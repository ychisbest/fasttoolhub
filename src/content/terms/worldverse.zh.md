---
slug: "worldverse"
term: "WorldVerse"
date: "2026-12-28T12:32+08:00"
source: "huggingface"
score: 0.76
url: "https://huggingface.co/papers/2612.39578"
locale: "zh"
excerpt: "WorldVerse：任意视角可组合，一个世界可穿行。"
intro: "**WorldVerse** 是一个视频扩散世界模型，用来把有限的观察变成可以穿行的连贯三维世界。论文题为 “WorldVerse: Any Views To Compose, One World To Traverse”，出现在 Hugging Face 每日论文（[huggingface.co/papers/2612.39578](https://huggingface.co/papers/2612.39578)），页面显示 2026 年 12 月 23 日发布、12 月 25 日提交。\n\n摘要写道：“Generative world modeling transforms limited observations into a coherent 3D world for traversal across sparse views, continuous trajectories, and multiple routes.”（生成式世界建模把有限的观察转化为连贯的三维世界，以便在稀疏视角、连续轨迹和多条路线之间穿行。）项目页为 [world-verse.github.io](https://world-verse.github.io)。"
explain: "## 要解决的问题\n\n摘要指出，基于视角的模型分别合成各个视角，但不能保证轨迹平滑；基于轨迹的视频模型则把计算花在过渡帧上，并削弱不同路线和再次访问之间的一致性。\n\n## 三项设计\n\nWorldVerse 通过三项设计，把精确的相机控制、灵活的视角组织和一致的跨视角合成结合起来：\n\n- **逐帧 VAE 潜变量与双向联合注意力**：把视角从顺序片段中解耦，一次生成离散、连续和混合布局。\n- **RankRoPE**：用位姿排序替代帧索引，以获得轨迹平滑、置换不变性，以及再次访问时的空间记忆。\n- **统一的三维渲染引导**：注入点云或 3D 高斯泼溅（3DGS）先验，并结合 Plücker 射线和仅相机训练，在未观察和受损区域保留生成先验。\n\n作者还把 WorldVerse 改成 4 步自回归变体，用于流式、长时程探索。摘要称，实验显示它在带精确相机控制和空间记忆的单图探索、稀疏视角新视角合成，以及 3DGS 增强方面表现突出。共同一作在讨论区表示，已发布模型检查点、推理代码和可运行示例。"
usage: "## 适合谁\n\n研究生成式世界模型、新视角合成和相机可控视频生成的研究者与开发者。\n\n## 如何了解\n\n1. 阅读 [Hugging Face 论文页](https://huggingface.co/papers/2612.39578)。\n2. 打开项目页 [world-verse.github.io](https://world-verse.github.io) 查看演示。\n3. 如需复现，查找作者发布的检查点、推理代码和示例。"
---
