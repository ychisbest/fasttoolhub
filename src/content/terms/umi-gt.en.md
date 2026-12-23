---
slug: "umi-gt"
term: "UMI-GT"
date: "2026-12-23T20:32+08:00"
source: "gh"
score: 0.93
url: "https://github.com/Xin200203/UMI-GT"
locale: "en"
excerpt: "UMI-GT turns wrist video and inertial measurements into metric end-effector trajectory labels for robot learning."
intro: "**UMI-GT** is an open-source project created on 23 December 2026 that quickly gained stars. Its title is *UMI-GT: Inertially Grounded Visual Geometry for Metric End-Effector Trajectories from Handheld Demonstrations*. It converts wrist-camera video plus inertial measurements into metric motion labels for robot learning.\n\nThe repository was created around 15:46 Beijing time on 23 December and passed well over 100 stars within about 45 minutes."
explain: "## Problem\n\nHandheld demonstrations are easy to collect, but visual geometry often lacks a reliable metric scale, so end-effector paths are hard to use directly as training labels.\n\n## Approach\n\nProject notes describe recovering end-effector trajectories with:\n\n- a learned scale prior\n- gyroscope integration\n- a shared scale solver\n\nThe result is metric motion labels rather than scale-ambiguous visual tracks."
usage: "## Who it is for\n\nResearchers working on robot manipulation, imitation learning, and handheld demonstration capture.\n\n## Getting started\n\n1. Read the repository [Xin200203/UMI-GT](https://github.com/Xin200203/UMI-GT).\n2. Prepare wrist video and synchronized inertial measurements.\n3. Follow the project flow to produce metric end-effector labels for downstream policy training."
---
