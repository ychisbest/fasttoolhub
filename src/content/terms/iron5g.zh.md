---
slug: "iron5g"
term: "Iron5G"
date: "2026-12-22T08:32+08:00"
source: "gh"
score: 0.88
url: "https://github.com/miolini/iron5g"
locale: "zh"
excerpt: "GitHub 热门仓库 miolini/iron5g（152 stars）：基于 Rust 的 5G NR UE、gNodeB 与核心网仿真框架，原生支持 no_std + alloc 嵌入式环境。"
intro: "**Iron5G**（`miolini/iron5g`）是一个用 **Rust** 编写的开源 **5G NR（New Radio）端到端仿真框架**（上线两天即收获 152 stars）。\n\n它完整覆盖用户终端（UE）、基站（gNodeB）与 5G 核心网（Core）仿真，并原生支持 `no_std + alloc`，兼顾内存安全与嵌入式/裸机场景的可移植性。"
explain: "## 解决什么问题\n\n传统 5G 协议栈与仿真器（如 srsRAN、OpenAirInterface）主要用 C/C++ 编写，构建复杂且容易出现内存安全漏洞，也较难裁剪到无标准库的嵌入式或 WASM 环境。\n\n## 核心价值\n\n- **端到端 Rust 实现**：用 Rust 类型系统与内存安全保障复杂通信协议栈的可靠性。\n- **支持 `no_std + alloc`**：便于移植到资源受限设备、内核态或沙箱仿真环境。"
usage: "## 适合谁\n\n无线通信与 5G 协议栈研究者、电信软件工程师，以及从事嵌入式网络仿真的 Rust 开发者。\n\n## 如何使用\n\n1. 访问项目仓库：[github.com/miolini/iron5g](https://github.com/miolini/iron5g)。\n2. 使用 `cargo` 构建并运行内置的 UE / gNodeB / Core 联合仿真测试。"
---
