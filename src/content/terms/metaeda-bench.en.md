---
slug: "metaeda-bench"
term: "MetaEDA-Bench"
date: "2026-12-28T12:32+08:00"
source: "huggingface"
score: 0.7
url: "https://huggingface.co/papers/2612.35130"
locale: "en"
excerpt: "MetaEDA-Bench: Can AI Agents Build the Tools That Design Chips?"
intro: "**MetaEDA-Bench** is a benchmark of whether AI agents can build electronic design automation (EDA) tools for a given circuit. The paper is titled \"MetaEDA-Bench: Can AI Agents Build the Tools That Design Chips?\" and appeared on Hugging Face daily papers ([huggingface.co/papers/2612.35130](https://huggingface.co/papers/2612.35130)), which shows it published on December 22 and submitted on December 25, 2026.\n\nThe abstract says: \"Designers use existing electronic design automation (EDA) tools to turn specifications into layouts. Can an AI agent build such tools for a given circuit? We call this task MetaEDA.\""
explain: "## Task setup\n\nThe abstract says: \"We introduce MetaEDA-Bench, which evaluates agents on the same 15 open-source circuits in 90 standalone tasks and 15 end-to-end tasks.\" The standalone tasks cover register-transfer level (RTL) design, gate-level netlist construction, placement, clock tree synthesis, detailed routing and repair of design-rule violations. End-to-end tasks span specification to layout. The MetaEDA Score measures delivery and resource use against fixed references.\n\n## Results\n\nThe abstract says tools written by GPT-6.3 Astra and DeepSeek-V4.1-Flash-1214 delivered accepted layouts for 15 and seven circuits, respectively. GPT and DeepSeek both delivered RV32IM layouts despite failing to route a fixed implementation of the same specification. Neither used its exported RTL to select gates. On all five circuits with paired commercial results for both agents, commercial tools used less cell area when they started from GPT's gate-level netlist than when they synthesized its RTL.\n\nThe abstract says these results show that AI agents can develop circuit-specific EDA tools and jointly optimize circuits and their implementation tools to explore design alternatives beyond conventional design flows. Detailed benchmark results and design files are available from the link given with the paper."
usage: "## Who it is for\n\nResearchers studying AI agents and chip-design automation, and engineers interested in generated EDA tools.\n\n## How to learn more\n\n1. Read the [Hugging Face paper page](https://huggingface.co/papers/2612.35130).\n2. Separate the 90 standalone tasks from the 15 end-to-end tasks.\n3. Look at the detailed results and design files linked from the paper."
---
