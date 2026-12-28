---
slug: "toolforge"
term: "ToolForge"
date: "2026-12-28T12:32+08:00"
source: "x"
score: 0.68
url: "https://x.com/savannah__395/status/2136264265095090271"
locale: "zh"
excerpt: "我做了 ToolForge，用来在发布前发现这类问题。"
intro: "**ToolForge** 是一个开源工具，用来检查 API 规格变更是否会破坏旧的调用，并可以把同一个 API 转成 MCP 服务器、CLI 和 Agent Skill。2026 年 12 月 25 日（北京时间），开发者 @savannah__395 发帖：“What breaks when an optional API field becomes required?”（当一个可选的 API 字段变成必填时，会破坏什么？）并写道：“I built ToolForge to catch that before shipping. It checks old calls against a new spec and turns one API into an MCP server, a CLI, and an Agent Skill.”\n\n仓库 [github.com/Savannah-395/toolforge](https://github.com/Savannah-395/toolforge) 介绍：“Build an MCP server, a CLI and an Agent Skill from the same OpenAPI, Swagger or cURL input. Preview the HTTP request each tool would send. When the API changes, replay old calls before you regenerate.”项目采用 Apache-2.0 许可证。"
explain: "## 生成工具\n\nToolForge 接受 OpenAPI、Swagger 或 cURL 输入，并从同一份输入生成 MCP 服务器、命令行工具和 Agent Skill。它可以预览每个工具将发送的 HTTP 请求，便于在生成前检查参数和路径。\n\n## 检查变更\n\n当 API 发生变化时，ToolForge 会在重新生成之前重放旧的调用。开发者举的例子是：一个原本可选的字段变成必填。旧调用如果没有这个字段，就可能失败。先重放旧调用，可以在发布前发现这类破坏。\n\n## 试用\n\n项目提供网站 [savannah-395.github.io/toolforge](https://savannah-395.github.io/toolforge/) 和浏览器中的 Studio，可以用示例项目或经过脱敏的规格试用。发布版本为 v1.0.0。"
usage: "## 适合谁\n\n维护 API、并把 API 暴露给 MCP 客户端、命令行或智能体的开发者。\n\n## 如何开始\n\n1. 打开 [ToolForge 仓库](https://github.com/Savannah-395/toolforge) 或 [Studio](https://savannah-395.github.io/toolforge/studio.html?lang=en)。\n2. 提供 OpenAPI、Swagger 或 cURL 输入。\n3. 预览将要发送的 HTTP 请求，再生成 MCP 服务器、CLI 和 Agent Skill。\n4. API 变更后，先重放旧调用，再重新生成。"
---
