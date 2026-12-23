---
slug: "dreamtamer"
term: "DreamTamer"
date: "2026-12-24T00:32+08:00"
source: "gh"
score: 0.86
url: "https://github.com/robbyant-research/DreamTamer"
locale: "en"
excerpt: "DreamTamer is an RL post-training framework for action-conditioned world models that improves reliability across sampling seeds for the same observations and robot actions."
intro: "**DreamTamer** is a research project published on GitHub by robbyant-research. The repository was created at 21:27 Beijing time on 23 December 2026 and had about 18 stars at scan time. Its subtitle is “From Lucky Samples to Reliable Futures in Action Conditioned World Models.”\n\nThe README says: “DreamTamer is an RL post-training framework for action-conditioned world models (Genie Envisioner, DreamDojo, and Ctrl-World) that improves reliability across sampling seeds for the same observations and robot actions.”"
explain: "## The problem it targets\n\nAn action-conditioned world model predicts future frames from the current observation and robot actions. With the same input, changing the sampling seed can change the result a lot. DreamTamer aims to make outcomes reliable across seeds instead of depending on lucky samples.\n\n## Published details\n\n- Type: reinforcement learning post-training framework\n- Backbones: Genie Envisioner, DreamDojo and Ctrl-World\n- Authors from Shanghai Jiao Tong University, Ant Group, Nanjing University, South China University of Technology, Huazhong University of Science and Technology, and Zhejiang University\n- Project page, Hugging Face checkpoints (Robbyant-Research/DreamTamer), and comparison videos\n- Docs cover training and setup, timestep calibration, paper evaluation, the FDCE reward, and dataset splits\n- The FDCE motion reward uses SAM 3 for foreground segmentation and CoWTracker for point tracking\n- Install with `pip install -r requirements.txt`"
usage: "## Who it is for\n\nPeople researching robot world models, reliability of video prediction, and RL post-training.\n\n## Getting started\n\n1. Open [robbyant-research/DreamTamer](https://github.com/robbyant-research/DreamTamer).\n2. Run `pip install -r requirements.txt` as the README says.\n3. Read the Training & Setup docs and choose Genie Envisioner, DreamDojo or Ctrl-World as the backbone.\n4. Get trained weights from the [Hugging Face checkpoints](https://huggingface.co/Robbyant-Research/DreamTamer) and compare results across seeds in the visualization videos."
---
