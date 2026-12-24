---
slug: "tensoraxiom"
term: "TensorAxiom"
date: "2026-12-24T12:32+08:00"
source: "sitemap"
score: 0.8
url: "https://tech.ifeng.com/c/8z78uQQhgpA"
locale: "zh"
excerpt: "TensorAxiom 是物原科技（TensorWorld）发布的通用物理基础模型，从八类物理公理出发预训练，据称在 12 个领域的 30 项仿真任务中达到工业级精度，速度约为传统数值求解器的 1000 倍。"
intro: "**TensorAxiom** 是 TensorWorld 物原科技于 2026 年 12 月 23 日发布的通用物理基础模型。凤凰网科技转载的爱范儿文章（2026-12-24 12:06 发布）写道：“12月23日，TensorWorld 物原科技正式发布通用物理基础模型 TensorAxiom，他们试图从物理学的第一性原理出发，补上工业 AI 最关键的这块拼图。”文章还说：“从芯片散热到赛车气动，从光刻到深海工程，不同领域的物理仿真任务，如今可以共享同一个预训练模型。”\n\n爱范儿此前的报道称，TensorAxiom 从八类基本物理机制出发，探索物理 AI 全新的 Scaling 方向，在 12 个领域的 30 项仿真任务中达到工业级精度，实现约千倍仿真加速，并与 GPT Astra 协同完成工程设计闭环优化。"
explain: "## 技术思路\n\n许多 AI 仿真模型围绕特定任务构建，进入新的工程领域往往需要重新准备数据甚至从头训练。物原科技从物理学的第一性原理出发，寻找不同物理现象背后共有的基本规律，例如芯片中的热量传递与赛车周围的空气流动都涉及扩散机制。团队从大量控制方程和工程应用问题中归纳出八类基本物理机制，称为“物理公理”（Axioms），并构建了包含超过一亿个仿真样本、覆盖 100 多万种三维几何结构的预训练数据集。\n\n这一路线延续了创始团队的 Transolver 系列（提高物理场建模的空间分辨率）和 GeoPT（引入合成动力学预训练）。继几何结构与动力学之后，物理规律的覆盖范围成为其探索物理基础模型规模化学习的第三个维度。通过统一预训练，不同工程任务可以从同一组模型权重出发，只需少量专用数据即可适配。\n\n## 效果\n\n- 覆盖具身智能、飞机空气动力学、半导体制造、储能、地下勘探等 12 个领域的 30 项仿真任务，据称均达到工业级精度。\n- 单个样本的预测仅需数秒，速度约为传统数值求解器的 1000 倍。\n- 星连资本的文章称，仿真误差较从头训练的模型降低 39.3%（中位数）。\n- 与 GPT Astra 协同开展的 10 项工程设计任务中，每项均在 20 分钟内完成闭环优化，并进一步通过了实物物理检验。TensorWorld 在 X 上称，TensorAxiom 作为 AI 工程设计的物理验证器，使芯片峰值温度降低 2°C、气动阻力降低 16%。\n\n以上数字均来自公司披露和媒体报道。"
usage: "## 适合谁\n\n从事工业仿真、物理 AI、芯片散热、空气动力学、能源和地下勘探等工程设计的研发团队，以及研究物理基础模型的研究者。\n\n## 如何了解和使用\n\n1. 阅读发布报道：[凤凰网科技/爱范儿](https://tech.ifeng.com/c/8z78uQQhgpA)、[爱范儿：物原科技发布 TensorAxiom](https://www.ifanr.com/digest/1703994)、[Pandaily（英文）](https://pandaily.com/tensorworld-tensoraxiom-physics-foundation-model-industrial-simulation)。\n2. 查看官方发布帖：[TensorWorld 在 X 上的介绍](https://x.com/TensorWorldAI/status/2135460456202739830) 和官网 [tensorworld.com](https://www.tensorworld.com/)。\n3. 公开报道没有说明 TensorAxiom 是否开放权重或提供公开 API，接入方式需以物原科技官方信息为准。"
---
