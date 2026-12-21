---
slug: "clef-2"
term: "Clef 2"
date: "2026-12-21T12:32+08:00"
source: "x+web"
score: 0.89
url: "https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/"
locale: "en"
excerpt: "Cloudflare released Clef 2 (@cf/cloudflare/clef-2), its second-generation Apache 2.0 open-weight multimodal decision model on Workers AI and Hugging Face. Built on a Qwen4 MoE backbone, it reads text, JSON, and up to 32 images in a single pass at ~100ms typical latency (up to 2.7x faster on long inputs)."
intro: "**Clef 2** (`@cf/cloudflare/clef-2`) is **Cloudflare**'s second-generation **open-weight multimodal decision model**, available on Cloudflare Workers AI and under an **Apache 2.0** license on Hugging Face.\n\nBuilt on a **Qwen4 MoE** backbone, Clef 2 is purpose-built for fast classification, routing, moderation, and structured judgment: it reads text, JSON, and up to **32 images** in a single pass with ~**100ms** typical latency."
explain: "## What problem it solves\n\nProduction pipelines for content moderation, intent routing, verification, and multi-label triage need fast, deterministic decisions without paying frontier chat-model latency and cost. Clef 2 answers multiple structured questions about multimodal inputs in one pass.\n\n## Key capabilities\n\n- **Higher accuracy & lower latency**: Qwen4 MoE backbone improves classification, reasoning, and tool calling over Clef v1, responding in ~100ms and up to 2.7x faster on long inputs.\n- **Multimodal input**: handles text, JSON, and up to 32 images per request.\n- **Hosted or self-hosted**: call `@cf/cloudflare/clef-2` directly on Workers AI or download the Apache 2.0 weights from Hugging Face.\n- **Practical caveat**: community evaluations highlight benchmark variance across task types and hosting cost considerations for self-hosting—benchmark on your own production workload before migrating."
usage: "## Who it is for\n\nBackend and AI platform teams building low-latency moderation, routing, triage, and structured multimodal decision pipelines.\n\n## Getting started\n\n1. Read the [Cloudflare Workers AI Changelog](https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/).\n2. Run a shadow test against `@cf/cloudflare/clef-2` on Workers AI using your real classification or moderation prompts.\n3. Download the Apache 2.0 weights on Hugging Face if you need self-hosted deployment."
---
