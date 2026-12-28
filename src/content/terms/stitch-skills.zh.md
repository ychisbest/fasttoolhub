---
slug: "stitch-skills"
term: "Stitch Skills"
date: "2026-12-28T12:32+08:00"
source: "x"
score: 0.74
url: "https://x.com/Dadiefz/status/2136232452012073302"
locale: "zh"
excerpt: "Google Labs 开源了 Stitch Skills（Apache-2.0），通过 MCP 把 Google Stitch 直接接入你的智能体。"
intro: "**Stitch Skills** 是 Google Labs 开源的一组智能体技能和插件，用于把 Google Stitch 接入编程智能体。2026 年 12 月 25 日（北京时间），X 用户 @Dadiefz 发帖：“Want cleaner design-to-code inside your coding agent?”并写道：“Google Labs open-sourced Stitch Skills (Apache-2.0), wiring Google Stitch straight into your agent via MCP.”（Google Labs 开源了 Stitch Skills（Apache-2.0），通过 MCP 把 Google Stitch 直接接入你的智能体。）帖子还说需要 Stitch API key，一条命令即可安装，并链接到 [github.com/google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)。\n\n仓库 README 标题为 “Stitch Design Skills”，介绍：“A collection of agent skills and plugins for Google Stitch, following the Agent Skills open standard. Compatible with coding agents including Antigravity, Claude Code, Codex, Cursor, GitHub Copilot, and OpenCode.”"
explain: "## 前提条件\n\nREADME 说明，这些技能需要 Stitch MCP 服务器（`https://stitch.googleapis.com/mcp`）。首先在 [stitch.withgoogle.com](https://stitch.withgoogle.com) 的 Settings → API Keys 创建 Stitch API key，或按 Stitch MCP 设置说明使用 OAuth / Google Cloud 认证。然后为所用智能体添加 `stitch` MCP 服务器。README 提醒，API key 应存放在全局或用户配置、或环境变量中，不要提交到 git。\n\n## 安装方式\n\n仓库把 16 个技能打包成 3 个仅含技能的插件：`stitch-design`、`stitch-build` 和 `stitch-utilities`。\n\n- 最简单的方式是让智能体自己安装：把 README 中的安装提示粘贴给编程智能体。\n- 使用 `npx skills add google-labs-code/stitch-skills --skill '*'` 安装全部 16 个技能，适用于 Antigravity、Claude Code、Codex、Cursor、GitHub Copilot 等兼容 Agent Skills 的客户端。\n- 使用 `npx plugins add google-labs-code/stitch-skills` 安装插件包，支持 claude-code、cursor、codex、github-copilot、vscode、grok 和 kimi。\n\nREADME 指出，这些技能之间常有依赖，例如 `stitch::code-to-design` 会串联 `stitch::extract-static-html`、`stitch::extract-design-md` 和 `stitch::upload-to-stitch`。如果选择性安装，应包含全部所需依赖。"
usage: "## 适合谁\n\n希望在编程智能体中使用 Google Stitch 做设计到代码工作的开发者。\n\n## 如何开始\n\n1. 在 Stitch 设置中创建 API key。\n2. 按 README 为你的智能体配置 Stitch MCP 服务器。\n3. 运行 `npx skills add google-labs-code/stitch-skills --skill '*'`，或让智能体按仓库说明安装。\n4. 确认 MCP 服务器已配置，再让智能体使用这些技能。"
---
