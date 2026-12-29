# MCP Server 接入指南

WechatMsg 内置标准 [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) Server（基于官方 Python `mcp` SDK），用于向 Codex、Claude Desktop、GitHub Copilot、Cursor 等支持 MCP 的客户端提供**本机只读微信归档检索能力**。

## 安全边界

- **零密钥暴露**：MCP 工具仅读取已解密归档目录下的 SQLite 与 JSON，不读取也不返回 `keys.json` 或任何原始加密密钥。
- **不触碰微信源目录**：MCP 运行时不扫描 `Weixin.exe` 内存，也不会修改 `xwechat_files`。
- **受控写入**：除 `export_bundle` 可按需向 `<out>\<wxid>\exports\` 写出离线导出包外，其余 9 个工具均为纯只读查询。
- **多账号支持**：所有查询工具都接受可选的 `wxid` 参数；未传时使用当前活动账号。

## 前置条件

1. 已安装 `wechatmsg`（含 `mcp>=2.0` 依赖）。
2. 已至少对目标账号完成一次数据库解密（`wechatmsg all` 或在 Web 工作台执行一键全流程）。

## 快速接入

### 方式 A：直接发给 AI Agent 自动配置（推荐）

对于 **Codex、Claude Code、GitHub Copilot、Cursor Agent**，直接复制通用接入提示词发给 Agent 即可自动写入配置并调用 `list_accounts` 验收，详见 [AI Agent 接入指南](AGENT_INTEGRATION.md) 或在 Web 设置页 `/settings?tab=mcp` 一键复制。

### 方式 B：手动粘贴客户端配置

> Web 设置页 `/settings?tab=mcp` 会自动填入你本机 `.venv\Scripts\wechatmsg.exe` 的真实绝对路径。

#### VS Code / GitHub Copilot（`.vscode/mcp.json`）

```json
{
  "servers": {
    "wechatmsg": {
      "type": "stdio",
      "command": "C:\\path\\to\\WechatMsg\\.venv\\Scripts\\wechatmsg.exe",
      "args": ["mcp"]
    }
  }
}
```

#### Codex（`~/.codex/config.toml`）

```toml
[mcp_servers.wechatmsg]
command = 'C:\path\to\WechatMsg\.venv\Scripts\wechatmsg.exe'
args = ["mcp"]
```

若要固定单个微信账号，可在 `args` 前加上 `--wxid`：

```toml
[mcp_servers.wechatmsg]
command = 'C:\path\to\WechatMsg\.venv\Scripts\wechatmsg.exe'
args = ["--wxid", "wxid_example", "mcp"]
```

#### Claude Desktop / Cursor（`stdio`）

```json
{
  "mcpServers": {
    "wechatmsg": {
      "command": "C:\\path\\to\\WechatMsg\\.venv\\Scripts\\wechatmsg.exe",
      "args": ["mcp"]
    }
  }
}
```

#### Streamable HTTP 模式（可选）

如果客户端需要通过本机 HTTP 连接，可运行：

```powershell
wechatmsg mcp --transport streamable-http --host 127.0.0.1 --port 8766
```

## 工具清单

| 工具名 | 权限 | 用途与关键参数 |
| --- | --- | --- |
| `list_accounts` | 只读 | 列出所有发现的在线/离线微信账号、别名、归档就绪状态与当前活动账号 |
| `get_archive_overview` | 只读 | 获取指定账号（`wxid?`）的消息、联系人、媒体、朋友圈与收藏统计 |
| `list_sessions` | 只读 | 列出私聊、群聊或公众号会话（`kind`: `chat`/`direct`/`group`/`biz`/`all`，`query`，`sort`: `recent`/`count`，`limit`） |
| `get_messages` | 只读 | 查询单会话消息（`session_wxid`，`limit`，`offset`，`date_from`，`date_to`，`msg_types`，`sender`，`query`） |
| `search_messages` | 只读 | 跨全部已导出聊天和公众号全文搜索关键词（`query`，`kind`，`limit`） |
| `list_contacts` | 只读 | 查询联系人/群聊/公众号列表（`tab`，`query`，`label` 按真实标签名筛选，`only_with_chat`，`limit`） |
| `get_contact_detail` | 只读 | 读取联系人或群聊的完整资料、标签、消息类型占比、群公告与群成员名单 |
| `search_sns` | 只读 | 浏览与搜索朋友圈时间线（`query`，`limit`，`offset`） |
| `search_favorites` | 只读 | 浏览与搜索微信收藏（`query`，`fav_type`，`limit`，`offset`） |
| `export_bundle` | 写本地 `exports/` | 将单个联系人、多选会话或条件筛选结果导出到 `<out>\<wxid>\exports\` 并返回生成目录与统计 |

## 典型提问示例

配置完成后，可以直接向 AI 客户端提问：

- “先查一下我本地有哪些微信归档账号，列出最近聊天最多的 10 个会话。”
- “搜一下我和张三上个月聊到过的合同和发票相关消息，整理成待办。”
- “查一下标签为「同学」的联系人列表，并把某位联系人的全部聊天记录导出成 HTML 和 Markdown。”
