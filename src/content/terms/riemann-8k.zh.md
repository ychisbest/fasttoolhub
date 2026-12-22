---
slug: "riemann-8k"
term: "Riemann-8K"
date: "2026-12-22T20:32+08:00"
source: "hf+gh"
score: 0.91
url: "https://huggingface.co/papers/2612.32252"
locale: "zh"
excerpt: "Hugging Face 热门论文与开源数据集 Riemann-8K（上海交大 SJTU，11 upvotes）：从 1700 万行黎曼猜想 Lean 形式化证明库中挖掘出的 8K 高质量可验证数学训练数据。"
intro: "**Riemann-8K** 是由上海交通大学（SJTU）研究团队发布并登上 2026 年 12 月 22 日 Hugging Face Daily Papers 的形式化数学训练数据集与研究项目（论文 `2612.32252`，GitHub `waltonfuture/Riemann-8K`）。\n\n2026 年 11 月 Levent Alpöge 借助 Claude 发布了超过 1700 万行 Lean 代码的黎曼猜想形式化证明库；Riemann-8K 从这一庞大证明库中系统挖掘并提炼出高质量、可机器验证的训练数据，用于提升大模型的形式化定理证明能力。"
explain: "## 解决什么问题\n\n形式化定理证明（Formal Theorem Proving）长期受限于高质量、高难度且可编译验证的 Lean 训练数据稀缺。直接重放 1700 万行巨型证明库门槛极高，Riemann-8K 将其转化为易于训练与评测的高价值子集。\n\n## 核心特性\n\n- **源自前沿巨型证明库**：直接挖掘自黎曼猜想 Lean 形式化库，覆盖深层解析数论与现代数学推理。\n- **严格可验证**：每条数据均基于 Lean 形式化检查，避免自然语言数学数据中的推理谬误。\n- **开源可用**：论文与代码仓库同步公开，便于数学推理模型微调与强化学习研究。"
usage: "## 适合谁\n\n形式化数学与 Lean 4 社区研究者、数学推理大模型训练团队，以及关注 AI4Math 的开发者。\n\n## 如何开始\n\n1. 阅读论文：[huggingface.co/papers/2612.32252](https://huggingface.co/papers/2612.32252)。\n2. 访问 GitHub 仓库：[github.com/waltonfuture/Riemann-8K](https://github.com/waltonfuture/Riemann-8K) 获取数据构建与使用说明。"
---
