---
slug: "spannercg"
term: "SpannerCG"
date: "2026-12-21T12:32+08:00"
source: "x+web"
score: 0.88
url: "https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner"
locale: "en"
excerpt: "Google Cloud open-sourced Spanner code graph (SpannerCG) on December 18, 2026: a code-graph indexer and MCP tool backed by Cloud Spanner that maps symbols, calls, and dependencies, cutting AI coding agent token usage by up to 50% and tool calls by up to 65% in benchmarks."
intro: "**SpannerCG** (Spanner code graph) is an open-source **code-graph indexer and MCP tool** introduced by **Google Cloud** on **December 18, 2026**.\n\nIt builds a shared graph of repository symbols, calls, and dependencies inside **Cloud Spanner Graph** and exposes deterministic graph queries natively via **Model Context Protocol (MCP)** so AI coding agents stop wasting tokens on multi-turn file scanning."
explain: "## What problem it solves\n\nAt enterprise repository scale, AI coding agents spend a large share of their token budget greedily grepping and reading files just to locate callers and dependencies. SpannerCG replaces exploratory scanning with deterministic graph traversals.\n\n## Key capabilities\n\n- **Major cost & turn reductions**: Google Cloud benchmarks on large multi-file repos show up to **50% fewer tokens** and up to **65% fewer tool calls**.\n- **Precise navigation & impact analysis**: queries symbol definitions, call graphs, and cross-file dependencies directly in Spanner Graph.\n- **Native MCP integration**: plugs into MCP-compatible coding agents and IDEs.\n- **Shared enterprise graph**: index once and serve precise code context across engineering teams."
usage: "## Who it is for\n\nEngineering organizations scaling AI coding agents across large monorepos or multi-file codebases who want to cut token spend and improve code navigation accuracy.\n\n## Getting started\n\n1. Read the official Google Cloud announcement: [Cut AI coding agent token costs with code graphs on Spanner](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner).\n2. Index your repositories into a Cloud Spanner Graph instance using SpannerCG.\n3. Register the SpannerCG MCP server in your coding agent and measure token and tool-call savings."
---
