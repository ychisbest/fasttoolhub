---
slug: "jjamtong-10b"
term: "JjamTong-10B"
date: "2026-12-28T12:32+08:00"
source: "huggingface"
score: 0.64
url: "https://huggingface.co/nextsideai/JjamTong-10B-v1-1225"
locale: "en"
excerpt: "Korean barracks/cafeteria slang for the single bucket where leftovers from completely unrelated dishes get tossed together."
intro: "**JjamTong-10B** is an experimental mixed language model from nextsideai. The name comes from the Korean \"짬통\", literally a slop bucket. The model page is [huggingface.co/nextsideai/JjamTong-10B-v1-1225](https://huggingface.co/nextsideai/JjamTong-10B-v1-1225). The radar record shows the model was created on December 26, 2026.\n\nThe model page explains: \"짬통 (JjamTong, lit. \\\"Slop Bucket\\\") — Korean barracks/cafeteria slang for the single bucket where leftovers from completely unrelated dishes get tossed together.\" The radar record summarizes it as a mixed model of about 10.1 billion parameters, with the name referring to joining pieces from different model families."
explain: "## Structure\n\nThe model page says that instead of vertically cloning layers from a single dense model, JjamTong-10B-v1-1225 keeps an uncut 42-layer `google/gemma-4-E4B-it` spine and horizontally grafts 672 sparse SWE experts from `Qwen/Qwen4-35B-A3B` plus 336 sparse reasoning/engineering experts from `thinkingmachines/Inkling-2-Mini-Base` across all 21 even layers. The title also labels it Tri-Strata-10.1B-A4.4B.\n\nThese parts are unified in 4-bit Walsh-Hadamard MXINT4 and run in 5.07 GB peak reserved VRAM on a single 8 GB AMD Radeon RX 7600, or on any NVIDIA CUDA GPU.\n\n## Experimental status\n\nThe page warns that this is a hardware-constrained experimental release. Because the checkpoint was built under single 8 GB consumer GPU constraints, requiring 4-bit compression, vocabulary pruning from 262,144 to 65,536, partial donor expert harvesting, and a short alignment budget of about 100 steps, it has not yet recovered the full fidelity and alignment losses relative to the unmodified full-precision upstream models."
usage: "## Who it is for\n\nDevelopers and researchers studying model grafting, mixtures of experts, and low-VRAM quantization.\n\n## How to learn more\n\n1. Open the [model page](https://huggingface.co/nextsideai/JjamTong-10B-v1-1225).\n2. See how parts of Gemma, Qwen and Inkling are combined.\n3. Read the limits of the experimental release before using it for evaluation."
---
