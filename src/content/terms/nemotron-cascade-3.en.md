---
slug: "nemotron-cascade-3"
term: "Nemotron Cascade 3"
date: "2026-12-21T12:32+08:00"
source: "x+hf"
score: 0.92
url: "https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B"
locale: "en"
excerpt: "NVIDIA open-sourced Nemotron-Labs-Cascade-3-30B-A3B on December 18, 2026: a 30B Mixture-of-Experts agentic coding model activating just 3B parameters per token with a 1M context window, scoring 75.7 on SWE-bench Verified and 85.3 on Terminal Bench 2.1."
intro: "**Nemotron Cascade 3** (`nvidia/Nemotron-Labs-Cascade-3-30B-A3B`) is an open **30B Mixture-of-Experts agentic coding model** released by **NVIDIA** on **December 18, 2026**.\n\nActivating only **3B parameters per token** with a **1M-token context window**, it scores **75.7 on SWE-bench Verified** and **85.3 on Terminal Bench 2.1**, targeting fast local and private-cluster AI coding agents."
explain: "## What problem it solves\n\nCoding agents run tight multi-turn loops of file reads, shell commands, and iterative fixes where latency and compute cost compound quickly. Nemotron Cascade 3 delivers strong agentic coding performance at 3B-active inference cost.\n\n## Key capabilities\n\n- **3B active parameters**: high token throughput and low latency for local workstations and high-concurrency clusters.\n- **Strong coding benchmarks**: 75.7 on SWE-bench Verified and 85.3 on Terminal Bench 2.1.\n- **1M-token context**: accommodates large repositories and long debugging traces.\n- **Open ecosystem**: published with weights on Hugging Face and companion NVIDIA research documentation, with community GGUF quants already live."
usage: "## Who it is for\n\nDevelopers and engineering orgs building local or on-prem AI coding assistants, automated bug-fixing agents, and terminal workflows.\n\n## Getting started\n\n1. Check the [Hugging Face model card](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) and [NVIDIA Research blog](https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/).\n2. Serve with vLLM, SGLang, or llama.cpp using community GGUF builds.\n3. Connect to your terminal coding agent or evaluation harness to benchmark on your codebase."
---
