# CLI 命令参考

`wechatmsg` 提供从密钥提取、数据库解密、媒体转码、定制打包到 Web 服务与 MCP Server 的全部命令行能力。

## 通用语法

```powershell
wechatmsg [--account-dir PATH] [--wxid WXID] [--out PATH] [--temp PATH] <subcommand> [options]
```

### 全局选项

| 选项 | 说明 | 默认值与优先级 |
| --- | --- | --- |
| `--version` | 输出版本号并退出 | — |
| `--account-dir PATH` | 直接指定单个微信 4.x 账号目录（包含 `db_storage/`） | 自动扫描发现 |
| `--wxid WXID` | 在多个微信账号中选择目标账号（可填 `wxid_xxx` 或带后缀目录名） | `active_wxid` 或首个发现账号 |
| `--out PATH` | 归档根目录；各账号数据写入 `<out>\<wxid>\` | `--out` > `WECHATMSG_OUTPUT_ROOT` > `wechatmsg.local.toml` > 同级 `.wxmsg/` |
| `--temp PATH` | 临时缓冲目录（大体积 ZIP 打包时按需创建，完成后自动清理） | `--temp` > `WECHATMSG_TEMP_ROOT` > `wechatmsg.local.toml` > `<out>\_temp` |

### 环境变量

| 变量名 | 用途 |
| --- | --- |
| `WECHATMSG_CONFIG_PATH` | 指定 `wechatmsg.local.toml` 的绝对路径 |
| `WECHATMSG_DATA_DIR` | 额外的微信数据根目录（`xwechat_files` 或其上级目录） |
| `WECHATMSG_OUTPUT_ROOT` | 覆盖归档根目录 |
| `WECHATMSG_TEMP_ROOT` | 覆盖临时缓冲目录 |

## 输出、编码与自动化约定

- **标准输出与编码**：`status`、`accounts`、`config show`、`config set`、`decode-images`、`export`、`bundle` 均向 `stdout` 输出 UTF-8 JSON；长任务（`keys`、`decrypt`、`export`、`all`）在过程中按行输出进度日志，最终汇总 JSON 打印在末尾；错误消息统一输出到 `stderr`。
- **路径与覆盖行为**：
  - `decrypt` 会覆盖 `<out>\<wxid>\decrypted_db\` 下的同名明文 `.db` 并清理残留 `-wal/-shm`，绝不修改微信源目录。
  - `export` 与 `decode-images` 均按已存在文件大小/文件名做幂等断点续跑，重跑时跳过已完成媒体。
  - `bundle` 每次生成带时间戳（`YYYYMMDD_HHMMSS`）的独立目录或 ZIP，不覆盖历史导出包；ZIP 模式通过 `--temp` / `temp_root` 缓冲并在完成后清理临时文件。

## 退出码

| 退出码 | 含义 |
| --- | --- |
| `0` | 执行成功 |
| `2` | 未找到微信账号目录或目标 `wxid` |
| `3` | 密钥提取失败或图片密钥监听超时 |
| `4` | 数据库解密校验未全通过，或执行导出时归档尚未解密 |
| `5` | 检查或应用自动更新失败（网络错误、鉴权不足或 SHA-256 校验不通过） |

---

## 批处理与脚本示例（PowerShell）

```powershell
# 逐账号自动备份全部已发现的微信账号（仅当源目录可用时）
$info = wechatmsg accounts | ConvertFrom-Json
foreach ($a in $info.accounts) {
  if ($a.source_available) {
    Write-Host ">>> Archiving $($a.wxid) ($($a.alias))"
    wechatmsg --wxid $a.wxid all
    if ($LASTEXITCODE -ne 0) {
      Write-Warning "Account $($a.wxid) exited with code $LASTEXITCODE"
    }
  }
}
```

---

## 子命令详情

### `status`

输出微信进程、当前活动账号、加密数据库数量与本地密钥库就绪状态（JSON 格式，写入 `stdout`）。

```powershell
wechatmsg status
wechatmsg --wxid wxid_example status
```

### `accounts`

列出所有发现的微信账号（包含本机 `xwechat_files` 在线源账号及 `<output_root>` 下仅剩离线归档的账号），输出 JSON。

```powershell
wechatmsg accounts
```

### `config`

查看或修改本地配置文件 `wechatmsg.local.toml`。

```powershell
# 查看当前生效配置（JSON）
wechatmsg config show

# 设置归档根目录与临时目录
wechatmsg config set --output-root "D:\WeChatArchive" --temp-root "D:\Temp\WechatMsg"

# 添加额外扫描目录（多微信或旧机迁移目录）并设置别名
wechatmsg config set --add-scan-root "E:\Backup\xwechat_files" --alias "wxid_example=工作号"

# 切换默认活动账号
wechatmsg config set --active-wxid wxid_example

# 重置首次启动向导状态
wechatmsg config set --setup-completed false
```

### `keys`

从运行中的 `Weixin.exe` 进程只读提取数据库密钥、表情 AES 密钥与 V2 图片 AES 密钥，全部校验通过后写入 `<out>\<wxid>\keys.json`。

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `--deep-image` | 关闭 | 对进程可读内存做 16 字节对齐深度扫描以查找 V2 图片密钥（耗时较长） |
| `--watch-image` | 关闭 | 若当前未命中 V2 图片密钥，持续轮询进程内存直至在微信中点开 1–2 张原图 |
| `--timeout N` | `180` | 监听超时秒数 |

```powershell
wechatmsg keys
wechatmsg keys --watch-image --timeout 180
```

### `decrypt`

使用已验证的密钥解密 `db_storage` 下全部 SQLCipher 4 数据库，写入 `<out>\<wxid>\decrypted_db\`。

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `--no-wal` | 关闭 | 跳过加密 `-wal` 事务帧合并 |
| `--no-verify` | 关闭 | 跳过逐页 `HMAC-SHA512` 校验（不建议） |

```powershell
wechatmsg decrypt
```

### `decode-images`

使用已保存的 V2 图片 AES 密钥补解全部 `.dat` 图片（自动兼容 V2 / V1 / 旧版单字节 XOR，并在安装 `av` 后将 `wxgf` 转为 JPEG），支持断点续解。

```powershell
wechatmsg decode-images
```

### `fetch-emojis`

（可选联网）从聊天记录 XML 自带的微信官方 CDN 地址（域名白名单限定 `*.tc.qq.com` / `*.qpic.cn` / `*.qlogo.cn` / `*.weixin.qq.com` / `*.wechat.com`）补下本地已被微信清理的历史表情，并永久保存到 `<out>\<wxid>\media\emojis\`。

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `--limit N` | `0` | 最多补下的唯一表情数，`0` 表示全部 |

```powershell
wechatmsg fetch-emojis
wechatmsg fetch-emojis --limit 200
```

### `export`

基于 `decrypted_db/` 与账号源媒体目录，全量导出聊天会话、公众号、通讯录与群聊、头像、WAV 语音、表情、图片、视频、文档附件、朋友圈、收藏及辅助库 JSON。

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `--no-media` | 关闭 | 跳过语音、表情、图片、视频和文档附件的处理，仅导出结构化文本与通讯录 |
| `--fetch-emojis` | 跟随设置（默认关闭） | 导出完成后自动从微信官方 CDN 补下本地缺失表情 |

```powershell
wechatmsg export
wechatmsg export --fetch-emojis
wechatmsg export --no-media
```

### `all`

按顺序执行 `keys` → `decrypt` → `export`（同样支持 `--no-media` 与 `--fetch-emojis`）。

```powershell
wechatmsg all
wechatmsg --wxid wxid_example all --no-media
```

### `bundle`

面向单联系人整体备份、部分多选会话或条件筛选结果的自定义打包命令，支持直接生成自包含离线目录或 ZIP 压缩包。

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `--scope` | `selected` | `single` / `selected` / `all_chats` / `all_biz` / `all` |
| `--session WXID` | 空 | 目标会话 username，可重复传入多个 |
| `--formats` | `html,json,txt` | 逗号分隔：`html,json,txt,md,csv` |
| `--from YYYY-MM-DD` | 空 | 起始日期（含） |
| `--to YYYY-MM-DD` | 空 | 结束日期（含） |
| `--types` | 空 | 逗号分隔：`text,image,voice,video,emoji,file,link,pay,system` |
| `--sender` | 空 | `self`、`other` 或具体发言人 `wxid` |
| `--query` | 空 | 消息正文或应用标题关键词 |
| `--label` | 空 | 自定义导出目录或压缩包名称前缀 |
| `--no-media` | 关闭 | 不打包关联媒体文件 |
| `--zip-out PATH` | 空 | 输出为指定路径的 ZIP；不传时写入 `<out>\<wxid>\exports\` 目录 |

```powershell
# 单个联系人整体打包为 ZIP（含 5 种格式与全部关联媒体）
wechatmsg bundle --scope single --session wxid_friend --formats html,json,txt,md,csv --zip-out "D:\Backup\friend.zip"

# 导出 2026 年全年包含某关键词的文件与文本消息到本地目录
wechatmsg bundle --scope all_chats --from 2026-01-01 --to 2026-12-31 --types text,file --query "合同"
```

### `web`

启动本地 FastAPI 后端与 React Web 前端，提供全流程工作台、聊天归档查看器、独立设置页与首次启动引导。

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `--host` | `127.0.0.1` | 监听地址（安全起见请保持回环地址） |
| `--port` | `8765` | 监听端口 |
| `--open` | 关闭 | 启动后自动打开浏览器（若尚未完成首次配置，默认先打开 `/setup`） |
| `--view` | `workflow` | `workflow` / `viewer` / `settings` / `setup` / `both` |

```powershell
wechatmsg web --open --view both
wechatmsg web --port 8765 --view settings
```

### `mcp`

启动标准 Model Context Protocol (MCP) 只读归档服务。详见 [MCP 接入指南](MCP.md)。

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `--transport` | `stdio` | `stdio` / `streamable-http` / `sse` |
| `--host` | `127.0.0.1` | HTTP/SSE 传输时的绑定地址 |
| `--port` | `8766` | HTTP/SSE 传输时的绑定端口 |

```powershell
wechatmsg mcp
wechatmsg mcp --transport streamable-http --port 8766
```

### `update`

检查并从 GitHub Releases 自动下载、校验 `SHA256SUMS.txt` 并应用更新。公开仓库免配置直连；私有仓库自动按 `WECHATMSG_GITHUB_TOKEN` > `wechatmsg.local.toml` > 本机 `gh` 登录凭据鉴权。

- **单文件 `.exe` 模式**：下载校验后通过独立批处理等待当前进程退出、原地原子替换自身可执行文件（保留原路径与同级 `.wxmsg/` 数据）。
- **Python 环境模式**：下载校验后使用当前解释器 `pip install --upgrade --no-deps` 升级内置前端的 Wheel。

```powershell
# 仅检查是否有新版本（输出 JSON）
wechatmsg update check

# 自动下载、校验 SHA-256 并应用更新
wechatmsg update apply
```

### `license`

管理本机 `WM1-` 授权码与 Ed25519 签名凭证（默认支持 **24 小时**断网离线宽限）。所有数据读取、解密、导出及 MCP 命令均需先完成本机激活。

```powershell
# 查看当前授权与离线宽限剩余时长
wechatmsg license status
wechatmsg license status --online

# 同意合规声明并激活本机（详见 DISCLAIMER.md）
wechatmsg license activate --code WM1-0123456789ABCDEF... --accept-disclaimer

# 手动联网续验，刷新 24 小时离线宽限
wechatmsg license verify

# 换机前主动解绑本机，释放 1 个设备名额
wechatmsg license deactivate
```
