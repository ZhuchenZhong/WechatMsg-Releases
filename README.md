<div align="center">

<h1>WechatMsg</h1>

<p>
  面向 Windows 微信 4.x / 4.2+ 的本地数据库解密、全量归档导出、Web 查看器与只读 MCP 工具（官方发行版）
</p>

<p>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D4?style=flat-square" />
  <img alt="Release" src="https://img.shields.io/github/v/release/ZhuchenZhong/WechatMsg-Releases?style=flat-square&color=07C160" />
</p>

<p>
  <a href="https://github.com/ZhuchenZhong/WechatMsg-Releases/releases/latest">下载最新版</a> ·
  <a href="DISCLAIMER.md">合规与免责声明</a> ·
  <a href="docs/CLI.md">CLI 参考</a> ·
  <a href="docs/AGENT_INTEGRATION.md">AI Agent 接入</a> ·
  <a href="docs/MCP.md">MCP 参考</a> ·
  <a href="docs/PRIVACY_AND_SECURITY.md">隐私与安全</a>
</p>

</div>

> **合规使用与免责声明（下载及运行前必读）**：本软件为独立开发的本地只读数据备份辅助工具，**与腾讯公司（Tencent）及微信（WeChat）官方无任何关联、合作或认可关系**，**仅限用于备份、整理和离线查阅您本人合法拥有的本地微信聊天记录**。严禁将本软件用于未经数据权利人授权读取、解密、复制或传播他人隐私数据，或任何违反法律法规的用途。本软件按“现状（AS IS）”提供，因违规使用或个人导出数据保管不当产生的一切法律责任与风险均由使用者自行承担。完整条款请参阅 [DISCLAIMER.md](DISCLAIMER.md)。

---

## 快速开始

1. 前往 [Releases](https://github.com/ZhuchenZhong/WechatMsg-Releases/releases/latest) 下载单文件免安装版 **`WechatMsg-v1.0.0-win-x64.exe`** 与 **`SHA256SUMS.txt`**。
2. （推荐）校验文件完整性：
   ```powershell
   Get-FileHash .\WechatMsg-v1.0.0-win-x64.exe -Algorithm SHA256
   ```
3. 将可执行文件放到期望目录（例如 `D:\Tools\WechatMsg\`）后**双击运行**：
   - 自动启动本地回环 Web 服务（默认 `http://127.0.0.1:8765`，端口冲突自动顺延）并打开浏览器；
   - 首次启动进入 **`/activate`** 激活页，阅读并勾选《合规使用声明与免责条款》，输入 `WM1-` 授权码完成本机激活（Ed25519 签名验证，支持 **24 小时**断网离线宽限）；
   - 随后按 **`/setup`** 3 步引导确认微信账号与本地归档目录（默认写入可执行文件同级的 `.wxmsg/`），即可进入 **`/workflow`** 全流程工作台与 **`/viewer`** 聊天归档查看器。

## 核心能力

- **全本地只读解密**：不重启微信、不注入 DLL、不改写微信源目录；支持微信 `4.x / 4.2+` 按库独立密钥双路提取（页 1 HMAC-SHA512 校验）与 SQLCipher 4 + 加密 `-wal` 提交帧合并解密。
- **全媒体还原**：支持 V2/V1/旧版 `.dat` 图片解码与图片密钥监听、`wxgf` 转 JPEG、本地与商店表情还原（及默认关闭、可手动开启的微信官方 CDN 缺失表情补齐）、SILK v3 语音转 24kHz WAV、头像、视频与文件附件归档。
- **全量浏览与灵活导出**：虚拟滚动自动加载完整对话、日期/类型/发送者/关键词组合筛选、全库检索、通讯录标签/群成员管理、朋友圈与收藏浏览；支持全量、多选会话、勾选消息与单联系人整体打包（离线 HTML / JSON / TXT / Markdown / CSV + 关联媒体）。
- **多微信账号与标准只读 MCP**：同一台电脑支持多账号热切换；同一单文件内置标准只读 MCP Server（`WechatMsg-v1.0.0-win-x64.exe mcp`），可一键接入 Codex、Claude Desktop、GitHub Copilot 与 Cursor，绝不暴露微信密钥。
- **SHA-256 校验自动更新**：在 **设置 → 软件更新** 或通过 `update apply` 命令免配置直连本仓库检查新版，校验 `SHA256SUMS.txt` 后原地原子替换并重启。

## 联网边界说明

- **聊天记录、联系人、媒体与微信密钥绝不上传任何服务器**，所有解密、检索、导出与 MCP 查询全部在本机离线完成。
- 对外联网仅限三类：
  1. **授权激活与续验**（必需）：连接 `https://api.k1d.tech/wechatmsg/v1/` 验证授权码与续期 24 小时离线宽限（仅发送不可逆本机 SHA-256 指纹、设备名与版本号）；
  2. **软件更新检查**（可在设置页关闭）：检查本仓库 GitHub Releases；
  3. **缺失表情联网补齐**（默认关闭，需手动开启）：仅访问微信官方 CDN 白名单域名补下本地缓存已被微信清理的历史表情。

更多详情见 [隐私与安全说明](docs/PRIVACY_AND_SECURITY.md) 与 [合规与免责声明](DISCLAIMER.md)。
