---
slug: "neuralsplice"
term: "NeuralSplice"
date: "2026-12-22T00:32+08:00"
source: "gh"
score: 0.9
url: "https://github.com/joshuaswarren/neuralsplice"
locale: "zh"
excerpt: "开源自适应跨引擎本地大模型推理运行时 joshuaswarren/neuralsplice（221 Stars，今日 X 热议）：内置 Neural Reflex 与 Neural Conductor，支持 20+ 推理引擎与 Windows/Mac/Linux，本地推理最高提速 2.28 倍、长上下文缓存复用最高提速 83 倍，并可调用苹果闲置 NPU。"
intro: "**NeuralSplice**（`joshuaswarren/neuralsplice`）是一款刚刚走红的开源自适应跨引擎本地大模型推理运行时，核心由 **Neural Reflex** 与 **Neural Conductor** 两个调度组件构成。\n\n无需更换显卡或修改模型权重，它就能在 Windows、macOS 与 Linux 上协同调度 20 多个本地推理引擎，并压榨包括 Apple 闲置 NPU 在内的异构硬件算力。"
explain: "## 解决什么问题\n\n本地部署 LLM 时，不同推理引擎（llama.cpp、MLX、vLLM 等）和不同硬件单元（GPU、CPU、NPU）各自为战，长上下文重复计算开销极大。NeuralSplice 试图做一层统一的自适应运行时来自动匹配最优路径与缓存复用。\n\n## 核心特性\n\n- **跨引擎自适应调度**：内置 Neural Reflex 与 Neural Conductor，兼容 20+ 主流本地推理引擎。\n- **显著推理与缓存加速**：社区实测与介绍指出，无需改模型即可实现最高 2.28 倍本地推理加速，超长上下文缓存复用最高提速 83 倍。\n- **异构硬件利用**：支持 Windows、Mac、Linux 全平台，并能调用 Apple Silicon 上平时闲置的 NPU 算力。"
usage: "## 适合谁\n\n本地部署大模型的开发者、Mac/PC 端侧 AI 玩家、追求更低延迟与更高长上下文吞吐的个人与团队。\n\n## 如何上手\n\n1. 访问 GitHub 仓库查看源码、支持引擎列表与安装说明：[github.com/joshuaswarren/neuralsplice](https://github.com/joshuaswarren/neuralsplice)。\n2. 根据本机平台（Windows / macOS / Linux）配置已有的本地推理后端并接入 NeuralSplice 运行时。"
---
