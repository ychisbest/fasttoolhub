---
slug: "relic-y2k"
term: "Relic-Y2K"
date: "2026-12-21T16:32+08:00"
source: "hf"
score: 0.88
url: "https://huggingface.co/GeneralReasoning/Relic-Y2K-20B-Chat"
locale: "en"
excerpt: "General Reasoning open-sourced Relic-Y2K-20B-Chat on Hugging Face (Apache-2.0, 338 likes): a 20B point-in-time language model pre-trained strictly on text written before January 1, 2000 (cutoff Dec 31, 1999), enabling verifiable backtesting of AI forecasts and scientific estimates against 21st-century reality."
intro: "**Relic-Y2K** (`GeneralReasoning/Relic-Y2K-20B-Chat`) is the first open Apache-2.0 release in **General Reasoning**'s **Relic** series of point-in-time language models.\n\nThis 20B-parameter chat model was pre-trained strictly on text written before **January 1, 2000** (knowledge cutoff: December 31, 1999). Because the 21st century is an unseen future to Relic-Y2K, researchers can immediately score its forecasts and scientific estimates against what actually happened over the next quarter century."
explain: "## What Problem It Solves\n\nEvaluating whether AI can genuinely forecast future events or extrapolate scientific discoveries is notoriously hard: modern LLMs have memorized recent history (data contamination), while testing true future predictions takes years. Relic-Y2K solves this by freezing pre-training at Y2K.\n\n## Key Features\n\n- **Strict Dec 31, 1999 Cutoff**: Trained exclusively on pre-2000 corpora with zero 21st-century contamination.\n- **Instant Historical Backtesting**: Turns 2000–2026 reality into a verifiable out-of-sample benchmark for forecasting, economics, and science.\n- **Open 20B Apache-2.0 Weights**: Standard `transformers` compatibility makes it easy for academic labs and forecasting teams to run controlled experiments."
usage: "## Who It's For\n\nAI forecasting researchers, scientific-discovery benchmark authors, and teams studying true out-of-distribution generalization without hindsight bias.\n\n## Getting Started\n\n1. Inspect the model card and methodology at [GeneralReasoning/Relic-Y2K-20B-Chat](https://huggingface.co/GeneralReasoning/Relic-Y2K-20B-Chat).\n2. Load the 20B weights via `transformers` or vLLM.\n3. Prompt the model with pre-2000 evidence to generate testable forecasts and score them against verified 21st-century outcomes."
---
