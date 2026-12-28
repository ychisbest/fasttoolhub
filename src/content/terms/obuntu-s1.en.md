---
slug: "obuntu-s1"
term: "Obuntu S1"
date: "2026-12-28T12:32+08:00"
source: "huggingface"
score: 0.6
url: "https://huggingface.co/obuntu-os/obuntu-s1-v4"
locale: "en"
excerpt: "Reads every typed or spoken request first and returns route (act / type / answer / describe / ground / pilot / escalate / stop)"
intro: "**Obuntu S1** is an intent-routing model in the Obuntu system. It reads a typed or spoken request first and then decides the route. The model page is [huggingface.co/obuntu-os/obuntu-s1-v4](https://huggingface.co/obuntu-os/obuntu-s1-v4). The radar record shows the model was created on December 25, 2026 (Beijing time).\n\nThe model card is titled \"Model card: Obuntu S1 v4 (System-1 router + voice intent)\" and says it is in use by Obuntu Voice, Pilot and the AI router. Weights are not in git; they are installed with `obuntu-model-fetch s1`. The page says: \"Reads every typed or spoken request first and returns route (act / type / answer / describe / ground / pilot / escalate / stop)\"."
explain: "## Outputs\n\nBesides the route, it returns perception (none / atspi / vision) and job. For act, it chooses one of 761 Obuntu actions. Slots are filled deterministically. It acts only when confident (p >= 0.5), the action is safe, and every detail was understood.\n\n## Base model\n\nThe base is `sentence-transformers/all-MiniLM-L6-v2`, under Apache-2.0, with 22 million parameters. The structure is mean pooling plus 4 linear heads.\n\n## Changes in v4\n\nThe page says that compared with v3.1, v4 adds strictly decontaminated intent-kind training rows, plus synthetic colloquial paraphrases, disjoint lexical traps, in-app contrasts and multi-step chains. It also uses 3-seed teacher ensemble soft-label distillation, and a second-stage exact analytical RLVR that penalizes false acts, wrong acts and unsafe misroutes, with a KL anchor. The fused model remains 23.1 MB."
usage: "## Who it is for\n\nDevelopers studying on-device intent routing, voice assistants, and conditions for safe actions.\n\n## How to start\n\n1. Open the [model card](https://huggingface.co/obuntu-os/obuntu-s1-v4).\n2. Fetch the weights with `obuntu-model-fetch s1` as described.\n3. Review the route, perception and action outputs, and the confidence and safety conditions for acting."
---
