---
slug: "flito"
term: "FLiTo"
date: "2026-12-21T12:32+08:00"
source: "hf"
score: 0.88
url: "https://huggingface.co/apple/FLiTo"
locale: "zh"
excerpt: "Apple AI/ML Research 在 Hugging Face（apple/FLiTo）与 GitHub（apple-aiml-research/ml-flito）开源 FLiTo（Fast High-Fidelity 3D Generation via Image Supervision）：基于 LiTo（ICLR 2026）表面光场分词器蒸馏出的单步图生 3D 模型，在 B200 上仅需 0.2 秒、M5 Max MacBook 上 3.2 秒即可生成高保真 3D 模型，在 HF 趋势榜名列前茅（654 likes）。"
intro: "**FLiTo**（Fast High-Fidelity 3D Generation via Image Supervision）是 **Apple AI/ML Research** 发布的 **极速单步图生 3D（image-to-3D）生成模型**，权重与代码同步公开于 Hugging Face（`apple/FLiTo`）与 GitHub（`apple-aiml-research/ml-flito`）。\n\nFLiTo 将图像监督蒸馏与 Apple 先前发表于 ICLR 2026 的 **LiTo（Surface Light Field Tokenization）** 结合，把 3D 生成压缩到单步推理：**在 B200 上仅需 0.2 秒，在 M5 Max MacBook 上仅需 3.2 秒**。"
explain: "## 解决什么问题\n\n高质量 3D 生成模型通常依赖多步扩散或耗时优化，难以用于实时设计迭代、交互式工具或端侧设备。FLiTo 通过新颖的图像监督蒸馏损失函数，在单步生成中保持 LiTo 的高保真几何与表面光场细节。\n\n## 核心特性\n\n- **单步极速生成**：B200 仅 0.2 秒，Apple Silicon（M5 Max MacBook）仅 3.2 秒，显著降低 3D 内容生成延迟。\n- **基于 LiTo 潜空间分词**：直接生成 LiTo 表面光场分词器的潜变量 token，再解码为高保真 3D 表示。\n- **端侧友好与开源完整**：提供项目主页、开源代码与 Hugging Face 权重，便于研究复现与产品集成。"
usage: "## 适合谁\n\n游戏资产管线、AR/VR 与空间计算应用开发者、3D 设计工具团队以及多模态 3D 生成研究者。\n\n## 如何上手\n\n1. 查看 [Hugging Face 模型页](https://huggingface.co/apple/FLiTo)、[项目主页](https://apple-aiml-research.github.io/ml-flito/) 与 [GitHub 仓库](https://github.com/apple-aiml-research/ml-flito)。\n2. 按仓库说明安装依赖并下载权重，输入单张参考图测试单步 3D 生成速度与几何保真度。\n3. 在 Apple Silicon 或 NVIDIA GPU 上评估与现有 3D 渲染/建模管线的对接方式。"
---
