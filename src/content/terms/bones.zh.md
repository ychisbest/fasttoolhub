---
slug: "bones"
term: "Bones"
date: "2026-12-24T04:32+08:00"
source: "x"
score: 0.74
url: "https://x.com/spacemandev/status/2135774750181867588"
locale: "zh"
excerpt: "Bones 是一个没有编辑器的开源游戏引擎，用 Blood 语言编写：用户用语言描述需求，由 AI 智能体写代码，引擎负责渲染、运行和测试，同一份源码可在本地和浏览器中运行。"
intro: "**Bones** 是一个“可以对话”的游戏引擎。发布帖写道：“Meet Bones: a game engine with no editor. You say what you want, an AI agent writes the game, and the engine renders it, plays it and tests it.”帖子称它可以构建 3D、2D、多人、网页和原生游戏，游戏可以录制游玩过程用于模型训练，并具备 AI 试玩等功能，而且免费、开源，用 Blood 语言编写。\n\nGitHub 仓库 spacemandev-git/bones-games-engine 的 README 说明：Bones 没有编辑器，你说出想要什么，AI 智能体编写代码和简短的文本配方，引擎负责渲染、运行和测试结果。每个游戏都从同一份源码构建为本地版本和浏览器版本（WebGPU）。"
explain: "## 可以做什么\n\nREADME 和发布线程介绍了五类用途：\n\n- 3D 游戏：带面部和布料的角色、有天气的地形、汽车、船和飞机、物理效果等\n- 2D 游戏：方形、等距和六边形瓦片，以文本编写的像素画，光线会被墙挡住的灯等\n- 多人世界：在自己的服务器上运行一个世界，本地游戏和浏览器都能加入\n- 用于学习的世界：任何游戏都能变成世界模型的训练数据，包括画面、深度、法线、物体、运动和动作\n- 可被他人修改的世界：graft 是玩家可以在游戏运行时加入的模组，organ 是给游戏制作者用的模块\n\n## 与智能体配合\n\nREADME 提供 Bones skill，教编码智能体从想法到经过测试的游戏的流程，支持 Claude Code、Codex、opencode、copilot 和 gemini。\n\n## 公开信息\n\n- 发布线程称 Bones 0.2 以 MIT 许可证发布\n- README 说明 Bones 采用 MIT 许可证；捆绑的字体采用 SIL Open Font License 1.1\n- README 提醒：graft 运行在一个尚无独立审查的封闭环境中，只应启用来自可信作者的 graft\n- 支持 macOS（Apple silicon）和 Linux"
usage: "## 适合谁\n\n想借助 AI 编码智能体制作游戏的开发者、需要生成训练数据的世界模型研究者，以及关注 Blood 语言生态的人。\n\n## 如何开始\n\n1. 在 [bloodandbones.dev](https://bloodandbones.dev) 上试玩浏览器中的演示游戏。\n2. 阅读仓库 [spacemandev-git/bones-games-engine](https://github.com/spacemandev-git/bones-games-engine) 的 README 快速开始部分。\n3. 安装 README 指定版本的 Blood 编译器（0.0.20），克隆仓库并运行 `sh tools/fetch-native.sh`、`npm ci` 等准备步骤。\n4. 用 `tools/bones new my_game --kind third` 创建游戏，再用 `tools/dev.sh my_game` 打开并在编辑后热重载。\n5. 如需配合编码智能体，运行 `tools/install-skill.sh` 安装 Bones skill。"
---
