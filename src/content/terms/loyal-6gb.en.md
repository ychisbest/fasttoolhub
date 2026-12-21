---
slug: "loyal-6gb"
term: "Loyal 6GB"
date: "2026-12-21T16:32+08:00"
source: "hf"
score: 0.91
url: "https://huggingface.co/LoyalAI/loyal-6gb"
locale: "en"
excerpt: "Loyal AI open-sourced Loyal 6GB on Hugging Face (Apache-2.0, based on Qwen3.8-27B): a 26.9B ternary-weight (-1, 0, +1) local AI model packed into a single 6.16 GB GGUF with 262K context, thinking, and tool calls, surging to #2 on HF trending (658 likes, 265K+ downloads)."
intro: "**Loyal 6GB** is an Apache-2.0 open-source **27B ternary-weight language model** built by **Loyal AI** (`LoyalAI/loyal-6gb`) specifically for local AI and personal assistants running on consumer computers.\n\nBased on `Qwen3.8-27B`, it stores nearly every weight as `-1`, `0`, or `+1`, shrinking the entire 26.90B model—tokenizer and chat template included—into a single **6.16 GB GGUF** (8.7x smaller than full precision) while retaining **262K context**, thinking, and tool-calling capabilities."
explain: "## What Problem It Solves\n\n27B-class models normally demand high-end GPUs or 32 GB+ unified memory. Loyal 6GB leverages ternary weights so everyday laptops and desktops can run a capable, private 27B assistant offline.\n\n## Key Features\n\n- **Single 6.16 GB GGUF**: Packs 26.90B parameters in `-1 / 0 / +1` ternary representation with zero extra files needed.\n- **262K Context Window**: Handles long documents, multi-file repositories, and extended personal assistant sessions.\n- **Thinking & Tool Calling**: Built for agentic local workflows with native reasoning and function calls.\n- **Massive Early Adoption**: Surged to #2 on Hugging Face trending with 658+ likes and 265,000+ downloads within days."
usage: "## Who It's For\n\nDevelopers and privacy-focused users wanting a strong 27B local assistant on consumer laptops, Apple Silicon Macs, or modest GPUs.\n\n## Getting Started\n\n1. Download `loyal-6gb.gguf` from [LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) or read the overview at [loyal.ai/6gb](https://loyal.ai/6gb).\n2. Launch it via a compatible local GGUF runtime (such as `llama.cpp`).\n3. Wire it up to local MCP tools or personal document stores for an offline AI assistant."
---
