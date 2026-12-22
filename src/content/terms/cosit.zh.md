---
slug: "cosit"
term: "CoSiT"
date: "2026-12-22T16:32+08:00"
source: "hf"
score: 0.89
url: "https://huggingface.co/papers/2612.34071"
locale: "zh"
excerpt: "Hugging Face 热门论文 CoSiT（南洋理工大学，28 upvotes）：面向真实机器人操作的 Real-to-Sim-to-Real 框架（Construct, Simulate, and Transfer），让策略在多样化仿真试错中演化并将试错经验迁移回真实世界执行。"
intro: "**CoSiT**（全称 **Construct, Simulate, and Transfer**）是南洋理工大学（NTU）在 Hugging Face Daily Papers 发布的机器人操作新框架（28 upvotes）。\n\n针对真实物理环境中机器人试错成本高昂、难以大规模积累经验的痛点，CoSiT 构建了一套完整的 **Real-to-Sim-to-Real** 闭环：先将真实场景重建进仿真环境，让智能体策略在多样化仿真试错中不断演化，再把提炼出的试错记录直接用于真实世界操作。"
explain: "## 解决什么问题\n\n在真机上进行强化学习或策略探索既耗时又容易损坏硬件，而纯仿真策略又常遭遇 Sim-to-Real 鸿沟。CoSiT 通过“重建—仿真演化—经验迁移”三步法，让机器人在低成本虚拟空间中先完成试错闭环。\n\n## 核心机制\n\n- **Construct（重建）**：基于真实场景快速构建对应仿真环境。\n- **Simulate（仿真试错）**：让智能体策略在多样化变体中反复试错并记录关键成败经验。\n- **Transfer（迁移执行）**：将仿真阶段沉淀的试错记录直接转化为真机执行的决策依据。"
usage: "## 适合谁\n\n机器人操作、Sim-to-Real 迁移学习及具身智能仿真平台方向的研发人员。\n\n## 如何开始\n\n1. 在 Hugging Face 查看论文页面：[huggingface.co/papers/2612.34071](https://huggingface.co/papers/2612.34071)。"
---
