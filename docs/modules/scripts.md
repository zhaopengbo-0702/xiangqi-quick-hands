# `scripts/` 模块文档（校验、诊断、冒烟测试与打包工具链）

`scripts/` 包含项目全部开发辅助脚本，覆盖静态完整性检查、本地诊断服务、真实浏览器 Playwright 冒烟测试、Windows 本地原生主机安装/卸载、扩展图标生成、评估曲线绘图及发行包构建。仓库本身无 `npm install` 第三方运行时依赖（仅 Playwright 冒烟脚本与 Matplotlib 绘图脚本需按需提供外部环境）。

---

## 1. `package.json` 入口命令映射

| npm 命令 | 对应脚本 | 作用 |
| --- | --- | --- |
| `npm.cmd test` | `node --test tests/*.test.cjs` | 执行全部 15 个 Node.js 自动化测试套件 |
| `npm.cmd run check` | `node scripts/check.cjs` | 校验扩展 JS 语法、MV3 清单与内置引擎/NNUE 哈希 |
| `npm.cmd run verify` | `node scripts/dev-server.cjs` | 启动本地诊断与兼容验证 HTTP 服务（默认 `127.0.0.1:8791`） |
| `npm.cmd run package` | `powershell -NoProfile -ExecutionPolicy Bypass -File scripts/package.ps1` | 校验版本一致性、同步 GPL 源码并打包发行 zip 及 `SHA256SUMS.txt` |

---

## 2. 全部脚本清单与职责

### 2.1 质量检查与发行打包

| 脚本 | 运行环境 | 核心职责 |
| --- | --- | --- |
| `scripts/check.cjs` | Node.js 22 | 1) 对 `extension/` 下全部 9 个 JS 文件执行 `node --check` 语法检查；2) 校验 `offscreen.html`、兼容 `stockfish.*`、图标文件存在；3) 校验 `pikafish.js`、`pikafish.wasm`、`pikafish.nnue` 的精确 SHA-256；4) 确认 `manifest_version === 3`。 |
| `scripts/package.ps1` | Windows PowerShell | 1) 强制校验 `extension/manifest.json` 与 `package.json` 版本号严格一致且符合 `X.Y.Z`；2) 将 `third_party/fairy-stockfish-b2e693ef.tar.gz` 复制到 `extension/engine/corresponding-source.tar.gz`，并将 `third_party/pikafish-wasm/` 的 7 个构建/源码/校验文件同步至 `extension/engine/pikafish/source/`；3) 打包 `extension/*` 为根目录 `xiangqi-quick-hands-v<version>.zip` 并生成匹配文件名的 `SHA256SUMS.txt`。 |
| `scripts/make-icons.ps1` | Windows PowerShell (`System.Drawing`) | 绘制红底白框白字「帥」的 `extension/icons/icon32.png` 与 `extension/icons/icon128.png`。 |

### 2.2 本地原生主机管理与诊断

| 脚本 | 运行环境 | 核心职责 |
| --- | --- | --- |
| `scripts/install-pikafish.ps1` | Windows PowerShell + Python 3.9+ | 校验 `third_party/pikafish/runtime.json` 指定的 exe 与 NNUE 哈希；自动扫描 Edge/Chrome/Chromium 用户目录发现指向本仓库 `extension/` 的扩展 ID（或通过 `-ExtensionId` 手动指定）；在 `%LOCALAPPDATA%\XiangqiQuickHands\PikafishHost\` 生成 `host.py`、`host.bat`、`config.json`、`com.xiangqi.quick_hands.pikafish.json`、`installation.json`，并写入 `HKCU:\Software\...\NativeMessagingHosts\com.xiangqi.quick_hands.pikafish` 注册表项。支持参数 `-Threads`（1–16，默认 4）、`-Hash`（16–1024，默认 128）、`-PythonPath`、`-InstallDirectory`。 |
| `scripts/uninstall-pikafish.ps1` | Windows PowerShell | 校验 `installation.json` 标记后，仅清理匹配的 HKCU 注册表项与生成的 5 个宿主文件；不删除引擎文件与用户数据。 |
| `scripts/pikafish-diagnostic.cjs` | Node.js + 已安装本地主机 | 读取 `%LOCALAPPDATA%\XiangqiQuickHands\PikafishHost\` 配置，直接拉起 `host.py` 走完整 Native Messaging 帧握手、NNUE 探测与开局搜索，验证本机 Pikafish 可用性。 |
| `scripts/dev-server.cjs` | Node.js | 本地 HTTP 验证服务器（优先绑定 `127.0.0.1:8791`，冲突时尝试 `8792`）。首页提供同源 `POST /api/verify` 串行触发 `runDiagnostic()`；`/wasm` 页面提供带 COOP/COEP 头的 Fairy-Stockfish WASM 兼容性验证页。正常浏览器使用扩展不依赖此服务。 |

### 2.3 Playwright 真实浏览器冒烟测试（可选，需另行安装 Playwright 与 Chromium）

> 所有冒烟脚本均基于本地 HTML/React 夹具并拦截 `https://play.xiangqi.com/**`，**严禁对公开真人匹配执行自动化测试**；输出截图与日志保存在被 `.gitignore` 忽略的 `test-results/` 目录。

| 脚本 | 验证目标与关键环境变量 |
| --- | --- |
| `scripts/browser-smoke.cjs` | 端到端加载真实 `extension/`，在模拟 React Fiber 双缓冲树与 SPA 跳转夹具中验证自动行棋与恢复场景。支持互斥场景开关：`XQ_SMOKE_SYNC=1`（局面同步中断恢复）、`XQ_SMOKE_RELOAD=1`（扩展重载恢复）、`XQ_SMOKE_ACK=1`（延迟落子确认）、`XQ_SMOKE_BACKGROUND=1`（后台标签页心跳行棋），以及 `XQ_SMOKE_SIDE=red\|black`、`XQ_SMOKE_ARTIFACT_PREFIX`。 |
| `scripts/panel-smoke.cjs` | 在真实 Chromium 中验证 Shadow DOM 面板渲染、拖拽定位、8 方向缩放与 `A− / A+` 步进、布局持久化、字体尺寸、滚动条与收起行为。 |
| `scripts/puzzle-smoke.cjs` | 验证题库/竞速/分析模式契约、严禁读取 `answerTree`/`model_answer`（通过 getter 陷阱断言 `answerReads === 0`）、延迟确认与反侦查鼠标点击落点分布，并用独立 SciPy PCHIP 系数核对面板评分显示。 |
| `scripts/pikafish-wasm-smoke.cjs` | 结合 `dev-server.cjs` 与无头 Chromium 启动 `extension/pikafish-worker.js`，验证真实浏览器下 NNUE 校验、WASM 搜索深度 ≥ 6、合法着法与耗时 < 4300ms。 |

### 2.4 文档图表生成

| 脚本 | 运行环境 | 核心职责 |
| --- | --- | --- |
| `scripts/plot_evaluation_curve.py` | Python (`numpy`, `scipy`, `matplotlib`) | 使用与 `extension/content.js` 完全一致的 6 节点 PCHIP 参数生成 `docs/assets/evaluation-q-vs-cp.{png,svg,pdf,csv,json}`。 |

---

## 3. 修改本模块后的必检事项

1. 修改 `scripts/dev-server.cjs` 或诊断逻辑后，运行 `npm.cmd test`（重点覆盖 `tests/dev-server.test.cjs`）。
2. 修改 `scripts/check.cjs` 或 `scripts/package.ps1` 后，务必实测 `npm.cmd run check` 与 `npm.cmd run package`，并确认打包结果不提交到 Git 历史（`*.zip` 与 `/SHA256SUMS.txt` 已在 `.gitignore` 中忽略）。
