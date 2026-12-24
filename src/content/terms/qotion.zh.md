---
slug: "qotion"
term: "Qotion"
date: "2026-12-24T20:32+08:00"
source: "gh"
score: 0.75
url: "https://github.com/fastestdevalive/qotion"
locale: "zh"
excerpt: "Qotion 是一个可自托管的开源 Notion 替代品：在自己的电脑或服务器上运行文档、数据库和团队讨论，支持实时协作编辑和评论，并内置 MCP 服务器，让 Claude、Cursor 等 AI 智能体在授权范围内读写同一批页面。"
intro: "**Qotion** 是一个开源、可自托管的工作空间项目，GitHub 仓库为 [fastestdevalive/qotion](https://github.com/fastestdevalive/qotion)，仓库简介是 “Self-hosted, open-source Notion alternative with databases, live co-editing and a built-in MCP server for AI agents”（可自托管的开源 Notion 替代品，带数据库、实时协作编辑和面向 AI 智能体的内置 MCP 服务器）。\n\nREADME 的标语是：“The open-source, self-hosted Notion alternative that your AI agents can use too.”（你的 AI 智能体也能使用的开源、自托管 Notion 替代品。）并说明：“Qotion is a workspace for docs, databases and team discussion that runs on your own computer or server.”（Qotion 是一个运行在你自己电脑或服务器上的文档、数据库和团队讨论工作空间。）README 声明 Qotion 是独立项目，与 Notion 无关。"
explain: "## 功能\n\nREADME 列出的功能包括：\n\n- **实时页面**：多人实时共同编写，支持提示框、清单、表格、代码和封面。\n- **数据库**：表格、看板、日历和列表视图，支持关联、汇总（rollup）和公式。\n- **MCP 服务器**：智能体可以在你选定的工作空间中搜索、阅读、创建和编辑内容。\n- **评论**：讨论串、提及和收件箱，支持推送和邮件提醒。\n- **团队空间**：每个团队一个共享区域，每个人一个私人区域。\n- **模板**：五个内置起点，带实时预览和一步撤销。\n- **离线**：打开过的页面在离线时仍可编辑，恢复联网后同步。\n- **自托管**：一个应用容器加 Postgres，文件保存在自己的磁盘上。\n\n内置模板覆盖项目跟踪、内容日历、个人财务、习惯追踪和“第二大脑”等用法；从 Notion 迁移时，可通过 Templates → Import from Notion 让自己的 AI 应用复制页面及其文本、数据库和视图。\n\n## 架构\n\n- **一个服务器**：API、实时更新、协作编辑、MCP 和后台任务都运行在一个应用容器中。\n- **智能体不是旁路**：MCP 工具调用与网页应用相同的服务，每次调用都会重新检查权限。\n- **Postgres 承担主要工作**：保存内容、搜索索引和任务队列，不需要另外运行 Redis 或搜索服务。\n\n技术栈方面，前端使用 React、Vite、BlockNote 和 Yjs；服务端使用 Node.js、Fastify、Hocuspocus、Better Auth 和 MCP SDK；数据层使用 Postgres、Drizzle 和 pg-boss。许可证为 MIT。"
usage: "## 适合谁\n\n希望把文档和数据库放在自己服务器上、并让 AI 智能体参与协作的个人和团队。\n\n## 如何开始\n\n1. 准备 Docker（含 Compose）和一个用于登录的 Google OAuth 客户端。\n2. 下载发布版 `compose.yaml`，把 Google 客户端 JSON 放入同一目录。\n3. 运行 README 中的 setup 容器命令生成带新密钥的 `.env`，然后 `docker compose up -d --wait`。\n4. 在浏览器打开 `http://localhost:3000` 并登录。\n5. 连接 Claude Code：`claude mcp add --scope user --transport http qotion <你的 Qotion 地址>/mcp`，再在 Claude Code 中运行 `/mcp` 登录并选择允许访问的工作空间。"
---
