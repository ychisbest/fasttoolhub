---
slug: "swiftwam"
term: "SwiftWAM"
date: "2026-12-22T16:32+08:00"
source: "hf"
score: 0.9
url: "https://huggingface.co/papers/2612.29342"
locale: "zh"
excerpt: "Hugging Face 热门论文 SwiftWAM（DAGroup-PKU，30 upvotes）：从零训练的滚动多视界隐空间世界-动作模型（Rolling Multi-Horizon Latent World-Action Model），无需数十亿参数预训练视频/VLM 底座即可实现实时机器人操作。"
intro: "**SwiftWAM** 是北京大学 **DAGroup-PKU** 在 Hugging Face Daily Papers 发布的具身智能新架构（论文《*SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation*》），上线即获 30 upvotes。\n\n针对现有世界-动作模型（WAM）过度依赖数十亿参数预训练视频模型或 VLM 导致推理缓慢的问题，SwiftWAM 提出**从零训练的滚动多视界隐空间世界-动作模型**，专攻高频实时机器人操作。"
explain: "## 解决什么问题\n\n机器人通用智能体（RUA）泛化强但延迟高，而传统世界-动作模型（WAM）往往背负庞大的预训练视觉/视频底座，在真实机械臂高频闭环控制中难以满足实时性要求。\n\n## 核心思路\n\n- **从零训练的紧凑隐空间建模**：摆脱对数十亿参数预训练视频大模型的依赖，大幅压缩计算开销。\n- **滚动多视界（Rolling Multi-Horizon）预测**：在隐空间内持续滚动预测多步环境演化与动作序列，兼顾前瞻规划与实时响应。"
usage: "## 适合谁\n\n具身智能、世界模型（World Models）与机器人实时控制方向的科研人员及工程团队。\n\n## 如何开始\n\n1. 在 Hugging Face 阅读论文详情：[huggingface.co/papers/2612.29342](https://huggingface.co/papers/2612.29342)。\n2. 关注作者团队后续公开的代码与评测基准复现实验。"
---
