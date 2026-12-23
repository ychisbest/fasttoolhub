---
slug: "ethbench"
term: "EthBench"
date: "2026-12-24T00:32+08:00"
source: "x+web"
score: 0.8
url: "https://blog.ethereum.org/2026/12/23/ethbench"
locale: "en"
excerpt: "EthBench is a research benchmark released by the Ethereum Foundation on 23 December 2026 that measures how well AI systems understand Ethereum, starting with coding agents implementing new protocol specifications."
intro: "**EthBench** is a benchmark released by the Ethereum Foundation. The foundation blog post of 23 December 2026, “EthBench: how well does AI understand Ethereum?”, says: “Today, we are sharing the first release of EthBench, a research benchmark designed to measure how well AI systems understand Ethereum. The initial suite measures how well coding agents implement new Ethereum protocol specifications in clients.”\n\nA Chinese news post on X also says that on 23 December the Ethereum Foundation launched EthBench and had 17 widely used models write new protocol changes for core clients such as Geth, Reth and Prysm."
explain: "## What it measures\n\nThe first release tested 17 widely used models across 5 major execution and consensus clients: Geth, Reth, Nethermind, Prysm and Lighthouse. There are 195 custom protocol specifications covering execution, consensus and cross-layer changes, in three difficulty tiers: 75 Small, 75 Medium and 45 Large tasks.\n\n## Why custom specs and private tests\n\nHistorical EIPs and client PRs are already in model training data, so testing on past forks mostly measures recall. Each task instead specifies a custom BenchFork upgrade activating after the current baseline forks. Task statements and client scaffolds are public, while verification fixtures stay private to prevent contamination: 51,612 hidden checks spanning state transitions, Hive vectors, Engine API pairing, RPC, differential fuzzing, performance, and adversarial and multi-node tests.\n\n## Scoring\n\nA task is solved only when the build, the client's own tests, and every hidden test across every component pass."
usage: "## Who it is for\n\nResearchers evaluating coding agents and models, and Ethereum client developers.\n\n## How to look into it\n\n1. Read the Ethereum Foundation post [EthBench: how well does AI understand Ethereum?](https://blog.ethereum.org/2026/12/23/ethbench).\n2. Check the difficulty tiers and scoring rules, including why passing requires every hidden test.\n3. When comparing models, note that tasks use custom specifications and are not directly comparable with tests based on historical EIPs."
---
