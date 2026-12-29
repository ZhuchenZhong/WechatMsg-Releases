# AI Agent 接入指南

WechatMsg 提供 **MCP Server**（面向日常对话检索）与 **结构化 CLI**（面向批处理与脚本自动化）两种本地接入方式，方便 Codex、Claude Code、GitHub Copilot、Cursor、OpenClaw 等 AI Agent 在保护隐私的前提下检索你本机的微信归档。

## 方式一：通用提示词一键让 Agent 自动接入 MCP（推荐）

如果你的 Agent 具备读写本机配置的权限（如 Codex、Claude Code、GitHub Copilot、Cursor Agent），直接把下面这段提示词复制发给它即可，无需手动查阅不同客户端的配置文件路径与格式（也可以在 Web 设置页 `/settings?tab=mcp` 一键复制已自动填入本机真实路径的版本）：

```text
请为当前客户端接入本机的 WechatMsg 只读微信归档 MCP Server（stdio 传输）：
- 服务名：wechatmsg
- 启动命令：<替换为你的绝对路径，例如 C:\Projects\WechatMsg\.venv\Scripts\wechatmsg.exe>
- 启动参数：["mcp"]
- 安全说明：该服务仅在本地只读检索已解密归档（支持多微信账号参数 wxid），不联网、不暴露密钥。
请按你当前环境支持的官方配置方式写入用户级 MCP 配置（不要覆盖其他已有 MCP），接入完成后调用 `list_accounts` 工具验证连接是否正常。
```

若本机有多个微信账号、但只想把其中某一个账号开放给 Agent，将启动参数改为：

```json
["--wxid", "wxid_example", "mcp"]
```

## 方式二：VS Code / 编辑器手工配置

对于偏好直接粘贴 JSON / TOML 的编辑器或桌面端，请查看 [MCP Server 接入指南](MCP.md) 中对应的 **VS Code / Copilot (`mcp.json`)**、**Codex (`~/.codex/config.toml`)**、**Claude Desktop** 与 **Cursor** 配置片段。

## 方式三：通过 CLI 调用（适合脚本与无 MCP 环境）

WechatMsg 的只读查询与配置命令均向 `stdout` 输出 UTF-8 编码的 JSON，错误信息写入 `stderr`，可直接被 Agent 的 Shell 工具消费：

```powershell
# 1. 查看账号与归档是否就绪
wechatmsg accounts
wechatmsg status

# 2. 按条件把某联系人或主题记录导出为 AI 易读的 JSON / Markdown 目录
wechatmsg bundle --scope single --session wxid_example --formats json,md --no-media
```

完整参数与退出码见 [CLI 命令参考](CLI.md)。

## 推荐的 Agent 调用顺序

向 Agent 下达微信归档检索任务时，建议让它按以下顺序分步调用，避免一次拉取过大上下文：

1. **`list_accounts`**：确认本机有哪些账号及各自归档是否已解密；
2. **`list_sessions`** 或 **`list_contacts`**：先定位目标联系人/群聊的 `username`（或按微信标签筛选）；
3. **`search_messages`**：跨全库按关键词缩小范围，拿到命中的 `session_wxid` 与消息 `index`；
4. **`get_messages`**：结合 `date_from`、`date_to`、`msg_types`、`sender` 与 `limit` 精确读取目标片段；
5. **`export_bundle`**：需要保留离线档案给用户查阅时，将筛选结果写入本地 `exports/` 目录。

## 权限与安全边界

- MCP Server **永不读取或返回 `keys.json` 及任何数据库/媒体加密密钥**；
- MCP Server **不扫描微信进程内存，也不修改微信源目录 `xwechat_files`**；
- 唯一写操作 `export_bundle` 严格限定在 `<output_root>\<wxid>\exports\` 目录内；
- 当归档尚未更新到最新消息时，由用户在本地手动触发 `wechatmsg all` 或在 `/workflow` 点击全流程更新，不建议将自动提取密钥交给无人值守的外部流程。
