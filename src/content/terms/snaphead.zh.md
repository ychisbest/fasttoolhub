---
slug: "snaphead"
term: "SnapHead"
date: "2026-12-24T16:32+08:00"
source: "gh"
score: 0.66
url: "https://github.com/SnapHead3D/SnapHead"
locale: "zh"
excerpt: "SnapHead 是一个面向游戏开发的 3D 人头生成工具，可以从一张照片或一段文字描述生成带绑定、可直接用于 Unity、Unreal Engine 5、Blender、Godot 和网页的 3D 头部模型，并提供专为编码智能体设计的 CLI 和 Claude Code 插件。"
intro: "**SnapHead** 是 GitHub 组织 SnapHead3D 发布的 3D 头部生成工具，仓库 [SnapHead3D/SnapHead](https://github.com/SnapHead3D/SnapHead) 创建于 2026 年 12 月 24 日 03:36 UTC（北京时间 11:36），描述为 “Generate rigged 3D heads from a single photo for AI coding agents and game development”。README 写道：“SnapHead turns a single photo or a text description into a rigged 3D head, ready for Unity, Unreal Engine 5, Blender, Godot, and the web. It is made for coding agents and for game developers.”（SnapHead 把一张照片或一段文字描述变成带绑定的 3D 头部，可直接用于 Unity、Unreal Engine 5、Blender、Godot 和网页。它专为编码智能体和游戏开发者打造。）官网为 [snaphead.dev](https://snaphead.dev)。"
explain: "## 解决的问题\n\nREADME 指出，编码智能体现在可以在几分钟内搭好一个能玩的游戏，但写出主角的脸仍然需要建模师、一次扫描和数小时清理。SnapHead 希望从命令行或编码智能体里用几秒钟补上这一步。\n\n## 主要特性\n\n- **一张照片或文字提示生成**：输入一张照片或文字描述即可得到人头模型。\n- **自带面部绑定**：包括 ARKit 52 个表情基、身体骨架、眼部和牙齿几何体。\n- **原生导出目标**：GLB、FBX、USDZ、VRM 1.0、Unity、Unreal Engine 5，以及 Blendshape 滑块。\n- **体积与细节**：GLB 小于 3 MB，约 2 万个三角形，提供 2K/4K PBR 贴图；每个头部都有 LOD1/LOD2 和碰撞体。\n- **服务端处理**：文件在服务端生成，电脑上不需要 GPU。\n\n## 为智能体设计\n\n- **命令行**：全局参数 `--json` 输出机器可读 JSON；`--output` 下载结果并原子写入；`--progress` 向 stderr 输出逐行 JSON 进度；`--dry-run` 在不消耗额度的情况下预览请求。\n- **Claude Code 插件**：提供 `/snaphead:create`，适合“给主角做一张脸”这类请求；提供 `/snaphead:account` 查看额度。插件由 MCP 服务器加清单组成，因此也能供其他支持 MCP 的编辑器使用。"
usage: "## 适合谁\n\n独立游戏开发者、使用 AI 编码智能体快速制作游戏原型的团队，以及需要角色头像资产的 3D 创作者。\n\n## 如何开始\n\n1. 在 [snaphead.dev](https://snaphead.dev) 注册账号并获取 API key。\n2. 安装 CLI：`npm install -g @snaphead/cli`，然后执行 `snaphead login`。\n3. 生成头部：`snaphead generate photo.jpg --wait` 或 `snaphead generate --prompt \"a weathered sea captain\" --wait`。\n4. 查看额度：`snaphead usage`；Claude Code 用户也可以安装插件后使用 `/snaphead:create`。\n5. 下载导出的 GLB/FBX 等文件，导入 Unity、Unreal、Blender 或 Godot。"
---
