---
slug: "intellect-4"
term: "Intellect-4"
date: "2026-12-23T04:32+08:00"
source: "hf"
score: 0.94
url: "https://huggingface.co/papers/2612.35428"
locale: "en"
excerpt: "Trending on Hugging Face Daily Papers (22 upvotes): Intellect-4 by PrimeIntellect—an open-weight 284B-parameter MoE agentic model post-trained from DeepSeek-V4-Flash-Base alongside its open-source stack (prime-rl, verifiers, prime-agent)."
intro: "**Intellect-4** is an open-weight **284B-parameter Mixture-of-Experts (MoE)** model released by **PrimeIntellect** for long-running agentic workloads.\n\nPost-trained from **DeepSeek-V4-Flash-Base** on a single unified stack spanning data generation, supervised fine-tuning, asynchronous reinforcement learning (1,130 steps over 9.5 days on 456 B200 GPUs), and evaluation, PrimeIntellect open-sources the model weights on Hugging Face alongside `prime-rl`, `verifiers`, and `prime-agent`."
explain: "## Key Technical Highlights\n\n- **284B MoE Foundation**: Built on DeepSeek-V4-Flash-Base for high capability with sparse activation efficiency.\n- **Co-Designed Agentic RL Stack**: Jointly optimizes post-training data, environments, agent harnesses (`prime-agent`), and asynchronous RL infrastructure (`prime-rl` + `verifiers`).\n- **Open Weights & Tooling**: Releases both weights and the underlying RL/evaluation stack for community reproducibility."
usage: "## Who It's For\n\nAI researchers, RL post-training engineers, and teams building autonomous long-horizon coding or tool-use agents.\n\n## Getting Started\n\n1. Read the paper on Hugging Face: [huggingface.co/papers/2612.35428](https://huggingface.co/papers/2612.35428).\n2. Explore the launch write-up and open-source stack at [primeintellect.ai/blog/intellect-4](https://www.primeintellect.ai/blog/intellect-4)."
---
