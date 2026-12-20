# 宿主 × 插件契约 v1.0

宿主（host）负责：版本与自更新、插件加载与启停、配置、审计、HTTP。
具体功能一律由插件提供。宿主代码里不得出现任何具体插件的名字。

## 1. 能力（capability）

| 能力 | 方向 | 说明 |
| --- | --- | --- |
| `translate` | 插件 → 宿主 | `translate(list[str]) -> list[str]`，英→中；条数与顺序必须一致，失败返回空串 |
| `ocr` | 插件 → 宿主 | `ocr(image) -> [{"text", "box":(x,y,w,h)}]`，按行从上到下 |
| `overlay` | 插件 → 宿主 | `show(items) / hide()`，把译文贴到屏幕 |
| `capture` | 插件 → 宿主 | `grab() -> image`，屏幕取帧 |

一个插件可以声明多个能力。同一能力可以有多个插件，宿主按 `priority` 从大到小取用，
也可以用 `preferred=plugin_id` 指定。

## 2. 插件清单 `plugin.json`

```json
{
  "id": "translate-local",
  "version": "0.1.0",
  "hostApi": "1.0",
  "entry": "stlxw.plugins.translate:TranslatePlugin",
  "capabilities": ["translate"]
}
```

字段校验见 `schema/plugin.schema.json`。`entry` 是 `模块:类`；类必须提供
`id / version / capabilities / start(host) / stop()`。

## 3. 版本兼容

`hostApi` 形如 `主.次`：

- 主版本必须与宿主一致，否则**拒绝加载**（审计 `plugin_incompatible`）
- 次版本可以低于或等于宿主，**不得高于**宿主
- `id` 撞车：先加载者生效，后来者被拒（审计 `plugin_conflict`）

## 4. 生命周期

1. 宿主扫插件目录 → 读 `plugin.json` → 校验字段 → 校验 `hostApi` → 注册
2. 注册通过后宿主调 `start(host)`；`start` 里才能拿 `host.store / host.http / host.audit`
3. 退出时按注册的逆序调 `stop()`；插件异常不得影响其它插件与宿主

审计事件：`plugin_start` / `plugin_start_fail` / `plugin_load_fail` / `plugin_conflict` /
`plugin_incompatible`。

## 5. 宿主给插件的东西

| 接口 | 约定 |
| --- | --- |
| `host.store` | KV 配置，落盘 0600，键名用 `插件id.键` |
| `host.http` | 请求不得跟随任意跳转；响应上限 64KB；超时必须有 |
| `host.audit` | 只记元数据，**禁止记录被翻译的原文/译文** |
| `host.capability(name)` | 取能力实现，拿不到返回 null |

## 6. 三铁律

1. **端即仓**：每端独立仓库，跨端引用即 CI 失败。
2. **不许跨端挂载**：不共享文件系统、不共享进程。
3. **只共享契约不共享运行时**：共享物只有本文档、术语数据、测试向量；禁止 monorepo。
