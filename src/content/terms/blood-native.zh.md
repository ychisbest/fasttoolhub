---
slug: "blood-native"
term: "Blood Native"
date: "2026-12-24T20:32+08:00"
source: "gh"
score: 0.6
url: "https://github.com/erkamyaman/blood-native"
locale: "zh"
excerpt: "Blood Native 是一个独立的移动应用框架：用 Anomaly 开发的新语言 Blood 编写 iOS 和 Android 应用，直接绘制到 React Native 的 Fabric 渲染器上生成真正的原生视图，并通过 Expo 创建、热重载和构建。"
intro: "**Blood Native** 是一个开源项目，GitHub 仓库为 [erkamyaman/blood-native](https://github.com/erkamyaman/blood-native)，仓库简介是 “Write iOS and Android apps in Blood. Real native views, run with Expo.”（用 Blood 编写 iOS 和 Android 应用。真正的原生视图，用 Expo 运行。）作者是 erKam Yaman。\n\nREADME 写道：“Blood is a new compiled language by Anomaly. That is the whole point of this project: you write a phone app in their language. The screens, the logic, the motion and the tests are all Blood.”（Blood 是 Anomaly 开发的一门新的编译型语言。这正是本项目的全部意义：用他们的语言编写手机应用。界面、逻辑、动效和测试全部使用 Blood。）并说明：“Blood Native draws your program straight onto React Native's Fabric renderer, so your screen is made of real iOS and Android views and React is never in the render path.”（Blood Native 把你的程序直接绘制到 React Native 的 Fabric 渲染器上，因此屏幕由真正的 iOS 和 Android 视图组成，React 从不参与渲染。）README 声明 Blood Native 是独立项目，与 Anomaly 无关。此前收录的 Blood 是这门语言本身。"
explain: "## 编程模型\n\nREADME 的示例应用由三部分组成：`State` 是应用记住的状态，`Msg` 是可能发生的事件，`on` 修改状态，`draw` 描述界面。没有 hooks、JSX，也不需要编写 JavaScript。测试可以在电脑上运行，不需要手机。\n\n## 功能\n\n- **原生视图**：文本、图片、滚动视图、长列表、输入框、开关、下拉刷新和加载指示器。\n- **原生界面**：堆栈、标题栏、模态框和底部面板，带系统自带的返回手势。\n- **布局与样式即值**：Flexbox、渐变、阴影和深色模式，样式名拼错会成为编译错误。\n- **动效**：弹簧动画在编译后的代码中逐帧运行，并遵循“减弱动态效果”设置。\n- **热重载**：保存 `.blood` 文件后手机会跟随更新并保留状态；README 称在 Android 模拟器的 Expo Go 中从保存到显示用时 0.9 到 1.5 秒。\n- **浏览器预览**：`npm run web` 可在浏览器中打开同一个应用。\n\n## 局限\n\nREADME 说明这是 2026 年 12 月 24 日制作的早期 alpha 版本，名称可能变化；目前只在模拟器和仿真器上测试过，尚未在真机上测试；Android 需要 64 位 ARM 手机和 Android 9 以上，iOS 需要 17 以上；长列表的行共用同一高度，还没有标签页、拖动手势或视频。许可证为 MIT。"
usage: "## 适合谁\n\n对 Blood 语言感兴趣、想用它开发移动应用的开发者，以及关注原生渲染性能的移动开发者。\n\n## 如何开始\n\n1. 准备 Node 22.13 或更新版本、Blood 0.0.20，以及能生成 WebAssembly 的 clang。\n2. 检查环境：`npx blood-native doctor`。\n3. 创建应用：`npx blood-native new my-app`，进入目录后 `npx expo start`。\n4. 用 Expo Go 扫描二维码，或按 `i` / `a` 打开模拟器；应用代码在 `src/main.blood`。\n5. 需要自行构建时，使用 `npx expo run:ios` 或 `npx expo run:android`（iOS 构建需要 Mac）。"
---
