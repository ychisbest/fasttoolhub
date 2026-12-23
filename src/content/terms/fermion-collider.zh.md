---
slug: "fermion-collider"
term: "Fermion Collider"
date: "2026-12-24T04:32+08:00"
source: "x"
score: 0.7
url: "https://x.com/yoitsmanan/status/2135778845945192712"
locale: "zh"
excerpt: "Fermion Collider 是 Fermion Research 随 Neutrino-2 一起开源的本地智能体命令行工具，采用 Apache-2.0 许可证、无依赖，支持自定义 Python 工具和 MCP 服务器。"
intro: "**Fermion Collider**（命令名为 `collider`）是 Fermion Research 发布的本地智能体工具。发布帖写道：“We are also open-sourcing Fermion Collider, a lightweight local agent harness for Neutrino-2 to get started in one command, with pluggable tools.”并称 Fermion-KV 已在 Collider 中上线。\n\nNeutrino-2 的研究页面称，Fermion Collider 是面向 Neutrino-2 的开源（Apache-2.0）智能体接口，没有依赖。GitHub 仓库 fermionresearch/collider 的 README 补充说，它也可以配合任何兼容 OpenAI 的本地服务器（`http://127.0.0.1:8000/v1`）使用。"
explain: "## 特点\n\n- 研究页面称 Collider 完全在本机运行，不需要 API key，没有遥测，也没有订阅\n- 研究页面称 `pip install -U fermion-research` 会在 Apple silicon Mac 和 Linux NVIDIA GPU 上同时安装 collider 和 Neutrino-2 运行时\n- 默认设置为中等推理强度、最多 16,384 个输出 token，并带有自动结束思考和内置的思考循环熔断\n- 可以通过 `--tool-module` 接入自定义 Python 工具，或通过 `--mcp-config` 接入 stdio MCP 服务器\n- README 说明 Collider 基于 Nous Research 的 Hermes Agent（MIT 许可证）构建\n\n## KV 缓存模式\n\nREADME 说明 `--kv` 选项适用于 Apple silicon，NVIDIA 引擎始终使用 BF16 缓存：\n\n- `--kv auto`（默认）：根据上下文自动选择，32K/65K 使用 Balanced，131K 时自动切换到 Compact\n- `--kv compact`：在任意上下文长度下占用最少内存\n- `--kv fp16`：未压缩的 FP16 KV 缓存"
usage: "## 适合谁\n\n希望在本机运行 Neutrino-2 或其他兼容 OpenAI 接口的本地模型，并让它调用工具的开发者。\n\n## 如何开始\n\n1. 运行 `pip install -U fermion-research` 安装运行时和 collider。\n2. 运行 `collider` 进入交互式智能体会话；如果没有服务器在运行，它会自动启动 `fermion serve neutrino-2`。\n3. 用 `collider \"任务描述\"` 执行一次性任务，用 `collider doctor` 检查安装。\n4. 在 Python 文件中定义 `register_tools(registry)`，再用 `--tool-module` 加载；或准备 `mcpServers` JSON 文件，用 `--mcp-config` 接入 MCP 服务器。\n5. 源码和说明见 [fermionresearch/collider](https://github.com/fermionresearch/collider)。"
---
