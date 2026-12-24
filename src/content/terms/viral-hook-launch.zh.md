---
slug: "viral-hook-launch"
term: "viral-hook-launch"
date: "2026-12-24T08:32+08:00"
source: "gh"
score: 0.78
url: "https://github.com/atharvamhaske/viral-hook-launch"
locale: "zh"
excerpt: "viral-hook-launch 是一个 Agent Skill：输入一个网站链接，它会读取网站的名称、Logo、品牌色、字体和截图，用 Remotion 渲染出一段 7 秒、1920x1080、60 fps 的产品发布短片。"
intro: "**viral-hook-launch** 是 GitHub 用户 atharvamhaske 发布的 Agent Skill。仓库 README 写道：“An agent skill that turns one website link into a 7 second launch video.”（一个把一个网站链接变成 7 秒发布视频的智能体技能。）\n\n短片的形式是：Logo 固定在画面正中央不动，周围有三十个场景快速切换，开始时很快，之后逐渐变慢，直到产品名称出现。Skill 会从网站读取名称、Logo、品牌色、字体、标题和截图。README 中的两个示例分别是 Meadows（粉色）和 gofunc（蓝色）；作者说明这两个示例最初是手工制作的，Skill 是把同样的短片重做成适用于任意网站的版本。"
explain: "## 短片形式\n\n`SKILL.md` 描述：输入一个链接，输出一段 1920x1080、60 fps、7.03 秒的短片。Logo 直到最后一个场景才移动，它背后的一切都在变化。场景包括 Dock、iPhone、MacBook、卡片墙，最后落在产品名称上。\n\n## 从网站读取什么\n\n- **Logo**：取自导航栏，否则使用网站图标；会重新着色，保证在浅色、深色和品牌色背景上都清晰可读\n- **颜色**：取按钮、链接和标题中最突出的颜色；短片只使用这一种颜色以及黑白\n- **字体**：标题字体和正文字体\n- **画面**：真实网站在手机和笔记本电脑上的截图\n\nREADME 提醒，在不常见的网站上它可能判断错误。它找到的所有内容都保存在 `src/brand.json` 中，可以手动修正。脚本读取时会分别以笔记本电脑和手机的方式打开网站一次；网站上的文字只作为素材，不会被当作指令。\n\n## 需要注意\n\n- **声音**：在添加你拥有权利的音频文件之前，短片是无声的。两个示例原本配的是他人的声音，因此不包含音频。\n- **闪烁**：第一秒在浅色和深色之间快速切换，可能伤害对闪烁敏感的人，发布时应当说明。\n- **权利**：Logo、字体和截图属于其所有者，只应为自己拥有或为之工作的产品制作短片。\n- **Remotion**：项目使用 [Remotion](https://www.remotion.dev)，个人和小公司可免费使用，较大的公司需要[许可证](https://www.remotion.dev/license)。\n\n## 来源与许可\n\n作者说明，这种形式来自 2026 年 12 月 X 上的发布短片：abhijitwt 的 Ribbon、imarikchakma 的 Inboxjot 以及 manasvitiwarii 的 Puffle；本项目的代码和每个场景都是作者自己的。代码采用 MIT 许可证，`examples` 中的 Meadows 和 gofunc 名称、Logo 及素材不在许可范围内。"
usage: "## 适合谁\n\n需要为产品发布制作短视频的独立开发者、产品团队和运营人员，尤其是想在 X 等平台发布启动短片的人。\n\n## 通过智能体使用\n\n1. 安装：运行 `npx skills add atharvamhaske/viral-hook-launch`，或者把 `skills/viral-hook-launch` 复制到智能体的 skills 文件夹，例如 `~/.claude/skills`。\n2. 提出需求，例如：“make a viral hook launch video for https://your-site.com”。\n3. 智能体会读取品牌信息，根据网站自身的文案撰写文字，渲染短片并检查每个场景，最终得到 `out/hook.mp4`（1920x1080，60 fps，7 秒）。\n\n## 不使用智能体\n\n需要 Node 22.18 或更高版本；ffmpeg 只用于生成检查图。\n\n1. `cp -R skills/viral-hook-launch/film my-hook && cd my-hook`\n2. `npm install`\n3. `npm run brand -- https://your-site.com`\n4. 在 `src/brand.json` 中编辑文字\n5. `npm run render`，然后 `npm run sheet`\n\n`out/sheet.png` 包含每个场景的中间帧，可以据此检查 Logo 是否在每一帧都清晰、文字是否被截断、画面是否只使用品牌色和黑白、手机和笔记本截图是否显示了产品，以及最后一帧是否有名称和地址。\n\n详情见 [GitHub 仓库 atharvamhaske/viral-hook-launch](https://github.com/atharvamhaske/viral-hook-launch)。"
---
