---
slug: "wedex"
term: "WEDex"
date: "2026-12-28T12:32+08:00"
source: "huggingface"
score: 0.66
url: "https://huggingface.co/papers/2612.40532"
locale: "en"
excerpt: "WEDex: Can Frontier Models Control Two Dexterous Hands in the Real World?"
intro: "**WEDex** is a real-world benchmark of whether frontier models can control a bimanual robot with two five-fingered hands. The paper is titled \"WEDex: Can Frontier Models Control Two Dexterous Hands in the Real World?\" and appeared on Hugging Face daily papers ([huggingface.co/papers/2612.40532](https://huggingface.co/papers/2612.40532)), which shows it published on December 24 and submitted on December 25, 2026, with WorldEngineAI listed.\n\nThe abstract says: \"We present WEDex, a real-world benchmark in which frontier models control a bimanual robot with two five-fingered hands.\""
explain: "## Setup\n\nEvery model uses the same harness: at each decision it sees three camera images and a text state report and answers with tool calls that locate points, move the arms and shape the hands. The authors evaluate seven models, each at its provider's high reasoning setting, on 33 tasks in 4,305 trials, and a human judge scores every trial against a rubric of steps.\n\n## Results\n\nWith the full harness, the best model, GPT-6.3 Astra, succeeds in 45.2% of its trials and the weakest in 4.8%. Success does not hold up across repeated trials: the best model solves 22 tasks at least once but only 5 in all ten. Over 40% of full-harness trials complete no rubric step, and those that get further most often stall where a held object has to act on another, such as a key entering a lock. When models declare a task done, Claude Opus 5.5 is wrong in 14 of 33 cases, Gemini 4 Neon and GPT-6.3 Astra in only 3% and 5%.\n\nOn 19 core tasks, removing depth perception does not lower success; removing calibration as well lowers it by 10.8 percentage points, and removing the library of hand postures lowers it by 6.8 points on average, though not for the best model."
usage: "## Who it is for\n\nResearchers studying robot manipulation, dexterous hands, and control by multimodal models.\n\n## How to learn more\n\n1. Read the [Hugging Face paper page](https://huggingface.co/papers/2612.40532).\n2. Look at the task cards, trial videos and chart data on the project blog.\n3. Separate success at least once from success across repeated trials."
---
