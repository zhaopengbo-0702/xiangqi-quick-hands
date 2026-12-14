# `native-host/` 模块文档（本地原生 Pikafish 桥接服务）

`native-host/` 提供可选的本地原生引擎伴随程序（Native Messaging Host），使扩展在 Windows 上可以优先调用本机原生编译的 `Pikafish-Windows-x86-64-universal.exe` 以获得更高搜索速度；当本机未安装该组件时，扩展会自动回退到内置 Pikafish WASM，不影响正常使用。

---

## 1. 文件清单

| 文件 | 语言 / 运行要求 | 职责 |
| --- | --- | --- |
| `native-host/host.py` | Python 3.9+（仅依赖标准库） | 实现 Chrome/Edge Native Messaging stdio 帧通信、安全校验、UCI 命令白名单过滤与原生 Pikafish 子进程管理 |

---

## 2. 启动方式与配置文件契约

由 `scripts/install-pikafish.ps1` 安装到 `%LOCALAPPDATA%\XiangqiQuickHands\PikafishHost\` 并生成 `host.bat` 启动包装脚本及浏览器 Native Messaging 清单（主机名固定为 `com.xiangqi.quick_hands.pikafish`）。

### 命令行参数

```text
python -u host.py --config <config.json> <caller_origin> [--parent-window <hwnd>]
```

Windows 下启动时会调用 `msvcrt.setmode` 将 `stdin` / `stdout` 切换为二进制模式（`O_BINARY`），防止 CRLF 换行转换破坏 4 字节长度前缀帧。

### `config.json` 校验规则（`load_config`）

启动时必须通过全部以下校验，否则直接返回错误帧并退出（退出码 `1`）：

1. **`allowed_origins`**：长度为 1–8 的数组，每项必须严格匹配 `^chrome-extension://[a-p]{32}/$`，且调用方 `caller_origin` 必须在白名单内。
2. **文件与完整性校验**：
   - `enginePath` 与 `networkPath` 必须是存在的绝对路径且不含控制字符。
   - `engineSha256` 与 `networkSha256` 必须是合法的 64 位十六进制字符串，且与磁盘实际文件 SHA-256 完全一致。
3. **资源范围限制**：
   - `threads`：整数，范围 `1..16`（默认 `4`）。
   - `hash`：整数，范围 `16..1024` MiB（默认 `128`）。

---

## 3. 通信帧协议与 UCI 命令白名单

### 3.1 帧格式

遵循 Chromium Native Messaging 标准：
- 4 字节小端无符号整型长度前缀（`<I`）+ UTF-8 JSON 对象字节流。
- 单条消息上限：`MAX_MESSAGE_BYTES = 65536`（64 KB）。
- 输出使用 `Writer` 线程锁串行写入，防止并发写入截断帧。

### 3.2 下行指令白名单（`validate_command`）

仅接受 `{"type": "command", "command": "<uci>"}` 结构，指令长度 ≤ 8192 且仅允许可打印 ASCII（`0x20..0x7E`）：

- **基础控制**：`uci`、`isready`、`ucinewgame`、`d`、`eval`、`stop`、`quit`、`setoption name Clear Hash`
- **搜索指令**：
  - `go infinite`、`go perft 1`
  - `go movetime <N>`（`1 <= N <= 3500`）
  - `go depth <N>`（`1 <= N <= 128`）
- **允许的引擎选项**：
  - `Threads`（`1..16`）、`Hash`（`16..1024`）、`MultiPV`（`1..4`）、`Move Overhead`（`0..5000`）
  - `Ponder`（仅允许 `false`）、`UCI_ShowWDL`（`true`/`false`）
- **局面设置**：
  - `position startpos` 或 `position fen <FEN>`（校验 10×9 棋盘、双王唯一、半步数 `0..119`、回合数 `1..100000`）
  - 可选 `moves <m1> <m2> ...`（1–1024 步，每步符合 `[a-i][0-9][a-i][0-9]` 且起点 ≠ 终点）

**注意**：`EvalFile` 等涉及任意文件路径的选项不在运行时白名单中，仅由 `host.py` 在初始化阶段依据已校验的 `config.json` 内部下发，防止恶意消息篡改网络路径。

### 3.3 上行消息类型

- `{"type": "engine", "line": "<uci stdout line>"}`：逐行转发引擎 stdout（单行长度上限 16,000 字符）。
- `{"type": "ready", "name": "Pikafish", "version": "...", "nnue": "...", "networkSha256": "...", "threads": N, "hash": M, "enginePid": PID}`：初始化与 NNUE 探测通过后发送。
- `{"type": "error", "error": "..."}`：协议错误、非法指令或致命错误回报。

---

## 4. 初始化状态机与运行时保护（`NativeHost`）

1. **三线程 I/O 驱动**：独立守护线程分别读取 `stdin` 帧（`read_native`）、引擎 `stdout`（`read_engine`）和 `stderr`（`read_stderr`，保留最近 6 行），汇总至有界事件队列（`maxsize=256`）。
2. **启动状态机**（总超时 15 秒）：
   - `uci`：发送 `uci`，等待 `uciok`；下发 `Threads`、`Hash`、`EvalFile`、`Ponder false`、`position startpos`、`go depth 1`，转入 `probe`。
   - `probe`：要求同时观测到包含 `nnue` + `evaluation` + `using`（且不含 `disabled`）的日志行，以及合法的 `bestmove <move>`，随后发送 `isready` 转入 `synchronizing`。
   - `synchronizing`：收到 `readyok` 后转入 `ready` 并向扩展发送 `ready` 元数据消息。
3. **搜索看门狗与并发限制**：
   - 搜索进行中仅允许接收 `stop`、`isready`、`quit`，拒绝其他指令。
   - 超过 `3.6s` 自动补发一次 `stop`；超过 `4.3s` 判定超时并终止会话。
4. **干净退出（`close`）**：
   - 收到 `stdin` EOF 或 `quit` 时，优先写入 `quit\n` 等待 0.25s，超时则依次 `terminate()`（等 0.5s）→ `kill()`（等 0.5s），确保不遗留孤儿引擎进程。

---

## 5. 相关测试与调试工具

- 单元测试与真实引擎集成测试：[tests/native-host.test.cjs](../../tests/native-host.test.cjs)、[tests/native-engine.test.cjs](../../tests/native-engine.test.cjs)、[tests/native-relay.test.cjs](../../tests/native-relay.test.cjs)
- 安装 / 卸载脚本：[scripts/install-pikafish.ps1](../../scripts/install-pikafish.ps1)、[scripts/uninstall-pikafish.ps1](../../scripts/uninstall-pikafish.ps1)
- 本机诊断：[scripts/pikafish-diagnostic.cjs](../../scripts/pikafish-diagnostic.cjs)（通过 `npm.cmd run verify` 提供网页触发入口）
