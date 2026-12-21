---
slug: "blender-anything"
term: "Blender-Anything"
date: "2026-12-21T20:32+08:00"
source: "gh"
score: 0.9
url: "https://github.com/TiElixir/blender-anything"
locale: "zh"
excerpt: "GitHub 爆火 3D 代理技能 TiElixir/blender-anything（5 天 1,765 Stars）：用手机拍一段真实空间视频，即可按真实物理尺寸还原到 Blender 5 中；先测量再建模，并为每个物体标注尺寸与置信区间。"
intro: "**Blender-Anything** 是一款面向 **Blender 5** 的 AI 代理技能（Agent Skill，仓库 `TiElixir/blender-anything`），上线 5 天即在 GitHub 获得超过 1,760 颗星。\n\n只需用手机拍摄一段真实房间或场景的视频，它就能驱动代理将其按**真实物理尺寸**重建为可编辑的 Blender 3D 场景，不再是比例失真的粗略网格。"
explain: "## 解决什么问题\n\n传统的照片/视频转 3D 流程往往丢失真实世界比例，且生成难以编辑的整体网格，室内设计或场景复刻仍需大量手工测量与重建模。Blender-Anything 引入“先测量、再建模、标误差”的代理工作流。\n\n## 核心特性\n\n- **手机视频到真实尺度 3D**：输入普通手机拍摄的环境视频，输出符合真实厘米级尺度的 Blender 场景。\n- **先测量并标注置信度**：代理先估算空间和物体尺寸，并显式标注误差范围与推测项（如 `clock, ±4 cm`、`floor tiles, 60 cm`、`box depth, guess`）。\n- **原生适配 Blender 5**：生成规范的线框与实体对象，便于直接在 Blender 中继续精修、布光与渲染。\n- **Agent Skill 形态**：可直接集成进主流编码/自动化 Agent 工作流，并附带活跃的社区 Discord。"
usage: "## 适合谁\n\n3D 美术师、建筑与室内设计师、独立游戏开发者，以及希望用 AI 代理快速做实景白模还原的 Blender 用户。\n\n## 如何上手\n\n1. 安装 **Blender 5** 并访问项目仓库：[github.com/TiElixir/blender-anything](https://github.com/TiElixir/blender-anything)。\n2. 将 `blender-anything` 作为 Agent Skill 安装到你的 AI 代理环境中。\n3. 用手机环拍目标空间并提交视频，检查代理生成的尺寸标注与 Blender 场景文件。"
---
