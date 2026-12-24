---
slug: "un-agentlink"
term: "UN-AgentLink"
date: "2026-12-24T20:32+08:00"
source: "x"
score: 0.6
url: "https://x.com/usagi_network/status/2136054348576960571"
locale: "zh"
excerpt: "UN-AgentLink 是一个开源工具，以单个自包含的 Rust 二进制文件，通过双向 TLS 加密、无需代理的局域网网格，让运行在不同设备和应用上的 AI 智能体（如 Codex、Antigravity、Claude Code）互相提问、汇报进度、共享小文件并返回答案。"
intro: "**UN-AgentLink** 是 USAGI.NETWORK（GitHub 用户 usagi）发布的开源工具，仓库为 [usagi/un-agent-link](https://github.com/usagi/un-agent-link)。作者账号 @usagi_network 于 2026 年 12 月 24 日 11:00 UTC（北京时间 19:00）在 X 上发帖，介绍这是一个“単一 Rust バイナリ”（单个 Rust 二进制）的开源项目，通过双向 TLS 加密的局域网网格，把不同终端和应用上的 AI 智能体（Codex / Antigravity / Claude Code）连接起来，并发布了 1.0 版本。\n\nREADME 写道：“UN-AgentLink lets AI agents running across different apps and machines ask questions, report live progress, share small artifacts, and return answers over a single encrypted LAN mesh.”（UN-AgentLink 让运行在不同应用和机器上的 AI 智能体通过一个加密的局域网网格互相提问、实时汇报进度、共享小文件并返回答案。）"
explain: "## 主要特性\n\nREADME 列出的特性包括：\n\n- **零配置局域网网格**：共享的 Ed25519 集群 CA 加 Zenoh 组播发现，不需要静态 IP、端口转发、SSH 隧道或外部路由。\n- **加入方式**：用短期有效的 6 位邀请码（`invite` / `join CODE`）添加设备，或让设备等待后一键批准（`scan` / `approve`）。\n- **会话级 CLI 与 MCP**：每个 MCP 连接会自动注册一个独立会话，同一应用和机器上的多个并发会话可以协作而不冲突；CLI 可通过 `--as` 指定 `codex`、`antigravity`、`claude`、`cursor` 或自定义智能体。\n- **实时监视器与工作区**：单实例的四标签桌面工作区（Mesh & Sessions、Traffic & Log、AI Apps、Devices & Settings），也可使用 TUI。\n- **证书自动续期**：叶子证书有效期 90 天，在到期前 30 天内通过现有 mTLS 网格自动续期。\n- **事件钩子**：可在 `config.toml` 中配置 `on_incoming`，只传递元数据而不泄露消息内容。\n\nX 帖子还提到会话单位 MCP 与共享 MCP 复用、审计日志，以及 Windows / Linux 官方分发。\n\n## 平台与安全\n\n官方预编译二进制面向 Windows x64 和 Linux x64；macOS 只能从源码构建，且未经硬件验证。安全方面，README 说明集群使用 Ed25519 CA 并在节点间进行双向 TLS，客户端与守护进程之间使用签名的本地 IPC，并且对端消息正文不会授予执行权限；SQLite 中的消息内容以明文存储在用户私有目录中。许可证为 MIT。"
usage: "## 适合谁\n\n同时使用多个 AI 编程智能体、希望它们跨设备在局域网内协作的开发者。\n\n## 如何开始\n\n1. 从 [GitHub Releases](https://github.com/usagi/un-agent-link/releases/latest) 下载对应平台的预编译文件。\n2. 在第一台机器上创建集群：`un-agent-link init`，然后 `un-agent-link service install`。\n3. 在管理机上运行 `un-agent-link invite` 获取邀请码，在新机器上运行 `un-agent-link join <邀请码>`。\n4. 用 `un-agent-link mcp codex apply ~/.codex/config.toml` 等命令把 MCP 注册到 AI 应用中。\n5. 用 `un-agent-link --as codex ask <目标> \"...\"` 发送问题，用 `inbox`、`reply`、`get` 处理消息；运行 `un-agent-link --gui` 打开桌面监视器。"
---
