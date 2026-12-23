---
slug: "ufakzeka-2"
term: "ufakzeka-2"
date: "2026-12-24T04:32+08:00"
source: "hf"
score: 0.64
url: "https://huggingface.co/ufakai/ufakzeka-2"
locale: "zh"
excerpt: "ufakzeka-2 是 ufak AI 基于 Qwen3.5-2B 开发的 15.1 亿参数土耳其语优先语言模型，支持土耳其语对话、原生工具调用、基于文本作答和语音模式的简短回复。"
intro: "**ufakzeka-2** 是 ufak AI 发布的土耳其语优先语言模型。模型卡介绍：ufakzeka-2 有 15.1 亿参数，基于 `Qwen/Qwen3.5-2B-Base` 构建。团队保留了基础模型的文本部分，把词表替换为包含从土耳其语文本中学习的 20,000 个新 token 的 65,536 token 词表，在 350 亿 token（约 70% 为土耳其语）上继续预训练，然后针对土耳其语对话、原生工具调用、基于给定文本作答、语音场景的简短回复和数学进行了后训练。\n\n该仓库提供用于 transformers 的 bf16 权重；llama.cpp 的 GGUF 文件（Q4_K_M 和 Q3_K_M）位于 `ufakai/ufakzeka-2-GGUF`。"
explain: "## 评测亮点\n\n模型卡给出的是团队自己评测框架下的结果，对比对象为未剪枝的 Qwen3.5-2B instruct 模型：\n\n- TurkishMMLU：50.6，对比 41.9\n- gsm8k-tr（仅问题）：61.2，对比 42.1\n- 300 道未见过的土耳其语应用题：89.7，对比 71.7\n- 对无法从文本回答的问题，99.7% 的情况下回答“metinde yok”\n\n## 已知弱点\n\n模型卡坦承：\n\n- 英语、代码和英语指令遵循低于对比模型，例如英语 GSM8K 为 63.0 对 73.3，HumanEval+ 为 29.3 对 50.6\n- 在 150 条土耳其语测试上，严格工具调用准确率为 54.0%\n- 在 280 段真实土耳其语对话的盲评中，AI 阅读者在约 44% 的对话中标出了至少一个错误事实\n- 模型没有思考模式\n\n## 公开信息\n\n- 许可证：Apache License 2.0\n- 训练序列最长 4,096 token，最后阶段允许到 8,192；`config.json` 中 262,144 的上限继承自基础模型，模型并未在该长度上训练"
usage: "## 适合谁\n\n需要在本地或自托管环境中使用土耳其语小模型的开发者，以及研究多语言小模型的研究者。\n\n## 如何开始\n\n1. 打开模型页面 [ufakai/ufakzeka-2](https://huggingface.co/ufakai/ufakzeka-2)，或在浏览器中通过 https://sohbet.ufakzeka.com/en 试用。\n2. 使用支持 Qwen3.5 架构的 transformers 版本；模型卡称评测使用 5.22.1，并用 5.27.1 检查了加载和示例。\n3. 用 `AutoTokenizer` 和 `AutoModelForCausalLM` 加载 `ufakai/ufakzeka-2`，通过 `apply_chat_template` 构造对话后生成。\n4. 工具调用时通过 `tools` 参数传入工具定义，解析返回的 `<tool_call>` 块中的 JSON。\n5. 如需在 CPU 或浏览器中运行，可使用 GGUF 版本。"
---
