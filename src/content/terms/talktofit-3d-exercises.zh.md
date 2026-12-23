---
slug: "talktofit-3d-exercises"
term: "TalktoFit 3D Exercises"
date: "2026-12-24T04:32+08:00"
source: "gh"
score: 0.7
url: "https://github.com/cihataykas/talktofit-3d-exercises"
locale: "zh"
excerpt: "TalktoFit 3D Exercises 是一个 MIT 开源的 3D 健身动作库，在男性和女性人体模型上演示 680 个动作，并提供网页、iPhone 和 Android 播放器。"
intro: "**TalktoFit 3D Exercises** 是开发者 Cihat 发布的开源项目。README 介绍：“680 exercises in 3D, on a male and a female body, with players for the web, iPhone and Android.”\n\nREADME 说明，你可以旋转人体、放慢动作、只查看某一块肌肉，或者在动作进行中切换正确姿势和常见错误。项目不使用视频：每个动作都是一个约 280 KB 的小型动作文件，实时绘制。这些动作来自 iPhone 健身应用 TalktoFit。"
explain: "## 三个平台的播放器\n\n- 网页：播放器位于 `web/src/player`，只需要 three.js\n- iPhone：以 Swift 包形式提供，需要 iOS 18，只依赖 RealityKit\n- Android：以 `exercise-player.aar` 形式提供，需要 Android 12 和 OpenGL ES 3，不需要 3D 库；README 说明应用需要使用 Jetpack Compose，另有不依赖 Compose 的 `ExercisePlayerView`\n\n## 网页播放器接口\n\nREADME 示例展示了 `ExercisePlayer` 的用法：`load` 加载动作和身体模型，`speed` 调整速度，`select` 只显示某块肌肉，`compare` 在错误姿势和正确姿势之间切换。\n\n## 已知限制\n\n- 动作是根据从侧面拍摄的视频重建的，深度是估计值\n- 约 30 个动作中，身体部位在某些时刻会相互穿插超过 3 厘米\n- 脚部没有脚趾关节\n- 肌肉颜色表示哪些肌肉在发力以及大致强度，并非测量结果\n- README 声明这不是医疗建议\n\n## 许可\n\nMIT，涵盖播放器、动作和人体模型，可用于商业产品；TalktoFit 名称和标志不在许可范围内。"
usage: "## 适合谁\n\n开发健身、康复或运动类应用的开发者，以及想在应用中加入 3D 动作演示的团队。\n\n## 如何开始\n\n1. 在浏览器中打开 [网页播放器](https://cihataykas.github.io/talktofit-3d-exercises/) 试用。\n2. 克隆仓库 [cihataykas/talktofit-3d-exercises](https://github.com/cihataykas/talktofit-3d-exercises)，安装 Node.js 22 或更新版本，运行 `npm install` 和 `npm run dev`；README 提示文件约 460 MB。\n3. 网页集成：把 `web/src/player` 复制到项目中，安装 `three`，并把 `data` 文件夹放到服务器上。\n4. iPhone 集成：将该仓库添加为 Swift 包，并把 `data` 文件夹加入应用。\n5. Android 集成：从最新发布页下载 `exercise-player.aar` 放入 `libs`，并把 `data` 文件夹复制到 `src/main/assets`。"
---
