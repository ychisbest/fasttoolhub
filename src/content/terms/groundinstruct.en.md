---
slug: "groundinstruct"
term: "GroundInstruct"
date: "2026-12-22T00:32+08:00"
source: "hf"
score: 0.85
url: "https://huggingface.co/datasets/TinyNX/GroundInstruct"
locale: "en"
excerpt: "New Hugging Face dataset TinyNX/GroundInstruct (released Dec 20, CC-BY-SA-4.0): 17,451 training examples across 20 topics teaching small language models (SLMs) to use Web Search and Calculator tools for grounded answers."
intro: "**GroundInstruct** (`TinyNX/GroundInstruct`) is a newly released Hugging Face dataset (December 20, 2026, CC-BY-SA-4.0) containing **17,451 training examples** across 20 topics.\n\nIt trains small language models (SLMs) to invoke **Web Search** and **Calculator** tools—individually or together—before producing a complete, grounded response."
explain: "## What Problem It Solves\n\nSmall language models have limited parametric memory and struggle with factual recency and arithmetic accuracy. GroundInstruct gives SLMs clean supervision on when and how to ground answers with search and calculation.\n\n## Key Highlights\n\n- **17,451 Examples Across 20 Topics**: Each trajectory pairs a user question with search, calculation, or both, followed by a grounded answer.\n- **SLM-Focused Tool Use**: Targets the two highest-leverage grounding primitives.\n- **Ready-to-Load Formats**: Compatible with Hugging Face `datasets`, pandas, Polars, and Croissant."
usage: "## Who It's For\n\nSLM fine-tuning engineers, edge-AI developers, and researchers working on grounded tool use.\n\n## Getting Started\n\n1. Inspect the dataset at [huggingface.co/datasets/TinyNX/GroundInstruct](https://huggingface.co/datasets/TinyNX/GroundInstruct) and load via `load_dataset(\"TinyNX/GroundInstruct\")`."
---
