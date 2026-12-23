---
slug: "promera-2"
term: "Promera-2"
date: "2026-12-24T04:32+08:00"
source: "x"
score: 0.85
url: "https://x.com/bjing2016/status/2135819822365917623"
locale: "zh"
excerpt: "Promera-2 是 Divergence Labs 以 MIT 许可证发布代码和权重的生物分子生成模型，重点用于纳米抗体（VHH）设计，并在纳米抗体设计基准中对 17 个靶点中的 15 个产生了结合物。"
intro: "**Promera-2** 是 Divergence Labs 发布的抗体设计模型。发布帖写道：“Today, we're releasing Promera-2, an antibody design model that significantly advances the open-source ecosystem towards the closed-source frontier.”帖子称代码和权重以 MIT 许可证发布。\n\nGitHub 仓库 DivergenceLabs/promera2 的 README 说明，Promera-2 是一个用于结构预测和设计的生物分子生成模型，特别侧重于 VHH（纳米抗体）设计。它曾作为 Benchling 与 Divergence Labs 合作开展的大规模 SPR 基准 BenchBench-NanobodyDesign 的一部分接受实验验证。"
explain: "## 方法概述\n\n发布帖称，Promera-2 建立在一个面向设计调整的前沿共折叠模型之上，改进了当前先进的设计算法，并引入新的推理扩展和群体精炼技术，以系统性地改进小规模设计组合。\n\n## 公开结果\n\n- 在与 Benchling 合作的纳米抗体设计基准中，对 17 个靶点中的 15 个产生了结合物（88%），多于其他任何方法\n- 单个设计的命中率为 13%\n- 使用不到 200 GPU 小时的算力，每个靶点测试 24 个设计\n- 团队还报告了一个针对 APJ G 蛋白偶联受体的候选部分激动剂抗体，并称据其所知这是首个来自开源模型的此类抗体\n\n## 功能与限制\n\nREADME 列出的功能包括共折叠、纳米抗体设计、精炼、打分与筛选，以及兼顾多样性的选择。README 提醒：设计、精炼、打分和选择目前只针对单链蛋白靶点的 VHH 进行过测试，其他配置可能需要调整，不保证正确；共折叠支持一般的生物分子复合物。"
usage: "## 适合谁\n\n从事蛋白质结构预测、抗体或纳米抗体计算设计的研究人员，以及希望了解开源抗体设计模型进展的读者。\n\n## 如何开始\n\n1. 阅读发布帖线程中链接的[预印本](https://divergencelabs.com/publications/promera2.pdf)。\n2. 打开代码仓库 [DivergenceLabs/promera2](https://github.com/DivergenceLabs/promera2)，按 README 的安装说明准备环境并下载权重。\n3. README 指向三个智能体技能文档，分别说明完整的设计流程以及 Modal 和 Slurm 后端的运行方式。\n4. 使用前阅读 README 中关于适用范围的警告。"
---
