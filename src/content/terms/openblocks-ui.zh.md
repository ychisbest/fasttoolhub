---
slug: "openblocks-ui"
term: "OpenBlocks UI"
date: "2026-12-24T04:32+08:00"
source: "gh"
score: 0.66
url: "https://github.com/XiaoDuoYa/openblocks-ui"
locale: "zh"
excerpt: "OpenBlocks UI 是一个浏览器扩展加开发者 SDK，让常用的 AI 聊天以流式、沙箱隔离的方式生成可交互的界面，比如图表、计算器和模拟实验。"
intro: "**OpenBlocks UI** 的口号是“Intelligent UI for everyone”。README 介绍：“Bring generative UI to the AI you already use.”也就是让你常用的 AI 也能生成可操作的图表、计算器和模拟实验。\n\nREADME 说明其工作方式：模型编写 Markdown 和小型 JSX 函数，每个回答在各自的本地 QuickJS worker 中运行。不同区域通过名称共享状态，每次点击都会在本地更新界面。项目提供浏览器扩展和开发者 SDK。"
explain: "## 使用方式\n\n- 内置演示客户端：选择 DeepSeek、OpenAI、Claude、Gemini 或 OpenRouter 作为提供商，输入密钥，在输入框中打开 OpenBlocks 后开始聊天\n- 浏览器扩展：下载 ZIP，在 Chrome 或 Edge 中以开发者模式加载；DeepSeek 是主要适配对象，ChatGPT、Claude 和 Gemini 支持实验性的插入和渲染\n- 开发者 SDK：用 `withOpenBlocks` 给系统提示词加上说明，再用 React 的 `OpenBlocks` 组件或 Web 的 `mount` 渲染回答\n\n## 示例\n\nREADME 列出 12 个示例，分为工作（工作坊预算、项目规划、垃圾邮件过滤）、日常（学习计划、账单分摊、披萨面团）、学习（日照、折射、短语动词）和创意（点云、窗边夜景、色彩对比）四类。\n\n## 公开信息\n\n- 当前版本：v0.2.3\n- 从源码运行需要 Node.js 22.12+ 和 npm\n- README 称项目受 OpenAI 关于 Intelligent UI 的工程文章启发，是独立项目，与 OpenAI 无关联\n- 许可证：从提交 ffd3b3f 起，原创部分使用 MITNC-1.0，这是一个 source-available 许可证，第 2 节排除了 Anthropic 及相关方"
usage: "## 适合谁\n\n希望 AI 聊天给出可交互回答的普通用户，以及想在自己的聊天应用中加入生成式界面的开发者。\n\n## 如何开始\n\n1. 打开仓库 [XiaoDuoYa/openblocks-ui](https://github.com/XiaoDuoYa/openblocks-ui) 阅读 README，或在演示站点查看示例。\n2. 浏览器扩展：下载扩展 ZIP 并解压，在 Chrome 或 Edge 的扩展页面开启开发者模式并加载已解压的扩展，然后在聊天页面授权当前站点。\n3. SDK：下载 v0.2.3 的 `openblocks-ui-0.2.3.tgz` 并用 npm 安装，在系统提示词中调用 `withOpenBlocks`，再用 `OpenBlocks` 或 `mount` 渲染回答。\n4. 从源码运行：`npm ci` 后运行 `npm run dev`，本地客户端地址为 http://127.0.0.1:8090。"
---
