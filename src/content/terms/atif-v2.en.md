---
slug: "atif-v2"
term: "ATIF v2.0"
date: "2026-12-21T16:32+08:00"
source: "x+web"
score: 0.89
url: "https://opensource.googleblog.com/2026/12/one-open-format-for-ai-agent-trajectories-why-were-building-atif-v2-0-with-harbor.html"
locale: "en"
excerpt: "Google and Harbor co-authored and released ATIF v2.0 (Agent Trajectory Interchange Format), an open-source specification unifying how AI agent harnesses log prompts, tool calls, cache tokens, and errors—already live in Agents CLI 2.0, Agent Command Center, Raindrop SDK, and 30+ harnesses."
intro: "**ATIF v2.0** (Agent Trajectory Interchange Format v2.0) is an open-source specification co-authored by **Harbor** and **Google** engineers to standardize how AI agent runs are recorded and shared.\n\nInstead of shipping another proprietary log format, Google joined Harbor to co-develop ATIF v2.0—creating a shared \"black box\" format for agent prompts, tool calls, token accounting, and errors across harnesses."
explain: "## What Problem It Solves\n\nA survey by Google and Harbor across 30 existing agent converters uncovered severe fragmentation—including five different field names for cache-write tokens and six for tool errors. That mismatch makes cross-agent benchmarking, debugging, and trajectory-based training painful.\n\n## Key Features\n\n- **One Canonical Trajectory Schema**: Captures prompts, reasoning steps, tool invocations, outputs, token metrics, and failures in a consistent structure.\n- **Rapid Ecosystem Adoption**: Already live in Google's open-source `Agents CLI 2.0` and `Agent Command Center`, 30+ Harbor harnesses, and observability tools like Raindrop SDK.\n- **Built for Evals & Post-Training**: Standardized traces plug directly into replay viewers, automated graders, and SFT/RL data pipelines without per-harness parsers."
usage: "## Who It's For\n\nTeams building coding agents, evaluation harnesses, agent observability platforms, or trajectory-driven post-training pipelines.\n\n## Getting Started\n\n1. Read the launch post on the [Google Open Source Blog](https://opensource.googleblog.com/2026/12/one-open-format-for-ai-agent-trajectories-why-were-building-atif-v2-0-with-harbor.html) and the spec at [atif.harborframework.com](https://atif.harborframework.com/).\n2. Emit ATIF v2.0 traces from your agent runtime, or test via Agents CLI 2.0 / Raindrop SDK.\n3. Run unified analytics and failure-mode diffs across multiple agent frameworks using one parser."
---
