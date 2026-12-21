---
slug: "delta3r"
term: "Delta3R"
date: "2026-12-22T04:32+08:00"
source: "hf"
score: 0.86
url: "https://huggingface.co/papers/2612.31363"
locale: "zh"
excerpt: "Hugging Face Daily Papers 热门论文 Delta3R（arXiv:2612.31363，81 赞）：提出帧级 Delta 注意力（FDA），用固定大小的循环状态实现低显存、低漂移的流式在线 3D 重建。"
intro: "**Delta3R**（论文 *Delta3R: Delta Memory for Streaming 3D Reconstruction*，`arXiv:2612.31363`）是今日登上 Hugging Face Daily Papers 高赞前列（81 upvotes）的新流式三维重建模型。\n\n它围绕**帧级 Delta 注意力（Frame-wise Delta Attention, FDA）**设计，在从连续视频流在线恢复相机位姿与场景几何时，同时控制显存上限、单帧计算量与长序列累积误差。"
explain: "## 解决什么问题\n\n流式在线 3D 重建需要一边读取视频帧一边实时估计相机姿态与三维几何。随着视频变长，传统全注意力方案显存与计算量爆炸，而简单滑窗又会丢失长程几何约束导致漂移。\n\n## 核心思路\n\n- **固定大小循环状态（Delta Memory）**：利用 FDA 机制将新输入帧的所有 token 联合更新到定长循环记忆状态中。\n- **长短程几何兼顾**：在有界显存和恒定单帧开销下保留长程与短程几何证据，显著抑制长序列误差累积。"
usage: "## 适合谁\n\n三维视觉（3D Vision）、SLAM、空间智能、机器人感知与实时视频重建方向的研究者与工程师。\n\n## 如何了解\n\n1. 查看 Hugging Face 论文主页与社区讨论：[huggingface.co/papers/2612.31363](https://huggingface.co/papers/2612.31363)。\n2. 阅读 arXiv `2612.31363` 原文了解 FDA 数学细节与长视频流评测结果。"
---
