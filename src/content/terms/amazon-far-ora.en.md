---
slug: "amazon-far-ora"
term: "Amazon-FAR Ora"
date: "2026-12-21T20:32+08:00"
source: "hf"
score: 0.92
url: "https://huggingface.co/Amazon-FAR/Ora-BF16"
locale: "en"
excerpt: "Amazon FAR open-sourced Ora (Apache-2.0, based on Qwen3.5-9B) on Hugging Face: a 9B vision-language-action (VLA) robotics model that reasons in words and controls two robot arms at 30 Hz, released with BF16, FP8, NVFP4, and DFlash2 checkpoints plus an interactive HF Space."
intro: "**Amazon-FAR Ora** is an open-weight (Apache-2.0) 9B vision-language-action (VLA) robotics policy released by **Amazon FAR** on Hugging Face.\n\nFine-tuned from `Qwen/Qwen3.5-9B`, Ora combines natural-language reasoning with **30 Hz bimanual robot arm control**, shipping alongside BF16, FP8, NVFP4, and DFlash2 checkpoints plus a live Hugging Face Space."
explain: "## What Problem It Solves\n\nBimanual manipulation requires both semantic planning and low-latency motor control. Ora unifies verbal reasoning and 30 Hz dual-arm action generation in a single 9B open-weight model.\n\n## Key Highlights\n\n- **Qwen3.5-9B Backbone**: Bundles the camera processor, text tokenizer, and action tokenizer into one cohesive policy package.\n- **30 Hz Dual-Arm Control**: Streams smooth control commands for two robot arms while reasoning in words.\n- **Quantized & Accelerated Variants**: Ships in reference `BF16` as well as `FP8`, `NVFP4`, and `DFlash2` checkpoints for faster inference.\n- **Apache-2.0 License**: Permissively licensed for academic research and commercial robotics integration."
usage: "## Who It Is For\n\nRobotics researchers, embodied-AI engineers, and teams building bimanual manipulation pipelines.\n\n## Getting Started\n\n1. Explore the interactive demo on [Hugging Face Spaces](https://huggingface.co/spaces/Amazon-FAR/Ora).\n2. Download the reference weights at [Amazon-FAR/Ora-BF16](https://huggingface.co/Amazon-FAR/Ora-BF16) (or choose FP8/NVFP4 for supported GPUs).\n3. Follow the inference and robot-integration guide at [ora-omni.github.io](https://ora-omni.github.io) and [github.com/amazon-far/Ora](https://github.com/amazon-far/Ora#usage)."
---
