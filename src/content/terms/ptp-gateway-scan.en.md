---
slug: "ptp-gateway-scan"
term: "ptp-gateway-scan"
date: "2026-12-23T12:32+08:00"
source: "x+gh"
score: 0.85
url: "https://github.com/pwntheprompt/ptp-gateway-scan"
locale: "en"
excerpt: "PwnThePrompt's first open-source security tool: a read-only, zero-dependency scanner that detects unauthenticated self-hosted AI endpoints across authorized estates."
intro: "**ptp-gateway-scan** is **PwnThePrompt**'s first open-source security utility, built to identify **unauthenticated self-hosted AI endpoints and gateways** across authorized infrastructure.\n\nMotivated by CSA findings showing 36,769 exposed self-hosted AI endpoints in September 2026—of which only 2.02% returned an HTTP authentication challenge—ptp-gateway-scan gives defenders fast visibility before exposure turns into abuse."
explain: "## Key Highlights\n\n- **Read-Only Discovery**: Focuses strictly on visibility and authentication checks without intrusive exploitation (\"Reachable ≠ exploitable\").\n- **Zero Dependencies**: Lightweight design that drops cleanly into internal security audits and recurring asset inventories.\n- **Built for AI Infrastructure**: Targets self-hosted model gateways and inference endpoints that traditional web scanners often miss."
usage: "## Who It's For\n\nSecOps engineers, cloud security auditors, and DevOps teams operating self-hosted LLM gateways or inference clusters.\n\n## Getting Started\n\n1. Clone the repository on GitHub: [github.com/pwntheprompt/ptp-gateway-scan](https://github.com/pwntheprompt/ptp-gateway-scan).\n2. Run exclusively against your own authorized targets and lock down any endpoints lacking authentication challenges."
---
