---
slug: "saros"
term: "Saros"
date: "2026-12-23T20:32+08:00"
source: "gh"
score: 0.8
url: "https://github.com/Cirquar-Tech/Rehearsal"
locale: "zh"
excerpt: "Saros 是 Rehearsal 论文中的统一动作条件世界模型，用约 5,000 小时异构机器人经验训练。"
intro: "**Saros** 是 Rehearsal 工作中提出的统一动作条件世界模型（unified action-conditioned world model）。论文摘要写道，Saros 用 5,000 小时异构机器人经验训练。Rehearsal 仓库内置了 Saros 推理后端。\n\nGitHub 上另有一些也叫 Saros 的无关项目（例如其他机器人或游戏相关仓库），这里的 Saros 特指 Cirquar-Tech / arXiv 2612.34257 中的世界模型。"
explain: "## 角色\n\n在 Rehearsal 框架里，Saros 提供动作条件的世界模型，让策略可以在模型内部预演动作后果。\n\n## 与 RIMPO 的关系\n\n论文说明，RIMPO 会在 Saros 中从关键决策点分叉出短 rollout，探索替代动作，并用任务评分准则评估进展和执行质量。"
usage: "## 适合谁\n\n需要世界模型来做具身策略评估或离线改进的团队。\n\n## 如何开始\n\n1. 从 [Cirquar-Tech/Rehearsal](https://github.com/Cirquar-Tech/Rehearsal) 查看 Saros 推理后端。\n2. 阅读 [arXiv 2612.34257](https://arxiv.org/abs/2612.34257) 中关于训练数据和动作条件建模的说明。\n3. 在模型内从记录轨迹分叉 rollout，比较替代动作。"
---
