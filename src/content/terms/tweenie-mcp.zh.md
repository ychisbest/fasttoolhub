---
slug: "tweenie-mcp"
term: "Tweenie MCP"
date: "2026-12-28T12:32+08:00"
source: "x"
score: 0.78
url: "https://x.com/vihanga_n/status/2136253465253101839"
locale: "zh"
excerpt: "介绍 Tweenie MCP。向你的 AI 智能体描述一个动画，得到一个可以在网站上播放的小文件。"
intro: "**Tweenie MCP** 是 Tweenie 提供的 MCP 服务器，让 Claude、Cursor 或其他支持 MCP 的 AI 应用制作 `.twn` 动画。2026 年 12 月 25 日（北京时间），作者 @vihanga_n 发帖：“Introducing Tweenie MCP.”并写道：“Describe an animation to your AI agent, get a tiny file you can play on your website.”（向你的 AI 智能体描述一个动画，得到一个可以在网站上播放的小文件。）帖子还说：“Works with Claude, Cursor and more. Free to try, no After Effects needed.”（支持 Claude、Cursor 等，可免费试用，不需要 After Effects。）\n\n文档页 [MCP server | Tweenie](https://overshoot.vihanga.dev/tweenie/docs/ai/mcp) 说明：“@tweenie/mcp gives an AI app the tools to make Tweenie animations. You describe the animation; the AI writes the scene, looks at rendered frames, fixes what it sees and saves a .twn file. After Effects isn't needed.”（@tweenie/mcp 为 AI 应用提供制作 Tweenie 动画的工具。你描述动画，AI 编写场景、查看渲染帧、修正看到的问题，并保存 .twn 文件。不需要 After Effects。）"
explain: "## 工作方式\n\n用户说明什么应该动、动作应该是什么感觉，以及保存到哪里。文档给出的示例是：“Make a loader with three bouncing dots in #a6e635 and save it to my Desktop.”也可以要求它为 SVG 文件制作动画、使用电脑上已安装的字体，或修改它之前生成的 `.twn`。除了 `.twn`，它还会保存一个播放动画的 HTML 页面和场景的 JSON。`.twn` 文件可以用任意网页播放器播放。\n\n## 工具\n\nAI 会自行选择工具，用户不必点名。文档列出的工具包括：`get_guide`（场景格式、动作建议和示例）、`validate_scene`（找出错误和可能的问题）、`render_preview`（渲染帧供 AI 查看）、`export_twn`（保存 `.twn`）、`inspect_twn`（查看 `.twn` 的内容）、`text_to_shapes`、`svg_to_layers`、`list_fonts`，以及 `licence`。\n\n## 许可证与数据\n\n预览免费且没有标记。没有完整许可证时，导出的文件角落会带一个小的 Tweenie 标志。Tweenie 许可证为一次性 30 美元，可以去掉这个标志；它与 After Effects 扩展使用同一许可证。编写场景和渲染预览在本地电脑上进行；导出需要联网，场景会发送到 Tweenie 服务器，由服务器打包并签名文件。"
usage: "## 适合谁\n\n希望用文字描述为网站制作小型动画的前端开发者和 UI 设计师，尤其是不想使用 After Effects 的人。\n\n## 如何开始\n\n1. 准备 Node.js 20 或更高版本。\n2. 在 Claude Code 中运行 `claude mcp add tweenie -- npx -y @tweenie/mcp`；在 Cursor 中把同样的命令写入 `~/.cursor/mcp.json`。\n3. 描述动画内容、风格和保存位置。\n4. 用网页播放器播放生成的 `.twn` 文件；如需去掉导出文件上的标志，再考虑许可证。"
---
