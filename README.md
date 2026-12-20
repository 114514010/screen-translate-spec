# screen-translate-spec

识屏翻译（Screen Translate）系列的**唯一共享物**：契约、数据、测试向量。

本仓库**不含任何可执行代码**（无 Kotlin / Java / JS / Python 源文件，无 gradle/npm 配置）。
端的边界就是代码的边界：`screen-translate-android`、`screen-translate-windows` 各自独立仓库、独立 CI、独立版本号，
只允许通过本仓库的**数据快照 + 校验和**发生联系，不允许直接引用对端源码，不允许跳仓库挂载。

```
本仓库只回答三件事：
1. 术语长什么样   → terms/terms.txt + terms/MANIFEST.json
2. 服务怎么说话   → schema/server-api.md
3. 日记怎么写     → schema/audit.schema.json
```

## 目录

| 路径 | 作用 | 变化频率 |
| --- | --- | --- |
| `terms/terms.txt` | 内置术语表（英→中），各行 `原文 => 译法 | 常见错译 @@ 语境正则` | 低频，改动必须升版本号 |
| `terms/MANIFEST.json` | 术语表 sha256 + 条目数，客户端校验用 | 随 terms.txt 一起改 |
| `schema/server-api.md` | 可选翻译服务的 HTTP 契约（含鉴权） | 极低频 |
| `schema/audit.schema.json` | 审计日志单行 JSON schema | 极低频 |
| `vectors/glossary.vec.tsv` | 术语命中/守卫的测试向量（TSV，任何语言一行解析），各端单测跑同一份 | 随 terms 增加 |
| `VERSION` | 契约版本，语义化 | 按需 |

## 版本策略

- `PATCH`：新增术语，不改已有条目语义。
- `MINOR`：新增字段（向后兼容）。
- `MAJOR`：改文件格式、改协议字段名、改语义 —— 各端必须同步升依赖版本，否则 CI 拒绝。

## 各端如何使用（只读 + 校验，不复制逻辑）

```bash
# 客户端仓库里跑（示例：Android）
SPEC_DIR=../screen-translate-spec node tools/sync-spec.mjs
```

`sync-spec.mjs` 只做三件事：拷 `terms.txt` 到 `app/src/main/assets/`、对 `MANIFEST.json` 里的 sha256 做比对、
不一致直接非零退出。**术语匹配与守卫逻辑各端自己实现**，用 `vectors/glossary.vec.tsv` 对齐行为 —— 这就是"共享契约，不共享运行时"。

## 边界铁律（违反即 CI 失败）

1. 端的边界 = 代码的边界：本仓库不出现任何 `.kt/.java/.js/.py/.cs/.go`。
2. 不许跳仓库挂载：客户端仓库不得引用另一个客户端仓库的路径、包名、构建产物。
3. 只共享契约：跳仓库引用只能指向本仓库的**数据文件与文档**，且必须带 sha256 校验。

## 许可证

MIT
