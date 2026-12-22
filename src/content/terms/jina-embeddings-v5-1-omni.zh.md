---
slug: "jina-embeddings-v5-1-omni"
term: "jina-embeddings-v5.1-omni"
date: "2026-12-22T08:32+08:00"
source: "hf"
score: 0.94
url: "https://huggingface.co/papers/2612.31221"
locale: "zh"
excerpt: "Hugging Face Daily Papers 论文 jina-embeddings-v5.1-omni（arXiv:2612.31221）：推出 0.95B nano 与 1.56B small 两款全模态嵌入模型，覆盖文本、图像、文档、视频与音频五大模态。"
intro: "**jina-embeddings-v5.1-omni**（论文 *jina-embeddings-v5.1-omni: Improving Embeddings Across Tasks and Modalities*，`arXiv:2612.31221`）是 Jina AI 推出的最新一代全模态向量嵌入模型家族。\n\n本次包含 **jina-embeddings-v5.1-omni-nano（0.95B 参数）** 与 **jina-embeddings-v5.1-omni-small（1.56B 参数）** 两款轻量级模型，在 `jina-embeddings-v5-omni` 基础上通过分阶段持续训练，实现对**文本、图像、文档、视频与音频**的统一向量表征。"
explain: "## 解决什么问题\n\n企业级多模态 RAG 和跨模态搜索系统通常需要为文本、图片、PDF 文档、音频和视频分别维护不同的嵌入模型与向量空间，架构复杂且难以跨模态联合检索。jina-embeddings-v5.1-omni 用单个 1B 级紧凑模型将五大模态映射到统一语义空间。\n\n## 核心价值\n\n- **紧凑高效**：提供 0.95B 和 1.56B 两个高性价比尺寸，便于本地或私有化部署。\n- **全基准验证**：在 MTEB Multilingual v2、MIEB、MAEB、MVEB 与 MMEB-V3 五大跨模态基准上完成系统评测。"
usage: "## 适合谁\n\n构建多模态 RAG、文档检索、音视频内容搜索与跨模态推荐系统的 AI 工程师。\n\n## 如何了解\n\n1. 查看 Hugging Face 论文页：[huggingface.co/papers/2612.31221](https://huggingface.co/papers/2612.31221)。\n2. 在 Hugging Face 上关注 Jina AI 发布的 nano（0.95B）与 small（1.56B）模型权重与基准细节。"
---
