---
slug: "vestigon"
term: "Vestigon"
date: "2026-12-24T20:32+08:00"
source: "gh"
score: 0.86
url: "https://github.com/vestigonhq/vestigonhq"
locale: "zh"
excerpt: "Vestigon 是一个命令行安全工具：在本机查找 Claude Desktop、Claude Code 和 Cursor 的 MCP 配置、日志和聊天记录中遗留的钱包私钥并涂黑，同时把 MCP 服务器固定到本地副本，在新版本运行前检查其变化。"
intro: "**Vestigon** 是一个开源命令行工具，GitHub 仓库为 [vestigonhq/vestigonhq](https://github.com/vestigonhq/vestigonhq)，官网为 [vestigon.xyz](https://vestigon.xyz)。仓库简介是 “Find the wallet keys your MCP clients left behind, and check server updates before they run.”（找出 MCP 客户端遗留的钱包密钥，并在服务器更新运行前进行检查。）\n\nREADME 开头写道：“Vestigon finds wallet keys in MCP configs, logs and chat transcripts on your computer, and stops an MCP server from changing its code behind your back.”（Vestigon 在你电脑上的 MCP 配置、日志和聊天记录中查找钱包密钥，并防止 MCP 服务器在你不知情的情况下更换代码。）README 标注这是早期版本（early build），支持 macOS 和 Linux，需要 Node 22 或更新版本，通过 npm 包 `vestigon` 安装。"
explain: "## 工作方式\n\nREADME 说明：\n\n- **涂黑（Redaction）**：在同一文件中以相同长度覆盖相同字节，仍在写入的客户端不会丢失内容。备份只保存被替换的片段，用 AES-256-GCM 加密，密钥存放在系统钥匙串中，备份 7 天后删除。\n- **配置修改**：逐个服务器条目编辑配置，其他位置的注释和排版保持不变；`uninstall` 会恢复原始条目。\n- **固定版本（Pinning）**：把服务器及其全部依赖保存在 `~/.vestigon/pkgs`，不运行安装脚本，每次启动前检查副本。\n- **新版本检查**：逐个包比较新版本，并在 OSV 中查询；未经 `approve` 不会接受新版本。\n- **网络访问**：通过 `cli/net.mjs`，拒绝不在允许列表中的主机。`scan` 不发送任何数据；`--balances` 会把钱包地址发送给 RPC。\n\nREADME 特别提醒：如果密钥已经暴露，应自行转移资金；涂黑并不能让密钥重新变得安全，Vestigon 也从不转移资金。\n\n## 局限\n\n- 代码检查只是粗略过滤：在样本集中能发现 5 个有害更新中的 4 个。\n- 不覆盖 Python（uvx）、Windows、代币余额；Cursor 的聊天数据库只报告、不读取。\n- 需要安装脚本才能工作的服务器无法从固定副本启动。\n- README 称尚未以运行中的应用形式测试 Claude Desktop 和 Cursor，也没有经过数周的日常使用。\n\nREADME 还声明该项目独立，与文中提到的公司无关。许可证为 MIT。"
usage: "## 适合谁\n\n在 macOS 或 Linux 上使用 Claude Desktop、Claude Code 或 Cursor 连接 MCP 服务器，并担心钱包私钥泄露或 MCP 服务器被供应链攻击的用户。\n\n## 如何使用\n\n1. 安装：`npm install -g vestigon`。\n2. 只读扫描：`vestigon scan`（不联网，也不会打印密钥）。\n3. 需要时用 `vestigon scan --fix` 涂黑日志中的密钥，或用 `vestigon scan --balances` 查询暴露钱包的余额。\n4. 先运行 `vestigon init --dry-run` 查看将固定哪些服务器，再运行 `vestigon init`。\n5. 如需还原，运行 `vestigon uninstall`。"
---
