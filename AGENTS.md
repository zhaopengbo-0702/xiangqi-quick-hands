# AGENTS.md — 象棋快手（`xiangqi-quick-hands`）项目级开发规范

本文件适用于在本仓库工作的全部 AI 编程代理与贡献者。开展任务前，请先查阅对应模块文档；完成代码开发后，必须遵循下方文档同步与验证规则。

---

## 一、核心规则：每次代码开发后必须同步更新对应文档

> **强制规则（Documentation Sync Rule）**
> 每次进行代码开发（包括新增功能、修改行为、调整消息协议/配置项/存储键/错误码、增删文件或脚本、变更测试套件、更新引擎资产或 CI 流程）后，**必须**在同一次任务中同步更新 `docs/` 下对应的模块文档（以及受影响的专题/算法文档或 `README.md`），不得只改代码不改文档。

### 执行要求

1. **按改动路径同步文档**：对照下表，定位并更新所有受影响的文档，确保文档中的文件清单、接口/消息协议、状态机逻辑、配置项、校验值与测试覆盖清单与最新代码完全一致。
2. **新增模块或文档时同步索引**：如新增了顶层目录模块、子模块文档或专题文档，必须同步更新 [`docs/README.md`](docs/README.md) 与本文件（`AGENTS.md`）中的文档索引。
3. **无影响说明**：仅当修改完全属于局部格式整理、注释调整或纯内部实现细节且不改变任何模块职责、文件结构、协议、配置或可观测行为时，方可不修改文档；但仍须核对对应文档并在任务总结中明确说明已核查且无需变更。

### 代码变更 → 对应文档映射表

| 代码改动范围 | 必须同步检查 / 更新的文档 |
| --- | --- |
| `extension/*.js`、`extension/manifest.json`、`extension/offscreen.html`、`extension/icons/` | [`docs/modules/extension.md`](docs/modules/extension.md)（涉及搜索策略时同步 [`extension/engine/POLICY.md`](extension/engine/POLICY.md)；涉及评分/走势曲线时同步 [`docs/evaluation-mapping.md`](docs/evaluation-mapping.md) 或 [`docs/evaluation-history.md`](docs/evaluation-history.md)；涉及用户可见功能时同步 [`README.md`](README.md)） |
| `native-host/host.py` | [`docs/modules/native-host.md`](docs/modules/native-host.md) |
| `third_party/**`、`extension/engine/**` | [`docs/modules/third-party.md`](docs/modules/third-party.md)、[`docs/modules/extension.md`](docs/modules/extension.md)、[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) |
| `scripts/**`、`package.json`（scripts 字段） | [`docs/modules/scripts.md`](docs/modules/scripts.md) |
| `tests/*.test.cjs` | [`docs/modules/tests.md`](docs/modules/tests.md) |
| `docs/**`、`.github/**`、`README.md`、`CHANGELOG.md`、版本号变更 | [`docs/modules/docs-and-ci.md`](docs/modules/docs-and-ci.md)、[`docs/README.md`](docs/README.md)、本文件 `AGENTS.md` |

---

## 二、项目文档索引

### 1. 文档总入口与仓库模块文档（`docs/`）

| 文档路径 | 对应仓库目录 | 内容摘要 |
| --- | --- | --- |
| [`docs/README.md`](docs/README.md) | 全局 | 文档总索引与四层运行时数据流总览 |
| [`docs/modules/extension.md`](docs/modules/extension.md) | `extension/` | MV3 清单、MAIN/ISOLATED 双世界桥接、站点适配与反侦查辅助、Shadow DOM 面板、Service Worker 后台心跳、Offscreen 自适应调度、WASM/Native 后端与完整消息协议表 |
| [`docs/modules/native-host.md`](docs/modules/native-host.md) | `native-host/` | `host.py` Native Messaging 帧协议、来源与 SHA-256 配置校验、UCI 白名单、初始化探测状态机与进程清理 |
| [`docs/modules/third-party.md`](docs/modules/third-party.md) | `third_party/` | Pikafish 原生运行时、Pikafish WASM 源码与补丁、Fairy-Stockfish 源码、多处 SHA-256 校验点、WASM 重建流程与 GPL/NNUE 分离许可边界 |
| [`docs/modules/scripts.md`](docs/modules/scripts.md) | `scripts/` | `npm` 脚本入口、静态检查、本地诊断服务、4 个 Playwright 冒烟脚本、本地原生主机安装/卸载、图标绘制与发行打包脚本 |
| [`docs/modules/tests.md`](docs/modules/tests.md) | `tests/` | 15 个 Node.js 自动化测试套件映射表、反侦查/契约测试覆盖范围、运行方式与新增测试规范 |
| [`docs/modules/docs-and-ci.md`](docs/modules/docs-and-ci.md) | `docs/` & `.github/` | 文档体系结构、GitHub Actions CI 流水线（`ci.yml`）、Release 日志与发版版本同步清单 |

### 2. 评估算法与专题文档（`docs/`）

| 文档路径 | 内容摘要 |
| --- | --- |
| [`docs/evaluation-mapping.md`](docs/evaluation-mapping.md) | 从引擎 `cp` 到面板六位局势指数的 `tanh + PCHIP` 完整数学公式 |
| [`docs/evaluation-history.md`](docs/evaluation-history.md) | 本局评估走势记录规则、我方视角转换、第 0 手开局补采与 SVG PCHIP 平滑曲线公式 |
| [`docs/evaluation-curve.md`](docs/evaluation-curve.md) | 面板绝对值 $`q(\mathrm{cp})`$ 分段解析式与 Python 绘图复现说明 |
| [`docs/cumulative-advantage.md`](docs/cumulative-advantage.md) | v2.8.0 平均优势积分的历史归档说明（v3.0.0 已移除，仅供查阅） |

### 3. 引擎契约与项目根文档

| 文档路径 | 内容摘要 |
| --- | --- |
| [`extension/engine/POLICY.md`](extension/engine/POLICY.md) | 引擎搜索契约、历史步重建核对、自适应重要性公式与结果字段定义 |
| [`README.md`](README.md) | 面向用户的安装更新指南、页面支持表与面板功能说明 |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | 开发环境、测试与验证要求、打包规范与原生主机调试说明 |
| [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) | 第三方组件来源与独立许可声明（GPL-3.0-or-later vs NNUE 非商业条款） |
| [`third_party/pikafish/SOURCE.md`](third_party/pikafish/SOURCE.md) | 官方原生 Pikafish 运行时来源与校验和 |
| [`third_party/pikafish-wasm/SOURCE.md`](third_party/pikafish-wasm/SOURCE.md) | Pikafish WASM 构建来源、校验和与 Docker Emscripten 重建步骤 |

---

## 三、开发约束与提交前验证清单

1. **零外部 npm 依赖**：核心代码与测试均基于原生 Web/Extension API、Node.js 22 内置模块与 Python 3.9+ 标准库，勿随意引入 `package.json` 依赖。
2. **保留核心安全不变量**：
   - 自动落子前必须保留局面/对局身份校验、截止时间校验、取消检查与弹窗遮挡检测；进入 `destination-dispatched` 阶段后严禁自动重发点击。
   - 题库模式下严禁读取 `answerTree` 或 `model_answer`。
   - 严禁削弱 Pikafish/NNUE 的 SHA-256 完整性校验或 `depth 1` NNUE 实测探测。
   - 严禁使用公开真人匹配执行自动化或冒烟测试。
3. **开发收尾必跑检查**（Windows PowerShell）：
   ```powershell
   npm.cmd test
   npm.cmd run check
   ```
   若修改涉及打包逻辑或版本号，还应核对 `package.json` 与 `extension/manifest.json` 版本一致并验证 `npm.cmd run package`（不提交生成的 `*.zip` 与 `/SHA256SUMS.txt`）。
