---
slug: "asyncrua"
term: "AsyncRUA"
date: "2026-12-23T00:32+08:00"
source: "hf+gh"
score: 0.9
url: "https://huggingface.co/papers/2612.35234"
locale: "en"
excerpt: "Trending Hugging Face Daily Paper AsyncRUA ('Keep Moving, Robot', 36 upvotes, GitHub SuhZhang/AsyncRUA): an asynchronous execution framework for native VLM robot-use agents using Speculative Forecasting, Command Correction, and Motion Blending."
intro: "**AsyncRUA** is an **asynchronous execution framework for native VLM robot-use agents (RUAs)** introduced in the paper *Keep Moving, Robot* (arXiv `2612.35234`, trending on Hugging Face Daily Papers on December 22, 2026 with 36 upvotes, code at `SuhZhang/AsyncRUA`).\n\nIt turns the stop-and-wait synchronous inference loop of VLM-controlled robots into a continuous, smooth asynchronous loop."
explain: "## Problem It Solves\n\nIn standard synchronous RUA loops, a robot executes one end-effector (EEF) command, pauses to observe the outcome, and waits for the VLM to decode the next action—hurting both speed and motion smoothness.\n\n## Three Core Components\n\n1. **Speculative Forecasting**: The VLM drafts the next command while the robot is still executing the current one, minimizing or eliminating idle waits.\n2. **Command Correction**: Uses new observations to revise misaligned forecasts, reusing the forecast as a draft for speculative decoding to speed up correction.\n3. **Motion Blending**: Uses the forecast to switch targets early for smooth transitions between nearly aligned motions.\n\nEvaluations on LIBERO, LIBERO-Plus, and LIBERO-PRO show faster and smoother robot execution with comparable task success rates."
usage: "## Who It's For\n\nEmbodied AI researchers, robotics engineers building VLM/VLA policies, and teams optimizing real-time robot control latency.\n\n## Links\n\n- Hugging Face Paper: [huggingface.co/papers/2612.35234](https://huggingface.co/papers/2612.35234)\n- Project Page: [suhzhang.github.io/AsyncRUA](https://suhzhang.github.io/AsyncRUA/)\n- GitHub Repo: [github.com/SuhZhang/AsyncRUA](https://github.com/SuhZhang/AsyncRUA)"
---
