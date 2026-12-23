---
slug: "rimpo"
term: "RIMPO"
date: "2026-12-23T20:32+08:00"
source: "gh"
score: 0.85
url: "https://github.com/Cirquar-Tech/Rehearsal"
locale: "en"
excerpt: "RIMPO is Rehearsal's rubric-guided policy optimization algorithm, branching short rollouts in the Saros world model."
intro: "**RIMPO** is the rubric-guided policy optimization algorithm introduced by the Rehearsal paper. It appears with the Saros world model in arXiv 2612.34257 and in Cirquar-Tech's Rehearsal repository.\n\nThe name is an acronym-like proper name rather than a generic word, so it scores well as a specific name."
explain: "## What the algorithm does\n\nThe abstract says RIMPO explores alternative actions in Saros through short rollouts branched from critical decision points, and uses task-specific rubrics to assess task progress and execution quality.\n\nOffline improvement can therefore compare alternative choices inside the world model instead of relying only on the originally demonstrated action."
usage: "## Who it is for\n\nResearchers working on offline reinforcement learning and embodied policy optimization.\n\n## Getting started\n\n1. Read the RIMPO description in [arXiv 2612.34257](https://arxiv.org/abs/2612.34257).\n2. Check the implementation in the [Rehearsal repository](https://github.com/Cirquar-Tech/Rehearsal).\n3. Define task rubrics and compare short branched rollouts at critical decision points."
---
