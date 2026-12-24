---
slug: "sharpest"
term: "Sharpest"
date: "2026-12-24T16:32+08:00"
source: "gh"
score: 0.68
url: "https://github.com/AndrewChien/Sharpest"
locale: "zh"
excerpt: "Sharpest 是一门正在开发中的原生编程语言，尽量沿用 C# 语法，用静态所有权和借用规则管理资源，并通过 LLVM 生成机器码，目标是达到接近 Rust 的运行性能。"
intro: "**Sharpest** 是 GitHub 用户 AndrewChien 开发的编程语言项目，仓库 [AndrewChien/Sharpest](https://github.com/AndrewChien/Sharpest) 创建于 2026 年 12 月 24 日 04:59 UTC（北京时间 12:59），描述为：“一门兼容 C# 语法但性能对齐 Rust 的编程语言。目前未完成，正在迭代中。”上一轮扫描时它尚未进入 GitHub 候选池，本轮出现并达到约 17 star。\n\nREADME 写道：“Sharpest 是一门正在实现的原生语言：尽量使用 C# 语法，通过静态所有权和借用规则管理资源，并以 LLVM 生成机器码。目标优先级依次是运行性能、内存占用、C# 迁移成本和构建速度。”"
explain: "## 设计目标\n\n- **语法**：尽量使用 C# 语法，降低 C# 开发者的迁移成本。\n- **资源管理**：通过静态所有权和借用规则管理资源，类似 Rust 的思路，避免垃圾回收带来的停顿。\n- **编译**：以 LLVM 生成机器码，属于原生编译语言。\n- **优先级**：运行性能 > 内存占用 > C# 迁移成本 > 构建速度。README 还说明：“Rust 始终是运行性能、内存占用和代码生成质量的主要参照，.NET JIT/NativeAOT 仅作补充比较。”\n\n## 当前状态\n\n作者明确说明项目“目前未完成，正在迭代中”，完整约束记录在仓库根目录的设计方案文档中。因此它目前更适合关注和实验，而不是生产使用。"
usage: "## 适合谁\n\n编程语言爱好者、C# 开发者，以及关注所有权模型和原生编译性能的工程师。\n\n## 如何了解\n\n1. 阅读仓库 README 和设计方案文档：[AndrewChien/Sharpest](https://github.com/AndrewChien/Sharpest)。\n2. 关注仓库更新，了解编译器实现进度和可用的示例。\n3. 由于项目尚未完成，试用前请确认当前版本支持哪些语法和平台。"
---
