# 自动更新契约 v1.0

每次程序启动前先问一次：有没有新版。有 → 下载、校验、替换、告知；替换失败 → 保持旧版并可回滚。
不做静默升级：安装/替换前必须让用户看到。

## 1. 查询

```
GET https://api.github.com/repos/{owner}/{repo}/releases/latest
Accept: application/vnd.github+json
User-Agent: <端名>-updater
```

- 只认 `releases/latest`（预发布不参与）
- 返回内容缓存 1 小时，避免每次启动都打 API
- 404（还没有任何 release）视为「无更新」，不报错、不打扰
- 403（限流）同样视为「无更新」，只记审计

## 2. 版本比较

`tag_name` 去掉前缀 `v`，按 `主.次.补` 逐段转整数比较；缺失段按 0 处理。
**严格大于**才认为有新版。

## 3. 资产命名（固定，按端区分）

| 端 | 资产名 |
| --- | --- |
| Linux | `stlx-linux-x86_64.tar.gz` |
| Windows | `stlx-windows-x64.zip` |
| Android | `screentranslate-<版本>-arm64.apk` |

资产名必须**精确匹配**；找不到就放弃本次更新（审计 `update_no_asset`），不猜、不随机挑。

## 4. 完整性校验

按顺序取 sha256：`asset.digest`（形如 `sha256:...`）→ release 说明里的一行
`sha256: <hex>`。两者都没有 → **拒绝安装**（审计 `update_no_sha`）。
算出来的值不等于声明值 → 删除下载文件并中止（审计 `update_sha_mismatch`）。

## 5. 下载

- 只允许 `https`
- 跳转链只允许落在 `github.com` / `objects.githubusercontent.com` /
  `github-releases.githubusercontent.com` / `codeload.github.com`
- 体积上限 200MB，超限立即中止并删除
- 下载到临时文件，校验通过才落盘

## 6. 安装与回滚

```
<workdir>/versions/<版本>/…     # 解包内容
<workdir>/current.txt          # 当前版本号
<workdir>/prev.txt             # 上一版版本号（用于回滚）
```

- Linux 包是 tar.gz：解包前拒绝绝对路径、`..`、符号/硬链接、设备文件、条目数 >5000、展开总量 >200MB
- Windows 包是 zip：同上，另外拒绝符号链接标志位
- Android 是 APK：不自动装，交给系统安装器（用户点确认）
- 切换 = 原子写 `current.txt`；旧目录保留，回滚就是把它写回 `current.txt`

## 7. 告知与打扰

启动时若发现新版：

```
发现新版本 x.y.z（当前 a.b.c）
[y] 更新 / [n] 跳过 / [s] 7 天内不再问
```

- 等待上限 15 秒，超时按「跳过」
- 非交互环境（无 TTY / 服务模式）不问、不装，只记一条审计
- 选 `s` 后写入 `update_skip = {version, until: now+7d}`；只对**这一个版本**生效
- 更新完成：一句话告知 + 提示重启生效

审计事件：`update_applied` / `update_fail` / `update_rollback` / `update_sha_mismatch` /
`update_no_asset` / `update_no_sha`。

## 8. 发布清单（人做的部分）

1. 改 `VERSION`
2. 打包：`tools/build-tarball.sh`（Linux）/ `tools/build-zip.py`（Windows）
3. 建 release，tag 写 `v<版本>`
4. 上传资产，文件名**必须**与上表一致
5. release 说明里贴一行 `sha256: <hex>`（脚本会打印）
