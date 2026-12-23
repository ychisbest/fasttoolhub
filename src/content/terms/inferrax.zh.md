---
slug: "inferrax"
term: "Inferrax"
date: "2026-12-24T04:32+08:00"
source: "x"
score: 0.88
url: "https://x.com/eraznafre/status/2135770562417025069"
locale: "zh"
excerpt: "Inferrax 是 MIT 开源、完全用 Rust 和 Metal 4.1 编写的 Apple Silicon 本地大模型推理引擎，无需 Python，可在约 23 GiB 内存中运行 95B-A7B MoE 模型。"
intro: "**Inferrax** 是一个面向 Apple Silicon 的本地大模型推理引擎。开发者在 X 上宣布开源时写道：它是一个“zero-Python Rust + Metal 4.1 LLM engine for Apple Silicon”，当时位列 Hacker News 第 2 名，并以 MIT 许可证开源。\n\nGitHub 仓库 erfanzar/inferrax 的 README 称，Inferrax 是一个只做推理的 LLM 引擎，并内置 OpenAI/Anthropic 兼容服务器，完全用 Rust 和 Metal 4.1 从零编写。它通过只读 mmap 直接读取 MLX SafeTensors 检查点，不依赖 Python、MLX 运行时或 llama.cpp，并能把 95B-A7B 的 MoE 模型放进约 23 GiB 统一内存。"
explain: "## 核心思路\n\nREADME 指出，常规本地运行时会把整个模型加载或通过 mmap 调入统一内存。一个 95B-A7B MoE 检查点在磁盘上占 46.55 GiB，每层有 512 个路由专家；在 Apple MLX 中完整加载需要 42.6 GiB，超出 32–36 GiB 的 Pro 款 Mac，即使在 64 GiB 的 M5 Max 上也会增加 5.2 GiB 交换空间。但每个 token 只激活 10/512 个专家（1.95%）。\n\nInferrax 据此采用有界的专家驻留策略：\n\n- 专家不做预先加载：SafeTensors 分片以只读方式内存映射，非路由的共享权重在加载时重新量化为 MXFP4 / NVFP4\n- 只按路由预填充，并与 I/O 重叠：路由器选出 top_k 专家，只为缺失的专家发起多线程存储读取\n- 硬性限制大小的 SLRU GPU 专家缓存池：热点专家固定在固定大小的 Metal 块中，README 称所有运行中交换空间为 0 B\n- 融合的 Metal 4.1 NAX 内核，以及经目标模型验证的 DFlash2 或原生 MTP 推测解码\n\n## 公开基准\n\nREADME 给出的数据均在 Apple M5 Max（40 核 GPU、64 GiB、macOS 27.3、Metal 4.1）上测得，贪心解码，生成 128 个 token：\n\n- Qwen4-35B-A3B：普通贪心解码 182.8 tok/s（编码），Apple MLX 为 81.5 tok/s；加上 DFlash2 推测解码为 274.9 tok/s\n- Mistral 5 95B-A7B：19 GiB 专家缓存上限时峰值物理内存 23.19 GiB，91.1 tok/s，交换空间 0\n- 支持的架构：Mistral Large 5、Qwen4 MoE、Qwen3.5 / Qwen3-Next\n\n## 限制\n\n- 仅支持 Apple Silicon 上的 macOS\n- 只做推理，且为纯文本运行时；多模态附件会被转换为确定性占位符"
usage: "## 适合谁\n\n在 Apple Silicon Mac 上本地运行大模型、尤其是较大 MoE 模型的开发者，以及希望把 Claude Code 或 OpenAI SDK 接到本地模型的用户。\n\n## 如何开始\n\n1. 打开仓库 [erfanzar/inferrax](https://github.com/erfanzar/inferrax)。\n2. 在项目中运行 `cargo build --release --locked` 构建。\n3. 用 `./target/release/inferrax serve <模型路径>` 启动服务，README 给出了 95B-A7B 与 Qwen4-35B-A3B 的示例参数，例如 `--quant mxfp4 --expert-cache-mib 19456`。\n4. 服务提供 OpenAI 和 Anthropic 兼容接口，README 示例用 `ANTHROPIC_BASE_URL=http://127.0.0.1:8085 ANTHROPIC_API_KEY=local claude` 把 Claude Code 指向本地服务。\n5. 其他命令包括 `inferrax chat`、`inferrax inspect`、`inferrax generate` 和 `inferrax bench`；基准复现方法见仓库中的 BENCHMARKS.md。"
---
