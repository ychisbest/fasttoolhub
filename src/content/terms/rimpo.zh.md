---
slug: "rimpo"
term: "RIMPO"
date: "2026-12-23T20:32+08:00"
source: "gh"
score: 0.85
url: "https://github.com/Cirquar-Tech/Rehearsal"
locale: "zh"
excerpt: "RIMPO 是 Rehearsal 提出的评分准则引导策略优化算法，在 Saros 世界模型中从关键决策点分叉短 rollout。"
intro: "**RIMPO** 是 Rehearsal 论文提出的 rubric-guided policy optimization 算法。它和世界模型 Saros 一起出现在 arXiv 2612.34257 以及 Cirquar-Tech 的 Rehearsal 仓库中。\n\n名字是缩写式专名，不是普通英文单词，因此作为具体名称的把握较高。"
explain: "## 算法在做什么\n\n论文摘要说明：RIMPO 在 Saros 中，从关键决策点分叉出短 rollout，探索替代动作，并用任务特定的评分准则（rubrics）评估任务进展和执行质量。\n\n这让离线改进不必只依赖原始示范动作，而可以在世界模型里比较“如果当时换一种做法”。"
usage: "## 适合谁\n\n做离线强化学习、具身策略优化的研究者。\n\n## 如何开始\n\n1. 阅读 [arXiv 2612.34257](https://arxiv.org/abs/2612.34257) 中 RIMPO 的定义。\n2. 在 [Rehearsal 仓库](https://github.com/Cirquar-Tech/Rehearsal) 查看实现与配置。\n3. 为任务准备评分准则，在 Saros 中对关键决策点做短 rollout 比较。"
---
