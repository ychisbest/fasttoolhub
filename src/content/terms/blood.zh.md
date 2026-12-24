---
slug: "blood"
term: "Blood"
date: "2026-12-24T16:32+08:00"
source: "gh"
score: 0.72
url: "https://github.com/anomalyco/blood"
locale: "zh"
excerpt: "Blood 是 Anomaly 开发的系统编程语言，可编译为原生代码和 WebAssembly，具备编译期所有权检查、类型化效果、结构化并发和增量式工具链；目前处于早期 pre-alpha 阶段。"
intro: "**Blood** 是 Anomaly（GitHub 组织 anomalyco）开发的系统编程语言，官方仓库 [anomalyco/blood](https://github.com/anomalyco/blood) 创建于 2026 年 12 月 12 日，简介为 “A stupidly fast language for building anything.”（一门快得离谱、什么都能构建的语言），官网为 [blood-lang.org](https://blood-lang.org)。README 写道：“Blood is a systems programming language. It compiles to native code and WebAssembly.”（Blood 是一门系统编程语言，可编译为原生代码和 WebAssembly。）\n\n12 月 23 日以来，GitHub 上出现了一批用 Blood 编写或移植的项目，例如 Ratatui 的 Blood 移植 batatui、awesome-blood 资源列表、用 Blood 写的 macOS 磁盘分析工具 leech、Blood 版 uv（uv-blood）等，Blood 成为多个新仓库共同出现的名字，因此本轮收录。收录时官方仓库约有 8.2k star。"
explain: "## 主要特性\n\n根据官方 README：\n\n- **增量检查**：`blood check` 会复用之前的结果，`blood test` 会跳过结果不可能变化的测试。README 称在 Blood 自身 360 万行代码中，修改编译器函数的一行后检查约需 0.2 秒。\n- **易于测试**：函数会列出所用的服务（如文件系统或时钟），测试时可以替换；支持基于属性的测试和模型检查（`verify` 库）。\n- **内存安全**：在编译期检查所有权，没有垃圾回收，也不需要生命周期参数。\n- **结构化并发**：任务可以竞速、并行或设置时间限制。\n\n社区维护的 awesome-blood 概括为：编译期所有权检查、类型化效果、结构化并发、增量工具，以及官方自带的包生态。\n\n## 成熟度\n\nREADME 明确警告：Blood 处于早期 pre-alpha，变化会很大，1.0 之前不保证向后兼容；所有权检查器存在已知缺口，加密与 TLS 未经审计，不要用于生产环境。"
usage: "## 适合谁\n\n对系统编程语言、内存安全和编译器工具链感兴趣的开发者，以及想尝试把 Rust 项目移植到新语言的人。\n\n## 如何开始\n\n1. 阅读官方仓库 README 的 Get started 部分：[anomalyco/blood](https://github.com/anomalyco/blood)，或访问官网 [blood-lang.org](https://blood-lang.org)。\n2. 查看社区资源列表 [hashgraph-online/awesome-blood](https://github.com/hashgraph-online/awesome-blood)，了解生态中的库和工具。\n3. 参考移植案例，例如 [orhun/batatui](https://github.com/orhun/batatui)（Ratatui 的 Blood 移植）。\n4. 注意它仍是 pre-alpha，语法和工具可能随时变化，不建议用于生产。"
---
