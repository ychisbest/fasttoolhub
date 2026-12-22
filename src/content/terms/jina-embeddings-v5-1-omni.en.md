---
slug: "jina-embeddings-v5-1-omni"
term: "jina-embeddings-v5.1-omni"
date: "2026-12-22T08:32+08:00"
source: "hf"
score: 0.94
url: "https://huggingface.co/papers/2612.31221"
locale: "en"
excerpt: "Hugging Face Daily Paper jina-embeddings-v5.1-omni (arXiv:2612.31221): introduces 0.95B nano and 1.56B small omni-modal embedding models for text, image, documents, video, and audio."
intro: "**jina-embeddings-v5.1-omni** (*jina-embeddings-v5.1-omni: Improving Embeddings Across Tasks and Modalities*, `arXiv:2612.31221`) introduces two compact omni-modal embedding models: **jina-embeddings-v5.1-omni-nano (0.95B)** and **jina-embeddings-v5.1-omni-small (1.56B)**.\n\nExtending `jina-embeddings-v5-omni` via staged continued training, both models encode text, images, documents, video, and audio into a unified representation space."
explain: "## What Problem It Solves\n\nMultimodal search and RAG stacks often juggle separate encoders for text, PDFs, images, audio, and video. jina-embeddings-v5.1-omni unifies all five modalities inside sub-2B models.\n\n## Key Highlights\n\n- **Two Practical Sizes**: 0.95B (`nano`) and 1.56B (`small`) for cost-effective inference.\n- **Comprehensive Evaluation**: Benchmarked across MTEB Multilingual v2, MIEB, MAEB, MVEB, and MMEB-V3."
usage: "## Who It Is For\n\nSearch engineers and AI developers building multimodal RAG, document understanding, or audio/video retrieval pipelines.\n\n## How to Explore\n\n1. Read the paper on Hugging Face: [huggingface.co/papers/2612.31221](https://huggingface.co/papers/2612.31221).\n2. Review its benchmark breakdowns across text, image, audio, video, and mixed modalities."
---
