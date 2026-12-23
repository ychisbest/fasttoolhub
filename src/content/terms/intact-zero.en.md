---
slug: "intact-zero"
term: "INTACT-Zero"
date: "2026-12-24T04:32+08:00"
source: "gh"
score: 0.84
url: "https://github.com/Roboparty/INTACT-Zero"
locale: "en"
excerpt: "INTACT-Zero is a zero-shot sim-to-real robot manipulation project from RoboParty that trains a roughly 18M-parameter policy purely in simulation on 500 to 1,000 trajectories per task and deploys it directly on physical robots."
intro: "**INTACT-Zero** is a robot manipulation project from RoboParty. The project site is titled “INTACT-zero · Zero-Shot Sim-to-Real Robot Demonstrations” and says: “Zero-shot sim-to-real manipulation with a ~18M policy.”\n\nThe site says the policy uses a compact model of about 18M parameters, trained purely in simulation on 500–1,000 trajectories per task, and deployed zero-shot onto physical robots. The GitHub repository Roboparty/INTACT-Zero mainly serves as the entry point to the project site and is licensed Apache-2.0."
explain: "## Published figures\n\nThe project site lists:\n\n- About 18M model parameters; a compact policy deployed directly on physical robot hardware\n- Zero-shot sim-to-real transfer: trained purely in simulation with zero real-world fine-tuning\n- 500–1,000 pure simulation trajectories per task, with zero real-world data\n- About 5 ms policy inference latency on a consumer RTX 5060 GPU\n\n## Demonstrated tasks\n\nThe site shows real-world demonstrations on contact-rich tasks, all recorded at 1x real-time speed:\n\n- JEPA letter block arrangement: dual-arm Piper\n- Bimanual Rubik's Cube face turn: dual-arm Piper\n- Upright whiteboard marker insertion: dual-arm Piper\n- Fine-grained AirPods case insertion: Luna V3\n\n## Multi-task and correction\n\n- One roughly 18M policy, co-trained, performs the Rubik's Cube face turn, upright marker insertion and JEPA letter arrangement in one continuous take\n- The site also shows autonomous Rubik's Cube re-grasp and retry, JEPA block tracking under human perturbation, and autonomous multi-turn error correction on the Rubik's Cube"
usage: "## Who it is for\n\nResearchers and engineers working on robot manipulation, sim-to-real transfer and small policy models.\n\n## Getting started\n\n1. Open the project site [INTACT-Zero](https://roboparty.github.io/INTACT-Zero/) and watch the real-world demos and uncut recordings.\n2. Check the [GitHub repository](https://github.com/Roboparty/INTACT-Zero) for the published materials and license.\n3. The repository README currently mainly links to the project site, so check the site and later repository updates for training or deployment details."
---
