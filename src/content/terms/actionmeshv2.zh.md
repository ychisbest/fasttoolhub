---
slug: "actionmeshv2"
term: "ActionMeshV2"
date: "2026-12-22T12:33+08:00"
source: "hf"
score: 0.92
url: "https://huggingface.co/papers/2612.29558"
locale: "zh"
excerpt: "Meta 在 Hugging Face 推出 ActionMeshV2（论文与在线 Space）：基于自监督 3D 形状分解的长时程 4D 生成框架，可在保持 3D 资产身份与几何不退化的前提下，按参考视频动作驱动 3D 资产动画。"
intro: "**ActionMeshV2** 是由 Meta（`facebook/ActionMeshV2`）发布的 **4D 动态 3D 生成**研究框架与在线演示 Space（论文 *ActionMeshV2: Self-Supervised 3D Shape Factorization for Long 4D Generation*）。\n\n它面向“用参考视频驱动任意 3D 资产运动”的任务，基于预训练 3D 生成器的通用 **VecSet 潜空间（latents）**，通过自监督 3D 形状分解，将资产固有形态与动态运动解耦，从而实现长时程、几何稳定的 4D 动画生成。"
explain: "## 解决什么问题\n\n现有的前馈式 video-to-4D 方法通常存在两类痛点：要么逐帧重新生成 3D 潜变量导致计算昂贵且物体形状逐渐漂移退化，要么只绑定特定网格顶点或 3D Gaussian 表示而难以泛化。ActionMeshV2 将 3D 潜变量分解为固定的身份/形状分量与随时间变化的运动分量，既保真又适合长序列。\n\n## 核心特点\n\n- **通用 VecSet 潜空间表示**：兼容预训练 3D 生成器的潜在结构，不局限于单一几何格式。\n- **形状与运动自监督解耦**：驱动动作时保持 3D 资产“是什么”不变。\n- **提供 Hugging Face 在线体验**：可通过 `facebook/ActionMeshV2` Space 直接试用。"
usage: "## 适合谁\n\n3D/4D AIGC 研究者、游戏与影视动画管线工程师，以及探索视频驱动 3D 资产动画的创作者。\n\n## 如何体验\n\n1. 阅读 Hugging Face 论文页：[huggingface.co/papers/2612.29558](https://huggingface.co/papers/2612.29558)。\n2. 访问官方演示 Space：[huggingface.co/spaces/facebook/ActionMeshV2](https://huggingface.co/spaces/facebook/ActionMeshV2)。"
---
