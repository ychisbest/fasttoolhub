---
slug: "dreamtamer"
term: "DreamTamer"
date: "2026-12-24T00:32+08:00"
source: "gh"
score: 0.86
url: "https://github.com/robbyant-research/DreamTamer"
locale: "zh"
excerpt: "DreamTamer 是面向动作条件世界模型的强化学习后训练框架，用来提高同一观测和机器人动作下不同采样种子之间的可靠性。"
intro: "**DreamTamer** 是 robbyant-research 在 GitHub 上发布的研究项目，仓库创建于北京时间 2026 年 12 月 23 日 21:27，本次扫描时约 18 个 star。副标题是「From Lucky Samples to Reliable Futures in Action Conditioned World Models」。\n\nREADME 写道：「DreamTamer is an RL post-training framework for action-conditioned world models (Genie Envisioner, DreamDojo, and Ctrl-World) that improves reliability across sampling seeds for the same observations and robot actions.」"
explain: "## 它解决什么问题\n\n动作条件世界模型会根据当前观测和机器人动作预测未来画面。同一输入换一个采样种子，结果可能差别很大。DreamTamer 的目标是让结果不再依赖「运气好的样本」，而是在不同种子下都更可靠。\n\n## 公开信息\n\n- 类型：强化学习后训练框架\n- 支持的骨干：Genie Envisioner、DreamDojo、Ctrl-World\n- 作者来自上海交通大学、蚂蚁集团、南京大学、华南理工大学、华中科技大学和浙江大学\n- 提供项目页、Hugging Face 检查点（Robbyant-Research/DreamTamer）和可视化对比视频\n- 文档包括训练与安装、时间步校准、论文评估、FDCE reward 和数据划分\n- FDCE 运动奖励用到 SAM 3 做前景分割、CoWTracker 做点跟踪\n- 安装方式：`pip install -r requirements.txt`"
usage: "## 适合谁\n\n研究机器人世界模型、视频预测可靠性和强化学习后训练的人。\n\n## 如何开始\n\n1. 打开仓库 [robbyant-research/DreamTamer](https://github.com/robbyant-research/DreamTamer)。\n2. 按 README 执行 `pip install -r requirements.txt`。\n3. 阅读 Training & Setup 文档，选择 Genie Envisioner、DreamDojo 或 Ctrl-World 作为骨干。\n4. 从 [Hugging Face 检查点](https://huggingface.co/Robbyant-Research/DreamTamer) 获取已训练权重，并对照可视化视频查看不同种子下的结果。"
---
