---
slug: "tallymem"
term: "Tallymem"
date: "2026-12-24T20:32+08:00"
source: "hf"
score: 0.7
url: "https://huggingface.co/what-the-sid/tallymem"
locale: "zh"
excerpt: "Tallymem 是一个供应用和 AI 智能体使用的嵌入式记忆库：配合一个 2300 万参数、可在 CPU 上运行的文本嵌入模型，存入简短事实后用自然语言提问，即可取回对应的已存事实或较早的消息，并以 JSON 返回答案。"
intro: "**Tallymem** 是一个面向应用和 AI 智能体的嵌入式记忆库，代码在 GitHub 仓库 [what-the-sid/tallymem](https://github.com/what-the-sid/tallymem)，配套模型在 Hugging Face 的 [what-the-sid/tallymem](https://huggingface.co/what-the-sid/tallymem)。\n\nGitHub README 的介绍是：“A small trained model plus a counting layer that learns from the facts you store. You add short facts, ask in your own words, and get the stored value back as JSON. No GPU, no vector database, no language model writing the answer.”（一个小型训练模型，加上一个从你存储的事实中学习的计数层。你添加简短事实，用自己的话提问，就能以 JSON 取回存储的值。不需要 GPU、向量数据库，也不需要由语言模型来写答案。）\n\n模型卡描述配套模型：“A small text-embedding model trained for one job: finding the stored fact or the earlier message that answers a plain-language question.”（一个只为一件事训练的小型文本嵌入模型：找出能回答自然语言问题的已存事实或较早的消息。）"
explain: "## 模型\n\n- 2300 万参数，输出 768 维单位长度向量，最多读取 128 个 token。\n- 用 ONNX Runtime 在 CPU 上运行，不需要 PyTorch 或 GPU。\n- 从 [MongoDB/mdbr-leaf-ir](https://huggingface.co/MongoDB/mdbr-leaf-ir) 微调而来，许可证 Apache 2.0。\n- 默认 `model.onnx` 为 92 MB；8 位版本 `model_int8.onnx` 为 23 MB，每个问题约快一倍。\n\n## 功能\n\nREADME 列出的能力包括：\n\n- `add` 存储事实，`ask` 返回最佳匹配及分数；分数低于 `min_score`（默认 0.6）时返回 `found: false`，用于在没有存储相关主题时拒绝回答。\n- 用 `tags` 和 `scopes` 把事实限定在某个范围（例如某个用户）内。\n- `add_turn` 按原样存储聊天消息，可按时间范围查询，也可附带相邻的上下文消息。\n- `set` 让同一 key 的最新事实生效，并可查看历史版本。\n- 保存为单个文件，或通过 `Memory.open` 使用 Qdrant（本地文件夹或服务器）持久化；另有一个小型 HTTP 服务器。\n\n## 评测\n\n模型卡给出作者在 CPU 上测得的结果：\n\n- **LongMemEval（small）**：Tallymem 配合该模型的证据轮次 top-5 命中率为 92.8%，top-10 为 96.6%。\n- **LoCoMo**：Tallymem 配合该模型时，全部证据进入 top 30 的比例为 76.3%；模型单独使用为 64.5%，低于更大的模型。\n- **简短事实**：在约 600 条事实的库中，正确选出事实的比例为 98.8%，对从未存储的事实有 99.6% 会拒绝回答。\n\n局限：仅支持英语；只在简短事实和聊天消息上训练和测试；结果尚未被他人复现。"
usage: "## 适合谁\n\n想给应用、助手或 AI 智能体加上本地、轻量、可离线记忆检索能力的开发者。\n\n## 如何开始\n\n1. 安装：`pip install git+https://github.com/what-the-sid/tallymem`（需要 Python 3.9+、numpy、onnxruntime 和 tokenizers）。\n2. 创建 `Memory()`，首次使用会自动下载模型。\n3. 用 `mem.add(text, value)` 存入事实，用 `mem.ask(\"...\")` 提问，读取返回 JSON 中的 `found`、`answer` 和 `score`。\n4. 需要持久化时，使用 `mem.save(path)` 或 `Memory.open(\"./folder\")`。"
---
