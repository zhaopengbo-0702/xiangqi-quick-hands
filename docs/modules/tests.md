# `tests/` 模块文档（Node.js 自动化单元与契约测试套件）

`tests/` 使用 Node.js 内置测试运行器（`node:test` + `node:assert/strict`）编写，零第三方测试框架依赖，共包含 **15 个测试文件**，全面覆盖扩展核心逻辑、协议边界、反侦查行为、后台心跳恢复、本地原生主机以及开发服务。

---

## 1. 运行方式与平台行为

```powershell
# 运行全部 15 个测试文件
npm.cmd test

# 运行单个测试文件（示例）
node --test tests/operation-variation.test.cjs
```

- **推荐环境**：Node.js 22 + Python 3.9+（`native-host.test.cjs` 与 `native-engine.test.cjs` 包含在 64 位 Windows 上拉起真实 `host.py` + `Pikafish-Windows-x86-64-universal.exe` 的集成测试；非 Windows 环境会自动跳过依赖 Windows 原生 exe 的用例）。
- CI 中（`.github/workflows/ci.yml`）在 `windows-latest` 上完整运行 `npm.cmd test`。

---

## 2. 测试文件与被测模块映射表

| 测试文件 | 用例数 | 主要覆盖源码 | 核心验证内容 |
| --- | ---: | --- | --- |
| `tests/page-bridge.test.cjs` | 7 | `extension/page-bridge.js` | React Fiber 已提交根路径重建、bailout 共享子节点处理、拒绝脱离 DOM 的宿主、遍历步数上限、v3 nonce 协议隔离旧协议与防重复监听 |
| `tests/adapter.test.cjs` | 22 | `extension/site-adapter.js` | FEN 标准化（红方 `r→w`、马/象字符统一）、翻转棋盘与第 10 路坐标映射、选子阶段暂停阻断落子、超时阻断、隐藏标签页落子、弹窗遮挡拦截、快速对手回子确认 |
| `tests/adapter-recovery.test.cjs` | 12 | `extension/site-adapter.js` | 落子状态机 `actionStage` 精确语义：`before-selection`/`selected` 阶段失败可安全恢复；`destination-dispatched` 之后绝不重发点击；确认阶段读超时容错与上下文切换/判错/终局停止 |
| `tests/operation-variation.test.cjs` | 11 | `extension/site-adapter.js` | **反侦查辅助专项**：停顿时间边界（含非法随机样本兜底）、点击坐标落在 `[0.42, 0.58]` 内且 `mousedown/mouseup/click` 三事件同点一致、偏移点击触发弹窗遮挡拦截、停顿期间取消/切局/超时安全中止 |
| `tests/online-contract.test.cjs` | 8 | `page-bridge.js`、`site-adapter.js` | 在线对局 `/game/:id` 参与者强证明、观战者可读但禁止落子、只读棋盘阻断、回放/终局/非己方回合阻断、路由与模式不匹配拦截、选子期间撤销参与者权限立即中止 |
| `tests/puzzle-contract.test.cjs` | 8 | `page-bridge.js`、`site-adapter.js` | 题库/练习/挑战/竞速/分析路由分类、**禁止读取 `answerTree`/`model_answer`**、完成/判错/只读暂停与重试独立 `gameID`、最后一步切只读后仍能正常确认、竞速计时与生存无计时区分、分析模式只分析不点击 |
| `tests/controller.test.cjs` | 128 | `extension/content.js` | 悬浮面板 UI 全部交互、缩放与拖拽布局持久化、评估映射与 PCHIP 本局走势图、第 0 手开局补采与重试退避、自动行棋与暂停二次确认、扩展上下文失效（`Extension context invalidated`）彻底清理资源 |
| `tests/background-pulse.test.cjs` | 13 | `extension/background.js` | 后台订阅顶级帧与实时对局 URL 鉴权、Service Worker 重启后由 Offscreen 心跳仅恢复活跃运行会话、取消订阅竞态防护、卡死标签页不阻塞其他会话、脉冲仅发往已订阅 `documentId` |
| `tests/lifecycle.test.cjs` | 8 | `extension/background.js` | 安装/启动/工具栏点击时的面板健康探活（`XQ_PING`）、按 MAIN → ISOLATED 顺序热恢复注入、多并发恢复按标签页串行防重复注入 |
| `tests/engine.test.cjs` | 19 | `extension/offscreen.js` | 引擎初始化与变体配置、开局搜索与单步预算上限、仅已完成的精确评分 PV 更新深度、FEN 与历史步合法性校验及 `d` 局面重建核对、取消搜索重置引擎防迟到 `bestmove`、自适应重要性评估公式 |
| `tests/wasm-engine.test.cjs` | 5 | `extension/wasm-engine.js`、`extension/pikafish-worker.js`、`extension/native-engine.js` | 原生不可用自动回退至 Pikafish WASM 并保留 `nativeError`、原生 NNUE 校验失败作为硬错误不静默降级、WASM 启动前校验 NNUE SHA-256 与 depth-1 探测、坐标边界与错误传递 |
| `tests/native-engine.test.cjs` | 4 | `extension/native-engine.js`、`extension/offscreen.js` | `PikafishProtocol` 命令与输出 0–9 ↔ 1–10 坐标转换（含 `moves`/`pv`/`ponder`/`perft`/`Checkers:`）、原生就绪必须同时满足 NNUE 证据与合法探测步、真实 Python Host + 官方原生 Pikafish 端到端自适应搜索 |
| `tests/native-host.test.cjs` | 6 | `native-host/host.py` | 分片 UTF-8 长度前缀帧解析与非法帧拒绝、并发写入帧完整性、UCI 命令白名单防注入与越界选项、配置来源白名单与双 SHA-256 校验、EOF 关闭子进程（含启动阶段）、真实原生 Pikafish 探测搜索与退出 |
| `tests/native-relay.test.cjs` | 4 | `extension/engine-client.js` | 仅允许本扩展 `offscreen.html` 建立 `xq-pikafish-native` 端口、双向转发 UCI 与引擎回复、原生启动失败关闭双端端口并透传错误、Offscreen 重试仅限 `XQ_ENGINE_WARMUP` 绝不重放 `XQ_ENGINE_ANALYZE` |
| `tests/dev-server.test.cjs` | 3 | `scripts/dev-server.cjs` | 验证页面内容标识、`/api/verify` 仅接受同源无负载 POST、并发诊断请求串行化且异常释放锁 |

---

## 3. 新增与维护测试规范

1. **命名规范**：统一使用 `tests/<topic>.test.cjs`，使 `npm.cmd test`（`node --test tests/*.test.cjs`）自动发现。
2. **反侦查与自动化改动要求**：凡涉及棋盘读取、随机化延迟、点击行为、节奏模拟、取消或恢复机制的改动，必须补充或更新对应测试（尤其是 `operation-variation.test.cjs`、`adapter.test.cjs`、`adapter-recovery.test.cjs`、`controller.test.cjs`），验证**超时边界、取消阻断、局面变化防护与禁止重复落子**均未被破坏。
3. **禁止外部网络依赖**：单元测试必须完全离线可重复执行，通过内存/模拟 DOM 或本地子进程构造夹具。
