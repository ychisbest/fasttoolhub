---
slug: "jdix"
term: "jdix"
date: "2026-12-22T12:33+08:00"
source: "gh"
score: 0.91
url: "https://github.com/jdx/jdix"
locale: "en"
excerpt: "Trending GitHub repo jdix (121 stars, by jdx): a ground-up, clean-room MIT reimplementation of Nix in Rust — evaluator, store, and builder with no daemon, no /nix, and no Nix required."
intro: "**jdix** (`jdx/jdix`) is a ground-up, **clean-room MIT-licensed reimplementation of Nix in Rust**, encompassing the **evaluator, store, and builder**.\n\nUnlike traditional Nix installations, jdix requires **no daemon, no `/nix` directory, and no pre-installed Nix**."
explain: "## What Problem It Solves\n\nNix offers strong reproducibility, but its root-level `/nix` store, background daemon, and C++ stack create friction in restricted enterprise machines, containers, and macOS setups. jdix rethinks the stack in Rust with zero system-level daemon or `/nix` requirements.\n\n## Key Highlights\n\n- **Clean-room MIT Rust implementation**: Easy to audit, embed, and distribute.\n- **No daemon, no `/nix`**: Works without invasive root filesystem setup.\n- **End-to-end core**: Implements evaluator, store, and builder from scratch."
usage: "## Who It's For\n\nDevelopers, DevOps engineers, and build-system enthusiasts who want Nix-style evaluation and reproducible builds without traditional Nix setup overhead.\n\n## How to Get Started\n\n1. Explore the repo: [github.com/jdx/jdix](https://github.com/jdx/jdix).\n2. Follow the README to build with Cargo and test evaluating or building Nix expressions."
---
