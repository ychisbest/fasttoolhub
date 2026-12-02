---
slug: "textorca"
term: "TextOrca"
locale: "zh"
date: "2026-12-03T00:32+08:00"
source: "sitemap+web"
score: 0.93
url: "https://mistral.ai/news/keyrings-textorca-watermark"
excerpt: "Mistral 官方博客于 2026 年 12 月 2 日与 Keyrings 一并介绍 TextOrca：这是配套的文本水印检测器，官方称它给出有根据的保守 p 值——对指数项做概率分箱加权，并具有闭式尾部。官方写明，TextOrca 的计算不依赖于 Keyrings 自己的采样器，因此也可以给 TextSeal 的逐 token 分数打分；在同一批 TextSeal 输出上，它比 TextSeal 官方的熵加权检测器检出更多带水印回复。本窗口内 mistral.ai 站点地图新出现该官方博文；从 2026-10-01 到本窗口开始，未检索到更早的官方介绍帖。本雷达此前未收录这一名称。"
intro: "**TextOrca** 是 **Mistral** 在本窗口内通过官方博客、与 **Keyrings** 一并首次公布的文本水印检测器。官方文章 [Keyrings and TextOrca](https://mistral.ai/news/keyrings-textorca-watermark) 标注日期为 2026 年 12 月 2 日，并在本窗口对 mistral.ai 站点地图的扫描中作为新页面出现。从 2026-10-01 到本窗口开始，检索官方账号 @MistralAI 以及 mistral.ai 链接中的 TextOrca / “Keyrings”，没有更早的官方介绍帖。本窗口内也没有检索到 @MistralAI 的介绍帖；第三方账号从 14:26 UTC 起开始转述，时间落在本窗口之内。\n\n官方对 TextOrca 的核心说明是：它返回有根据的保守 p 值，具体是对指数项做概率分箱加权，并具有闭式尾部。官方特别强调，其中没有任何部分依赖于 Keyrings 自己的采样器，因此它也可以为 TextSeal 的逐 token 分数评分；在同一批 TextSeal 输出上，用 TextOrca 评分比 TextSeal 官方的熵加权检测器能检出更多带水印回复。也就是说，TextOrca 既是 Keyrings 的配套检测器，也被官方用来展示对已有水印方案检测力的提升。\n\n在同一篇博客的评测中（均为官方自报），在 256 token 的 ML4 输出、目标误报率 0.1% 的条件下，Keyrings 与 Keyrings + Copula 的检测率为 91%–95%；材料中同时给出了 “TextSeal 用 TextOrca 评分” 与 “TextSeal 官方检测器” 的对照。产品侧，Mistral 同一天宣布在 Vibe、API 与 Studio 提供生成内容标记与检测，并给出公开校验页 [mistral.ai/verify](https://mistral.ai/verify) 和检测 API。水印方法本身见本站的 **Keyrings** 词条；不要把检测器名和采样方法名当成同一个产品。\n\n要点：\n\n- 官方技术博客：https://mistral.ai/news/keyrings-textorca-watermark （标注 2026-12-02）；产品说明：https://mistral.ai/news/content-authenticity ；校验页：https://mistral.ai/verify ；\n- 这是一个**新的具体检测器名**，与同期公布的水印方法 Keyrings 成对出现，但不是同一个名字。"
explain: "## 为什么值得关注\n\n本雷达此前没有收录 “TextOrca”。它是 Mistral 官方在本窗口随 Keyrings 一起点名的检测器，有独立的方法说明（保守 p 值、闭式尾部，且不绑定 Keyrings 采样器），并且官方用它展示了对 TextSeal 输出的检测提升。站点地图在本窗口将官方博文记为新页面，窗口开始前没有更早的官方介绍帖。\n\n## 边界\n\n首次公开介绍以 2026 年 12 月 2 日的官方博客为准。TextOrca 不是 Keyrings 的别名，也不是 TextSeal。产品校验页和检测 API 的具体能力、误报与漏报限制，以当时官方文档为准。本雷达未做独立复现。"
usage: "## 怎么跟进\n\n1. 读官方技术博客 [Keyrings and TextOrca](https://mistral.ai/news/keyrings-textorca-watermark)，重点看第 5 节对 TextOrca 检测器的说明，以及第 7 节中 “TextSeal 用 TextOrca 评分” 的对照。\n2. 产品与校验入口见 [Content authenticity](https://mistral.ai/news/content-authenticity) 和 [mistral.ai/verify](https://mistral.ai/verify)。\n3. 水印采样方法本身请看本站的 Keyrings 词条，避免两个名字混用。"
---
