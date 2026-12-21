---
slug: "basalt"
term: "Basalt"
date: "2026-12-21T20:32+08:00"
source: "hf"
score: 0.87
url: "https://github.com/jesdga95/basalt"
locale: "en"
excerpt: "Surfacing via trending HF model jesdga/Mistral-5-Nano-Basalt, Basalt (basaltllm.com, github.com/jesdga95/basalt) is a local LLM inference engine built specifically for NVIDIA Blackwell GPUs (sm_120) with OpenAI- and Anthropic-compatible APIs, running Mistral 5 Nano 95B-A7B with text, images, tools, MTP drafting, and up to 64 concurrent requests from a single self-contained file."
intro: "**Basalt** (`basaltllm.com`, `github.com/jesdga95/basalt`) is a local LLM inference engine purpose-built for **NVIDIA Blackwell GPUs (`sm_120`)**, trending on Hugging Face alongside the `jesdga/Mistral-5-Nano-Basalt` model package.\n\nIt exposes both **OpenAI- and Anthropic-compatible APIs** and runs large multimodal MoE models from a single self-contained file."
explain: "## What Problem It Solves\n\nGetting peak throughput on new NVIDIA Blackwell (`sm_120`) hardware often lags in general-purpose runtimes, especially for multimodal MoE models with speculative decoding. Basalt targets `sm_120` directly for streamlined local serving.\n\n## Key Highlights\n\n- **Blackwell (`sm_120`) Focused**: Engineered specifically for Blackwell GPU kernels (requires Basalt `0.9.0+`).\n- **Single-File MoE Serving**: Runs models like Mistral 5 Nano Preview (95B total / ~7B active) with text, images, tool calling, and native MTP drafting in one self-contained file.\n- **High Concurrency & Dual APIs**: Serves up to **64 concurrent requests** behind OpenAI- and Anthropic-compatible endpoints for drop-in use with coding agents."
usage: "## Who It Is For\n\nLocal AI enthusiasts and developers running NVIDIA Blackwell (`sm_120`) GPUs who want high-throughput local serving for coding and multimodal agents.\n\n## Getting Started\n\n1. Visit [basaltllm.com](https://basaltllm.com) or [github.com/jesdga95/basalt](https://github.com/jesdga95/basalt) to install Basalt `0.9.0+`.\n2. Download a Basalt-formatted model from Hugging Face such as [jesdga/Mistral-5-Nano-Basalt](https://huggingface.co/jesdga/Mistral-5-Nano-Basalt).\n3. Start the server and point any OpenAI- or Anthropic-compatible client to your local Basalt endpoint."
---
