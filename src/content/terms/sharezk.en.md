---
slug: "sharezk"
term: "ShareZK"
date: "2026-12-23T00:32+08:00"
source: "gh"
score: 0.88
url: "https://github.com/lmakuch/sharezk"
locale: "en"
excerpt: "Surging GitHub repo ShareZK (lmakuch/sharezk, 34 stars within 4 hours on 2026-12-22): an accountless, zero-knowledge encrypted pastebin and file-sharing app built with Next.js 16 and Ant Design 6."
intro: "**ShareZK** (`lmakuch/sharezk`) is an **accountless, zero-knowledge pastebin and file-sharing web app** launched on GitHub on December 22, 2026 (34 stars in under 4 hours).\n\nBuilt with Next.js 16 (App Router) and Ant Design 6, it encrypts text snippets and files directly in the browser before upload so the server never sees plaintext."
explain: "## How It Works\n\n- **Client-Side Zero-Knowledge Encryption**: Payloads are encrypted locally in the browser prior to transmission.\n- **Fragment-Only Decryption Key**: The decryption key stays in the URL fragment (`#…`), which browsers never transmit to the server.\n- **No Account Required**: Share snippets or files via a single link.\n\n## Deployment Options\n\n- Runs out of the box in-memory when `DATABASE_URL` is unset.\n- Ships with a `docker compose up --build` setup backed by `postgres:17-alpine` for self-hosted production."
usage: "## Who It's For\n\nDevelopers, DevOps teams, and privacy-conscious self-hosters who need a clean way to share secrets, configs, or temporary files.\n\n## Quick Start\n\n1. Live demo: [sharezk-demo.makuch.de](https://sharezk-demo.makuch.de)\n2. Source code: [github.com/lmakuch/sharezk](https://github.com/lmakuch/sharezk)\n3. Run locally with `npm install && npm run dev`, or deploy with PostgreSQL via `docker compose up --build`."
---
