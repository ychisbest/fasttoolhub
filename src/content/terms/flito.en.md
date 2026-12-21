---
slug: "flito"
term: "FLiTo"
date: "2026-12-21T12:32+08:00"
source: "hf"
score: 0.88
url: "https://huggingface.co/apple/FLiTo"
locale: "en"
excerpt: "Apple AI/ML Research released FLiTo (Fast High-Fidelity 3D Generation via Image Supervision) on Hugging Face (apple/FLiTo) and GitHub (apple-aiml-research/ml-flito): a one-step image-to-3D model distilled from LiTo (ICLR 2026) that generates high-fidelity 3D assets in 0.2s on a B200 and 3.2s on an M5 Max MacBook."
intro: "**FLiTo** (*Fast High-Fidelity 3D Generation via Image Supervision*) is a **one-step image-to-3D generation model** released by **Apple AI/ML Research**, with weights on Hugging Face (`apple/FLiTo`) and code on GitHub (`apple-aiml-research/ml-flito`).\n\nBy designing image-supervision distillation losses over **LiTo** (Surface Light Field Tokenization, ICLR 2026), FLiTo generates high-fidelity 3D assets in **0.2 seconds on a B200** and **3.2 seconds on an M5 Max MacBook**."
explain: "## What problem it solves\n\nHigh-fidelity 3D generative models typically rely on slow multi-step sampling or per-asset optimization, limiting interactive workflows and on-device use. FLiTo distills generation down to a single step while preserving LiTo's visual and geometric quality.\n\n## Key capabilities\n\n- **Sub-second cloud / few-second laptop inference**: 0.2s on B200 and 3.2s on an M5 Max MacBook.\n- **LiTo latent tokenization**: predicts latent tokens for LiTo's Surface Light Field tokenizer before decoding to 3D.\n- **Open research release**: weights, code, and project page are publicly available for evaluation and integration."
usage: "## Who it is for\n\nGame asset teams, spatial computing / AR / VR developers, 3D creation tool builders, and 3D generative AI researchers.\n\n## Getting started\n\n1. Visit the [Hugging Face model page](https://huggingface.co/apple/FLiTo), [project page](https://apple-aiml-research.github.io/ml-flito/), and [GitHub repository](https://github.com/apple-aiml-research/ml-flito).\n2. Follow the setup instructions to run single-image-to-3D inference on NVIDIA GPUs or Apple Silicon.\n3. Test output fidelity and latency against your 3D asset pipeline."
---
