---
slug: "spaghetticodebench"
term: "SpaghettiCodeBench"
date: "2026-12-22T12:33+08:00"
source: "hf"
score: 0.89
url: "https://huggingface.co/papers/2612.25624"
locale: "en"
excerpt: "SpaghettiCodeBench is a two-stage coding-agent benchmark across 30 task families that decouples from-zero repository construction from independent downstream maintenance to measure code maintainability beyond immediate test pass rates."
intro: "**SpaghettiCodeBench** (*Solving Tasks or Building Spaghetti Repositories?*) is a two-stage benchmark across **30 task families** designed to evaluate whether coding agents produce **maintainable repositories** rather than just passing immediate tests."
explain: "## What Problem It Solves\n\nMost coding benchmarks reward immediate test completion, overlooking verbose, duplicated, or tightly coupled spaghetti code that slows down future changes. SpaghettiCodeBench decouples evaluation into two phases:\n\n1. **From-zero construction**: A builder agent creates the repository.\n2. **Independent maintenance**: A downstream maintainer must understand and extend that codebase.\n\n## Key Highlights\n\n- **30 task families**: Covers diverse repository-building and maintenance scenarios.\n- **Measures downstream engineering cost**: Exposes hidden technical debt created by coding agents."
usage: "## Who It's For\n\nAI coding-agent developers, model evaluation teams, and engineering leaders comparing agents on long-term code quality.\n\n## How to Learn More\n\n1. Read the paper on Hugging Face: [huggingface.co/papers/2612.25624](https://huggingface.co/papers/2612.25624).\n2. Use its two-stage build-then-maintain lens when evaluating internal coding workflows."
---
