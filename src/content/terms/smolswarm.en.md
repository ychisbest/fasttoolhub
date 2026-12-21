---
slug: "smolswarm"
term: "SmolSwarm"
date: "2026-12-21T16:32+08:00"
source: "hf"
score: 0.87
url: "https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B"
locale: "en"
excerpt: "Hugging Face released SmolSwarm (HuggingFaceSwarms/SmolSwarm-9B, Apache-2.0 on Qwen3.5-9B, 286 likes), an open multi-agent swarm model and toolkit spanning smol-swarm, Legion, pi-swarm, and the FineSwarms-Math dataset."
intro: "**SmolSwarm** is **Hugging Face**'s open-source **lightweight multi-agent swarm model and ecosystem**, headlined by `HuggingFaceSwarms/SmolSwarm-9B` (Apache-2.0, fine-tuned from `Qwen3.5-9B`).\n\nAlongside the 9B model trained on `FineSwarms-Math`, the release includes companion repositories (`smol-swarm`, `Legion`, and `pi-swarm`) and a technical blog demonstrating how small open models can coordinate as an effective swarm on complex reasoning tasks."
explain: "## What Problem It Solves\n\nRelying on massive frontier models for every sub-task is expensive, yet off-the-shelf small models struggle to coordinate cleanly in multi-agent loops. SmolSwarm trains a compact 9B model specifically for multi-agent delegation and collaboration.\n\n## Key Features\n\n- **Swarm-Trained 9B Model**: Supervised fine-tuning on `FineSwarms-Math` equips `Qwen3.5-9B` for structured multi-agent reasoning.\n- **Complete Open Ecosystem**: Ships with `huggingface/smol-swarm`, `huggingface/legion`, and `huggingface/pi-swarm` plus open training data.\n- **Single-GPU Friendly**: At 9B parameters, teams can spin up multi-instance swarms locally on modest hardware."
usage: "## Who It's For\n\nResearchers and engineers exploring multi-agent swarms, test-time compute via small-model collaboration, and low-cost self-hosted agent fleets.\n\n## Getting Started\n\n1. Check out the model card at [HuggingFaceSwarms/SmolSwarm-9B](https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B) and the launch post at [huggingface.co/blog/smolswarm](https://huggingface.co/blog/smolswarm).\n2. Clone [huggingface/smol-swarm](https://github.com/huggingface/smol-swarm) to run sample multi-agent workflows.\n3. Use `FineSwarms-Math` as a template to train domain-specific swarms on your own tasks."
---
