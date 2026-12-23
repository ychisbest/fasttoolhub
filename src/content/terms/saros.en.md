---
slug: "saros"
term: "Saros"
date: "2026-12-23T20:32+08:00"
source: "gh"
score: 0.8
url: "https://github.com/Cirquar-Tech/Rehearsal"
locale: "en"
excerpt: "Saros is the unified action-conditioned world model in the Rehearsal paper, trained on 5,000 hours of heterogeneous robot experience."
intro: "**Saros** is the unified action-conditioned world model introduced with Rehearsal. The abstract says Saros is trained on 5,000 hours of heterogeneous robot experience, and the Rehearsal repository includes a Saros inference backend.\n\nOther GitHub projects named Saros are unrelated. This entry is the world model in Cirquar-Tech's Rehearsal work and arXiv 2612.34257."
explain: "## Role\n\nInside Rehearsal, Saros supplies an action-conditioned world model so a policy can rehearse the consequences of actions.\n\n## Relation to RIMPO\n\nThe paper says RIMPO explores alternative actions in Saros through short rollouts branched from critical decision points, and uses task-specific rubrics to assess progress and execution quality."
usage: "## Who it is for\n\nTeams that want a world model for embodied policy evaluation or offline improvement.\n\n## Getting started\n\n1. Inspect the Saros backend in [Cirquar-Tech/Rehearsal](https://github.com/Cirquar-Tech/Rehearsal).\n2. Read [arXiv 2612.34257](https://arxiv.org/abs/2612.34257).\n3. Branch short rollouts from recorded trajectories and compare alternative actions."
---
