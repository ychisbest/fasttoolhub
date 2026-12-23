---
slug: "neutrino-2"
term: "Neutrino-2"
date: "2026-12-24T00:32+08:00"
source: "hf"
score: 0.84
url: "https://huggingface.co/FermionResearch/Neutrino-2"
locale: "en"
excerpt: "Neutrino-2 is a 26.4B-parameter looped reasoning model from Fermion Research, compressed to 4.80 GB and reported to keep 98.8% of the official release's accuracy across nine benchmarks."
intro: "**Neutrino-2** is a reasoning model released on Hugging Face by Fermion Research. The repository was created at 21:48 Beijing time on 23 December 2026, alongside a speculative decoding draft model, Neutrino-2-Draft.\n\nThe model card says: “Neutrino-2 is a 26.4-billion-parameter reasoning model with a looped architecture, compressed 10.87× by Fermion Research to 4.80 GB. It keeps 98.8% of the official release's accuracy across nine benchmarks (86.97% vs 88.01%).”"
explain: "## What it is\n\nNeutrino-2 is a reasoning model with a looped architecture, focused on compressing a large model so it can run locally and on small-memory devices.\n\n## Figures from the model card\n\n- Parameters: 26.4 billion\n- Size: 4.80 GB, 10.87× smaller than the 52.14 GB 16-bit weights and 4.07× smaller than the official 19.53 GB release\n- Fanless 16 GB MacBook Air (M5): over 100 tok/s, 102.1 tok/s sustained with the 131 MB speculative decoding head, and 17.3 tok/s on the CPU alone\n- NVIDIA H100: 1,640 tok/s at batch 128 on one GPU\n- 131,072-token context in 6.3 GB of RAM on a 16 GB MacBook Air with Fermion-KV\n- Nine-benchmark average 86.97% versus 88.01% for the official release, 98.8% retained\n- License: Fermion Community License 1.1\n- Tags include reasoning, looped, apple-silicon, edge-ai and local-agents"
usage: "## Who it is for\n\nDevelopers who want to run a reasoning model on a Mac or locally, and people following very low-bit compression.\n\n## Getting started\n\n1. Open [FermionResearch/Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2).\n2. Run `pip install -U fermion-research` as the model card says.\n3. Run `fermion chat neutrino-2` to start chatting; the first run downloads the weights and checks every SHA-256.\n4. For coding agents, the open-source Fermion Collider runs on top. Read the Fermion Community License 1.1 before use."
---
