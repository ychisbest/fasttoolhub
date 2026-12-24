---
slug: "ugokie"
term: "Ugokie"
date: "2026-12-24T20:32+08:00"
source: "gh"
score: 0.76
url: "https://github.com/jianghuading/WebGL_Skill_Ugokie"
locale: "zh"
excerpt: "Ugokie（動き絵，“会动的画”）是一个 agent skill 加 WebGL2 引擎：把一张角色插画拆成透明图层，修复并绑定后，生成可在网站和游戏中自己动起来的 Live2D 风格角色。"
intro: "**Ugokie** 是一个开源项目，GitHub 仓库为 [jianghuading/WebGL_Skill_Ugokie](https://github.com/jianghuading/WebGL_Skill_Ugokie)，仓库简介是 “Turn one character illustration into a Live2D-style character that moves by itself, for websites and games. Agent skill (Codex, Gemini, OpenCode, Claude Code) + WebGL2 engine. 動き絵”。\n\nREADME 写道：“Ugokie (動き絵, “moving picture”) turns a single character illustration into a Live2D-style character for websites and games. An image model splits the art into transparent layers, Python repairs and rigs them, and a small WebGL2 engine brings them to life.”（Ugokie 把一张角色插画变成用于网站和游戏的 Live2D 风格角色。图像模型把画作拆成透明图层，Python 修复并绑定它们，再由一个小型 WebGL2 引擎让它们动起来。）它可以作为 Codex、Gemini CLI、Antigravity、OpenCode、Claude Code 等 AI 智能体中的技能使用，也可以单独使用。README 声明这是独立项目，与 Live2D Inc. 无关，使用自己的格式，不读写 Cubism `.moc3` 文件。"
explain: "## 功能\n\n- **自己动起来**：呼吸、眨眼、头发和衣物摆动，每隔几秒出现一个新动作。\n- **可选分层模型**：Nano Banana 3、Seedream 5.5、Qwen-Image-Layered、Ideogram Layerize，或 See-through 导出的 PSD。\n- **绘制表情**：闭眼、笑眼和张嘴可以用原画风格绘制。\n- **面向游戏**：可在 PixiJS、Phaser 和 Three.js 中实时运行；可为 Godot 和 Unity 导出透明精灵图。\n- **体贴设计**：离开屏幕时进入休眠，对偏好减少动态效果的用户保持静止。\n\n## 自带图层\n\n如果已经有分层文件，就不需要调用模型：可以用 `import-folder` 导入图层文件夹，或用 `import-psd` 导入 PSD。使用自己的画作进行分层时需要 `ATLASCLOUD_API_KEY`，README 提醒这些是对第三方服务的付费调用，图片会上传到所选服务。\n\n## 局限与许可\n\n只支持一个正面视角，头部最多转动约 30 度；`atlas-nb3` 和 `grsai-isolate` 以外的分层模型，以及 Godot 和 Unity 的精灵图属于实验功能。许可方面：开源使用免费，采用 AGPL-3.0；闭源产品、游戏、应用和网站需要购买商业许可。示例角色 Enjaku-chan 的画作不包含在许可中。"
usage: "## 适合谁\n\n想让网站或游戏中的角色插画动起来的前端开发者、独立游戏开发者和插画作者。\n\n## 如何试用\n\n1. 克隆仓库：`git clone https://github.com/jianghuading/WebGL_Skill_Ugokie.git`。\n2. 创建虚拟环境并安装依赖：`python3 -m venv .venv && .venv/bin/pip install -r requirements.txt`（需要 Python 3.9 以上，试用无需 API 密钥）。\n3. 运行 `.venv/bin/python -m ugokie serve`，打开 `http://127.0.0.1:8765/studio/`。\n4. 作为技能安装：克隆到 `~/.agents/skills/ugokie`（Codex、Gemini CLI 等）或 `~/.claude/skills/ugokie`（Claude Code），然后让智能体用 ugokie 技能让角色动起来。\n5. 放到网页上：使用 `<ugokie-character src=\"rig.json\">` 自定义元素，并通过 HTTP 提供该目录。"
---
