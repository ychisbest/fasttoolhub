---
slug: "quartz-2b"
term: "QUARTZ-2B"
date: "2026-12-24T04:32+08:00"
source: "hf"
score: 0.66
url: "https://huggingface.co/spacetime9/QUARTZ-2B"
locale: "en"
excerpt: "QUARTZ-2B is a roughly 2B-parameter multimodal model built on Qwen3.5-2B that uses the QUARTZ architecture with no quadratic attention layers and a constant-memory KV state."
intro: "**QUARTZ-2B** is a model published on Hugging Face by spacetime9. The model card describes QUARTZ-2B as a 100% attention-free (0/24 quadratic attention layers), constant-memory (O(1) KV state), multimodal chat and reasoning language model with about 2B parameters, featuring the QUARTZ post-transformer architecture built on the Qwen3.5-2B backbone.\n\nThe card says that across a 7-benchmark zero-shot suite (ARC-Easy, ARC-Challenge, WinoGrande-XL, HellaSwag, TruthfulQA-MC1, GSM8K and MMLU-Pro), QUARTZ-2B achieves 43.3% average accuracy, above the full quadratic-attention Qwen3.5-2B baseline (42.3%)."
explain: "## Architecture\n\n- 24 layers in total, with 0 quadratic attention layers\n- 18 Linear DeltaNet layers (`Qwen3_5GatedDeltaNet`)\n- 6 QUARTZ layers (L3, L7, L11, L15, L19, L23) using the `ChunkParallelPaletteV3` global memory mixer (K = 8 signed memory jars)\n- Hamilton Quaternion Pixel Pooling, giving a 4x shorter global scan\n- Local precision window: a causal sliding window (`W_LOC = 128`) plus an intact token-0 attention sink\n- Cross-layer routing: Folded ZigZag Braids\n- float16 precision, about 4.0 GB\n\n## Evaluation details\n\n- Versus the baseline: ARC-Easy +3.0%, ARC-Challenge +5.0%, WinoGrande-XL +1.0%; ties on HellaSwag, TruthfulQA-MC1 and GSM8K\n- MMLU-Pro drops from 15.0% to 13.0%\n- Perplexity is slightly higher: held-out prose rises from 4.71 to 4.91, and WikiText-2 from 19.43 to 21.42\n- Local window ablation: GSM8K is 8.0% with `W_LOC = 32` and 36.0% with `W_LOC = 128`\n\n## Published details\n\n- License: Apache-2.0\n- Pipeline: image-text-to-text\n- Author: Shubham Barmase"
usage: "## Who it is for\n\nResearchers studying linear attention, attention-free architectures and long-context memory efficiency, and developers trying small multimodal models in resource-constrained settings.\n\n## Getting started\n\n1. Open the model page [spacetime9/QUARTZ-2B](https://huggingface.co/spacetime9/QUARTZ-2B) and read the architecture and evaluation notes.\n2. Check the files and usage information on the model page to confirm the required libraries and loading method.\n3. The model card does not include example code, so rely on the instructions on the model page before running it."
---
