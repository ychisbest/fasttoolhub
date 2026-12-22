---
slug: "llscenes"
term: "LLScenes"
date: "2026-12-22T16:32+08:00"
source: "hf"
score: 0.87
url: "https://huggingface.co/papers/2612.34577"
locale: "zh"
excerpt: "Hugging Face 热门论文与数据集 LLScenes（lllab，11 upvotes）：通过智能体从真实世界扫描图像建模的高保真可编辑 3D 场景数据集，首批发布 1,000 个源自 DL3DV 的室外场景，可直接用于物理仿真。"
intro: "**LLScenes** 是 **lllab** 在 Hugging Face Daily Papers 发布的高保真 3D 场景数据集（论文《*LLScenes: A Dataset of High-Fidelity 3D Scenes Modeled Agentically from Real-World Scans*》，11 upvotes）。\n\n该项目采用**智能体化（Agentic）建模流程**，从真实世界的采集图像重建出**可编辑的高保真 3D 场景**；首批公开版本包含源自 DL3DV 的 **1,000 个室外场景**，不仅还原原始视角，还可直接作为物理仿真的起点。"
explain: "## 解决什么问题\n\n神经辐射场（NeRF）或纯高斯泼溅重建虽然视觉逼真，但往往难以编辑、缺乏物理碰撞体与结构化语义，无法直接送入物理引擎做机器人或自动驾驶仿真。LLScenes 通过 Agent 驱动的 3D 资产与场景构建，打通“真实扫描 → 可编辑 3D 场景 → 物理仿真”的链路。\n\n## 核心特性\n\n- **可编辑 + 物理仿真就绪**：区别于纯渲染重建，输出适合交互编辑与物理模拟的结构化 3D 场景。\n- **首批 1,000 个室外场景**：基于 DL3DV 等真实采集数据构建，规模足以支撑模型训练与具身评测。"
usage: "## 适合谁\n\n3D 生成、空间智能、世界模型与具身智能物理仿真方向的科研与工程团队。\n\n## 如何开始\n\n1. 查看 Hugging Face 论文页：[huggingface.co/papers/2612.34577](https://huggingface.co/papers/2612.34577)。"
---
