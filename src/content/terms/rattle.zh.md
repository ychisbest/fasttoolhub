---
slug: "rattle"
term: "Rattle"
date: "2026-12-21T16:32+08:00"
source: "x+gh"
score: 0.93
url: "https://github.com/anthropics/rattle"
locale: "zh"
excerpt: "Anthropic 在 GitHub 公开研究预览版编程语言 Rattle（github.com/anthropics/rattle）：一种类 Rust、支持依赖类型（dependently-typed）的编程语言，目标是实现从源码到目标处理器可执行字节码的端到端形式化验证，并追求比 Rust 快 10 倍的 Debug 编译速度。"
intro: "**Rattle** 是 **Anthropic** 开源的一款研究预览版系统级编程语言（`github.com/anthropics/rattle`），采用类 Rust 语法与**依赖类型（dependent types）**设计。\n\nRattle 的核心愿景是将形式化验证一路贯通到目标处理器运行的可执行机器字节，在默认保障内存安全的基础上，进一步支持大型系统的功能正确性证明，同时将 Debug 编译速度目标定为 Rust 的 10 倍。"
explain: "## 解决什么问题\n\n在 AI 生成代码与高可靠性系统开发日益普及的背景下，传统静态类型语言虽然能防止部分内存错误，但难以对完整业务逻辑乃至编译产物做端到端正确性保证，而传统形式化验证工具链又往往编译缓慢、工程门槛过高。\n\n## 核心特性\n\n- **端到端正确性验证**：支持对通用程序进行从源码语义到目标 CPU 可执行字节的完整验证，并显式声明对运行环境的假设。\n- **默认内存安全 + 依赖类型**：延续 Rust 的安全理念，并引入依赖类型以表达更精细的不变量与规约。\n- **极速编译目标**：以比 Rust 快 10 倍的 Debug 构建与快速增量迭代为设计目标。\n- **社区迅速跟进**：开源后很快催生出零依赖原生应用（如用 Rattle 编写的轻量级开源 TradingView 替代品 OpenTick），但官方明确标注其仍为未经安全审计的研究预览版。"
usage: "## 适合谁\n\n关注编程语言设计、形式化验证、AI 辅助可验证代码生成以及系统级编译器的研究者与开发者。\n\n## 如何上手\n\n1. 访问官方仓库 [anthropics/rattle](https://github.com/anthropics/rattle) 阅读设计目标、语言特性与构建说明。\n2. 在本地沙箱环境中尝试编写带类型约束的小型验证程序，体验其类型检查与编译速度。\n3. 注意官方安全提示：该项目为研究预览且未经过安全审计，切勿直接用于生产部署或验证不可信/恶意代码。"
---
