---
slug: "rattle"
term: "Rattle"
date: "2026-12-21T16:32+08:00"
source: "x+gh"
score: 0.93
url: "https://github.com/anthropics/rattle"
locale: "en"
excerpt: "Anthropic released Rattle (github.com/anthropics/rattle) as an open-source research preview: a Rust-like, dependently-typed programming language aiming for end-to-end verification down to target executable bytes alongside 10x faster debug builds than Rust."
intro: "**Rattle** is an open-source research-preview programming language released by **Anthropic** (`github.com/anthropics/rattle`). It combines Rust-like ergonomics with **dependent types**.\n\nRattle aims to enable end-to-end verification of general-purpose programs all the way down to the executable bytes running on target hardware, providing memory safety by default while targeting 10x faster debug builds than Rust."
explain: "## What Problem It Solves\n\nAs AI-assisted code generation scales to critical systems, conventional type systems catch memory bugs but rarely prove end-to-end functional correctness, whereas traditional formal verification suites suffer from steep ergonomics and slow compile times.\n\n## Key Features\n\n- **End-to-End Verification**: Scales from default memory safety to functional correctness proofs down to emitted machine bytes, explicitly stating environmental assumptions.\n- **Rust-Like Dependently-Typed Design**: Bridges systems-programming familiarity with expressive type-level invariants.\n- **10x Faster Debug Builds**: Designed from the ground up for rapid compile-check-iterate loops compared to Rust.\n- **Immediate Ecosystem Curiosity**: Already used by early adopters to build zero-dependency native binaries like OpenTick, though Anthropic explicitly notes it is an unmaintained, unaudited research preview."
usage: "## Who It's For\n\nProgramming language researchers, formal-methods engineers, and developers exploring verifiable systems programming and AI-generated proofs.\n\n## Getting Started\n\n1. Explore the repository and design notes at [anthropics/rattle](https://github.com/anthropics/rattle).\n2. Build the toolchain locally in an isolated sandbox and experiment with dependently-typed modules.\n3. Heed the official warning: Rattle is a research preview without a security audit—do not use it for production workloads or untrusted code."
---
