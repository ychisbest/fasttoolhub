---
slug: "sparkdiffusion"
term: "SparkDiffusion"
date: "2026-12-22T16:32+08:00"
source: "gh"
score: 0.9
url: "https://github.com/AlibabaResearch/SparkDiffusion"
locale: "en"
excerpt: "AlibabaResearch open-sourced SparkDiffusion (419 stars): unified acceleration for video and streaming audio-visual generation combining RoLA, CrossDistill, and FP8 for up to 265x speedup on Wan."
intro: "**SparkDiffusion** (`AlibabaResearch/SparkDiffusion`, 419 stars) is a **unified acceleration framework for video and streaming audio-visual generation** released by Alibaba Research.\n\nBy combining **RoLA, CrossDistill, and FP8 quantization**, SparkDiffusion achieves up to **265× speedup** on Wan video models while also supporting streaming audio-visual synthesis."
explain: "## What Problem It Solves\n\nVideo diffusion transformers require heavy compute and dozens of denoising steps, making interactive or real-time audio-visual generation prohibitively slow. SparkDiffusion stacks distillation, structural optimization, and FP8 execution into a cohesive pipeline.\n\n## Key Highlights\n\n- **RoLA × CrossDistill × FP8**: Multi-layer acceleration without sacrificing visual quality.\n- **Up to 265× faster on Wan**: Dramatically cuts inference latency and GPU cost.\n- **Streaming audio-visual support**: Extends beyond offline clips to low-latency streaming generation."
usage: "## Who It's For\n\nML inference engineers, generative video platforms, and researchers optimizing diffusion models for real-time deployment.\n\n## How to Get Started\n\n1. Visit [github.com/AlibabaResearch/SparkDiffusion](https://github.com/AlibabaResearch/SparkDiffusion) and [sparkdiffusion.github.io](https://sparkdiffusion.github.io/).\n2. Follow the installation guide to benchmark accelerated generation on FP8-capable GPUs."
---
