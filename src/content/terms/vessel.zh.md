---
slug: "vessel"
term: "Vessel"
date: "2026-12-28T12:32+08:00"
source: "sitemap"
score: 0.7
url: "https://vercel.com/i/what-is-vessel"
locale: "zh"
excerpt: "Vessel 是一个开源的 React 框架，用于构建服务端渲染应用。"
intro: "**Vessel** 是一个开源的 React 框架，用于构建服务端渲染应用。Vercel 的介绍文章 [What is the Vessel React framework?](https://vercel.com/i/what-is-vessel) 日期为 2026 年 12 月 27 日，写道：“Vessel is an open-source React framework for building server-rendered apps. You can load data, handle form submissions, and render a page in one TypeScript file. Vessel separates the server code from the JavaScript it sends to the browser.”\n\n文章还说：“At build time, Vessel automatically decides which parts of a page React will hydrate.”并以演唱会页面为例：服务器可以在初始 HTML 中包含某个城市的票价，React 让计数器可交互，访客无需再次获取价格就能添加门票。"
explain: "## 适用场景\n\n文章称，Vessel 适合原型化交互程度因页面而异的网站。文档站的文章可以以纯 HTML 加载；产品目录中，React 可以只让尺码选择器变为可交互，而产品描述保持静态。在预订应用中，加载器可以在打开演唱会页面时检查余票，表单操作可以在保存预订前再次检查。文章提醒，Vessel 仍处于 alpha 阶段，这两步都应使用测试数据。\n\n## 构建方式\n\n构建时，Vessel 使用 esbuild 分别生成服务器和浏览器的包，并从浏览器包中移除 `load()` 和 `action()`，以及只被这些函数使用的导入。默认情况下，Vessel 使用用 Blood 编写的 HTTP 服务器提供文件和符合条件的预渲染页面，并通过私有 Unix 套接字把实时请求转给 Node.js。\n\n## 三种构建\n\n- **常规服务器**：`npm run build`，Node.js 处理实时请求。\n- **静态导出**：`npm run export`，主机提供 `dist/` 中的文件，只有构建时生成的路径可用。\n- **独立构建（实验性）**：`npm run build -- --standalone`，一个可执行文件打包 Blood、V8 和应用，主机不需要安装 Node.js。\n\nVessel 需要 Node.js 22.18 或更高版本，以及 npm 10 或更高版本。"
usage: "## 适合谁\n\n希望用 React 构建服务端渲染页面，并控制哪些部分需要发送到浏览器的 JavaScript 的开发者。\n\n## 如何开始\n\n1. 阅读 [Vercel 的 Vessel 介绍](https://vercel.com/i/what-is-vessel)。\n2. 准备 Node.js 22.18 或更高版本。\n3. 根据是否需要实时数据，选择常规服务器、静态导出或独立构建。\n4. 在 alpha 阶段使用测试数据验证加载器和表单操作。"
---
