---
slug: "g2-pico"
term: "G2-pico"
date: "2026-12-28T12:32+08:00"
source: "huggingface"
score: 0.6
url: "https://huggingface.co/AZERDSQ/G2-pico-base"
locale: "en"
excerpt: "A 20M-parameter decoder-only model logit-distilled from the 60M G2-nano-base"
intro: "**G2-pico** is a 20-million-parameter decoder-only language model distilled from the 60-million-parameter G2-nano-base. The model page is [huggingface.co/AZERDSQ/G2-pico-base](https://huggingface.co/AZERDSQ/G2-pico-base). The radar record shows the model was created on December 25, 2026.\n\nThe model page says: \"A 20M-parameter decoder-only model logit-distilled from the 60M G2-nano-base on a single 8GB NVIDIA Jetson. Base completion checkpoint.\" It adds: \"G2-pico-base is the 20M sibling of G2-nano, obtained by logit distillation from our own G2-nano-base. This is a capacity experiment: base checkpoint for text completion, not a chat model.\""
explain: "## Positioning\n\nThe page calls this a capacity experiment: a base checkpoint for text completion, not a chat model. For conversations, it says to use G1-nano-instruct. There is also an instruction-tuned sibling, G2-pico-instruct, but the page says chat content remains very limited at 20M.\n\n## Evaluation\n\nIt is a 3× smaller sibling of G2-nano-base using the same tokenizer and Llama-style architecture. On the canonical 7-task suite, this base scores 37.02% mean_7, versus 42.13% for the 60M teacher. The page also mentions an internal benchmark-tuned checkpoint that reaches 42.20%, but it is not published and is not a zero-shot comparison.\n\n## Architecture\n\nThe architecture is a Llama-style decoder-only Transformer with 19,995,210 parameters, 10 layers, hidden size 320, GQA, RoPE, SwiGLU and RMSNorm, and a context length of 2048 tokens."
usage: "## Who it is for\n\nDevelopers and researchers studying small-model distillation and text completion.\n\n## How to start\n\n1. Open the [model page](https://huggingface.co/AZERDSQ/G2-pico-base).\n2. Use it as a base model for text completion, not as a chat model.\n3. When comparing with the teacher G2-nano-base, note the difference in parameter count."
---
