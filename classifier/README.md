# classifier

`mihomo-versions-sync` 的资产分类规则（`ClassifierConfig`）。资产名到平台/格式的映射完全由本目录 JSON 驱动，代码不内置任何仓库的命名规则。

| 文件 | 说明 |
|------|------|
| `mihomo.json` | `MetaCubeX/mihomo` 默认规则，编译期嵌入 sync 二进制，开箱即用 |
| `meow-rs.json` / `clash-rs.json` | 对应仓库的规则，通过 `--classifier` 加载 |
| `AGENTS.md` | 供 agent 生成新仓库规则的指南 |

## 配置格式

```json
{
  "keep_extensions": ["gz", "zip"],
  "exclude_names": [],
  "platforms": [
    { "name": "darwin-aarch64", "patterns": ["darwin-arm64", "darwin-aarch64"] }
  ]
}
```

| 字段 | 说明 |
|------|------|
| `keep_extensions` | 保留的扩展名，按资产名最后一段精确匹配（`.tar.gz` 的末段是 `gz`）；`[]` 表示不过滤（含无扩展名的可执行文件）。缺省为 `["gz", "zip", "zst"]`；旧名 `keep_formats` 仍兼容 |
| `exclude_names` | 按精确资产名跳过，不支持通配符或正则 |
| `platforms[]` | 按顺序匹配：`patterns` 中任一子串出现在资产名中即归为该 `name`；区分大小写，首个匹配生效 |

`format` 由资产名自动推导，无需配置：`.tar.gz` → `tar.gz`；`gz`/`zip`/`zst` → 同名；其余 → `raw`。未列入上述格式的归档（如 `xz`、`bz2`、`7z`）会被记为 `raw`，应在 `keep_extensions` 中排除。

### 平台名

`platforms[].name` 只能是客户端支持的 10 个规范值，加载配置时会做 `validate()` 校验：

`darwin-x86_64`、`darwin-aarch64`、`windows-x86_64`、`windows-aarch64`、`windows-x86`、`windows-arm`、`linux-x86_64`、`linux-aarch64`、`linux-x86`、`linux-arm`

## 匹配流程

1. 资产名在 `exclude_names` 中 → 跳过。
2. `keep_extensions` 非空且末段扩展名不在其中 → 跳过。
3. 从上到下匹配 `platforms[].patterns`，命中首个规则 → 得到 `platform`。

未命中任何平台规则的资产（如辅助文件、不支持的平台）会自动跳过。

## 新增仓库规则

以现有 `classifier/*.json` 为模板复制为 `classifier/<repo>.json`：

1. 根据目标仓库的资产命名调整 `patterns`、`keep_extensions`、`exclude_names`。
2. 保留全部 10 个平台规则及常见别名（即使该仓库当前未发布某个平台），避免后续新增构建产物无法识别。
3. 每个 pattern 同时包含 OS 与架构 token，不要写裸 `arm64` / `x86`；顺序上把 `x86_64`/`aarch64`（以及 `amd64`/`arm64`/`x64`）规则放在 `x86`/`arm` 短词规则之前，防止跨平台误匹配。
4. 校验规则：

```bash
cargo run --bin mihomo-versions-sync -- \
  --repo <owner>/<repo> \
  --classifier classifier/<repo>.json \
  --out index/<repo>-releases.json \
  --max-versions 1
```

完整生成步骤与自检清单见 [`AGENTS.md`](AGENTS.md)。
