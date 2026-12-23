---
slug: "wenfeng"
term: "WenFeng"
date: "2026-12-23T08:32+08:00"
source: "gh"
score: 0.87
url: "https://github.com/ZackO2o/WenFeng"
locale: "en"
excerpt: "Trending new GitHub repo ZackO2o/WenFeng (60 stars): WenFeng v1.0.0 is an unquantized, zero-dependency pure Rust + Blackwell sm_121a LLM inference engine for 4x NVIDIA DGX Spark (GB10) featuring FP64-audited lossless mode and ~20.7K tok/s turbo mode."
intro: "**WenFeng (v1.0.0)** is an unquantized, zero-dependency **pure Rust + NVIDIA Blackwell `sm_121a`** LLM inference engine engineered specifically for **4× NVIDIA DGX Spark (GB10)** systems.\n\nIt focuses on zero-approximation execution: its native `--mode lossless` path is FP64-audited via `/v1/nll` (delivering 13,495 tok/s at cold 128K and 11,214 tok/s at true 1M context), while an opt-in `--mode turbo` pushes 1M throughput to 20,736 tok/s."
explain: "## Key Technical Highlights\n\n- **Zero-Crate Pure Rust**: Eliminates external crate bloat and runtime overhead for lean, auditable bare-metal serving.\n- **Purpose-Built for Blackwell `sm_121a`**: Tuned directly for 4× NVIDIA DGX Spark (GB10) hardware.\n- **Audited Lossless & Turbo Modes**: Pairs FP64-verified numerical fidelity (`--mode lossless`) with high-throughput long-context serving up to 1M tokens."
usage: "## Who It's For\n\nLLM systems engineers, Rust inference hackers, and teams running local unquantized models on NVIDIA DGX Spark (GB10) hardware.\n\n## Getting Started\n\n1. Review the repository, benchmarks, and build steps at [github.com/ZackO2o/WenFeng](https://github.com/ZackO2o/WenFeng).\n2. Compile on your Blackwell `sm_121a` setup and launch with `--mode lossless` or `--mode turbo`."
---
