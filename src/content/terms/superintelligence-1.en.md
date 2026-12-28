---
slug: "superintelligence-1"
term: "Superintelligence-1"
date: "2026-12-28T12:32+08:00"
source: "huggingface"
score: 0.72
url: "https://huggingface.co/plasmova/Superintelligence-1"
locale: "en"
excerpt: "Superintelligence 1 is a"
intro: "**Superintelligence-1** is a 72.9M-parameter reasoning language model and the first release in the Superintelligence ecosystem. The model page is [huggingface.co/plasmova/Superintelligence-1](https://huggingface.co/plasmova/Superintelligence-1), and the code is at [github.com/CyberTofue/Superintelligence-1](https://github.com/CyberTofue/Superintelligence-1). The radar record shows the model was created on December 25, 2026.\n\nThe model page says: \"Superintelligence 1 is a 72.9M-parameter frontier reasoning language model trained on just 20B tokens, and the first release in the Superintelligence ecosystem.\" It also says the model sets the state-of-the-art sub-100M reasoning frontier."
explain: "## The publisher's comparison\n\nThe page says it outperforms billion-parameter models up to 2,400x larger, including GPT-3 175B, LaMDA 137B, LLaMA-1 13B, Llama-2 13B, Gemma 1 2B, BLOOM 1.7B, and Pythia 1B, across math and science reasoning, while using 100x to 300x fewer training tokens than modern small models. These are the publisher's claims on the model card.\n\n## Benchmark figures\n\nThe page reports results for v1.1.0, 72.9M parameters and 20B tokens. On a single answer, GSM8K is 18.95%, and 8-try voting reaches 23.58%. MATH-500 is 4.00% on a single try, 7.20% with 8-try majority voting, and 19.00% pass@8. The page says it beats every major open model under 400M on GSM8K, along with several larger models; a single try beats Llama-2 13B on MATH-500, and it beats BLOOM 1.7B and Pythia 1B on ARC-Challenge.\n\n## Size\n\nThe Hugging Face page lists it as a text generation model with 72.9M parameters. The candidate record likewise summarizes it as a 72.9-million-parameter reasoning language model trained on 20 billion tokens."
usage: "## Who it is for\n\nResearchers and developers studying small reasoning models and trying math models with limited compute.\n\n## How to start\n\n1. Open the [Hugging Face model page](https://huggingface.co/plasmova/Superintelligence-1) for the model card and files.\n2. Check the [GitHub repository](https://github.com/CyberTofue/Superintelligence-1).\n3. If a GGUF variant is available, follow that variant's instructions to run it locally.\n4. When reading the benchmarks, separate single-answer scores from multi-try voting scores."
---
