---
slug: "microsoft-freehand"
term: "Microsoft FreeHand"
date: "2026-12-22T16:32+08:00"
source: "x+gh"
score: 0.95
url: "https://github.com/microsoft/FreeHand"
locale: "en"
excerpt: "Microsoft open-sourced FreeHand, a minimalist Bash-only agent harness applying 'The Bitter Lesson': just one bash tool, a ~200-word prompt, self-managed context, and a context/cost/time meter."
intro: "**Microsoft FreeHand** (`microsoft/FreeHand`) is an open-source, minimalist **AI agent harness** that applies Rich Sutton's *Bitter Lesson* to agent engineering.\n\nArguing that rigid preset workflows help weaker models but hold frontier models back, FreeHand strips the harness down to **one bash tool, a ~200-word prompt, model-managed context, and a meter for context, cost, and time**."
explain: "## What Problem It Solves\n\nMainstream agent harnesses have grown heavy with dozens of custom tools, brittle state machines, and sprawling system prompts. FreeHand tests the thesis that frontier models perform better when given a minimal, general-purpose Unix surface.\n\n## Key Highlights\n\n- **Single Bash tool**: Lets the model compose standard CLI utilities and scripts freely.\n- **~200-word prompt**: Minimizes prescriptive scaffolding that can interfere with model reasoning.\n- **Self-managed context & telemetry**: Gives the model visibility into context usage, cost, and elapsed time so it can pace itself."
usage: "## Who It's For\n\nAI engineers and researchers building coding agents, autonomous benchmarks, or evaluating minimal vs. heavyweight agent architectures.\n\n## How to Get Started\n\n1. Explore the repo at [github.com/microsoft/FreeHand](https://github.com/microsoft/FreeHand) and project site [microsoft.github.io/FreeHand](https://microsoft.github.io/FreeHand/).\n2. Run it inside an isolated sandbox with your preferred frontier model API."
---
