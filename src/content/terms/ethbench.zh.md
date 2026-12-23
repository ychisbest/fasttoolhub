---
slug: "ethbench"
term: "EthBench"
date: "2026-12-24T00:32+08:00"
source: "x+web"
score: 0.8
url: "https://blog.ethereum.org/2026/12/23/ethbench"
locale: "zh"
excerpt: "EthBench 是以太坊基金会在 2026 年 12 月 23 日发布的研究基准，衡量 AI 系统对以太坊的理解，首个版本测试编程智能体为以太坊客户端实现新协议规范的能力。"
intro: "**EthBench** 是以太坊基金会发布的基准测试。基金会博客在 2026 年 12 月 23 日发布文章「EthBench: how well does AI understand Ethereum?」，写道：「Today, we are sharing the first release of EthBench, a research benchmark designed to measure how well AI systems understand Ethereum. The initial suite measures how well coding agents implement new Ethereum protocol specifications in clients.」\n\nX 上的中文快讯也提到，12 月 23 日以太坊基金会推出 EthBench，用 17 个主流大模型为 Geth、Reth、Prysm 等核心客户端编写新协议。"
explain: "## 测什么\n\n首个版本测试 17 个常用模型，覆盖 5 个主要执行层和共识层客户端：Geth、Reth、Nethermind、Prysm 和 Lighthouse。任务是 195 个自定义协议规范，涵盖执行层、共识层和跨层改动，分三个难度：75 个 Small、75 个 Medium、45 个 Large。\n\n## 为什么用自定义规范和私有测试\n\n历史 EIP 和客户端 PR 已经在模型训练数据中，用过去的分叉测试更多是在测记忆。因此每个任务都定义一个在当前基线分叉之后激活的自定义 BenchFork 升级。任务说明和客户端脚手架公开，验证用例保持私有以防污染，共 51,612 个隐藏检查，包括状态转换、Hive 向量、Engine API、RPC、差分模糊测试、性能以及对抗和多节点测试。\n\n## 如何评分\n\n只有当构建、客户端自身测试以及所有组件上的全部隐藏测试都通过时，任务才算解决。"
usage: "## 适合谁\n\n评估编程智能体和模型能力的研究者，以及以太坊客户端开发者。\n\n## 如何了解\n\n1. 阅读以太坊基金会博客 [EthBench: how well does AI understand Ethereum?](https://blog.ethereum.org/2026/12/23/ethbench)。\n2. 查看任务难度划分和评分规则，理解为什么通过标准要求所有隐藏测试都通过。\n3. 比较不同模型时，注意任务是自定义规范，不能直接和基于历史 EIP 的测试结果对比。"
---
