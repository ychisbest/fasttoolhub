---
slug: "sparkdiffusion"
term: "SparkDiffusion"
date: "2026-12-22T16:32+08:00"
source: "gh"
score: 0.9
url: "https://github.com/AlibabaResearch/SparkDiffusion"
locale: "zh"
excerpt: "阿里巴巴研究团队开源视频与流式音视频生成加速框架 SparkDiffusion（419 stars）：融合 RoLA、CrossDistill 与 FP8 量化技术，在 Wan 视频模型上实现最高 265× 生成加速。"
intro: "**SparkDiffusion**（`AlibabaResearch/SparkDiffusion`）是阿里巴巴研究团队开源的**视频生成与流式音视频生成统一加速框架**，在 GitHub 迅速突破 **419 stars**。\n\n该框架将 **RoLA × CrossDistill × FP8** 等多项加速技术深度融合，据项目介绍在 **Wan** 视频生成模型上可实现最高 **265×** 的推理加速，并支持流式音视频生成（SparkStream）。"
explain: "## 解决什么问题\n\n高分辨率扩散视频模型（DiT）推理步数多、显存占用大、延迟高，难以用于实时交互或大规模商用渲染。SparkDiffusion 从蒸馏、低比特量化与注意力/结构优化多个维度联合压缩延迟，让视频与音视频生成逼近实时。\n\n## 核心特性\n\n- **RoLA × CrossDistill × FP8 协同加速**：端到端大幅减少推理步数与算力消耗。\n- **最高 265× 提速**：针对主流开源视频模型（如 Wan）展现显著吞吐提升。\n- **覆盖流式音视频**：不仅加速离线视频生成，也面向低延迟音视频流式输出场景。"
usage: "## 适合谁\n\nAIGC 视频平台工程师、开源视频扩散模型部署团队，以及研究扩散模型蒸馏与低比特加速的算法人员。\n\n## 如何开始\n\n1. 查看仓库 [github.com/AlibabaResearch/SparkDiffusion](https://github.com/AlibabaResearch/SparkDiffusion) 及项目主页 [sparkdiffusion.github.io](https://sparkdiffusion.github.io/)。\n2. 结合支持的 GPU（如支持 FP8 的 NVIDIA 显卡）运行推理加速示例。"
---
