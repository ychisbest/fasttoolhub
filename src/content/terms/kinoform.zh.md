---
slug: "kinoform"
term: "Kinoform"
date: "2026-12-24T16:32+08:00"
source: "gh"
score: 0.72
url: "https://github.com/nurikw3/kinoform"
locale: "zh"
excerpt: "Kinoform 是一个面向 AI 编写的 Three.js 动画的“时间感知”检查工具：它会运行并观察动画结果，指出哪一段时间内出了什么问题（例如主体移出画面），并给出修复建议，甚至能自动修复摄像机路径。"
intro: "**Kinoform** 是 GitHub 用户 nurikw3 发布的开源工具，仓库 [nurikw3/kinoform](https://github.com/nurikw3/kinoform) 创建于 2026 年 12 月 24 日 06:19 UTC（北京时间 14:19），描述为 “A time-aware linter for AI-written Three.js animations: finds what goes wrong over time and repairs the camera”。README 开头写道：“AI can write a 3D animation, but it can't see it. Kinoform watches the result and tells the AI what went wrong, when, and how to fix it.”（AI 能写出 3D 动画，却看不到结果。Kinoform 会观察结果，告诉 AI 哪里出了错、什么时候出错以及如何修复。）项目页为 [nurikw3.github.io/kinoform](https://nurikw3.github.io/kinoform/)。"
explain: "## 解决的问题\n\nREADME 用一个保龄球场景举例：需求是“球沿着球道滚下去击倒十个瓶子，摄像机跟在球后面飞”。AI 写出的代码能运行、物理也正确，但球不在画面里。由于程序没有报错，普通工具不会发现问题，Kinoform 可以发现。\n\n它输出的报告类似：\n\n```text\nERROR offscreen 0.90–2.30 s\n the camera overtakes ball at about 1.5 s: 0% visible, 50% needed\n```\n\n意思是 0.90 到 2.30 秒之间主体离开画面，摄像机在约 1.5 秒时超过了球，可见度为 0%，而要求是 50%。\n\n## 修复方式\n\n- **自动修复摄像机**：Kinoform 可以自己计算新的摄像机路径，不需要 AI 参与。\n- **交给 AI 修复**：其他问题会把报告交给 AI，由 AI 根据报告修改代码。\n- 在线演示可以对比自动计算出的摄像机路径，以及另一个 AI 仅根据报告（没有看到图像）写出的版本。\n\n## 运行要求\n\n需要 Node 26（可直接运行 TypeScript）；生成分镜图还需要 Google Chrome。"
usage: "## 适合谁\n\n用 AI 编码助手生成 Three.js 3D 动画、演示或网页动效的开发者。\n\n## 如何开始\n\n1. 安装 Node 26，克隆仓库：`git clone https://github.com/nurikw3/kinoform`，然后按 README 安装依赖。\n2. 先打开[在线演示](https://nurikw3.github.io/kinoform/)了解报告和修复效果。\n3. 让 AI 生成 Three.js 动画后，用 Kinoform 运行检查，阅读按时间段给出的错误报告，再选择自动修复摄像机或把报告交回 AI 修改。"
---
