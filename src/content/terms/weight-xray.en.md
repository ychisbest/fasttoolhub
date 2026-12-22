---
slug: "weight-xray"
term: "weight-xray"
date: "2026-12-23T00:32+08:00"
source: "gh"
score: 0.88
url: "https://github.com/aktor-lab/weight-xray"
locale: "en"
excerpt: "Surging day-1 GitHub repo weight-xray (aktor-lab/weight-xray, 33 stars on 2026-12-22, MIT): a deterministic 7-scan forensic health suite, dead-neuron scanner, and lossless pruner for open-weight LLMs without downloading full shards."
intro: "**weight-xray** (`aktor-lab/weight-xray`, MIT license) is a **deterministic 7-scan forensic health suite, dead-weight scanner, and lossless pruner for open-weight LLMs**, released by **Aktor Lab** on December 22, 2026 (33 stars on day 1).\n\nIt inspects and safely prunes dead neurons from public open-weight models **without downloading full shards**, requiring no GPU, no PyTorch, and no Hugging Face login—just Python 3.10+ and `numpy`."
explain: "## Key Capabilities\n\n- **7-Scan Forensic Health Suite**: Deterministic weight diagnostics where every reported metric is reproducible.\n- **Dead-Neuron Detection & Lossless Pruning**: Finds and safely removes dead neurons in open-weight LLMs.\n- **Zero Heavy Dependencies**: Runs on CPU across macOS, Linux, and Windows with only `numpy` and Python 3.10+—no `torch`, no GPU, no massive shard downloads."
usage: "## Who It's For\n\nLLM researchers, model-merging practitioners, and inference engineers auditing open-weight checkpoints.\n\n## Quick Start\n\n1. Repository: [github.com/aktor-lab/weight-xray](https://github.com/aktor-lab/weight-xray)\n2. Run directly with `uvx` (zero install):\n```bash\nuvx --with pillow --from git+https://github.com/aktor-lab/weight-xray weight-xray --help\n```"
---
