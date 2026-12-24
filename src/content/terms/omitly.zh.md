---
slug: "omitly"
term: "Omitly"
date: "2026-12-24T20:32+08:00"
source: "sitemap"
score: 0.76
url: "https://claude.com/marketplace/plugins/omitly"
locale: "zh"
excerpt: "Omitly 是一款 macOS 和 Windows 桌面 PDF 工具，在本机检查 PDF 中的敏感内容和涂黑泄露，能真正删除被涂黑区域的底层内容并生成可验证的报告，同时提供编辑、页面整理、表单和 OCR 等功能，并有面向 Claude 的免费本地 MCP 工具。"
intro: "**Omitly** 是一款桌面 PDF 软件，官网为 [omitly.app](https://omitly.app/)，标题是 “Omitly — Check any PDF before it leaves. Prove what was removed.”（在任何 PDF 离开之前进行检查，并证明删除了什么。）它出现在 Claude 插件市场（[claude.com/marketplace/plugins/omitly](https://claude.com/marketplace/plugins/omitly)），页面标注版本 v5.7.4（Dec 24, 2026），开发者身份已验证。\n\n市场页面介绍：“Free on-device PDF tools for Claude: find sensitive content in a PDF, check whether a redacted PDF still exposes sensitive text, and merge, split, extract and edit pages. Your PDFs never leave your machine.”（面向 Claude 的免费本地 PDF 工具：查找 PDF 中的敏感内容，检查已涂黑的 PDF 是否仍暴露敏感文字，以及合并、拆分、提取和编辑页面。你的 PDF 不会离开你的电脑。）"
explain: "## 涂黑与证明\n\n官网把涂黑流程分为三步：\n\n1. **选择**：框选姓名、账号、人脸或整段文字，对文本和图像都有效。\n2. **删除**：重写 PDF 内容流，删除底层的文字和图像数据，而不是在上面画一个方框；元数据也会被清除。\n3. **证明**：独立的一遍扫描重新检查输出，确认涂黑区域内没有任何内容被渲染或残留在字节中，并生成签名的审计日志。\n\n官网还提到签名审计日志和专业证书、PAdES 签名、Bates 编号和文件夹批处理。用它涂黑的文件会带有密封报告，可在桌面应用中免费验证；受密码保护的导出不会被密封。\n\n## 日常 PDF 功能\n\n官网列出编辑和批注、合并/拆分/重排/旋转/提取页面、填写表单、签名以及让扫描 PDF 可搜索（OCR）。官网强调这是桌面应用而不是云服务，没有上传，也没有内容遥测。\n\n## Claude 插件\n\n市场页面显示插件包含 1 个连接器（在你的电脑上运行）、2 个技能（`omitly-pre-send`、`omitly-redaction`）和 1 个命令 `/check`，用于在 PDF 离开本机之前检查是否仍有暴露或可恢复的敏感内容。官网示例中，可以让 Claude 检查某个 PDF 是否真的完成了涂黑，返回的结果会以掩码形式标出仍留在文本层中的社保号、卡号等。\n\n## 价格\n\n官网写明一次购买 A$199，含 12 个月更新，之后每 12 个月 A$99；已有版本无论是否续费都可继续使用。免费试用为 14 天或涂黑 5 份文档，以先到者为准，无需账号。"
usage: "## 适合谁\n\n需要发送、提交或共享敏感 PDF 的法律、合规、财务等人员，以及需要本地 PDF 编辑工具的用户。\n\n## 如何使用\n\n1. 从 [omitly.app](https://omitly.app/) 下载 macOS（Apple 芯片或 Intel）或 Windows 版本，可先用免费试用。\n2. 在 PDF 上框选需要删除的内容并执行涂黑，查看审计日志和验证结果。\n3. 在 Claude 中添加 Omitly 插件，用 `/check` 或直接提问，在本机检查 PDF 是否仍暴露敏感信息。\n4. 也可以使用官网提供的浏览器端免费泄露检查器。"
---
