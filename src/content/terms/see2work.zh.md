---
slug: "see2work"
term: "See2Work"
date: "2026-12-28T12:32+08:00"
source: "x"
score: 0.78
url: "https://x.com/itarutomy/status/2136258126575743226"
locale: "zh"
excerpt: "中国科学技术大学和 ByteDance 等作者发布了基准“See2Work”，用来衡量 AI 看图像或视频做出判断、并完成工作成果物的能力。"
intro: "**See2Work** 是一个衡量工作智能体在真实视觉工作空间中完成专业工作能力的基准，论文题为 “See2Work: Benchmarking Working Agents in Realistic Visual Workspaces”，2026 年 12 月 23 日提交到 arXiv（[arXiv:2612.39200](https://arxiv.org/abs/2612.39200)）。2026 年 12 月 25 日（北京时间），X 用户 @itarutomy 用日文介绍：“中国科学技術大学やByteDanceなどの著者らが、画像や動画を見て判断し、仕事の成果物まで仕上げるAIの実力を測るベンチマーク「See2Work」を発表した”。\n\n摘要写道：“We introduce See2Work, a benchmark of 120 visual working tasks across nine occupational domains and 24 scenarios. The tasks connect observations from images and videos to professional judgments and usable work products.”（我们提出 See2Work，包含 9 个职业领域、24 个场景中的 120 个视觉工作任务。这些任务把从图像和视频中的观察，与专业判断和可用的工作成果连接起来。）"
explain: "## 任务与构建方式\n\n日文介绍把这类工作称为 visual working：从图像或视频中读到的内容会影响后续判断，并决定最终成果物的形式。例子包括：从 VALORANT 比赛录像中选出反复出现的三个战术模式，与另一场比赛对照后制定练习计划；对照当时的影像和地图，把 1936 年北京的街道重建为可编辑的 3D 场景。成果物不只有 PDF 报告，还有电子表格、Blender 项目、视频和在浏览器中运行的应用。\n\n摘要说明，构建流程从职业需求出发，组装真实的工作空间，并检查其中的材料来建立 evidence maps（证据图）。这些图为任务设计、公开的请求和评分标准提供依据，证据、任务和评估标准都经过人工审查。每个任务还提供针对其工作流程的制作技能。\n\n## 评分与结果\n\n评估关注最终成果：先做有效性检查，再评估内容，并由两个智能体核验功能；判断不一致时，由更强的模型独立裁决。摘要写道：“Across nine model-harness configurations, rubric pass rates range from 46.3% to 68.9%, while only 2.5% to 11.7% of tasks satisfy every criterion.”（在 9 种模型与框架组合中，评分项通过率为 46.3% 到 68.9%，但只有 2.5% 到 11.7% 的任务满足全部标准。）\n\n日文介绍补充，表现最好的 Opus-5.5 满足了 68.9% 的评分项，但 120 个任务中只有 14 个（11.7%）全部满足并完成；作者认为“完成了七成”和“可以直接交付”是两回事。介绍还提醒，每种组合每个任务只运行一次，比较的是模型与框架的组合，而不是模型本身。"
usage: "## 适合谁\n\n研究多模态智能体、评估 AI 能否完成专业交付物的研究者和产品团队。\n\n## 如何了解\n\n1. 阅读 [arXiv 论文页面](https://arxiv.org/abs/2612.39200)。\n2. 查看任务如何从证据图构建，以及最终成果如何评分。\n3. 解读结果时，区分评分项通过率和全部完成的任务比例。"
---
