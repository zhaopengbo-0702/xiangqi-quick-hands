# `extension/` 模块文档（Chrome / Edge MV3 浏览器扩展本体）

`extension/` 是象棋快手的核心运行时代码与随包分发目录。浏览器以“加载解压缩的扩展”方式直接加载该目录；`npm run package` 也会直接将该目录打包为发行压缩包。

---

## 1. 清单配置与安全边界（`manifest.json`）

- **Manifest 版本**：MV3，要求 `minimum_chrome_version: "116"`（依赖 Offscreen Document、COOP/COEP 跨源隔离与 `SharedArrayBuffer`）。
- **权限**：`storage`、`offscreen`、`nativeMessaging`、`scripting`。
- **站点范围**：仅限 `https://play.xiangqi.com/*`。
- **内容脚本双世界注入**（`run_at: "document_idle"`）：
  - `world: "MAIN"`：`page-bridge.js`
  - `world: "ISOLATED"`：`site-adapter.js`、`content.js`
- **跨源隔离与 CSP**：
  - `cross_origin_opener_policy: same-origin`
  - `cross_origin_embedder_policy: require-corp`
  - `extension_pages` CSP 允许 `'wasm-unsafe-eval'` 与同源 `worker-src 'self'`，保障多线程 Pikafish WASM + SIMD128 运行。

---

## 2. 目录与文件清单

| 文件 / 子目录 | 运行环境 | 核心职责 |
| --- | --- | --- |
| `manifest.json` | 扩展清单 | 权限、内容脚本双世界配置、COOP/COEP 与 CSP 声明 |
| `page-bridge.js` | 页面 MAIN World | 读取 React Fiber 已提交状态树，输出标准化原始棋局快照 |
| `site-adapter.js` | 内容脚本 ISOLATED World | 路由判定、FEN/坐标标准化、落子前严格校验、反侦查随机停顿与偏移、落子派发与回执确认 |
| `content.js` | 内容脚本 ISOLATED World | Shadow DOM 悬浮面板 UI、缩放/拖拽、PCHIP 评估映射与本局评估曲线、自动行棋与开局补采主循环 |
| `background.js` | MV3 Service Worker | 消息来源与 URL 鉴权、单引擎所有权锁、后台运行标签页订阅与重启恢复、扩展按钮与热恢复注入 |
| `engine-client.js` | MV3 Service Worker | 按需创建/复用 Offscreen 文档、搜索串行队列与代际取消、中继 `xq-pikafish-native` 端口到 Native Messaging |
| `offscreen.html` | Offscreen Document | 依次加载 `wasm-engine.js`、`native-engine.js` 与 `type="module"` 的 `offscreen.js` |
| `offscreen.js` | Offscreen Document | UCI 协议封装、FEN/走法历史校验与重建验证、自适应预算评估、超时看门狗与 100ms 后台心跳 |
| `native-engine.js` | Offscreen Document | 定义 `PikafishProtocol`（0–9 与 1–10 行号转换）、Native 端口连接、`createPikafishEngine` 优先级调度 |
| `wasm-engine.js` | Offscreen Document | 创建 `pikafish-worker.js` Web Worker、校验 NNUE 验证标志与转发 UCI 指令 |
| `pikafish-worker.js` | Web Worker | 拉取并校验 `pikafish.nnue` SHA-256、写入 Emscripten 虚拟 FS `/pikafish.nnue`、执行 depth-1 探测并响应指令 |
| `engine/pikafish/` | 随包引擎资产 | `pikafish.js`、`pikafish.wasm`、`pikafish.nnue`、`LICENSE`、`NNUE-License.md` 及 `source/` GPL 对应源码 |
| `engine/stockfish.*` | 兼容回退资产 | 旧版 Fairy-Stockfish WASM（供兼容测试及无 Pikafish 环境回退）及 `POLICY.md` / `SOURCE.md` |
| `icons/` | 静态资源 | 扩展图标（`icon32.png`、`icon128.png`）与面板 Lucide SVG 图标（通过 `web_accessible_resources` 暴露给站点） |

---

## 3. 四层运行时模块详解

### 3.1 页面主世界桥接：`page-bridge.js`

- **单例保护**：挂载在 `window.__xiangqiAssistantBridgeV3`（销毁旧版 `__xiangqiAssistantBridgeV2`），提供 `{ version: 3, isAlive(), destroy() }`，防止重复注入导致多余监听器。
- **React Fiber 安全遍历（`committedAncestors`）**：
  - 从 `#game-grid`（分析模式下允许回退到 `#puzzle-board .board-container`）查找 `__reactFiber$` / `__reactInternalInstance$`。
  - 从 `rootState.current`（已提交的根 Fiber，`tag === 3`）向下重建宿主节点路径，规避 React bailout 子节点残留旧 `return` 指针的问题；同时限制候选集 ≤ 512、深度 ≤ 150、扫描节点 ≤ 4096，**绝不读取全局 store**。
- **路由模式识别（`routeMode`）**：
  - `computer`：`/computer-play`
  - `online`：`/play`、`/game/:id`
  - `puzzle`：`/puzzle/:id`、`/puzzle/:id/P`、`/puzzle/:id/C`、`/puzzle/race/:id`（排除 `custom`/`stats`/`record`/纯 `race` 列表页）
  - `analysis`：`/analysis/board`、`/review`、`/note`、`/lessons`、`/learn`、`/editor`、`/game-database`、`/watch`
- **关键安全约束**：
  - 题库模式下仅读取 `puzzle.initial_fen`、`movesHistory`（过滤 `initMove`）、状态与计时字段，**严禁读取 `answerTree` 或 `model_answer`**。
  - 在线模式下基于 `timers.server_clock`、`game_secs`、`move_secs` 实时计算 `clockRemainingMs`（每日棋 `isDaily` 不计时）。
  - 仅在 `moves.length === moveCount` 且所有走法均符合合法 UCI 格式（且长度 ≤ 1024）时输出 `completeUciMoves`。
- **跨世界通信协议**：监听同源 `window.postMessage`，校验 `type === "xiangqi-assistant:read:v3"`、32 位十六进制 `nonce` 与非负整数 `requestId`，回传 `type === "xiangqi-assistant:state:v3"`。

### 3.2 站点适配器与反侦查操作：`site-adapter.js`

以 UMD 形式同时导出给浏览器全局 `XiangqiSiteAdapter` 与 Node 测试模块（导出函数：`XiangqiSiteAdapter`、`normalizeFen`、`positionKey`、`routeMode`、`parseMove`、`displayCell`、`boardArray`、`applyPlacement`、`normalizeSnapshot`、`operationPattern`）。

- **标准化与坐标映射**：
  - `normalizeFen`：校验 10×9 棋盘与双王唯一性，将站点可能使用的红方标记 `r` 转为 `w`，将马/象字符 `h/H/e/E` 统一为 `n/N/b/B`。
  - `displayCell(square, flipped)`：在棋盘翻转时做 `file: 'a'..'i' ↔ 'i'..'a'`、`rank: 1..10 ↔ 10..1` 镜像转换，定位 `#game-grid .square` 的 `${rank}-${file}` 类名。
  - `applyPlacement(fen, move)`：在本地预推演走法后的棋子排布字符串，用于落子后的网站回执比对（校验起点非空、属于己方且终点非己方棋子）。
- **落子状态机（`play(bestmove, expected, options)`）**：
  1. `actionStage = "before-selection"`：检查取消与截止时间 → 重读棋盘并执行 `assertReady`（参与者身份、非观战/只读、剩余时间 ≥ 150ms、无弹窗遮挡、`gameKey`/`boardKey`/`flipBoard` 一致、90 格与最小尺寸就绪）。
  2. **反侦查辅助（`options.varyOperations === true`）**：
     - `operationPattern(random)` 生成两段有界随机停顿：`beforeSelectionMs ∈ [80, 220]` ms、`afterSelectionMs ∈ [60, 150]` ms。
     - `operationPause` 自动扣除 350ms 安全余量，绝不挤占截止时间；选子前停顿结束后会**重新读取并校验棋盘**，防止停顿期间局面变化导致误点。
     - `clickTarget(element, vary)` 在目标元素矩形内按 `[0.42, 0.58]` 比例随机采样点击坐标，先用 `document.elementFromPoint` 校验未被网站弹窗遮挡（遮挡时抛出 `XQ_BOARD_OBSCURED`），再依次派发同坐标的 `mousedown`、`mouseup`、`click` 事件。
  3. `actionStage = "selected"`：点击起点棋子 → 停顿 → 重读棋盘校验并确认 `.selected-piece` 已生效。
  4. `actionStage = "destination-dispatched"`：在目标格派发点击前立刻切换阶段（回调 `onStage`）；**一旦进入此阶段，输入截止时间结束，不再重试或补发任何点击**，仅以只读方式轮询确认网站已接收该步（支持对手秒回导致 `recentPositions` 中出现预期排布的识别）。
- **错误码约定**：`XQ_BOARD_NOT_READY`、`XQ_STATE_SYNC`、`XQ_READ_TIMEOUT`、`XQ_ACTION_TIMEOUT`、`XQ_CONTEXT_CHANGED`、`XQ_POSITION_CHANGED`、`XQ_BOARD_OBSCURED`、`XQ_CANCELLED`、`XQ_PUZZLE_WRONG`、`XQ_GAME_ENDED`。

### 3.3 控制面板与主控制器：`content.js`

- **UI 与隔离**：在 `document.documentElement` 下挂载 `#xq-quick-hands`，使用 `attachShadow({ mode: 'open' })` 隔离页面样式。
- **拖拽与整体缩放**：
  - 标题栏拖动定位，双击恢复默认位置与 100% 比例；8 方向句柄（`n/s/e/w/ne/nw/se/sw`）与 `A− / A+`（步进 10%）同步缩放 `zoom`（范围 `0.8 ~ 2.5`，受视口宽度自适应限制）。
  - 窄屏（`innerWidth < 700`）发起走子时自动收起面板。
- **持久化设置（`chrome.storage.local`）**：
  - `movetime`：默认 `3500`（可选 `800 / 1800 / 2800 / 3500` ms）
  - `mode`：`'adaptive'`（默认）或 `'fixed'`
  - `balance`：默认 `0.65`（范围 `0 ~ 1`，步进 `0.05`）
  - `varyOperations`：默认 `true`（“反侦查辅助”开关）
  - `panelLayout`：`{ scale, width, height, left, top }`
- **评估显示与本局走势**：
  - `normalizedEvaluation` 实现 `tanh(0.015 * cp)` + 6 节点保单调 PCHIP 插值并裁剪至 `[-0.999999, 0.999999]`（详见 [evaluation-mapping.md](../evaluation-mapping.md)）。
  - `evaluationCurveSegments` / `evaluationCurvePath` / `renderEvaluationHistory` 绘制本局平滑 SVG 曲线，支持鼠标悬停、触摸与键盘聚焦读数，自动按参与控制方统一视角，并在开始自动/走一步时对 `initFen` 做 650ms 第 0 手真实开局补采（详见 [evaluation-history.md](../evaluation-history.md)）。
- **主循环与安全防护**：
  - `tick()` 每 110ms 轮询页面状态；后台标签页定时器被浏览器节流时，由 `XQ_BACKGROUND_PULSE` 唤醒并调用 `flushPageTasks()` 驱动 `waitForPageTask` 与 `tick()`。
  - 暂停二次确认（`requestPause` 弹出 8 秒有效期的确认条，支持 `Esc` 取消，避免误触）。
  - 单步硬保护：单步耗时上限 `min(5000, remaining - 200)` ms，搜索时间上限 `min(budget, max(500, remaining - 900))` ms；非必杀局面要求至少达到 `depth >= 6` 才落子。
  - 可恢复错误自动等待恢复（`XQ_STATE_SYNC`、`XQ_READ_TIMEOUT`、`XQ_BOARD_NOT_READY`、`XQ_BOARD_OBSCURED`、`XQ_POSITION_CHANGED`），但**若错误发生在 `destination-dispatched` 之后则禁止自动重试**，防止重复落子。
  - 扩展热更新/上下文失效（`Extension context invalidated`）时调用 `invalidateContext()` 彻底销毁定时器与事件监听，防止僵尸脚本残留。

### 3.4 后台服务与引擎调度：`background.js`、`engine-client.js`

- **权限与单实例锁（`background.js`）**：
  - `isSupportedTab` 严格校验 `sender.id === chrome.runtime.id`、`sender.frameId === 0`、`origin === 'https://play.xiangqi.com'` 以及通过 `chrome.tabs.get` 核对实时标签页 URL（兼容 SPA 导航后 `sender.url` 滞留在旧路径的问题）。
  - 全局 `owner = { tabId, requestId }` 保证同一时刻仅有一个标签页占用引擎；关闭标签页自动取消当前搜索并撤销后台订阅。
- **后台心跳与 Service Worker 重启恢复**：
  - `backgroundTabs` 记录活跃运行中的标签页及其 `sessionId` 和 `documentId`。
  - 订阅数 > 0 时通知 Offscreen 启动 100ms 定时器，Offscreen 回发 `XQ_BACKGROUND_HEARTBEAT` 驱动 `background.js` 向对应标签页派发 `XQ_BACKGROUND_PULSE`。
  - 若 Service Worker 被浏览器回收后由存活的 Offscreen 心跳重新唤醒，`recoverBackgroundSubscriptions()` 会向已打开的对局标签页查询 `XQ_BACKGROUND_STATUS`，仅恢复原本已在运行的会话（绝不注入脚本或擅自开启自动行棋）。
- **面板热恢复（`recoverTab`）**：
  - 在 `onInstalled`、`onStartup` 及点击扩展工具栏图标（`chrome.action.onClicked`）时先发 `XQ_PING`，无响应时按顺序重新注入 `MAIN` 世界的 `page-bridge.js` 与 `ISOLATED` 世界的 `site-adapter.js` + `content.js`；非棋站页面点击图标则打开 `https://play.xiangqi.com/computer-play`。
- **Offscreen 管理与端口中继（`engine-client.js`）**：
  - 按需通过 `chrome.offscreen.createDocument({ reasons: ['WORKERS'] })` 创建 `offscreen.html`，通过 `searchTail` 串行化所有分析任务，并用递增 `generation` 丢弃已取消请求；停止心跳时绝不为了停止而新建 Offscreen 文档。
  - 仅允许来源为 `offscreen.html` 且无 `sender.tab` 的扩展内部连接名为 `xq-pikafish-native` 的运行时端口，将其双向中继至 `chrome.runtime.connectNative('com.xiangqi.quick_hands.pikafish')`。

### 3.5 Offscreen 与引擎后端：`offscreen.js`、`native-engine.js`、`wasm-engine.js`、`pikafish-worker.js`

- **坐标边界转换（`PikafishProtocol`）**：
  - 扩展内部与 Xiangqi.com 统一使用 `a..i` × `1..10`；Pikafish UCI 原生使用 `a..i` × `0..9`。
  - `toNativeCommand` 与 `fromNativeLine` 在边界处自动转换 `position ... moves`、`bestmove`、`ponder`、`info ... pv/currmove`、`perft` 与 `Checkers:` 中的行号；FEN 棋子排布保持原样。
- **后端选择优先级（`createPikafishEngine`）**：
  1. 优先尝试 `createNativePikafishEngine`（经由 `xq-pikafish-native` 端口连接本地 `host.py` + 原生 Pikafish）。
  2. 若原生通道不可用且报错**不是** NNUE/SHA-256 完整性错误，则自动回退到 `createPikafishWasmEngine`（记录 `nativeError`）。
  3. 两种 Pikafish 后端均强制要求启动时完成真实 `depth 1` 探测并观测到 `NNUE evaluation using ...` 证据；WASM Worker 在 `importScripts` 前还会强制校验 `pikafish.nnue` 字节长度（50,706,378）与 SHA-256。
  4. 仅当无 `createPikafishEngine` 时（如兼容验证页）才回退至 `Stockfish`（Fairy-Stockfish）。
- **自适应预算与搜索保护（`offscreen.js`）**：
  - 完整搜索与重要性公式详见 [extension/engine/POLICY.md](../../extension/engine/POLICY.md)。
  - 关键常量：`MAX_MOVETIME = 3500` ms、`WATCHDOG_MS = 4300` ms、`MIN_DEPTH = 6`、`PROBE_MS = 450` ms、`MIN_ALLOCATION_MS = 650` ms；取消搜索时直接重置/重启引擎以防迟到 `bestmove` 污染下一次搜索。

---

## 4. 扩展内部消息协议一览

| 消息通道 | `type` | 方向 | 作用 |
| --- | --- | --- | --- |
| `window.postMessage` | `xiangqi-assistant:read:v3` / `state:v3` | `site-adapter.js` ↔ `page-bridge.js` | 带 32-hex nonce 读取 React Fiber 棋局快照 |
| `chrome.runtime` | `XQ_WARMUP` | `content.js` → `background.js` | 预热引擎并返回后端与 NNUE 状态 |
| `chrome.runtime` | `XQ_ANALYZE` | `content.js` → `background.js` | 请求计算局面（含可选 `initialFen` / `moves`） |
| `chrome.runtime` | `XQ_CANCEL` | `content.js` → `background.js` | 取消当前进行中的搜索 |
| `chrome.runtime` | `XQ_BACKGROUND` | `content.js` → `background.js` | 注册或注销后台运行心跳订阅 |
| `chrome.tabs` | `XQ_PING` / `XQ_TOGGLE_PANEL` | `background.js` → `content.js` | 健康探活与切换面板展开/收起 |
| `chrome.tabs` | `XQ_BACKGROUND_STATUS` / `XQ_BACKGROUND_PULSE` | `background.js` → `content.js` | 重启恢复查询运行态与后台节拍唤醒 |
| `chrome.runtime` | `XQ_ENGINE_WARMUP` / `XQ_ENGINE_ANALYZE` / `XQ_ENGINE_CANCEL` / `XQ_ENGINE_PULSE` | `engine-client.js` → `offscreen.js` | 控制离屏引擎预热、搜索、取消与 100ms 心跳定时器 |
| `chrome.runtime` | `XQ_BACKGROUND_HEARTBEAT` | `offscreen.js` → `background.js` | 100ms 保活心跳，驱动后台标签页节拍 |
| `chrome.runtime.Port` | `xq-pikafish-native` | `native-engine.js` ↔ `engine-client.js` ↔ Native Host | 透传受限 JSON 格式 UCI 指令与引擎逐行输出 |

---

## 5. 修改本模块后的必检事项

1. 运行 `npm.cmd run check`：校验全部 9 个 JS 语法、清单版本与内置 Pikafish/NNUE 哈希。
2. 运行 `npm.cmd test`：覆盖 `page-bridge`、`adapter`、`adapter-recovery`、`operation-variation`、`controller`、`background-pulse`、`lifecycle`、`online-contract`、`puzzle-contract`、`engine`、`wasm-engine`、`native-engine`、`native-relay`。
3. 严禁削弱落子前校验（`assertReady`、取消与截止时间检查、弹窗遮挡检测、禁止 `destination-dispatched` 后重发）及题库禁止读取答案的契约。
