# 项目文档索引（`docs/`）

本目录集中维护 `xiangqi-quick-hands`（象棋快手）的模块架构文档与评估算法规范。进行任何代码开发后，请按根目录 [AGENTS.md](../AGENTS.md) 中的规范同步更新对应文档。

## 一、仓库目录模块文档（`docs/modules/`）

| 仓库目录 / 模块 | 模块文档 | 核心内容摘要 |
| --- | --- | --- |
| `extension/` | [docs/modules/extension.md](modules/extension.md) | MV3 扩展本体：四层运行时架构、消息协议、React Fiber 桥接、站点适配与反侦查辅助、控制面板 UI、后台心跳、自适应引擎调度与 WASM/Native 后端 |
| `native-host/` | [docs/modules/native-host.md](modules/native-host.md) | 本地原生 Pikafish 伴随桥接：`host.py` 帧协议、配置与 SHA-256 校验、UCI 命令白名单、初始化探测状态机与进程生命周期 |
| `third_party/` | [docs/modules/third-party.md](modules/third-party.md) | 第三方引擎资产与对应源码：Pikafish 原生运行时、Pikafish WASM 构建源码与补丁、Fairy-Stockfish 源码、完整性校验值与 GPL/NNUE 许可边界 |
| `scripts/` | [docs/modules/scripts.md](modules/scripts.md) | 工程脚本工具链：静态校验、本地诊断服务、Playwright 真实浏览器冒烟测试、本地原生主机安装/卸载、图表生成与发行包构建 |
| `tests/` | [docs/modules/tests.md](modules/tests.md) | 15 个 Node.js 单元与契约测试套件清单、覆盖矩阵、运行命令与平台行为说明 |
| `docs/` & `.github/` | [docs/modules/docs-and-ci.md](modules/docs-and-ci.md) | 文档体系、CI 自动验证与打包流水线（`.github/workflows/ci.yml`）及版本发布规范（`.github/releases/`） |

## 二、评估算法与专题文档

| 文档 | 说明 |
| --- | --- |
| [docs/evaluation-mapping.md](evaluation-mapping.md) | 引擎百分兵分（cp）到面板六位局势指数的 `tanh + PCHIP` 完整数学转换与推导 |
| [docs/evaluation-history.md](evaluation-history.md) | 本局评估走势记录规则、我方视角转换、第 0 手开局补采与 SVG 三次 Hermite 平滑曲线公式 |
| [docs/evaluation-curve.md](evaluation-curve.md) | 面板评估绝对值 $`q(\mathrm{cp})`$ 的分段解析式及 Python 绘图入口 |
| [docs/cumulative-advantage.md](cumulative-advantage.md) | v2.8.0 平均优势归一化积分的历史归档文档（v3.0.0 已从面板移除，仅供查阅） |

## 三、外部规范与项目根文档

- [README.md](../README.md)：面向用户的功能介绍、安装更新与页面支持列表
- [CONTRIBUTING.md](../CONTRIBUTING.md)：开发环境、验证要求、打包与原生主机调试说明
- [extension/engine/POLICY.md](../extension/engine/POLICY.md)：引擎搜索契约、历史步校验、重要性评估公式与限制说明
- [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md)：第三方组件清单与独立许可说明
- [CHANGELOG.md](../CHANGELOG.md)：逐版本变更历史

## 四、运行时数据流总览

```text
play.xiangqi.com 页面 DOM / React Fiber
  │
  ▼ (MAIN World)
extension/page-bridge.js
  │  window.postMessage (xiangqi-assistant:read:v3 / state:v3, 32-hex nonce)
  ▼ (ISOLATED World)
extension/site-adapter.js  <──>  extension/content.js (Shadow DOM 控制台 & 自动行棋循环)
  │  chrome.runtime.sendMessage (XQ_WARMUP / XQ_ANALYZE / XQ_CANCEL / XQ_BACKGROUND)
  ▼ (MV3 Service Worker)
extension/background.js  <──>  extension/engine-client.js (Offscreen 生命周期 & Native 端口中继)
  │  chrome.runtime.sendMessage (target: 'offscreen') / Port ('xq-pikafish-native')
  ▼ (Offscreen Document)
extension/offscreen.html + offscreen.js (UCI 调度 / 自适应预算 / 100ms 后台心跳)
  ├── 优先: extension/native-engine.js ──(Native Messaging)──> native-host/host.py ──> 本地 Pikafish.exe
  └── 默认回退: extension/wasm-engine.js ──(Web Worker)──> extension/pikafish-worker.js ──> pikafish.wasm + pikafish.nnue
```
