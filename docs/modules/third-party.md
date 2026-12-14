# `third_party/` 模块文档（第三方引擎资产、源码归档与合规边界）

`third_party/` 保存项目依赖的上游中国象棋引擎运行时、WebAssembly 重建原料以及 GPL 对应源码压缩包。该目录与 `extension/engine/` 共同确保引擎二进制的完整性验证与开源许可合规。

---

## 1. 目录结构与文件说明

| 路径 | 对应上游 | 用途与去向 |
| --- | --- | --- |
| `third_party/pikafish/runtime.json` | `official-pikafish/Pikafish` `Pikafish-2026-09-06` | 原生引擎元数据：可执行文件路径、共享 NNUE 相对路径、双 SHA-256、默认线程（4）与 Hash（128 MiB） |
| `third_party/pikafish/runtime/Pikafish-Windows-x86-64-universal.exe` | 同上 | 未修改的 Windows 64 位通用原生可执行程序（运行时自动匹配 AVX2/BMI2 等指令集），供 `native-host/host.py` 调用 |
| `third_party/pikafish/Pikafish-2026-09-06-source.tar.gz` | 同上 | 原生可执行程序对应的上游完整 GPL 源码归档 |
| `third_party/pikafish/SOURCE.md` | — | 原生运行时来源、SHA-256 与许可留存说明 |
| `third_party/pikafish-wasm/pikafish.js` & `pikafish.wasm` | `brianhliou/pikafish-wasm` `v0.1.0` | 未修改的浏览器 WASM/Emscripten 构建产物（SIMD128 + 8 线程池），与 `extension/engine/pikafish/` 保持逐字节一致 |
| `third_party/pikafish-wasm/Pikafish-6a59ee2f-source.tar.gz` | `official-pikafish/Pikafish` `@6a59ee2f` | WASM 编译所基于的 Pikafish 上游源码归档 |
| `third_party/pikafish-wasm/pikafish-wasm-v0.1.0-source.tar.gz` | `brianhliou/pikafish-wasm` `@4262e0f0` | 浏览器胶水层与构建仓库源码归档 |
| `third_party/pikafish-wasm/build.sh` & `source.patch` | 同上 | 使用 `emscripten/emsdk:3.1.74` 重建 `pikafish.js` / `pikafish.wasm` 的构建脚本与补丁（仅暴露 `pikafish_initialize` 与 `pikafish_command`） |
| `third_party/pikafish-wasm/SHA256SUMS`、`SOURCE.md`、`UPSTREAM-README.md` | 同上 | 校验和、重建命令与上游说明；打包时会复制到 `extension/engine/pikafish/source/` |
| `third_party/fairy-stockfish-b2e693ef.tar.gz` | Fairy-Stockfish `@b2e693ef` | 兼容回退引擎 `extension/engine/stockfish.*` 的 GPL 对应源码；打包时复制到 `extension/engine/corresponding-source.tar.gz` |

---

## 2. 共享 NNUE 网络与多处强校验点

项目**仅保留一份共享 NNUE 权重文件**，存放于 `extension/engine/pikafish/pikafish.nnue`（50,706,378 字节，对应 `2026-09-06` `master-net`，架构 `(62083, 1024, 32, 32, 1)`）。`.gitignore` 明确排除了在 `third_party/pikafish/runtime/` 下重复存放副本。

`third_party/pikafish/runtime.json` 通过相对路径 `../../extension/engine/pikafish/pikafish.nnue` 引用该网络。

以下校验点绑定了固定的 SHA-256 哈希，**更新任何引擎或 NNUE 文件时必须同步更新全部位置**：

| 资产 | 固定 SHA-256 | 校验位置 |
| --- | --- | --- |
| `pikafish.nnue` | `7d13d73569a9b571ba0eb20cf1596247bc2a42738967e61afef6482b231e900e` | `extension/pikafish-worker.js`（同时校验字节数）、`scripts/check.cjs`、`third_party/pikafish/runtime.json`、`native-host/host.py`（通过 `config.json`） |
| `pikafish.js` | `17bc398028450c4c56df27812324cca8e5af9e2c86662f4a0d7f5b328270df3a` | `scripts/check.cjs`、`third_party/pikafish-wasm/SHA256SUMS` |
| `pikafish.wasm` | `b437f89ca16a1ff9181878813d1991f60b22067dca6b3feb79a26033224a83b1` | `scripts/check.cjs`、`third_party/pikafish-wasm/SHA256SUMS` |
| `Pikafish-Windows-x86-64-universal.exe` | `0d57d64c212e78f96cba9e5e4f140d8872f8faa42ea631a27ab6c5db08509da3` | `third_party/pikafish/runtime.json`、`scripts/install-pikafish.ps1`、`native-host/host.py` |

---

## 3. WASM 引擎重建流程

如需从源码复现 `pikafish.js` 与 `pikafish.wasm`，可在 `third_party/pikafish-wasm/` 目录下执行（详见 [third_party/pikafish-wasm/SOURCE.md](../../third_party/pikafish-wasm/SOURCE.md)）：

```sh
mkdir pikafish-rebuild
tar -xzf Pikafish-6a59ee2f-source.tar.gz --strip-components=1 -C pikafish-rebuild
mkdir -p pikafish-rebuild/wasm
cp build.sh source.patch pikafish-rebuild/wasm/
cd pikafish-rebuild
patch -p1 < wasm/source.patch
docker run --rm -v "$PWD:/src" -w /src emscripten/emsdk:3.1.74 bash wasm/build.sh
```

---

## 4. 许可证与合规要求

- **引擎源码与 WASM 胶水层**：遵循 **GPL-3.0-or-later**。任何二进制分发都必须同时保留许可证文件（`Copying.txt` / `LICENSE`、`AUTHORS`）及对应源码归档与补丁。
- **NNUE 神经网络权重（`pikafish.nnue`）**：**不属于 GPL 授权范围**，受独立 `NNUE-License.md` 条款约束（仅限合法用途，未经许可禁止商业使用，衍生权重同样适用）。分发与文档中不得将其表述为 GPL 或无限制授权。
- 完整声明见根目录 [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)。
