---
slug: "dotta-experiments"
term: "Dotta Experiments"
date: "2026-12-24T20:32+08:00"
source: "gh"
score: 0.62
url: "https://github.com/aimrdy/dotta-experiments"
locale: "zh"
excerpt: "Dotta Experiments 是一个 Claude Code 技能：把单个物体建成真实的 3D 模型，再渲染成清晰细致的 hi-bit 像素风，可在浏览器中用 WebGPU 和 Three.js 旋转查看；附带武士刀、可拆解的手枪和 F-35 三个成品示例。"
intro: "**Dotta Experiments** 是一个 Claude Code 技能，GitHub 仓库为 [aimrdy/dotta-experiments](https://github.com/aimrdy/dotta-experiments)，仓库简介是 “A Claude Code skill for hi-bit style: real 3D objects drawn as crisp pixel art. Comes with a katana, a pistol that comes apart and an F-35. WebGPU + Three.js.”（一个 hi-bit 风格的 Claude Code 技能：把真实 3D 物体绘制成清晰的像素画。附带一把武士刀、一把可拆解的手枪和一架 F-35。WebGPU + Three.js。）\n\nREADME 写道：“A Claude Code skill for hi-bit style: real 3D objects drawn as crisp, detailed pixel art. Say what you want, and Claude builds it as a real 3D model, looks at it from every side and fixes what is wrong.”（一个 hi-bit 风格的 Claude Code 技能：真实 3D 物体被绘制成清晰细致的像素画。说出你想要的东西，Claude 会把它建成真实的 3D 模型，从各个角度查看并修正问题。）"
explain: "## 附带的三个示例\n\n- **武士刀（Katana）**：樱花、沿刀身流动的光，三种外观（像素、方块、卡通着色）。\n- **手枪（Pistol）**：瞄准镜、激光、手电、消音器，五种配色主题，可拆成 80 个零件。\n- **F-35**：飞行中带两架僚机，有导弹、热焰弹、敌机、机载摄像机和会说话的飞行员。\n\nREADME 说明可以用鼠标拖动旋转、滚轮缩放，像素在任何尺寸和运动中都保持清晰；在浏览器中通过 WebGPU 和 Three.js 运行。\n\n## 环境要求\n\n- Node 20.19 或更新版本。\n- 支持 WebGPU 的 Chrome 或 Edge。\n- 可选的 Windows 桌面应用需要 Rust。\n\nREADME 称已在 Windows 上测试，理论上也能在 macOS 和 Linux 上运行。声音方面，金属、木头和布料音效是 Kenney 的录音（CC0），其余为合成；喷气机飞行员以对话气泡形式“说话”。许可证为 MIT，用它制作的作品归用户所有。"
usage: "## 适合谁\n\n想用 Claude Code 等智能体制作像素风 3D 物体展示、武器或载具模型的开发者和创作者。\n\n## 如何安装和使用\n\n1. 把仓库链接 [github.com/aimrdy/dotta-experiments](https://github.com/aimrdy/dotta-experiments) 交给 Claude Code，并让它安装这个技能；或手动把 `skills/dotta-experiments` 文件夹复制到 `~/.claude/skills/`。\n2. 也可以作为插件安装：`/plugin marketplace add aimrdy/dotta-experiments`，然后 `/plugin install dotta-experiments@dotta-experiments`。\n3. 直接提出要求，例如 “Make me an ice sword like the katana”。第一次使用时 Claude 会建立一个包含三个示例的项目，左上角菜单可在它们之间切换。\n4. 不用智能体也可以先看看：克隆仓库后运行 `node skills/dotta-experiments/scripts/new-project.mjs my-project \"My Project\"`，再 `npm install` 和 `npm run dev`，打开 `http://localhost:5210`。"
---
