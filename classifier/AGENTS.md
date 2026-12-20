# Classifier Agent Guide

为新的 GitHub 仓库生成 `classifier/<repo>.json` 时遵循本指南。字段语义见 [`README.md`](README.md)，实现见 `src/classify.rs` 与 `src/platform.rs`。

## 输出

- 文件：`classifier/<repo>.json`
- 结构：`{ "keep_extensions": [], "exclude_names": [], "platforms": [{ "name": "...", "patterns": ["..."] }] }`

## 生成步骤

1. **采集资产名**：覆盖多个版本（最新、较早版本、prerelease），避免只按单一版本写规则。
   ```bash
   gh release list --repo <owner>/<repo> --limit 10
   gh release view <tag> --repo <owner>/<repo> --json assets --jq '.assets[].name'
   ```
2. **确定 `keep_extensions` 与 `exclude_names`**：
   - `keep_extensions` 写资产名末段扩展名（`.tar.gz` → `gz`）；目标是直接可执行文件且无扩展名时用 `[]`。
   - 排除 checksums、签名、源码包、文档，以及无法解压的归档（`xz`、`bz2`、`7z` 等会被记为 `raw`）。
   - 未命中任何平台规则的辅助文件会自动跳过；`exclude_names` 仅用于误命中平台的精确资产名（不支持通配符/正则）。
3. **编写 `platforms`**：
   - `platforms[].name` 只能取 10 个规范平台名（见 README），不能新增；**保留全部 10 个平台规则**，即使该仓库当前未发布对应平台。
   - 以现有 `classifier/*.json` 为模板。`patterns` 应包含该仓库的 target triple 写法（如 `x86_64-apple-darwin`）和常见别名（如 `darwin-amd64`、`linux-arm64`），保证后续命名变化仍可识别。
   - 每个 pattern 同时包含 OS 与架构 token，避免使用裸 `arm64`/`x86`；pattern 区分大小写。
   - 规则按数组顺序首个命中生效：`x86_64`/`aarch64`（以及 `amd64`/`arm64`/`x64`）规则必须排在 `x86`/`arm` 短词规则之前。
4. **校验**：
   - 确认 JSON 合法且平台名受支持（加载配置时会校验）。
   - 试跑少量版本，检查输出的 `platform` 和 `format`；确认不支持的操作系统/架构（如 `riscv64gc`、`freebsd`）被跳过：
     ```bash
     cargo run --bin mihomo-versions-sync -- \
       --repo <owner>/<repo> \
       --classifier classifier/<repo>.json \
       --out /tmp/<repo>-releases.json \
       --max-versions 1
     ```
   - 运行 `cargo test`，确认现有规则未被破坏。
5. **接入（如需）**：把新规则同步加入 `sync-config/sync-all.json`、`justfile` 与 `README.md` 的对应位置。

## 约束

- 不要把仓库特定命名硬编码进 Rust 代码。
- 不要改动 `platforms[].name` 的规范集合。
- `mihomo.json` 编译期嵌入 sync 二进制，修改它会影响默认 `MetaCubeX/mihomo` 规则。
