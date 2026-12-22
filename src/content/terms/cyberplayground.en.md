---
slug: "cyberplayground"
term: "CyberPlayground"
date: "2026-12-22T12:33+08:00"
source: "hf"
score: 0.9
url: "https://huggingface.co/papers/2612.18102"
locale: "en"
excerpt: "CyberPlayground (HF paper & cyberplayground-bench/cyberplayground dataset) is a controllable benchmark for repository-level agentic vulnerability discovery designed to avoid CVE contamination and diagnose why auditing agents succeed or miss bugs."
intro: "**CyberPlayground** is a controllable benchmark and Hugging Face dataset (`cyberplayground-bench/cyberplayground`) for evaluating **repository-level agentic vulnerability discovery** (paper: *CyberPlayground: A Controllable Benchmark for Repository-Level Agentic Vulnerability Discovery*)."
explain: "## What Problem It Solves\n\nEvaluating LLM security agents on known CVEs risks pre-training contamination, while naive synthetic samples lack realism. Outcome-only scores also hide why an agent catches one bug and misses another. CyberPlayground introduces controllable repository-level evaluation with deeper diagnostic visibility.\n\n## Key Highlights\n\n- **Repository-scale auditing**: Tests multi-file security reasoning rather than toy snippets.\n- **Contamination-aware design**: Moves beyond memorized public CVEs.\n- **Diagnostic insight**: Helps teams understand failure modes across discovery and verification."
usage: "## Who It's For\n\nAI security researchers, AppSec automation engineers, and teams benchmarking autonomous code-auditing agents.\n\n## How to Access\n\n1. Read the paper: [huggingface.co/papers/2612.18102](https://huggingface.co/papers/2612.18102).\n2. Explore the dataset: [huggingface.co/datasets/cyberplayground-bench/cyberplayground](https://huggingface.co/datasets/cyberplayground-bench/cyberplayground)."
---
