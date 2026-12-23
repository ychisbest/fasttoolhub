---
slug: "aerialsim"
term: "AerialSim"
date: "2026-12-24T04:32+08:00"
source: "x"
score: 0.74
url: "https://x.com/nahidalam/status/2135773646128067006"
locale: "zh"
excerpt: "AerialSim 是用于训练和评测视觉语言模型执行自主无人机任务的仿真环境与数据集，包含 36 类任务、7,201 个训练场景和 3,302 个测试场景。"
intro: "**AerialSim** 是用于训练和评测视觉语言模型执行自主无人机任务的项目。发布帖写道：“Today, we are releasing the AerialSim dataset for training and evaluating vision-language models on autonomous drone missions.”并列出 36 类任务、7,201 个训练场景、3,302 个测试场景，以及用于自主飞行的视觉模式和编码模式。\n\n项目博客介绍，AerialSim 是与 Prime Intellect 合作开发的强化学习环境，基于 Cosys-AirSim 和 Unreal Engine 5.5。数据集博客说明，任务类型定义智能体要完成什么，场景则是该任务的一个生成实例，具有特定的物体位置、路线和正确结果。"
explain: "## 两种控制方式\n\n- 视觉模式（AerialSim-Visual）：模型每一步接收一张相机图像，并从六个动作中选择一个：起飞、移动到某个位置、调整相机、悬停、降落或中止\n- 编码模式（AerialSim-Coding）：模型用无人机控制 API 编写 Python 程序，可以在练习飞行中测试并修改，最终程序在新的仿真实例中自主执行\n\n## 数据集构成\n\n- 36 类无人机任务，包括降落、避障、导航、巡逻、检查、搜索与回收、多站配送\n- 按评测目的分为 25 个视觉任务、8 个控制任务和 3 个飞行目标任务\n- 按复杂度分为 19 个单目标任务、12 个中等任务和 5 个长程任务\n- 相关任务类型归入 14 个任务家族\n- 场景在名为 City Park 的仿真城市公园中生成，训练和测试场景使用公园内不同的布局和位置\n\n## 奖励与结果\n\n环境使用二元成功/失败奖励（1/0），评估器检查任务结果、目标完成、飞行安全和场景约束四类条件。博客报告，在 56 个保留任务上，经过 GRPO 训练的 Qwen3.5-4B 任务成功率从 19.6% 提升到 33.9%，而 Claude Haiku 4.5 完成了其中 41 个。"
usage: "## 适合谁\n\n研究视觉语言智能体、强化学习环境和无人机自主控制的研究者。\n\n## 如何开始\n\n1. 阅读[数据集博客](https://nahidalam.github.io/posts/aerialsim-dataset/)，了解 36 类任务和场景构成。\n2. 阅读[环境博客](https://nahidalam.github.io/posts/aerialsim-env/)，了解两种控制模式、奖励设计和训练设置。\n3. 在 [Hugging Face 数据集页面](https://huggingface.co/datasets/nahidalam/aerialsim-missions)查看和获取数据。"
---
