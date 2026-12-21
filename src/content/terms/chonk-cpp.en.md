---
slug: "chonk-cpp"
term: "chonk.cpp"
date: "2026-12-21T16:32+08:00"
source: "gh"
score: 0.86
url: "https://github.com/V3sr/chonk.cpp"
locale: "en"
excerpt: "Surging GitHub project V3sr/chonk.cpp (301 stars in 3 days): CUDA extensions for llama.cpp to run sparse MoE models exceeding GPU VRAM—decoding NemoChonk-Nano-95B-A7B at 108.2–119.3 tokens/s on a single 24 GB RTX 3090 via VRAM expert caching, PCIe overlap, and MTP-2 speculative decoding."
intro: "**chonk.cpp** (`github.com/V3sr/chonk.cpp`) is a fast-rising set of **CUDA extensions for `llama.cpp`** designed to run sparse Mixture-of-Experts (MoE) models whose total weights exceed available GPU VRAM.\n\nOn a single Linux **24 GB RTX 3090**, `chonk.cpp` decodes the 95B-parameter `NemoChonk-Nano-95B-A7B` at **108.2 tokens/s** on 4,096-token prose prompts and up to **119.3 tokens/s** on warm short code prompts."
explain: "## What Problem It Solves\n\nSparse MoE models have low active compute per token, yet their total parameter count dwarfs 24 GB consumer GPUs. Conventional CPU offloading stalls on PCIe bandwidth, dragging generation down to a crawl.\n\n## Key Features\n\n- **Hot-Expert VRAM Caching**: Keeps frequently routed MoE experts resident in GPU memory.\n- **Overlapped PCIe Transfers**: Pipelines expert weight fetches asynchronously alongside CUDA compute to hide bus latency.\n- **MTP-2 Speculative Decoding**: Combines multi-token prediction with compact recurrent-state rollback to multiply single-GPU decode throughput."
usage: "## Who It's For\n\nLocal LLM enthusiasts and inference engineers running 24 GB consumer GPUs (like RTX 3090/4090) who want datacenter-grade speeds on 95B+ sparse MoE models.\n\n## Getting Started\n\n1. Check hardware prerequisites and build instructions at [V3sr/chonk.cpp](https://github.com/V3sr/chonk.cpp).\n2. Compile the CUDA extensions on Linux and pair them with a compatible MoE GGUF such as `NemoChonk-Nano-95B-A7B`.\n3. Run the included single-GPU benchmarks and tune cache budgets for your host RAM and PCIe topology."
---
