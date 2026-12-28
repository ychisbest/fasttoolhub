---
slug: "agentscopemap"
term: "AgentScopeMap"
date: "2026-12-28T12:32+08:00"
source: "x"
score: 0.72
url: "https://x.com/du6liu/status/2137144209253478494"
locale: "zh"
excerpt: "地图 AI 智能体工作台 AgentScopeMap"
intro: "**AgentScopeMap** 是一个开源的地图 AI 智能体工作台，把地图和 AI 对话结合起来，可以查地点、画路线和修改地图风格。2026 年 12 月 27 日（北京时间），作者 @du6liu 发帖：“开源了一个 AI 地图智能体工作台 AgentScopeMap：查地点、画路线、改地图风格”，并写道：“用 Java 21 + Spring Boot 3.5 + AgentScope 2.1 + MapLibre GL v5 重构并开源了一个地图 AI 智能体工作台 AgentScopeMap，采用 MIT 协议”。源码在 [github.com/1994sunshine/agentscopeMap](https://github.com/1994sunshine/agentscopeMap)。\n\n仓库 README 称它为 “Open-Source GIS & Intelligent Map Agent Workspace powered by AgentScope Java 2.1 and MapLibre GL v5”，并说明它结合 AgentScope Java 2.1 的 ReActAgent、高德地图 REST API 和 MapLibre GL v5，支持自然语言地理搜索、周边选址、多方式路线规划和实时地图控制。"
explain: "## 能做什么\n\n作者列出的能力包括：\n\n- **查地点、选址、看天气**：例如“帮我找东方明珠附近 1.5 公里的地铁站和咖啡馆”，AI 会调用高德接口，把结果标在地图上。\n- **多方式路线对比**：一句话同时对比驾车、公交、骑行和步行路线，并把路线画出来。\n- **修改地图风格**：例如说“我想要当前地图是冬天风格”，它会分析图层并修改底图配色。\n- **记住常用地点**：支持跨会话长期记忆，告诉它家和公司的位置后，可以说“查一下回家路线”。\n\n## 设计与部署\n\n作者称，内置 5 套免费的矢量或栅格底图，无需底图 Key，并支持浅色和深色主题切换。地图坐标和路线数据直接推给前端绘制，只把简短摘要发给大模型，以节省 token；单会话支持自动或手动压缩历史记录。README 说明，工具输出会从 GCJ-02 转为 WGS84 GeoJSON，通过 SSE 的 map_action 事件推到浏览器。\n\n前后端分离，带多用户登录隔离、监控和日志。配好大模型 Key 和高德 Key 后，可以用 `docker compose up -d --build` 启动。后端使用 Java 21、Spring Boot 3.5、AgentScope Java 2.1、PostgreSQL + PostGIS 和 Redis；前端使用 React 18、TypeScript、Ant Design 5 和 MapLibre GL v5。作者表示项目仍在持续完善。"
usage: "## 适合谁\n\n想用自然语言操作地图、做地点查询和路线规划的开发者，以及希望二次开发地图智能体的团队。\n\n## 如何开始\n\n1. 克隆 [agentscopeMap](https://github.com/1994sunshine/agentscopeMap)。\n2. 复制 `.env.example` 为 `.env`，填入大模型 Key 和高德 Key。\n3. 运行 `docker compose up -d --build`。\n4. 在对话中提出查地点、比路线或改地图风格的请求。"
---
