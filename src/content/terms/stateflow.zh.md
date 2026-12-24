---
slug: "stateflow"
term: "StateFlow"
date: "2026-12-24T16:32+08:00"
source: "gh"
score: 0.76
url: "https://github.com/SihuiJi/StateFlow"
locale: "zh"
excerpt: "StateFlow 是香港大学与 Adobe Research 提出的视频世界模型方法，用来预测镜头移开期间场景中物体状态的持续变化，结合分块自回归视频生成与时空感知记忆（STAM）。"
intro: "**StateFlow** 是一个视频世界模型研究项目，GitHub 仓库 [SihuiJi/StateFlow](https://github.com/SihuiJi/StateFlow) 创建于 2026 年 12 月 24 日 06:08 UTC（北京时间 14:08），描述为 “StateFlow: Modeling Out-of-Sight State Evolution of Video World Model”。作者来自香港大学和 Adobe Research。同一天 06:39 UTC，作者之一在 X 上发帖：“Introducing StateFlow: Modeling Out-of-Sight State Evolution of Video World Model. The world keeps evolving while the camera looks away, but most video world models freeze or reset it.”（介绍 StateFlow：建模视频世界模型中视野之外的状态演化。镜头移开时世界仍在继续变化，但大多数视频世界模型会让它冻结或重置。）"
explain: "## 核心思路\n\n仓库 README 的 TL;DR：“StateFlow models how previously observed states evolve while they are out of sight. It combines chunk-autoregressive video generation with Space-Time Aware Memory (STAM) and a two-stage curriculum: video-splicing pretraining, followed by camera-revisit fine-tuning.”（StateFlow 建模先前观察到的状态在离开视野后如何演化。它把分块自回归视频生成与时空感知记忆（STAM）结合，并采用两阶段课程：先做视频拼接预训练，再做镜头回访微调。）\n\n- **问题**：在游戏、机器人或交互式视频中，摄像机转开后，之前看到的物体（例如走动的人、行驶的车）应当继续运动；很多视频世界模型在镜头回来时却把它们停在原处或重置。\n- **方法**：分块自回归生成 + 时空感知记忆 STAM，所有路径共用“Spatiotemporal FPS”记忆选择器。\n- **训练**：Stage 1 视频拼接预训练，Stage 2 镜头回访微调，得到 StateFlow Base AR 模型；另有可选的 DMD LoRA 蒸馏。\n\n## 开放情况\n\nREADME 的 TODO 显示：两阶段训练、DMD LoRA 蒸馏、推理代码已发布，StateFlow Base AR 权重已放在 Hugging Face（zjuJish/StateFlow）；DMD LoRA 权重、StateFlowData 数据集和 StateFlowBench 基准标注为“待发布”。Hugging Face 页面标注了论文 arXiv:2612.31529。"
usage: "## 适合谁\n\n研究视频生成、世界模型、交互式视频和具身智能的研究者与工程师。\n\n## 如何试用\n\n1. 查看项目页 [sihuiji.github.io/StateFlow.github.io](https://sihuiji.github.io/StateFlow.github.io/) 和代码仓库 [SihuiJi/StateFlow](https://github.com/SihuiJi/StateFlow)，按 README 的 Installation 安装。\n2. 从 Hugging Face 下载 [zjuJish/StateFlow](https://huggingface.co/zjuJish/StateFlow) 的 Base AR 权重，运行 `inference.py`。\n3. 需要复现训练时，依次运行 `scripts/train_stage1.sh` 与 `scripts/train_stage2.sh`。\n4. 关注仓库 TODO，等待 DMD LoRA 权重、数据集和基准发布。"
---
