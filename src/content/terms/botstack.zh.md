---
slug: "botstack"
term: "Botstack"
date: "2026-12-24T04:32+08:00"
source: "x"
score: 0.86
url: "https://x.com/sarahfim/status/2135788582413464055"
locale: "zh"
excerpt: "Botstack 是一个 MIT 开源的常驻 AI 智能体平台，用 npx create-botstack 一条命令即可部署，支持网页、Slack、Telegram 和 iMessage 渠道。"
intro: "**Botstack** 是一个开源应用，用来运行属于自己的 AI 机器人。开发者 @sarahfim 在 X 上发帖介绍它时写道：“i reverse engineered Grok Bot, Muse and Instinct, and now i am open-sourcing”，并说明一条命令就能启动一个常驻智能体平台。\n\nGitHub 仓库 ComposioHQ/botstack 的说明是：Botstack 是一个开源应用，用于运行自己的 AI 机器人。每个登录的人都可以创建机器人，这些机器人能在网页、Slack、Telegram 和 iMessage 上聊天，通过 Composio 使用数千个应用，并能跨对话记住信息。一条命令即可完成设置并部署到自己的 Vercel 账户。"
explain: "## 它是什么\n\nBotstack 把“常驻智能体”做成可以自行部署的开源项目。发帖者列出的能力包括：\n\n- 支持 iMessage、Telegram 和 Slack 机器人\n- 2500+ 应用集成，并带有触发器，可响应 Slack 消息、邮件等实时事件\n- 持久记忆\n- 定时任务\n- 沙箱代码执行\n- 开箱即用的多用户支持，且每个用户可以有多个机器人\n\n## 渠道与依赖\n\nREADME 列出的渠道及接入方式：\n\n- 网页：内置\n- Slack：通过 Composio 的 Slack 机器人，无需安装\n- Telegram：通过 Photon，使用在 Telegram 中创建的机器人\n- iMessage：通过 Photon，每个人添加自己的手机号\n\n## 公开信息\n\n- 启动命令：`npx create-botstack`\n- 部署目标：Vercel\n- 许可证：MIT\n- 仓库说明提到它包含 Dominik Scholz 的 open-bot-avatar（MIT），并从 create-t3-app（MIT）起步"
usage: "## 适合谁\n\n想自己托管常驻 AI 机器人、并让它接入聊天渠道和第三方应用的开发者。\n\n## 如何开始\n\n1. 查看仓库 [ComposioHQ/botstack](https://github.com/ComposioHQ/botstack) 的 README。\n2. 准备 Node.js 26.15 或更高版本、GitHub CLI、Vercel 账户和 Composio API key；如需 iMessage 或 Telegram，还需要 Photon 账户。\n3. 运行 `npx create-botstack`。CLI 会询问名称、模型和渠道，然后创建私有 GitHub 仓库、带 Postgres 和 Redis 的 Vercel 项目并完成部署。\n4. 在同一文件夹再次运行该命令，可以继续设置或添加渠道。\n5. 如需本地开发，README 给出 `pnpm install`、复制 `.env.example` 为 `.env`、`./start-database.sh`、`pnpm db:migrate` 和 `pnpm dev`。"
---
