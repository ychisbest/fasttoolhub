---
slug: "3dgameagentbench"
term: "3DGameAgentBench"
date: "2026-12-28T12:32+08:00"
source: "huggingface"
score: 0.84
url: "https://huggingface.co/papers/2612.41291"
locale: "en"
excerpt: "3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements."
intro: "**3DGameAgentBench** is a benchmark for evaluating coding agents when game requirements keep changing. The paper page is [Hugging Face Papers 2612.41291](https://huggingface.co/papers/2612.41291), published on December 24, 2026; it was the #1 paper of the day on Hugging Face with 234 upvotes.\n\nThe abstract says: \"Coding agents can now turn natural language descriptions into playable 3D games.\" Over many turns of dialogue, however, users add new requirements and revise or withdraw earlier ones. Testing only the latest request can miss a broken feature, while reusing every earlier test can penalize a change the user requested."
explain: "## Benchmark design\n\nThe abstract says 3DGameAgentBench follows 65 browser-based 3D games through 529 user requests. For each saved build, the request history determines which behaviors to test and what each test should expect. Agents are ranked on the delivered games, and selected tests are replayed across builds to determine when failures first appear and whether requested changes persist.\n\n## Main findings\n\n- Among 25 agent configurations, the top two switched places when tests for earlier requirements still in force were added.\n- The authors evaluated 1,525 builds with both earlier and final-turn tests. Of the 53 that passed every final-turn test, 25 failed at least one earlier test.\n- In a separate study of 19 rule changes, 72 of 76 runs met the new rule when it took effect, and all 72 met it at every subsequent check through delivery.\n\nThese results suggest that looking only at final-turn tests can overstate the quality of the games an agent delivers."
usage: "## Who it is for\n\nResearchers and engineers who study or build coding agents and care about multi-turn requirement changes and regressions.\n\n## How to explore it\n\n1. Open the [paper page](https://huggingface.co/papers/2612.41291) to read the abstract and reach the paper.\n2. See how the benchmark uses request history to decide what to test.\n3. If you evaluate your own agents, consider its approach: check earlier requirements that are still in force, not only the final request."
---
