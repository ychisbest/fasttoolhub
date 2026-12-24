---
slug: "pocketlot"
term: "PocketLot"
date: "2026-12-24T20:32+08:00"
source: "gh"
score: 0.74
url: "https://github.com/arcadia-ai/pocketlot"
locale: "zh"
excerpt: "PocketLot（口袋剧场）是一个可自托管的 AI 创作工作台：把家里或本机的 NVIDIA 显卡变成 AI 视频、生图和短剧创作工具，可以在手机上远程操控，由 FastAPI 后端、React 前端和本地 GPU Worker 组成。"
intro: "**PocketLot**（口袋剧场）是一个开源项目，GitHub 仓库为 [arcadia-ai/pocketlot](https://github.com/arcadia-ai/pocketlot)，仓库简介是 “把家里或本机的 NVIDIA 显卡，变成随时在手机上远程操控的 AI 视频、生图与短剧创作工作台”。README 提供了线上体验地址 [pocketlot.aiverse.biz](https://pocketlot.aiverse.biz/)。\n\nREADME 的系统架构显示，手机或桌面浏览器经 Nginx 访问 React 前端和 FastAPI 后端，本地 GPU 主机上的 studio-worker 通过出站 HTTPS 轮询后端获取任务，并调用本地 LLM、Tela CLI 或 ComfyUI 进行推理。"
explain: "## 核心能力\n\nREADME 列出的能力包括：\n\n- **全模式视频创作**：文生视频、首帧图生视频、多参考图生视频（人物加场景参考）、基于尾帧续拍。内置本地 OpenAI 兼容 LLM 的两阶段导演策划，也支持直接模式。\n- **AI 短剧全流程**：把故事文本拆成剧本和角色设定，自动生成人物定妆照和场景图，规划分段；支持修改后只重算受影响片段、自动时间轴字幕、BGM 混音和整集合成。\n- **独立图片工作台**：基于 MiniMax-H3-Image，支持批量生图、提示词扩写、三视图预设、最多 3 张参考图和 4MP 高清出图。\n- **2K 后处理**：RelayVSR x2 2K 超分，以及结合人物参考图的 2K 框选修脸。\n- **单卡调度与监控**：一张显卡同一时间只驻留一个服务（LLM、常驻生图或视频渲染），队列页实时显示 GPU 负载、显存、温度等。\n- **多用户与移动端**：多账号数据隔离和配额、限时分享链接、Web Push 完成通知，前端为移动端 PWA。\n\n默认推理基于 Tela CLI 和 MiniMax-H3，ComfyUI 作为可回退的推理后端。仓库不内置模型权重。\n\n## 平台与许可\n\n服务端可在 Windows、Linux、macOS 上运行；本地 GPU Worker 依赖 NVIDIA GPU（CUDA），README 称 macOS 暂不原生支持 Worker。许可证为 MIT + NO CLAUDE License (MITNC-1.0)。"
usage: "## 适合谁\n\n拥有 NVIDIA 显卡、想在本地运行 AI 视频、生图或短剧流程，并从手机远程操作的创作者和开发者。\n\n## 如何开始\n\n1. 准备 Python 3.11+、uv、Node.js 20+ 和 ffmpeg，以及一个 OpenAI 兼容的本地 LLM 服务和 Tela CLI（或 ComfyUI）及相应权重。\n2. 克隆仓库：`git clone https://github.com/arcadia-ai/pocketlot.git`。\n3. 启动后端 API（`uvicorn app.main:app`，端口 18000），首次启动会创建 admin 账号，初始密码写入 `backend/data/initial-admin.txt`。\n4. 启动前端：`cd frontend && npm install && npm run dev`，打开 `http://127.0.0.1:5173`。\n5. 配置 `worker/.env` 并启动本机 GPU Worker，然后在队列页确认 Worker 在线，再新建项目生成第一条图片或视频。"
---
