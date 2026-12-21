---
slug: "delta3r"
term: "Delta3R"
date: "2026-12-22T04:32+08:00"
source: "hf"
score: 0.86
url: "https://huggingface.co/papers/2612.31363"
locale: "en"
excerpt: "Trending Hugging Face Daily Paper Delta3R (arXiv:2612.31363, 81 upvotes): introduces Frame-wise Delta Attention (FDA) to update a fixed-size recurrent memory state for bounded-memory streaming 3D reconstruction."
intro: "**Delta3R** (*Delta3R: Delta Memory for Streaming 3D Reconstruction*, `arXiv:2612.31363`) is a top-upvoted paper (81 upvotes) on Hugging Face Daily Papers.\n\nIt presents an online streaming 3D reconstruction model built around **Frame-wise Delta Attention (FDA)**, recovering camera poses and scene geometry from video streams with bounded memory and per-frame compute."
explain: "## What Problem It Solves\n\nOnline streaming 3D reconstruction must preserve both long-range and short-range geometric evidence without blowing up memory or accumulating drift over long video sequences.\n\n## Core Architecture\n\n- **Frame-wise Delta Attention (FDA)**: Jointly updates a fixed-size recurrent state using all tokens from each incoming frame.\n- **Bounded memory, low drift**: Maintains constant per-frame cost while limiting error accumulation across long sequences."
usage: "## Who It's For\n\nResearchers and engineers working on 3D reconstruction, visual SLAM, spatial AI, and embodied perception.\n\n## How to Explore\n\n1. Read the paper overview and discussion at [huggingface.co/papers/2612.31363](https://huggingface.co/papers/2612.31363).\n2. Check arXiv `2612.31363` for full architecture details and benchmarks."
---
