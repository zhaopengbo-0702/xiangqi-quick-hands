# `docs/` 与 `.github/` 模块文档（文档体系、CI 流水线与版本发布）

本模块涵盖仓库内的技术文档体系（`docs/` 与根目录说明文件）以及 GitHub Actions 持续集成与版本发行资产（`.github/`）。

---

## 1. `docs/` 文档体系

| 路径 | 分类 | 说明 |
| --- | --- | --- |
| `docs/README.md` | 文档总索引 | 汇总全部模块文档、算法文档、外部规范与运行时数据流图 |
| `docs/modules/*.md` | 仓库目录模块文档 | 按顶层目录拆分的 6 份工程实现文档（`extension`、`native-host`、`third-party`、`scripts`、`tests`、`docs-and-ci`），随代码变更同步更新 |
| `docs/evaluation-mapping.md` | 评估算法规范 | 自 v2.6.1 起：从 Pikafish NNUE 静态评估与搜索 `cp` 到 `tanh(0.015 * cp)` 再经 6 节点 PCHIP 插值输出六位局势指数的完整推导 |
| `docs/evaluation-history.md` | 评估走势规范 | 自 v2.7.0 起：本局评估点采集规则、我方视角统一、第 0 手 650ms 真实开局补采、节点斜率与 SVG 三次贝塞尔曲线绘制公式（对应 `extension/content.js`） |
| `docs/evaluation-curve.md` | 评估曲线解析式 | 绝对值 $`q(\mathrm{cp})`$ 的分段三次解析式及 Matplotlib 复现说明（对应 `scripts/plot_evaluation_curve.py`） |
| `docs/cumulative-advantage.md` | 历史归档 | v2.8.0 平均优势归一化积分公式与证明（v3.0.0 已从面板移除该功能，文档仅保留供查阅） |
| `docs/assets/` | 图表与数据资产 | 面板截图 `evaluation-history-panel.png` 及脚本导出的 `evaluation-q-vs-cp.{png,svg,pdf,csv,json}` |

---

## 2. 根目录说明与规范文档

| 文件 | 受众 / 角色 |
| --- | --- |
| `AGENTS.md` | 面向 AI 编程代理的项目级开发规范、强制文档同步更新规则与完整文档索引 |
| `README.md` | 面向终端用户与贡献者的项目总览、安装步骤、支持页面表、面板交互与评估说明 |
| `安装说明.html` | 面向终端用户的离线网页版安装与更新指南 |
| `CONTRIBUTING.md` | 贡献指南：开发环境、验证命令、打包规范与原生主机调试说明 |
| `CHANGELOG.md` | 逐版本变更记录 |
| `THIRD_PARTY_NOTICES.md` | 第三方组件（Pikafish、pikafish-wasm、Fairy-Stockfish、NNUE、Lucide 图标）来源与独立许可声明 |
| `LICENSE` | 项目源码主许可证（GPL-3.0-or-later） |

---

## 3. `.github/` 持续集成与发布日志

### 3.1 CI 工作流：`.github/workflows/ci.yml`

- **工作流名称**：`Verify and Package`
- **触发条件**：`push`、`pull_request`、`workflow_dispatch`
- **运行环境**：`windows-latest`，超时 15 分钟，权限仅 `contents: read`
- **执行步骤**：
  1. 检出代码，配置 Node.js `22` 与 Python `3.11`。
  2. `npm.cmd test`：运行全部 15 个单元测试与 Windows 原生 Pikafish 集成测试。
  3. `npm.cmd run check`：校验扩展语法、清单与 Pikafish/NNUE 哈希。
  4. `npm.cmd run package`：打包浏览器独立版 zip 并生成 `SHA256SUMS.txt`。
  5. 上传构建产物 `xiangqi-quick-hands-v<version>.zip` 与 `SHA256SUMS.txt` 为 Workflow Artifact（`if-no-files-found: error`）。

### 3.2 版本发布日志：`.github/releases/`

存放从 `v2.1.2.md` 至 `v3.0.0.md` 的各版本 GitHub Release 说明文档。

### 3.3 发版同步检查清单

变更版本号发布新版本时，以下位置必须保持一致：
1. `package.json` 中的 `version`
2. `extension/manifest.json` 中的 `version`（`scripts/package.ps1` 会强制校验二者相等）
3. `CHANGELOG.md` 与 `.github/releases/v<version>.md`
4. `README.md` 中的版本标题与下载链接（以及必要时的 `安装说明.html`）
5. `docs/` 下对应模块文档与受影响的算法文档
