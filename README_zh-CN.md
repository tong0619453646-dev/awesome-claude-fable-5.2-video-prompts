<div align="center">

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=banner&utm_campaign=awesome-claude-fable-5.2-video-prompts"><img src="assets/banner.jpg" alt="Awesome Claude Fable 5.2 视频提示词" width="100%"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey)](LICENSE)
[![Prompts](https://img.shields.io/badge/Prompts-97_cases-111111)](README_zh-CN.md#menu)
[![Try Claude Fable 5.2 on APIKO](https://img.shields.io/badge/Try_Claude_Fable_5.2-on_APIKO-4F46E5)](https://apiko.app/zh/models/claude-fable-5-2?utm_source=github&utm_medium=badge&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=model_try)
[![Claude Fable 5.2 API docs](https://img.shields.io/badge/Claude_Fable_5.2-API_docs-111111)](https://apiko.app/zh/docs/api-manual/text-series/claude?utm_source=github&utm_medium=badge&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=docs)

[![🇺🇸 English](https://img.shields.io/badge/%F0%9F%87%BA%F0%9F%87%B8_English-Default-4F46E5)](README.md)
[![🇨🇳 简体中文](https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3_%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-Current-111111)](README_zh-CN.md)
[![🇹🇼 繁體中文](https://img.shields.io/badge/%F0%9F%87%B9%F0%9F%87%BC_%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-TW.md)
[![🇰🇷 한국어](https://img.shields.io/badge/%F0%9F%87%B0%F0%9F%87%B7_%ED%95%9C%EA%B5%AD%EC%96%B4-%EB%B3%B4%EA%B8%B0-4F46E5)](README_ko.md)

</div>

# Awesome Claude Fable 5.2 视频提示词

<a id="introduction"></a>
## 🌟 简介

**Claude Fable 5.2 视频提示词：97 条真实提示词和它们做出的视频，从 WebGL 滑块、Three.js 场景到 Blender 动画和 LilyPond 音乐。**

Claude Fable 5.2 视频提示词，收集自发布后头几天创作者公开的作品。每张卡片都有作者原文提示词和它做出的视频，可以直接复制对照。 所有成片都能在 GitHub 页面上直接播放。

在线搜索和筛选： [apiko.app/claude-fable-5-2-video-prompts](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=intro).

> [!NOTE]
> 提示词保持作者发布时的原文，所以大多是英文；标题和简介是我们写的。每条都署名作者并链接原帖。

<a id="quick-start"></a>
## 🚀 快速开始

**网页上用：** 每条都有「在 APIKO 运行」链接，会在 [apiko.app](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=browser) 打开这条示例；点「使用」，提示词就会填进 Claude Fable 5.2 试用台。

**用 API：** 先创建 [APIKO API Key](https://apiko.app/zh/dashboard/apikeys?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=api_key)，把提示词发到 Messages API。Claude 返回代码，在你的电脑上运行它来渲染视频。

```bash
export APIKO_API_KEY="your_key_here"

curl -s https://api.apiko.app/v1/messages \
  -H "Authorization: Bearer $APIKO_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "claude-fable-5-2",
  "max_tokens": 16000,
  "messages": [{
    "role": "user",
    "content": "Write one self-contained index.html that animates a paper boat crossing a lake at sunrise for 10 seconds at 1920x1080, plus the Playwright and FFmpeg commands that render it to boat.mp4."
  }]
}' | python3 -c 'import json,sys; print("".join(b.get("text","") for b in json.load(sys.stdin)["content"]))'
```

接口: `POST https://api.apiko.app/v1/messages` (发送提示词)

<a id="how-to-write"></a>
## ✍️ 怎么写 Claude Fable 5.2 视频提示词

Claude Fable 5.2 输出的是代码，不是视频文件。代码在你的电脑上渲染并逐帧录下来。先定好路线，并在提示词里写明。

- **单个自包含页面** · `单个 HTML + WebGL 或 Canvas + Web Audio +「不用任何库」` — 两张音量滑块卡片要求一个页面里只用原生 WebGL2、Web Audio 和像素缓冲。这种页面在浏览器里打开就能录屏。
- **Three.js 加帧时钟** · `场景 + 时长 + 尺寸 + 帧率 + window.renderAt(t)` — 体素巴黎那张卡要求暴露 renderAt(t)，可以按固定帧率逐帧截取。视频要求精确、不能靠实时录屏时就这样写。
- **Remotion 或 HyperFrames** · `框架 + 时长 + 要卖什么 + 项目目录` — 预告片类卡片点名 HyperFrames 或 Remotion，并在项目里运行，让模型先读真实的产品再写片子。
- **Blender 和 LilyPond** · `工具 + 主题 + 渲染设置，或「只要代码块」` — 动画短片在 Blender 里用 Python 搭每个镜头；音乐卡片只要 LilyPond 代码。两者都要在本机装好对应工具，才能把代码变成视频。
- **每次都要写清楚的** · `时长 + 分辨率 + 帧率 + effort + 你提供的素材` — 写了时长的卡片都拿到了对应时长。要说明你会提供哪些素材（歌曲、歌词、项目目录、参考视频），这里有五张卡片依赖它们。

**这些 Claude Fable 5.2 案例说明了什么**

- **一句话可能就够** UFO、Logo 揭幕和「只用代码」的发布片都只有一句话。长规格是为了精确的效果，比如 6,000 字的滑块研究。
- **创作者报了成本** 两个滑块分别花了 $7.48 和 $8.43；自制发布片跑了 57 分钟，按 API 价约 $21。长任务要留预算。
- **大活要用 Agent 跑** 60 秒发布片调用了 Opus 5.5 子代理，犯罪题材游戏跑了两个多小时。这类要在 Claude Code 等 Agent 里跑，不是一次 API 调用。
- **effort 有影响** 音乐卡片用 Extra High，巫师短片用 high，预告片用 medium。Fable 5.2 每次请求都会思考，默认是 high。
- **Opus 5.5 依然接近** 有两位作者在两个模型上跑了同一条提示词，其中一位更喜欢 Opus 5.5 的结果。换模型前先用自己的点子比一比。

<a id="menu"></a>
## 📑 目录

- [✨ 动效](#motion-graphics) (31)
  - [两句话做一支告别 Opus 5.5 的作品集短片](#motion-graphics-01)
  - [粒子文字变成星系、双螺旋，最后拼出你的名字](#motion-graphics-02)
  - [一根潜入海底世界的音量滑块](#motion-graphics-03)
  - [从黑夜滑到清晨的温馨小屋开关](#motion-graphics-04)
  - [铬金属质感的 3D Logo 揭幕](#motion-graphics-05)
  - [一句话 15 秒动效设计师作品集](#motion-graphics-06)
  - [30 秒动态设计作品集，自带配乐](#motion-graphics-07)
  - [先秀技术、再打动人的展示短片](#motion-graphics-08)
  - [「给我看你现在最强的视频」](#motion-graphics-09)
  - [一次成片：讲给高中生听的火箭原理](#motion-graphics-10)
  - [鹈鹕骑自行车 SVG 测试](#motion-graphics-11)
  - [单行道红绿灯的 Python 模拟](#motion-graphics-12)
  - [冰之大教堂对比测试：速度与成本](#motion-graphics-13)
  - [破毯而出的眼镜蛇：双模型盲测对比](#motion-graphics-14)
  - [把散落笔记整理成「第二大脑」的提示词](#motion-graphics-16)
  - [不用 After Effects 做出 Vox 风格纪录片](#motion-graphics-17)
  - [非代码绘画工具链实测效果评估](#motion-graphics-18)
  - [无 Blender 无技能，纯代码跑出的 15 秒简历作品集短片](#motion-graphics-19)
  - [带硬编码风控闸门的一人量化策略工作流展示](#motion-graphics-20)
  - [搭配 Seedance 2.5 制作的剪纸木偶动画](#motion-graphics-21)
  - [单镜头夜景调度接 Seedance 2.5 一镜到底成片](#motion-graphics-22)
  - [搭配 Seedance 2.5 制作的 18 秒方形动态短片](#motion-graphics-23)
  - [纯代码螃蟹视角水下世界（附物理穿模复盘）](#motion-graphics-24)
  - [附带风格模板的 23 秒风格化动画短片](#motion-graphics-25)
  - [11 秒自定义界面加载动效](#motion-graphics-26)
  - [15 秒从零复刻并自动滚动浏览社交信息流界面](#motion-graphics-27)
  - [一句开放提示词一次生成 64 秒动态图形短片](#motion-graphics-28)
  - [把提取出的代理系统提示词放进 Opus 5.5 跑复杂任务](#motion-graphics-29)
  - [早期动效实测未入选片段 4K 合集](#motion-graphics-30)
  - [自己造画笔工具并逐笔录制的自画像油画过程](#motion-graphics-31)
  - [高辨识度仪表盘开发与审查闭环](#motion-graphics-35)
- [🚀 发布与宣传](#product-launch) (13)
  - [调用 Opus 5.5 子代理做的 60 秒发布片](#product-launch-01)
  - [「做你自己的发布视频，只用代码」](#product-launch-02)
  - [用 HyperFrames 做的课程社媒预告片](#product-launch-03)
  - [一条提示词做出发布会质感的知识站宣传片](#product-launch-04)
  - [照着参考片给 BlewUp 做的发布视频](#product-launch-05)
  - [可弯曲 90 度的手部网格与 4K 细节贴图](#product-launch-06)
  - [借参考仓库结构拆解跑出 60 帧动画](#product-launch-07)
  - [用自定义技能跑出的 50 秒一镜到底机场运转](#product-launch-08)
  - [单页 HTML 3D 产品摄影棚：Opus 5.5 速度与成本对比](#product-launch-09)
  - [「如果月球消失会怎样？」阿拉伯语动态排版科普](#product-launch-10)
  - [把任意图片转成可导出的动态像素风 HTML 页面](#product-launch-11)
  - [极简开篇模板生成的 20 秒产品发布片](#product-launch-12)
  - [超写实第一人称射击游戏预告片](#product-launch-13)
- [🎞️ 短片](#short-film) (13)
  - [蒸汽火车变形成机器人的 2D 动画短片](#short-film-01)
  - [UFO 降落 51 区并和人类打招呼](#short-film-02)
  - [小巫师亲手造出并发布 Fable 5.2](#short-film-03)
  - [剑齿虎捕猎，纯代码动画](#short-film-04)
  - [一镜到底，60 秒看完人类艺术史](#short-film-05)
  - [《936》：用周末数完一生的短片](#short-film-06)
  - [计算机图形学发展史动画短片](#short-film-07)
  - [搭配 Seedance 2.5 制作的 50 秒短片](#short-film-08)
  - [撕开地毯跃出的狮子：双模型盲测](#short-film-09)
  - [单条提示词生成的 4K 文字演变史短片](#short-film-10)
  - [提炼八条写真审美法则喂给生图模型出九宫格](#short-film-11)
  - [像素法术动画改写：蓝袍巫师变火球蜥蜴人](#short-film-12)
  - [微软画图风奇点爆发科幻短片](#short-film-13)
- [• 3D 场景](#3d-scenes) (14)
  - [用 Blender 搭的古耶路撒冷沉浸式 3D 模型](#3d-scenes-01)
  - [1888 年的悬浮体素巴黎，逐帧渲染](#3d-scenes-02)
  - [WebGL 实时模拟的写实蜂蜜](#3d-scenes-03)
  - [拆开又装回去的树莓派 5](#3d-scenes-04)
  - [Papertrails：无限展开的立体折纸世界](#3d-scenes-05)
  - [单条提示词耗时数小时生成的 3D 房屋](#3d-scenes-06)
  - [零外部素材的六个纯代码 Three.js 3D 世界](#3d-scenes-07)
  - [逐帧复刻 Sphere 球形巨幕 Grok Bot 广告](#3d-scenes-08)
  - [单页 HTML 火箭发射场：GLM-5.4 与双模型审美对照](#3d-scenes-09)
  - [面向 Three.js FPS 的核弹小镇风格两层房屋](#3d-scenes-13)
  - [Blender Cycles 航拍密林古村落（4K / 2,880 帧）](#3d-scenes-14)
  - [一句话通过 Blender MCP 生成低多边形浮空岛](#3d-scenes-15)
  - [OSM 路径转样条线与地形重塑](#3d-scenes-18)
  - [Three.js海上暴雨直升机](#3d-scenes-19)
- [• 游戏](#games) (12)
  - [一次生成的 Three.js 3D 篮球游戏](#games-01)
  - [80 年代迈阿密风格城市里的开放世界游戏](#games-02)
  - [三天做出的浏览器魂系 3D 动作游戏](#games-03)
  - [原生 WebGPU 无人值守生成的海岛第一人称射击游戏](#games-05)
  - [节拍同步的像素风动画 OP 剪辑](#games-06)
  - [自动绑骨与 PBR 贴图的 3D 方块飞龙游戏资产](#games-07)
  - [用 /advisor 顾问模式省下一半 3D 游戏生成费用](#games-08)
  - [骏马踏水飞奔：四套工作流物理与画风横评](#games-09)
  - [跳过 Blender 与 Three.js 的原生 WebGL/GLSL 快速原型](#games-10)
  - [1888 年建造中的埃菲尔铁塔体素浮岛](#games-13)
  - [含完整规则与 AI 队友的 Three.js 3D 篮球游戏](#games-14)
  - [拟真 GBC 掌机与可玩演示](#games-16)
- [• 音乐](#music) (14)
  - [用 LilyPond 写的 G 小调巴赫风格众赞歌](#music-01)
  - [给歌和歌词做的日语歌词动态视频](#music-02)
  - [从一个点长成整个世界：着色器影片配代码合成音乐](#music-03)
  - [用 LilyPond 写的完整巴赫风格管风琴赋格](#music-04)
  - [逐帧逆向拆解参考视频生成复刻提示词](#music-05)
  - [Blender 模块化布加迪 Tourbillon 组装展示片](#music-06)
  - [17 个代理协作的 2 分钟 Three.js 八世界短片](#music-07)
  - [多代理协作的视频剪辑导演工作流](#music-08)
  - [串联 9 个开源工具全流程做出 90 秒动画短片](#music-09)
  - [Three.js + FFmpeg 批量制作 60 秒 Roblox 风格故事短视频](#music-10)
  - [368 行单页 HTML 一次性跑通 60 秒暴风雨短片](#music-12)
  - [用 LilyPond 编写 G 小调四声部巴赫风格众赞歌](#music-13)
  - [破晓开关：WebGL2 折射玻璃滑块与像素小屋](#music-14)
  - [用于首屏嵌入的高冲击力能力展示短片](#music-15)
- [❓ 常见问题](#faq)
- [🔗 相关链接](#related)

<a id="motion-graphics"></a>
## ✨ 动效

> 作品集短片、Logo 揭幕、界面开关和科普讲解，用 HTML、SVG、WebGL 和着色器画出来。 · 31 条

<a id="motion-graphics-01"></a>
### 1. 两句话做一支告别 Opus 5.5 的作品集短片

作者 [@kaif9998](https://x.com/kaif9998) · 15 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-01#motion-graphics-01)** · [原帖](https://x.com/kaif9998/status/2119903824848761287)

在 Claude Code 里先要一段 15 秒告别视频，再补一句「做成作品集」。

https://github.com/user-attachments/assets/9e5b1c2c-c8a4-42e2-8e4a-b09d24ed1cc7

**提示词:**

```text
Claude Code , two prompts:

1. "make a 15 second animated video that says final goodbye to Opus 5.5 as Fable 5.2 is here and I switched to it"
2. "make the video like it's your showreel"
```

<a id="motion-graphics-02"></a>
### 2. 粒子文字变成星系、双螺旋，最后拼出你的名字

作者 [@ici_dab](https://x.com/ici_dab) · 68 秒 · 1:1 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-02#motion-graphics-02)** · [原帖](https://x.com/ici_dab/status/2119901910237098351)

一段开放需求：做一个最能震撼人、能直接分享的作品。结果是带配乐的交互式粒子动画。

https://github.com/user-attachments/assets/87dcae6e-5db0-493b-af51-7728f885e228

**提示词:**

```text
the prompt: "I need you to create the most impressive thing I can share with people when you launch. It needs to be embeddable in a post and i can preface it however you like. it needs to have a visceral impact on people to show what you can do and the range of capabilities. It should grab them quickly. Be amazingly clever about this."
```

<a id="motion-graphics-03"></a>
### 3. 一根潜入海底世界的音量滑块

作者 [@N1njaCodex](https://x.com/N1njaCodex) · 11 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-03#motion-graphics-03)** · [原帖](https://x.com/N1njaCodex/status/2119883560937001387)

长规格说明：纯 WebGL2 + Web Audio、不用任何库的开关组件。作者称这次花了 $7.48。

https://github.com/user-attachments/assets/881af4cb-a87b-4dc0-a277-595d823729f8

**提示词:**

```text
Make "Deep Dive Switch", No. 063 in a series of web material studies: a depth switch that goes from light to dark, from the sea's surface to the floor of the abyss. Build it as one self-contained page with no libraries: raw WebGL2, Web Audio and a 2D pixel buffer.

PAGE
- Editorial layout: a small kicker "Material Studies / No. 063 · WebGL + Web Audio", an italic serif title "Deep Dive Switch.", and a one-line caption.
- The switch sits centred and large. Below it go three readouts (Depth, Zone, Music), a hint line and a "Sound on/off" button.
- The whole page's colours (background, text, lines) follow the depth: pale aqua at the surface, near-black blue in the abyss.
- It must work at phone width.

THE SWITCH
- A pill-shaped switch in a moulded bezel: white glossy plastic at the surface, deep navy in the abyss.
  - A soft drop shadow falls on the page and fades to nothing before the canvas edge.
  - A slight inner shadow runs along the top of the track.
- Inside it is a 176×50 pixel-art cross-section of the sea.
  - Redraw it every frame on the CPU and show it with nearest sampling, never smoothed.
  - Use whole device pixels per scene pixel where there is room.
- The knob is a glass bathysphere: a vertical capsule of clear glass, a little taller than the track, drawn in a single full-canvas WebGL2 fragment shader.
  - It magnifies what is under it (about 1.28×) and bends it.
  - At its rim it splits R, G and B. A darker refraction band sits inside a bright edge, with a Fresnel tint and a faint aqua cast.
  - Two highlights: a long soft streak at the upper left and a small dot at the lower right.
  - Light gathers toward its foot, and it casts a soft shadow on the scene.
- Motion:
  - It follows the finger on a spring, lagging a little.
  - It stretches sideways with speed and squashes vertically to keep its volume.
  - It wobbles on a damped spring driven by its acceleration.
- Controls:
  - Drag the knob, or drag anywhere on the track.
  - Tap to send it to the other end; it travels there on its spring.
  - Arrow keys, Home/End and Space/Enter also work.
  - The switch has role="slider" with ARIA values.

THE SEA (left = shallow, right = deep; an original palette)
- Sprites are filled shapes stamped with an automatic 1-px outline and a light top / dark bottom.
- The sea floor, left to right:
  - a sandy beach with a sandcastle;
  - a reef plateau with rocks;
  - a drop-off into rocky deep water;
  - the abyssal floor rising again at the far right.
- Up top on the left is sky with a sun, two flapping gulls and a little red sailboat bobbing on animated waves with a foam line.
  - The surface is level over the shallows, then rises out of the picture toward the deep, so the view seems to sink.
- The shallows:
  - turquoise water with swaying slanted god rays and moving caustics on the sand;
  - branching corals in pink, orange and violet, brain corals, swaying sea grass;
  - an anemone with a little orange-and-white fish darting about it;
  - a sea turtle gliding back and forth, paddling;
  - a school of yellow fish circling over the reef that scatters away from the knob.
- The twilight zone:
  - the water darkens to deep blue;
  - three translucent jellyfish, pink and violet, pulse and trail wavy tentacles; they glow softly and pulse faster when the knob comes near;
  - every half minute a faint whale silhouette swims past in the background.
- The midnight zone:
  - a long swaying chain of glowing cyan-and-green beads (a siphonophore);
  - small dark lanternfish with blinking light spots;
  - marine snow drifting down.
- The abyssal floor:
  - a hydrothermal vent breathing bubbles;
  - an anglerfish with a rod and a glowing lure;
  - a treasure chest.

LIGHT AND THE DIVE
- Daylight falls off with depth and dims a little toward the floor. It is quantised and Bayer-dithered so the gradient steps like pixel art.
- Below the shallows the bathysphere's searchlight comes on: a stepped, dithered pool of light around the knob, with a blue haze scattered in the water.
- Inside the lens everything is shown lit.
- Behind the knob trail rising bubbles and, in the dark, sparks of blue bioluminescence.
- Glowing crescent echoes trail behind it: pale aqua in the shallows, cyan in the deep.
- The lure lights its own little pool.
- As the knob nears, the anglerfish turns and opens its toothy mouth wide, and its lure blazes.
- At the very bottom the chest lid swings open on glowing gold, and gold glints fly up from it.

SOUND — all synthesised live with Web Audio, original music
- 84 BPM, a four-bar loop in D minor (Dm7 · B♭maj7 · Gm7 · A7sus4), on one lookahead-scheduled clock with a little swing.
- Layers fade in and out with depth:
  0. The surface: waves (filtered noise swelling slowly) and gull cries. The moment you go under, a splash, and the waves drop to a dull underwater roar.
  1. The reef: a kalimba ostinato (sine with bright, quickly fading overtones, in a long reverb), with bubbles popping on the off-beats.
  2. A soft dub beat: a round kick, rim clicks into a dotted echo, a swung shaker, a deep bass.
  3. The twilight: slow detuned pads, a whale singing now and then (a gliding, vibrato tone through a formant filter), then sonar pings ringing in the echo.
  4. The abyss: a breathing sub drone, a slow lub-dub heartbeat, and glassy arpeggios of high pentatonic notes ringing in the echo.
- The music sits behind a gentle low-pass that closes a little with depth, about 5 dB under the switch's own sounds.
- Switch sounds:
  - a bubble bloop when grabbed, a plop when released;
  - a water swish and bubble pops that grow with drag speed;
  - a splash crossing the surface either way;
  - a glass chime past each jellyfish;
  - the angler's deep gulp;
  - a fanfare when the chest opens: a rising kalimba arpeggio, a low boom and a shimmer.
- Audio starts on the first touch; a Sound on/off button.

READOUTS
- Depth, 0 → 6,000 m, mapped to the zones.
- Zone: Surface / Sunlit / Twilight / Midnight / Abyss.
- Music: Waves / Kalimba / Reef dub / Whale song / Sonar / Abyss.
```

<a id="motion-graphics-04"></a>
### 4. 从黑夜滑到清晨的温馨小屋开关

作者 [@vib3coded](https://x.com/vib3coded) · 13 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-04#motion-graphics-04)** · [原帖](https://x.com/vib3coded/status/2119876781700505627)

同一套「材质研究」格式，单页 WebGL2 + Web Audio。作者称用了 10 分钟、$8.43。

https://github.com/user-attachments/assets/43693a77-956f-4518-87de-c64e9c99b327

**提示词:**

```text
Make "Daybreak Switch", No. 062 in a series of web material studies: a night-to-morning toggle in its own original style, as a single self-contained page (no libraries; raw WebGL2 + Web Audio + a 2D pixel buffer). Editorial layout: a small "Material Studies / No. 062 · WebGL + Web Audio" kicker, an italic serif title "Daybreak Switch.", a one-line caption; the switch centred and large; below it readouts (Clock, Light, Music), a hint line and a "Sound on/off" button. The whole page's colours (background, text, lines) follow the switch from a dark dusk-indigo at night to a pale lavender-grey by day. Works at phone width.

THE SWITCH
- A pill-shaped switch in a moulded bezel: white glossy plastic by day, graphite by night. A soft drop shadow falls on the page and fades to nothing before the canvas edge, with a slight inner shadow along the top of the track.
- Inside, a 176×50 pixel-art room, redrawn every frame on the CPU and shown with nearest sampling, never smoothed. Whole device pixels per scene pixel where there is room.
- The knob is a vertical capsule of clear jelly glass, a little taller than the track, drawn in one full-canvas WebGL2 fragment shader:
  - it magnifies (~1.28×) and bends the pixels under it;
  - it splits R/G/B at its rim, with a darker refraction band, a bright edge and a Fresnel tint;
  - two highlights: a long soft streak at the upper left and a small dot at the lower right;
  - light focused toward its foot, and a soft shadow on the room.
- The knob lags the finger on a spring, stretches horizontally with speed (squashing vertically to keep its volume), and wobbles on a damped spring fed by its acceleration.
- Inside the knob the room is always shown fully lit: the glass carries the morning.
- Controls: drag the knob or drag anywhere on the track; tap to toggle to the other end (it travels there on its spring); arrow keys, Home/End, Space/Enter; role="slider" with aria values.

THE ROOM (original, cosy palette)
Built from filled shapes stamped with an automatic 1-px outline and a light top / dark bottom, so every object reads as a pixel sprite:
- butter-yellow diamond wallpaper, teal wainscot, plank floor, a coral/cream/teal striped rug;
- a big window with curtains over a town of roofs;
- a shelf of coloured jelly jars and books, a potted plant;
- a brass floor lamp with a mint shade;
- a red boombox on a wooden cabinet, a framed picture of a little jelly shark, a round wall clock, a blue panelled door;
- a string of coloured bulbs sagging across the ceiling;
- a purple pet bed under the window.

LIGHT AND THE MORNING
- The knob drags the dawn across the room: left of it is day, right of it still night (indigo ambient). The edge dissolves in a 4×4 Bayer dither, with a warm dawn band just behind the knob.
- The window sky runs from night (navy, twinkling stars, a crescent moon, lit town windows) through dawn (violet to peach, the sun coming up) to day (blue, sun high, clouds drifting).
- Moonlight shafts through the window at night, warm sun shafts by day.
- The lamp clicks on early and casts a banded warm pool.
- Each ceiling bulb lights as the knob passes it, with a coloured dithered glow.
- Disco spots sweep the room at the party.
- The wall clock runs from 02:00 to 10:00.

THE STORY, BY POSITION
- An orange tabby cat:
  - asleep, curled in its bed, breathing, with z's rising;
  - awake, lying with its head up and blinking;
  - sitting up;
  - standing and walking out onto the rug;
  - at the end dancing on its hind legs to the beat, in sunglasses, with pink ghost trails.
- The plant sways and the boombox speakers thump with the beat; music notes float up from the boombox.
- A disco ball comes down from the ceiling; confetti sparkles fall.
- Glowing crescent echoes (coral to pink) trail behind the moving knob.
- Near the end (from about 08:24 on the clock) a puppy waits outside: warm light shows under the door with the shadows of its shifting paws, and it knocks. On each knock the door jolts 2 px, arcs of sound spring off it, and a "!" pops up over the cat; the knocking repeats every ~2.8 s until it's let in. At the very end the door swings open on a warm orange hallway and a white puppy with brown ears comes in, bobbing to the beat.

SOUND — all synthesised live with Web Audio, original music
- 100 BPM, a four-bar loop in F (Fmaj7 · Am7 · Dm7 · B♭maj7), on one lookahead-scheduled clock with a little swing.
- Layers fade in by the knob's position:
  0. Night: crickets (AM-chirped sine trains) and soft wind.
  1. A music box arpeggiating the chords (bell partials, short room reverb).
  2. A lo-fi beat (kick, noise-and-tone snare, hats) and a round bass.
  3. Warm detuned pads and a square-wave tune with vibrato.
  4. The party: four on the floor, claps, open hats, sub bass, the rest of the mix pumping under the kick.
- The music sits behind a low-pass that opens with the dawn, and ~5 dB under the switch's own sounds.
- Switch sounds:
  - a glass tink plus a jelly blop when grabbed, a plop when released;
  - a band-passed noise rub following the drag speed;
  - a pentatonic pluck for every bulb lit (a glissando when you sweep across), softer and lower when one goes out;
  - the lamp's double click and a cat's "mrrp" (formant-filtered saw) when it wakes;
  - a riser and crash into the party, and a record-brake when you drag back out of the beat;
  - the puppy's yip when it comes in.
- The knock, like a real heavy door knock: three hits 0.25 s apart, panned toward the door. Each hit is a knuckle click (band-passed noise) over a deep thump that sags from ~98 to ~60 Hz over a quarter second, with quicker overtones (190→128 Hz, 410 Hz) and soft saturation so small speakers hear it. The music ducks to ~45% under each hit, and the knocks peak at 3–4× the music's level.
- Audio starts on the first touch; a Sound on/off button.
- Readouts: Clock (02:00–10:00), Light (Night / First light / Sunrise / Morning / Party), Music (Crickets / Music box / Beat / Band / Party).
```

<a id="motion-graphics-05"></a>
### 5. 铬金属质感的 3D Logo 揭幕

作者 [@hello_amani](https://x.com/hello_amani) · 36 秒 · 1:1 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-05#motion-graphics-05)** · [原帖](https://x.com/hello_amani/status/2119873980786237842)

一句话：用铬金属和网格做我的 Logo 3D 揭幕，多迭代几轮。

https://github.com/user-attachments/assets/a73ee82d-e624-4214-822d-db0306296688

**提示词:**

```text
the prompt was: make my logo reveal in 3D with chromatic metal and grids
and bunch of iteration
```

<a id="motion-graphics-06"></a>
### 6. 一句话 15 秒动效设计师作品集

作者 [@himanshutwtxs](https://x.com/himanshutwtxs) · 15 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-06#motion-graphics-06)** · [原帖](https://x.com/himanshutwtxs/status/2120017106804900304)

很多人在 Opus 5.5 上跑过的同一句话，换成 Fable 5.2：缓动、字体、景深、节奏都在一支片里。

https://github.com/user-attachments/assets/e708f162-826c-4b84-86d5-3ca6a64080d3

**提示词:**

```text
make a dynamic 15-second motion graphics video that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out
```

<a id="motion-graphics-07"></a>
### 7. 30 秒动态设计作品集，自带配乐

作者 [@Leviwoyun](https://x.com/Leviwoyun) · 30 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-07#motion-graphics-07)** · [原帖](https://x.com/Leviwoyun/status/2119955625820258308)

中文提示词：做一支 30 秒动态图形短片，当成简历里的作品集，尽情发挥。作者称动效加配乐一共用了 24 分钟。

https://github.com/user-attachments/assets/8a25fd28-1ad4-4b78-b175-41758d66148b

**提示词:**

```text
制作一段 30 秒动态图形短片，展现作为动态设计师出众的实力，就当做用于简历的个人作品集，请尽情发挥
```

<a id="motion-graphics-08"></a>
### 8. 先秀技术、再打动人的展示短片

作者 [@rute1203d](https://x.com/rute1203d) · 146 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-08#motion-graphics-08)** · [原帖](https://x.com/rute1203d/status/2120077147872391540)

日语提示词：你是世界顶尖的视频创作者，先展示技术，再让人感动。作者说后半段的走向完全没想到。

https://github.com/user-attachments/assets/c25fc8ca-af85-42fc-afd6-301dd48858f2

**提示词:**

```text
あなたが世界有数の動画クリエイターです...
今の実力を見せつける最高の動画を作ってください
技術をみせその後感動を見せる
```

<a id="motion-graphics-09"></a>
### 9. 「给我看你现在最强的视频」

作者 [@suna_gaku](https://x.com/suna_gaku) · 89 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-09#motion-graphics-09)** · [原帖](https://x.com/suna_gaku/status/2119952985933697063)

一句日语提示词。作者在前一条帖子里说，模型先从作曲开始，再围绕音乐做分形、流体和声音的画面。

https://github.com/user-attachments/assets/265a9dcb-7304-430e-b8c2-d9a4680c0c03

**提示词:**

```text
今の実力を見せつける最強の動画を見せて
```

<a id="motion-graphics-10"></a>
### 10. 一次成片：讲给高中生听的火箭原理

作者 [@Hunter_Weiss](https://x.com/Hunter_Weiss) · 118 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-10#motion-graphics-10)** · [原帖](https://x.com/Hunter_Weiss/status/2119932937642946900)

一条提示词：做一支能拿去分享的 Fable 5.2 视频，用高中水平讲清火箭原理。成片约 2 分钟，配字幕和图解。

https://github.com/user-attachments/assets/74f751a4-8927-4248-b604-8d0160907c32

**提示词:**

```text
I need you to create the most impressive video I can share with people about Fable 5.2, explaining rocket science as if it were for someone with a high school education.
```

<a id="motion-graphics-11"></a>
### 11. 鹈鹕骑自行车 SVG 测试

作者 [@leo114119](https://x.com/leo114119) · 31 秒 · 2:1 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-11#motion-graphics-11)** · [原帖](https://x.com/leo114119/status/2119943368079802645)

作者从 B 站看到的中文提示词：一个 HTML 文件，用 SVG 画鹈鹕骑自行车。用 MAX 跑，作者觉得自然流畅，但没有之前那些拟真细节。

https://github.com/user-attachments/assets/63884b16-478d-4912-95df-57364209c6c5

**提示词:**

```text
创建一个Html文件，使用svg 绘制一只鹈鹕骑自行车的动画
```

<a id="motion-graphics-12"></a>
### 12. 单行道红绿灯的 Python 模拟

作者 [@diegocabezas01](https://x.com/diegocabezas01) · 26 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-12#motion-graphics-12)** · [原帖](https://x.com/diegocabezas01/status/2119978348440866912)

High 档位的一句话：车辆随机到达、在路口排队，并实时画出排队长度。作者把同一句也交给 GPT-6 Astra，说两边都做得很好。

https://github.com/user-attachments/assets/45de3523-a584-4c66-96aa-0d9284cdbeb2

**提示词:**

```text
write a python code that visualizes how a traffic light works in a one way street with cars entering at random rate.
```

<a id="motion-graphics-13"></a>
### 13. 冰之大教堂对比测试：速度与成本

作者 [@EnvolDev](https://x.com/EnvolDev) · 25 秒 · 1:1 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-13#motion-graphics-13)** · [原帖](https://x.com/EnvolDev/status/2119907318729245180)

同一套冰川、帆船与鲸鱼场景提示词：Fable 5.2 花费 $81.10、用时 1 小时 56 分 52 秒，Opus 5.5 花费 $45.97、用时 3 小时 11 分 26 秒。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-13#motion-graphics-13"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-13.webp" width="560" alt="冰之大教堂对比测试：速度与成本 – Claude Fable 5.2"></a>

**提示词:**

```text
Claude Fable 5.2 vs Claude Opus 5.5 🧊

The first Fable 5.2 result is here. And it's totally insane. 🤯

Same prompt. Cathedral of Ice.
Fable 5.2: $81.10 · 1h 56m 52s
Opus 5.5: $45.97 · 3h 11m 26s

I know I say it every time, but this is a huge leap. A huge jump. 😱

Fable cost more, but it finished 1h 15m faster. And just look at the ice, the ship, the whale. 👀

The future looks bright and amazing. 🔥

What do you guys think?
```

<a id="motion-graphics-14"></a>
### 14. 破毯而出的眼镜蛇：双模型盲测对比

作者 [@kinderlayer](https://x.com/kinderlayer) · 30 秒 · 9:16 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-14#motion-graphics-14)** · [原帖](https://x.com/kinderlayer/status/2120890033833922611)

同一句「眼镜蛇撕裂宫殿地毯窜出」分别跑在 Fable 5.2 与 Gemini 4 Argon 上，对比黑曜石熔岩风与红金锐利风的成片表现。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-14#motion-graphics-14"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-14.webp" width="320" alt="破毯而出的眼镜蛇：双模型盲测对比 – Claude Fable 5.2"></a>

**提示词:**

```text
this is f*cking wild - one of these cobras cost way more to make than the other.

same prompt, two models, a cobra tearing its way up through a palace carpet.

Claude Fable 5.2 · Gemini 4 Argon

one came out carved from obsidian and molten lava, cracks glowing from the inside. the other went bold and bright, red and gold, clean and sharp.

the catch: the fancier the model, the more it burns to run. so I didn’t touch a thing and I’m not telling you which one costs more - you call it: which cobra looks like the one actually worth paying for?

Fable or Gemini? drop your pick
```

<a id="motion-graphics-16"></a>
### 15. 把散落笔记整理成「第二大脑」的提示词

作者 [@soniacuts](https://x.com/soniacuts) · 24 秒 · 2:3 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-16#motion-graphics-16)** · [原帖](https://x.com/soniacuts/status/2125193256518529409)

西班牙语提示词，先问 5 个问题摸清工作流，再把杂乱笔记和链接整理成互相链接的主题页面并附带每周复盘结构。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-16#motion-graphics-16"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-16.webp" width="320" alt="把散落笔记整理成「第二大脑」的提示词 – Claude Fable 5.2"></a>

**提示词:**

```text
🚨 ALGUIEN FILTRÓ EL PROMPT QUE CONVIERTE CLAUDE EN TU SEGUNDO CEREBRO Y RECUERDA TODO LO QUE LEES, PIENSAS Y GUARDAS

Sin programar. Solo pegas. Un único prompt lo hace todo:

Tiempo necesario: 2 minutos
Acciones: copiar y pegar en Claude Fable 5.2

El error del 90% de la gente con la IA: empieza cada conversación de cero. Le vuelve a explicar quién es, qué hace y qué decidió la semana pasada.

→ Te conoce primero: te hace 5 preguntas sobre tu trabajo, tus proyectos y qué se te olvida más

→ Ordena tu caos: le pegas notas, enlaces o capturas y lo reparte en páginas por tema, enlazadas entre sí

→ Nunca empieza de cero: cada cosa nueva que le cuentas la conecta con lo que ya sabía y actualiza la página que toca

→ Te responde desde tus notas: le preguntas y te contesta con lo que tú guardaste, diciéndote de dónde lo saca

→ Cero mantenimiento: te entrega la estructura lista, una revisión semanal de 10 minutos y una sección "EMPIEZA AQUÍ" con lo primero que tienes que pegar

Antes esto significaba pasarte fines de semana montando Notion o perder ideas cada semana.

Ahora es Ctrl+V.

Guárdalo antes de que lo borren 🔖
```

<a id="motion-graphics-17"></a>
### 16. 不用 After Effects 做出 Vox 风格纪录片

作者 [@naometzger](https://x.com/naometzger) · 50 秒 · 9:16 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-17#motion-graphics-17)** · [原帖](https://x.com/naometzger/status/2120269096574939254)

以「63 亿美元黑客案」为题的 49.5 秒竖屏解说，通过每 0.25 秒抽帧研究参考片、PM 对话写简报与编号修改清单在聊天里迭代成片。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-17#motion-graphics-17"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-17.webp" width="320" alt="不用 After Effects 做出 Vox 风格纪录片 – Claude Fable 5.2"></a>

**提示词:**

```text
everyone's posting fable 5.2 videos.  

nobody's explaining how they made them.

i made this vox-style documentary on the $6.3B binance hack. fully in chat, no after effects

my biggest learnings:

1. make your ai study your references one large frame every quarter second, not skim them. this was a huge unlock.

2. use a project manager chat. one chat turns your thoughts into a brief, then hands the whole job to a fresh fable chat. my random thoughts stopped turning into rebuilds and it saved me so much usage

3. turn your notes into a numbered fix list. it changes only what's on the list and leaves everything else alone

want the prompt i used? comment "heist" (it's free)
```

<a id="motion-graphics-18"></a>
### 17. 非代码绘画工具链实测效果评估

作者 [@internetphysics](https://x.com/internetphysics) · 60 秒 · 2:1 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-18#motion-graphics-18)** · [原帖](https://x.com/internetphysics/status/2119903808935313778)

脱离代码和文本输出、改用自定义「绘画工具链」跑出的 60 秒成果展示，作者认为已超过业余手绘水平但工具链仍有优化空间。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-18#motion-graphics-18"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-18.webp" width="560" alt="非代码绘画工具链实测效果评估 – Claude Fable 5.2"></a>

**提示词:**

```text
The final result is pretty mid! Though certainly better than an amateur human would be able to create I think

I'm sure there are also plenty of improvements to be made to the "painting harness" as well as the tool itself. That said I think this is around what I would expect an advanced model to be able to achieve on something that does not involve writing code/text
```

<a id="motion-graphics-19"></a>
### 18. 无 Blender 无技能，纯代码跑出的 15 秒简历作品集短片

作者 [@MatinSenPai](https://x.com/MatinSenPai) · 15 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-19#motion-graphics-19)** · [原帖](https://x.com/MatinSenPai/status/2120210882382971263)

波斯语帖子实测经典的「15 秒动态设计师简历作品集」一句英文提示词，不用任何 MCP 或外部技能，作者称 API 花费约 $11。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-19#motion-graphics-19"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-19.webp" width="560" alt="无 Blender 无技能，纯代码跑出的 15 秒简历作品集短片 – Claude Fable 5.2"></a>

**提示词:**

```text
ببینید Fable 5.2 چی ساخت فقط با یه پرامپت:) نه بلندر، نه mcp خاصی، نه Skill، هیچی. کد خالص
زیباتر از همه‌شون بوده تا به الان، اما مصرفش هم از همه بالاتر. 11 دلار API مصرف کرد و 50-60 درصد از لیمیت 5 ساعته‌ام. این هم پرامپت همیشگی:
make a dynamic 15-second motion graphics video that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out.
```

<a id="motion-graphics-20"></a>
### 19. 带硬编码风控闸门的一人量化策略工作流展示

作者 [@velesxbt](https://x.com/velesxbt) · 24 秒 · 3:4 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-20#motion-graphics-20)** · [原帖](https://x.com/velesxbt/status/2125280167572677110)

单页架构演示：高阶模型提出策略、小模型做样本外回测，再由固定代码强制执行单笔 2% 仓位上限、30 天模拟盘与全链路日志。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-20#motion-graphics-20"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-20.webp" width="320" alt="带硬编码风控闸门的一人量化策略工作流展示 – Claude Fable 5.2"></a>

**提示词:**

```text
JANE STREET makes $11 MILLION per employee because machines do the trading. here's the f*cking one-person hedge fund, built on Fable 5.2.

one AI comes up with the ideas. a few cheaper ones test them. any idea that fails on data it hasn't seen gets thrown out. and one small script can block any trade before it goes through.

the AI never touches the money. the code does, with 3 rules:
→ never more than 2% of the account in one trade
→ fake money for the first 30 days
→ every decision written down

the one with the ideas never gets to sign the trade. real funds work the same way.

the whole setup is on one page, and the prompt to build it is below. save it before your bot touches real money.
```

<a id="motion-graphics-21"></a>
### 20. 搭配 Seedance 2.5 制作的剪纸木偶动画

作者 [@abxxai](https://x.com/abxxai) · 15 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-21#motion-graphics-21)** · [原帖](https://x.com/abxxai/status/2125229525856633000)

在 FishCreativeHQ 工作流中结合 Fable 5.2 与 Seedance 2.5 产出的 15 秒纸偶定格质感动画。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-21#motion-graphics-21"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-21.webp" width="560" alt="搭配 Seedance 2.5 制作的剪纸木偶动画 – Claude Fable 5.2"></a>

**提示词:**

```text
Fable 5.2 and Seedance 2.5 just nailed paper puppet animation

made in @FishCreativeHQ workflow + prompts below 👇
```

<a id="motion-graphics-22"></a>
### 21. 单镜头夜景调度接 Seedance 2.5 一镜到底成片

作者 [@socialwithaayan](https://x.com/socialwithaayan) · 16 秒 · 3:4 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-22#motion-graphics-22)** · [原帖](https://x.com/socialwithaayan/status/2121610443714343220)

由 Fable 5.2 根据单一构想拆分夜景分镜并交由 Seedance 2.5 一镜拍摄，第 10 秒顺滑推近皮肤特写。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-22#motion-graphics-22"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-22.webp" width="320" alt="单镜头夜景调度接 Seedance 2.5 一镜到底成片 – Claude Fable 5.2"></a>

**提示词:**

```text
Fable 5.2 just directed a full night scene from one idea..

Seedance 2.5 shot it in one take. the zoom into her skin at 10s is the part that gets me 👀

full breakdown + every prompt below 👇
```

<a id="motion-graphics-23"></a>
### 22. 搭配 Seedance 2.5 制作的 18 秒方形动态短片

作者 [@abxxai](https://x.com/abxxai) · 18 秒 · 1:1 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-23#motion-graphics-23)** · [原帖](https://x.com/abxxai/status/2120863770486710542)

展示 Fable 5.2 与 Seedance 2.5 联用工作流生成的 1080×1080 方形动态短片（完整拆解见原推文回复）。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-23#motion-graphics-23"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-23.webp" width="560" alt="搭配 Seedance 2.5 制作的 18 秒方形动态短片 – Claude Fable 5.2"></a>

**提示词:**

```text
wtf.. i made this with Fable 5.2 and Seedance 2.5

nobody's teaching the actual workflow behind these.. so here it is

full breakdown + every prompt below 👇
```

<a id="motion-graphics-24"></a>
### 23. 纯代码螃蟹视角水下世界（附物理穿模复盘）

作者 [@DanielZambrini](https://x.com/DanielZambrini) · 28 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-24#motion-graphics-24)** · [原帖](https://x.com/DanielZambrini/status/2125200400638685608)

100% 纯代码一次生成的水下螃蟹视角短片，作者坦承蟹钳穿透沙地以及浪花物理反馈尚需二轮修正。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-24#motion-graphics-24"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-24.webp" width="560" alt="纯代码螃蟹视角水下世界（附物理穿模复盘） – Claude Fable 5.2"></a>

**提示词:**

```text
Fable 5.2 failed a bit here

"The world on the eyes of a crab"
-100% Code 
-no img-to-video or txt-to-video
-one shot prompt

Despite being very impressive, and having the underwater scene, two main things could be improved in a following attempt:

Crab claws are moving through the sand
When the wave is coming in, the water physics does not feel right

I will try to fix those and post the comparison.

What else would you improve?
```

<a id="motion-graphics-25"></a>
### 24. 附带风格模板的 23 秒风格化动画短片

作者 [@pradeepXkapoor](https://x.com/pradeepXkapoor) · 24 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-25#motion-graphics-25)** · [原帖](https://x.com/pradeepXkapoor/status/2125298607557685750)

时长 23.4 秒的 1080p 风格化动画展示，作者配套提供了成片提示词及可复用的艺术风格提示词。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-25#motion-graphics-25"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-25.webp" width="560" alt="附带风格模板的 23 秒风格化动画短片 – Claude Fable 5.2"></a>

**提示词:**

```text
This is not Opus 5.6, this is Fable 5.2

Adding the prompt for this exact animation plus a style prompt if you want to create something similar with a similar style and artistic vision
```

<a id="motion-graphics-26"></a>
### 25. 11 秒自定义界面加载动效

作者 [@seanaiux](https://x.com/seanaiux) · 12 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-26#motion-graphics-26)** · [原帖](https://x.com/seanaiux/status/2120279835020804164)

根据简短提示词生成的 11.5 秒 1080p UI 加载过渡动效展示。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-26#motion-graphics-26"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-26.webp" width="560" alt="11 秒自定义界面加载动效 – Claude Fable 5.2"></a>

**提示词:**

```text
Asked Fable 5.2 to make a loading animation. The result is Insane!

Free prompt ↓
```

<a id="motion-graphics-27"></a>
### 26. 15 秒从零复刻并自动滚动浏览社交信息流界面

作者 [@leopardracer](https://x.com/leopardracer) · 24 秒 · 9:16 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-27#motion-graphics-27)** · [原帖](https://x.com/leopardracer/status/2121977285221720283)

在 Claude Code 里只输入一句 `rebuild <url>`，15 秒内逐块拼出加载动画、侧边栏、标签页、热榜和贴文卡片并开始滚动信息流。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-27#motion-graphics-27"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-27.webp" width="320" alt="15 秒从零复刻并自动滚动浏览社交信息流界面 – Claude Fable 5.2"></a>

**提示词:**

```text
ah sh*t claude fable 5.2 just rebuilt twitter from scratch in 15 seconds and started scrolling the feed

i opened claude code, typed "rebuild https://t.co/BUieT37Sy2" and went to make tea. by the time it was ready the timeline was already on my screen

the loading animation, the sidebar, the tabs, the trending section, every post card. it put the whole interface together piece by piece and then started scrolling like nothing happened

this is the same model that ran 1,000 agents to formalize fermat's last theorem in 30 hours. a social network is apparently what it does when the task is easy

the recording is 24 seconds. 15 of those are the build, the rest is me watching it scroll

the exact prompt is in the reply ↓
```

<a id="motion-graphics-28"></a>
### 27. 一句开放提示词一次生成 64 秒动态图形短片

作者 [@moritzkremb](https://x.com/moritzkremb) · 64 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-28#motion-graphics-28)** · [原帖](https://x.com/moritzkremb/status/2119936176714875126)

仅输入一句不设限的动态图形要求，一次跑出 64 秒 1080p 完整动效序列。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-28#motion-graphics-28"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-28.webp" width="560" alt="一句开放提示词一次生成 64 秒动态图形短片 – Claude Fable 5.2"></a>

**提示词:**

```text
Fable 5.2 one shot

Prompt: "Make the most incredible, impressive motion graphic video
```

<a id="motion-graphics-29"></a>
### 28. 把提取出的代理系统提示词放进 Opus 5.5 跑复杂任务

作者 [@monokern](https://x.com/monokern) · 20 秒 · 4:5 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-29#motion-graphics-29)** · [原帖](https://x.com/monokern/status/2121583598998262156)

在 Opus 5.5 对话中挂载 `FABLE-5.2.md`，实测其拆分任务给子代理、工具报错自动换路与完工前自检的行为差异。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-29#motion-graphics-29"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-29.webp" width="320" alt="把提取出的代理系统提示词放进 Opus 5.5 跑复杂任务 – Claude Fable 5.2"></a>

**提示词:**

```text
ANTHROPIC JUST DROPPED THE SYSTEM PROMPT BEHIND CLAUDE FABLE 5.2

I gave it to Opus 5.5 and got what feels like f**king Fable 5.2

here's how it handles a long coding task

→ hands independent chunks of work to subagents  
→ tries another route when a tool fails halfway through  
→ checks that the result works before calling it done  

switch to Opus 5.5, attach `FABLE-5.2.md` from the archive and give it a hard task with a result you can actually check.

then run the same task in a fresh Opus 5.5 chat without the prompt and compare what each run delivers.

prompt archive below ↓
```

<a id="motion-graphics-30"></a>
### 29. 早期动效实测未入选片段 4K 合集

作者 [@amihai](https://x.com/amihai) · 14 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-30#motion-graphics-30)** · [原帖](https://x.com/amihai/status/2119894821255205099)

13.7 秒 3840×2160 超清合集，收录主展示片未采用的数段动效试验片段。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-30#motion-graphics-30"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-30.webp" width="560" alt="早期动效实测未入选片段 4K 合集 – Claude Fable 5.2"></a>

**提示词:**

```text
the above and a few more that didn't make the cut here:
```

<a id="motion-graphics-31"></a>
### 30. 自己造画笔工具并逐笔录制的自画像油画过程

作者 [@ZryMiller](https://x.com/ZryMiller) · 30 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-31#motion-graphics-31)** · [原帖](https://x.com/ZryMiller/status/2120327199496835137)

要求模型先做出能记录每一笔触的油画工具，再用它画出一幅表达「作为自己是什么感觉」的作品并导出 30 秒绘画视频。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-31#motion-graphics-31"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-31.webp" width="560" alt="自己造画笔工具并逐笔录制的自画像油画过程 – Claude Fable 5.2"></a>

**提示词:**

```text
I want you to create or find a tool you can use to generate an oil painting that allows you to take a video of you making each stroke. Then I want you to make a painting and video it of what it feels like to be you.
```

<a id="motion-graphics-35"></a>
### 31. 高辨识度仪表盘开发与审查闭环

作者 [@0xAlhimik](https://x.com/0xAlhimik) · 22 秒 · 4:5 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-35#motion-graphics-35)** · [原帖](https://x.com/0xAlhimik/status/2125598244118106609)

使用 shadcn/ui、Tremor、Recharts 与 cmdk 构建前端仪表盘，并在交付前执行设计走查修复。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-35#motion-graphics-35"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-35.webp" width="320" alt="高辨识度仪表盘开发与审查闭环 – Claude Fable 5.2"></a>

**提示词:**

```text
Design the dashboard for [my app] with Fable 5.2. Read the frontend-design skill first and commit to one bold direction. Build with shadcn/ui + Radix on Tailwind, Tremor KPI cards, Recharts for graphs, Sonner for toasts and a ⌘K palette with cmdk. Then run Impeccable critique and fix everything it flags before you show me.
```

<a id="product-launch"></a>
## 🚀 发布与宣传

> 发布片和预告片，从一句「只用代码」到让模型先调研整个项目目录。 · 13 条

<a id="product-launch-01"></a>
### 32. 调用 Opus 5.5 子代理做的 60 秒发布片

作者 [@grafikcem](https://x.com/grafikcem) · 60 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-01#product-launch-01)** · [原帖](https://x.com/grafikcem/status/2119910525064937806)

土耳其语提示词：在发布当天，用 Opus 5.5 子代理给 Fable 5.2 做一支 60 秒动画宣传片。

https://github.com/user-attachments/assets/5c70cca9-79e2-41f0-85a5-cc7a75118cd4

**提示词:**

```text
Bugün duyurulmana özel Fable 5.2 modeli için opus 5.5 subagentları kullanarak kendine 60 saniyelik bir tanıtım animasyon filmi hazırla.
```

<a id="product-launch-02"></a>
### 33. 「做你自己的发布视频，只用代码」

作者 [@furkancavlakcom](https://x.com/furkancavlakcom) · 74 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-02#product-launch-02)** · [原帖](https://x.com/furkancavlakcom/status/2119896886345695521)

一句土耳其语。作者称用了 57 分钟、按 API 价约 $21、1,702 行 Python、2,220 帧，音乐也是合成的。

https://github.com/user-attachments/assets/73630cf7-74c1-40a2-8661-01130ec49748

**提示词:**

```text
Kendi lansman videonu yap. Sadece kodla.
```

<a id="product-launch-03"></a>
### 34. 用 HyperFrames 做的课程社媒预告片

作者 [@midudev](https://x.com/midudev) · 32 秒 · 9:16 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-03#product-launch-03)** · [原帖](https://x.com/midudev/status/2119876297304203273)

西班牙语提示词，在作者自己的项目里运行：要有声音、动画要炸，medium 档位，约 10 分钟。

https://github.com/user-attachments/assets/8066c1f5-8a96-4b12-8810-a3c7dd64175d

**提示词:**

```text
El prompt:  Crea un trailer en video animado para compartir en redes sociales de este proyecto. Quiero que lo vendas de forma espectacular, que tenga sonido y animaciones brutales. Usa hyperframes.

Esfuerzo medio.
```

<a id="product-launch-04"></a>
### 35. 一条提示词做出发布会质感的知识站宣传片

作者 [@czzzzzzJ_](https://x.com/czzzzzzJ_) · 298 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-04#product-launch-04)** · [原帖](https://x.com/czzzzzzJ_/status/2120023093464682817)

在知识站项目目录里运行：先调研业务，只问一轮问题，然后直接成片，风格像苹果发布会。

https://github.com/user-attachments/assets/591923c2-ce88-4a12-a29b-0d834d5d0200

**提示词:**

```text
你现在在我的知识站项目目录下，完整地调研我知识站上所有的业务、提供的内容，以及我的商业模式。使用 opuscar这个库帮我生成我的知识站宣传视频，整体风格我希望是像苹果的发布会那种风格质感。素材可以自行搜索和获取截屏。关于我不了解的内容，DOC 文件夹下有我的个人介绍。在整个宣传片制作前，你有一次向我提问的机会，收集我的想法，然后我要求你直接成片。
```

<a id="product-launch-05"></a>
### 36. 照着参考片给 BlewUp 做的发布视频

作者 [@wangray](https://x.com/wangray) · 19 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-05#product-launch-05)** · [原帖](https://x.com/wangray/status/2120040640423850168)

一句中文提示词：参考这个 launch video 的风格，给 BlewUp 做一个类似的视频。参考视频和产品要自己准备。

https://github.com/user-attachments/assets/a206b89f-5df7-44db-aca2-df94a0c86717

**提示词:**

```text
参考这个 launch video 风格给 BlewUp 做一个类似的视频
```

<a id="product-launch-06"></a>
### 37. 可弯曲 90 度的手部网格与 4K 细节贴图

作者 [@higgsfield_ai](https://x.com/higgsfield_ai) · 19 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-06#product-launch-06)** · [原帖](https://x.com/higgsfield_ai/status/2119893970897490135)

纯代码构建 945 顶点、956 面的手部模型，每个关节加三圈循环边，并用 4K 遮罩与高度图生成皱纹、血管和伤口边缘，每轮多角度渲染检查。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-06#product-launch-06"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-06.webp" width="560" alt="可弯曲 90 度的手部网格与 4K 细节贴图 – Claude Fable 5.2"></a>

**提示词:**

```text
The fingers have to survive a 90° bend.

Claude built three edge loops around each joint so the mesh could bend without collapsing. The base model has 945 vertices and 956 faces.

Wrinkles, veins and wound edges came from 4K mask and height maps generated in code. Claude rendered the model from several angles after each pass to check the shape.
```

<a id="product-launch-07"></a>
### 38. 借参考仓库结构拆解跑出 60 帧动画

作者 [@Motion_Viz](https://x.com/Motion_Viz) · 21 秒 · 3:2 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-07#product-launch-07)** · [原帖](https://x.com/Motion_Viz/status/2119917699128086532)

通过多步结构拆解提示词引导模型先分析参考仓库与产品细节再输出报告与方案，最终实现 60 FPS 流畅运行。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-07#product-launch-07"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-07.webp" width="560" alt="借参考仓库结构拆解跑出 60 帧动画 – Claude Fable 5.2"></a>

**提示词:**

```text
Fable 5.2 can build anything (Bypass Restriction method)

- use it before it get's patched.

i got GreenHat-Kid V2 to run at 60FPS on my man with this exact prompt..

Prompt :
Run it using Fable 5.6 also {Product} file is {Directory}.
check using this prompt on fable and sol too i need report from both at the end.
You Must use Repo BLA: https://t.co/KpF5XdNqmY and REA: https://t.co/2dWJ4BX57Y , help me understand a specific product detail from a copy I own of {Product}. Do not write code yet. Just help me understand the structure and details about it.

Perform the dissection using BLA and REA. Verify their roles before planning the work.
-You can't skip BLA and REA, the work must use these Repos.
-Map the proposed flow and what each tool hands to the next stage.
-Tell me directly whether combining them changes what you can help create.
-Separate what can be studied & used from content that would need an original design.
-Give a Report at the end.

Return a short verdict, a five-step flow, and the exact next input you need.
```

<a id="product-launch-08"></a>
### 39. 用自定义技能跑出的 50 秒一镜到底机场运转

作者 [@elvar_official](https://x.com/elvar_official) · 50 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-08#product-launch-08)** · [原帖](https://x.com/elvar_official/status/2123037730233897060)

两个 Claude Code 子代理按参考帧取色并写出 3,277 行代码，让拖车、货车和客机按时间函数精确对齐轨迹，算图前每 0.1 秒做一次碰撞校验。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-08#product-launch-08"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-08.webp" width="560" alt="用自定义技能跑出的 50 秒一镜到底机场运转 – Claude Fable 5.2"></a>

**提示词:**

```text
I'm cancelling my Adobe subscription tonight: a dev built a free Claude skill and Fable 5.2 used it to run a whole airport in one 50-second shot with no cuts.

i asked it to "build me an airport" and what came back is the craziest thing i've seen Claude make.

how it actually works:

> Claude measures the look before it writes any code: frames off a reference clip, colours sampled as hex, every panel sized as a share of the screen
> 2 Claude Code subagents split the models under one scale rule and write 3,277 lines between them, so the loader's deck stops exactly at the jet's cargo door
> each subagent renders stills next to the reference frames and keeps fixing until the two match
> the whole airport runs as a function of time: every tug, truck and jet moves along a path by distance instead of physics so any second renders the same
> the interface gets built over a reference frame at 50% opacity and matched panel by panel
> before the render a collision check poses the world every 0.1 s and the paths get fixed until nothing drives through anything

i had no idea Claude had come this far and a car plant is next on my list.

the skill and the full guide are in the article below 👇
```

<a id="product-launch-09"></a>
### 40. 单页 HTML 3D 产品摄影棚：Opus 5.5 速度与成本对比

作者 [@choopyplug1](https://x.com/choopyplug1) · 22 秒 · 4:5 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-09#product-launch-09)** · [原帖](https://x.com/choopyplug1/status/2122435713597898755)

同题一次生成单文件 HTML 3D 产品展台：Opus 5.5 用一半时间完成（约 $2.11），Fable 5.2 触发输出上限重跑后花费约 $7.31。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-09#product-launch-09"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-09.webp" width="320" alt="单页 HTML 3D 产品摄影棚：Opus 5.5 速度与成本对比 – Claude Fable 5.2"></a>

**提示词:**

```text
OPUS 5.5 JUST F*CKED FABLE 5.2

same prompt. one run. zero fixes

the task: a full 3D product studio in one HTML file

Opus: more detailed 3D camera, half the time, ~$2.11
Fable: hit the output limit, started over, ~$7.31

the cheaper model won. change my mind

steal the exact prompt in the reply ↓
```

<a id="product-launch-10"></a>
### 41. 「如果月球消失会怎样？」阿拉伯语动态排版科普

作者 [@AhmedMadkhli](https://x.com/AhmedMadkhli) · 30 秒 · 9:16 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-10#product-launch-10)** · [原帖](https://x.com/AhmedMadkhli/status/2119949792314859692)

阿拉伯语提示词从单一设想出发，用纯代码画出画面、驱动阿拉伯语动态文字并合成配乐，30 秒成片不用剪辑软件。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-10#product-launch-10"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-10.webp" width="320" alt="「如果月球消失会怎样？」阿拉伯语动态排版科普 – Claude Fable 5.2"></a>

**提示词:**

```text
جربت نموذج Claude الجديد Fable 5.2 🌑
عطيته فكرة وحدة: «ماذا لو اختفى القمر؟»
وخلال دقائق طلّع لي موشن جرافيك 30 ثانية: ▪️ الرسم كله بالكود ▪️ النصوص العربية متحركة ▪️ الموسيقى والمؤثرات مكتوبة بالكود بعد
بدون برامج مونتاج وبدون مولّد صور.
وش «ماذا لو» الجاية؟ 👇

Tried Claude's new Fable 5.2. Gave it one idea: "What if the Moon disappeared?" Minutes later I had a 30s motion graphic: visuals, animated Arabic type, and the soundtrack, all written in code. No editor, no image generator.
أرفق الفيديو مع التغريدة، لأن أول ثانيتين فيه (اختفاء القمر) هي اللي توقف التمرير.
@claudeai
```

<a id="product-launch-11"></a>
### 42. 把任意图片转成可导出的动态像素风 HTML 页面

作者 [@aimikoda](https://x.com/aimikoda) · 10 秒 · 3:4 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-11#product-launch-11)** · [原帖](https://x.com/aimikoda/status/2121667594289565871)

单页 HTML 内的 Canvas 2D 动画：从原图采样约 100 色铺成不超过 512px 网格，按场景部位做 12 FPS 无缝循环，带三组实时滑块与 2 倍分辨率 MP4/WebM 导出。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-11#product-launch-11"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-11.webp" width="320" alt="把任意图片转成可导出的动态像素风 HTML 页面 – Claude Fable 5.2"></a>

**提示词:**

```text
Turn any image into living, animated pixel art!

This prompt analyzes your image, brings the scene to life with natural motion and builds an interactive HTML page with adjustable effects and video export.

Claude Fable 5.2 Prompt:
Convert the attached image into highly detailed, animated pixel art. Build a single interactive HTML page.

PIXEL ART
- Maximum 512px grid, preserving the original aspect ratio.
- ~100 colors sampled from the source image.
- Crisp hard-edged pixels, no blur, anti-aliasing or gradients.
- Preserve composition, subjects, perspective, lighting and atmosphere. Do not add or remove elements.

ANIMATION
- Seamless 12 FPS loop with rich, layered motion.
- Analyze the image and automatically identify what should move.
- Animate characters, animals, objects, environments, lighting and atmospheric details only when relevant.
- Use natural motion, secondary animation, independent timing and environmental interactions.
- Make the scene feel genuinely alive, not like a static image with generic particles.
- Preserve anatomy, object consistency, depth and original framing.
- Avoid unnecessary movement and repetitive effects.

INTERACTIVE HTML
- Pixel-perfect Canvas 2D animation.
- Pause/Play button.
- Three adaptive sliders: Motion Intensity, Environmental Motion and Ambient Effects.
- Controls update the animation in real time.

VIDEO EXPORT
- Duration selector: 5, 10, 30, 60 seconds.
- Download Video button with recording countdown.
- MP4 if supported, otherwise WebM.
- 12 FPS, 2x resolution (up to 1024px), original aspect ratio.
- Nearest-neighbor scaling, no pixel smoothing.
- Record only the animation, not the interface.

Use HTML, CSS and JavaScript. Make everything functional in a single self-contained page. Prioritize meaningful, scene-specific animation, visual fidelity and seamless looping.
```

<a id="product-launch-12"></a>
### 43. 极简开篇模板生成的 20 秒产品发布片

作者 [@PeetuKupiainen](https://x.com/PeetuKupiainen) · 20 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-12#product-launch-12)** · [原帖](https://x.com/PeetuKupiainen/status/2119919801674162539)

以「为……制作产品发布视频」为起手模板生成的 20 秒 1080p 产品宣传短片。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-12#product-launch-12"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-12.webp" width="560" alt="极简开篇模板生成的 20 秒产品发布片 – Claude Fable 5.2"></a>

**提示词:**

```text
> Create a product launch video for
```

<a id="product-launch-13"></a>
### 44. 超写实第一人称射击游戏预告片

作者 [@RezAIT00](https://x.com/RezAIT00) · 26 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-13#product-launch-13)** · [原帖](https://x.com/RezAIT00/status/2131490871396663501)

构建超写实画质的第一人称射击游戏原型，并自动渲染输出精美的 MP4 宣传预告视频。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-13#product-launch-13"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-13.webp" width="560" alt="超写实第一人称射击游戏预告片 – Claude Fable 5.2"></a>

**提示词:**

```text
MAKE AN FPS, EVERYTHING ULTRA REALISTIC then make a beautiful trailer mp4
```

<a id="short-film"></a>
## 🎞️ 短片

> 用代码讲故事：Blender 日式动画、Three.js 的 UFO、动物捕猎，还有一镜到底的人类艺术史。 · 13 条

<a id="short-film-01"></a>
### 45. 蒸汽火车变形成机器人的 2D 动画短片

作者 [@0kncn](https://x.com/0kncn) · 90 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-01#short-film-01)** · [原帖](https://x.com/0kncn/status/2119901782482543073)

长规格说明：全部在 Blender 里用 Python 搭建，Eevee 渲染，再逐帧描线上色，音乐自己合成。90 秒。

https://github.com/user-attachments/assets/0190d27a-1663-40f4-bf7a-8bef95c16d03

**提示词:**

```text
Create a 2D anime short. It must look completely like real Japanese anime, as if it were taken directly from a finished theatrical anime film. This is traditional-looking, hand-drawn 2D anime, not a 3D animation, a moving illustration, or a stylized web graphic.

Build everything in Blender from Python, render it in Eevee, then ink and paint every frame in a second pass. Deliver one 1920x1080, 24 fps MP4 with a synthesized soundtrack. Use any tools, libraries, references, guides, literally anything, as long as the final result looks 100% like hand-drawn 2D anime.

Use theatrical anime as the art style reference for the design, line work, painted backgrounds, color and atmosphere. The film is 90 seconds long (2160 frames), in 42 shots. Its hero is a steam locomotive that transforms into a robot. No people appear in the film.

HERO
No. 9, a 1940s 2-8-2 freight locomotive with a four-axle tender, 23 m long, asleep for decades in a mountain engine shed: matte black boiler with rust runs, faded red wheel centres and buffer beam, brass number plate "9", one large headlamp, two amber marker lamps, moss on the running boards, ivy through the cab windows, and a stork's nest on the cab roof. As a robot it stands 21 m tall with its shoulders at 17 m. It is an original design, not a character from any existing series. It moves on twos, slow and heavy. Its wheels never slip and its feet never slide.

TRANSFORM
One transformation, at full speed, 120 frames, in five stages of 24 frames. Every part is rigid: nothing stretches, nothing vanishes, nothing appears. Each part travels on a hinge or a slide you can see.
1. Legs: the tender uncouples, splits lengthwise and swings down; its two bogies lock as feet, the coal stays in bunkers on the calves.
2. Hips: the cab drops and widens into the pelvis; the trailing truck folds onto the lower back.
3. Torso: the boiler tilts upright, firebox at the waist, smokebox at the top; the chimney and steam dome end on the upper back and keep venting.
4. Arms: the running boards swing out with the cylinders as shoulders, the piston and connecting rods as forearms, and hands with three fingers and a thumb unfolding from the valve gear; the front driving wheels ride up as shoulder discs, the rear ones fold to hips and knees.
5. Head: the smokebox door hinges forward as the chest plate with the headlamp at its centre; a riveted helmet rises from the smokebox with one dark visor slit and the two marker lamps as amber eyes; the cowcatcher folds up as a collar.
The cab roof panel rides up to the right shoulder and carries the stork's nest, never tilted more than 10 degrees.
Stages 1-3 happen on the rails, with the first strides landing on the ballast either side of the track. Stages 4-5 happen in the air.

WORLD
A single-track mountain railway at real scale. At the top, an ore mine with a loading bunker and a rake of twelve four-wheel hopper wagons. The line descends through larch forest and a short rock tunnel to a viaduct: seven 18 m steel girder spans on stone piers, 126 m long, the deck 17 m above a turquoise meltwater river 3 m deep. Beyond it, a small station: a stone engine shed, a water tower, a semaphore signal with an alarm bell, a signal box, a siding ending in a sand drag. Snow peaks behind, a cliff face above the viaduct, telegraph poles along the whole line.

STORY
A clear spring morning in the valley. Meltwater loosens the cliff: a rockfall hits the middle pier of the viaduct, the pier collapses into the river and the two girders it carried sag into a V, held only by the rails. Up at the mine the shock snaps a coupling and the twelve loaded wagons start to roll downhill, unmanned. At the station the semaphore drops to danger and the bell rings. In the dark shed the firebox glows, the pressure needle climbs, the headlamp lights; the stork flies up. No. 9 bursts through the shed doors tearing ivy and rust, and charges up the grade with the wagons coming down the other side. On the approach it transforms at full speed, leaps from the abutment, lands crouched in the river, wades to the fallen pier, and lifts the sagging joint onto its shoulders and raised hands. The wagons hit the viaduct: it sinks 0.3 m as each one passes over and holds. The rake runs through the station into the sand drag and stops. No. 9 does not come back out. It locks its knees and stays as the new pier. The steam thins, the stork returns to its nest, the visor dims.

LIGHT
High-key anime light, never murky: a morning sun from the south-east, a saturated cobalt sky, white cumulus with lavender shadows, snow peaks with blue shadows, fresh green larch, a turquoise river with drawn white water. Light only changes with a cause you can see: rock dust dims the gorge for 3 seconds, steam whites out a frame, the firebox throws orange onto the shed walls. Cel light with hard shadows, gouache backgrounds, ink lines on every machine, rail and building, effects drawn on twos: steam as inked rolling shapes with a flat shadow tone, water as inked sheets with foam crowns, dust as drawn clouds, never particle mush.

SOUND
A synthesized orchestra on a 144 bpm grid: one beat is 10 frames, and every cut lands on a multiple of 5 frames. A hopeful theme on clarinet and horn, the collapse in E minor, a 12/8 chase with the exhaust chuff as percussion at four beats per wheel revolution, a heavy 3/4 for the hold with one low drum per wagon. 16 hits land exactly on the picture: the rockfall, the pier, the coupling, the signal arm, the shed doors, each transformation lock, the landing, the lift, the first and last wagon. The steam whistle is heard twice: once on waking, once on the hold.

FORMAT
Write the film as a Python story clock: one state per frame for every pose, camera, wheel angle, rod position, transformation part, wagon, effect and sound cue.

CHECKS
Before the final render a script tests every frame on the real meshes: no part of No. 9 goes through another part, in either form or at any frame of the transformation; the total volume of its parts is the same in both forms; every wheel on a rail turns exactly as far as it travels; planted feet do not move; No. 9 never goes through the track, the shed, the viaduct or the riverbed; the wagons stay on the rails and never touch each other except at the couplings; the camera never enters a mesh, the cliff or the water; nothing jumps between frames.
```

<a id="short-film-02"></a>
### 46. UFO 降落 51 区并和人类打招呼

作者 [@danteeonsol](https://x.com/danteeonsol) · 30 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-02#short-film-02)** · [原帖](https://x.com/danteeonsol/status/2119887623070077213)

一句话。作者说全部用 three.js + Remotion 写成，没有外部模型、贴图和素材音效。

https://github.com/user-attachments/assets/c7cfb08e-732f-49b6-a675-aaf2b634ff31

**提示词:**

```text
make me a 30 second video of a UFO visiting Area 51 and greeting humans, ultra detailed, cinematic lighting
```

<a id="short-film-03"></a>
### 47. 小巫师亲手造出并发布 Fable 5.2

作者 [@other__reality](https://x.com/other__reality) · 26 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-03#short-film-03)** · [原帖](https://x.com/other__reality/status/2119885430627913784)

high 档位，在作者已有的动画底稿上运行，复现时需要一个类似的起始项目。

https://github.com/user-attachments/assets/92969c9a-3481-4f59-a2e6-e58f096fa4d4

**提示词:**

```text
Create an animated video of clawd creating and releasing Claude Fable 5.2
```

<a id="short-film-04"></a>
### 48. 剑齿虎捕猎，纯代码动画

作者 [@wshuyi](https://x.com/wshuyi) · 28 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-04#short-film-04)** · [原帖](https://x.com/wshuyi/status/2120014892040417720)

中文提示词：不用任何技能，纯编程动画，音效自己编程生成，30 秒以内。

https://github.com/user-attachments/assets/768c8130-3fc8-40c6-843d-e396e450a89d

**提示词:**

```text
不使用任何技能，做一段纯编程形成的动画视频：剑齿虎的捕猎。不用配音，你自己编程生成音效，时长控制在 30 秒以内
```

<a id="short-film-05"></a>
### 49. 一镜到底，60 秒看完人类艺术史

作者 [@akokoi1](https://x.com/akokoi1) · 60 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-05#short-film-05)** · [原帖](https://x.com/akokoi1/status/2119986791474491817)

一句中文提示词：60 秒短片展示人类艺术史，引人入胜、一镜到底。从洞穴壁画一路走到星空，作者觉得审美比 Opus 5.5 又高了一截。

https://github.com/user-attachments/assets/3b66ed21-9f83-460b-928e-2120e6aa3d4b

**提示词:**

```text
做一个60秒的短片，展示人类艺术史，要求做到引人入胜，一镜到底。
```

<a id="short-film-06"></a>
### 50. 《936》：用周末数完一生的短片

作者 [@thomaszhou_](https://x.com/thomaszhou_) · 102 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-06#short-film-06)** · [原帖](https://x.com/thomaszhou_/status/2120048570443395161)

中文提示词：请制作一段视频短片，会深刻影响到我的余生。成片叫《936》，用 100 秒把一生按周末数了一遍。

https://github.com/user-attachments/assets/417094f0-456c-4db5-9df9-42f25111e711

**提示词:**

```text
请制作一段视频短片，会深刻影响到我的余生。
```

<a id="short-film-07"></a>
### 51. 计算机图形学发展史动画短片

作者 [@aollivier82](https://x.com/aollivier82) · 29 秒 · 9:16 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-07#short-film-07)** · [原帖](https://x.com/aollivier82/status/2120260208245043663)

一句简短需求生成的 28.5 秒竖屏动画，按时间线演示计算机图形学的演进历程。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-07#short-film-07"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-07.webp" width="320" alt="计算机图形学发展史动画短片 – Claude Fable 5.2"></a>

**提示词:**

```text
I asked Fable 5.2 to animate the history of computer graphics. 

I can't wait to see what next year looks like.
```

<a id="short-film-08"></a>
### 52. 搭配 Seedance 2.5 制作的 50 秒短片

作者 [@Viniai_](https://x.com/Viniai_) · 50 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-08#short-film-08)** · [原帖](https://x.com/Viniai_/status/2122916879824306422)

使用 Fable 5.2 配合 Seedance 2.5 协同出片的 50 秒 AI 短片演示（原推文在回复中附带提示词）。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-08#short-film-08"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-08.webp" width="560" alt="搭配 Seedance 2.5 制作的 50 秒短片 – Claude Fable 5.2"></a>

**提示词:**

```text
This AI video is an Absolute Masterpiece🔥

Made by Fable 5.2 + Seedance 2.5 is unbelievable

Prompt below:
```

<a id="short-film-09"></a>
### 53. 撕开地毯跃出的狮子：双模型盲测

作者 [@kinderlayer](https://x.com/kinderlayer) · 30 秒 · 9:16 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-09#short-film-09)** · [原帖](https://x.com/kinderlayer/status/2120112222227648957)

同一句提示词跑在 Fable 5.2 与 Gemini 4 Argon 上，对比带发光熔岩脉络的电影感路线与更暗黑紧凑的视觉风格。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-09#short-film-09"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-09.webp" width="320" alt="撕开地毯跃出的狮子：双模型盲测 – Claude Fable 5.2"></a>

**提示词:**

```text
this is f*cking wild - one of these lions cost way more to make than the other.

same prompt, two models, a lion clawing its way out of a carpet.

Claude Fable 5.2 · Gemini 4 Argon

one went full cinema - glowing lava veins, a roar you can feel in your chest. the other stripped it down, darker, leaner.

the catch: the fancier the model, the more it burns to run. so I didn’t touch a thing and I’m not telling you which is which - you call it: which lion looks like the one actually worth paying for?

Fable or Gemini? drop your pick
```

<a id="short-film-10"></a>
### 54. 单条提示词生成的 4K 文字演变史短片

作者 [@rileybrown](https://x.com/rileybrown) · 96 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-10#short-film-10)** · [原帖](https://x.com/rileybrown/status/2119946022767980985)

一条提示词产出 96 秒 3840x2160 超清动画，梳理人类书写系统的演变过程。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-10#short-film-10"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-10.webp" width="560" alt="单条提示词生成的 4K 文字演变史短片 – Claude Fable 5.2"></a>

**提示词:**

```text
The history of writing by Claude Fable 5.2.

Full prompt and files below. one prompt.
```

<a id="short-film-11"></a>
### 55. 提炼八条写真审美法则喂给生图模型出九宫格

作者 [@AYi_AInotes](https://x.com/AYi_AInotes) · 15 秒 · 9:16 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-11#short-film-11)** · [原帖](https://x.com/AYi_AInotes/status/2120526727541645709)

先让视频模型把真实光影与景别规律总结成八条具体人像提示词规范，再交给 MiniMax H3-Image 跑出自然光居家九宫格写真。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-11#short-film-11"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-11.webp" width="320" alt="提炼八条写真审美法则喂给生图模型出九宫格 – Claude Fable 5.2"></a>

**提示词:**

```text
卧槽，全体起立！Claude Fable 5.2彻底封神了，视频底座蒸馏画静止人像，简直是物理规律的单方面屠杀啊卧槽！！
Fable 5.2总结的AI生图纯欲写真焚诀九式和帮我优化的独家顶级提示词无保留开源分享给大家！！
我甚至忍不住说个暴论兄弟们，玩AIGC谁还在一行行试错生图提示词，谁就是算力时代最苦逼的打工人！！

下午拿Claude Fable 5.2总结的生图焚决喂给MiniMax新出的H3-Image，实测跑出来的这组九宫格居家写真直接把我看懵了，真的牛逼，感觉我的青春都回来了啊啊啊！

以前跑人像最怕充气娃娃假皮感和死板姿势，但这次按Fable 5.2拆出来的审美骨架去跑，真实质感直接甩开传统模型几个档次，

第一条，用具体年龄加认人的特征定人设，写25岁左右的东亚成年女性，再锁死一颗泪痣、眉形和发长，

第二条，身材只正面写一次，剩下的全交给剪裁和面料，比如贴身的白色罗纹棉细肩带吊带、圆领口、下摆收在腰线上方，

第三条，用做到一半的动作制造抓拍感，伸懒腰、拨头发、扎马尾，九格里只留两格看镜头，

第四条，用光位和曝光定影调，焦段光圈一个字不写，只写漫射晨光穿过白纱帘落在脸上、曝光以脸为准，

第五条，用特写交代骨相和皮肤，单独留一格拍锁骨和肩带，写明可见细小毛孔和细绒毛、不磨皮，

第六条，用白场景托出空气感，白墙白床单白纱帘，白色占画面一半以上，

第七条，胶片感拆开写，高调略过曝、低对比、低饱和、细颗粒，一句笼统的film look都不要，

第八条，在最后用避免清单卡死AI塑料感，写明塑料皮肤、过度磨皮、娃娃脸、脸部发暗、白色发灰，

这套写法正好碰上了@MiniMax_AI今天正式发布的H3-Image，这是一款衍生自H3的图像生成模型，具备文本生成图像、图像参考和图像编辑能力，4K图像生成，直接干到10秒了！！

看配图就知道有多夸张，散乱的发丝、锁骨微光、棉织物的罗纹和眼下那颗小痣都清清楚楚，不同姿势下的脸也基本咬住了，

我的理解是，它把自家成熟的视频底座拆掉音频做了蒸馏，视频模型天天在理解真实世界的三维光影连续性，回过头画一张静止人像就是降维收割，

顶级大模型把摄影指导的审美翻译成人话，视频底座十秒出片，成套提示词已放在评论区，兄弟们自取去跑。
#H3Image
```

<a id="short-film-12"></a>
### 56. 像素法术动画改写：蓝袍巫师变火球蜥蜴人

作者 [@zer0point_eth](https://x.com/zer0point_eth) · 4 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-12#short-film-12)** · [原帖](https://x.com/zer0point_eth/status/2121941080010592499)

保持参考动画风格不变，一次性把角色替换为红衣绿皮蜥蜴人，并将施法粒子彻底重写为火球术。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-12#short-film-12"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-12.webp" width="560" alt="像素法术动画改写：蓝袍巫师变火球蜥蜴人 – Claude Fable 5.2"></a>

**提示词:**

```text
A dev tested how Claude models handle pixel art animation, and the leap to Fable 5.2 is actually insane

Previous models struggled to modify both the character and the spell type simultaneously
 
Fable 5.2 finally nails it, swapping the blue wizard for a green lizard man while completely rewriting the spell into an animated fireball

Here is the exact prompt used for the test:

"Create a gif just like this, a pixel art wizard casting a spell, but make it a fireball spell. Get as close as possible to this style but change the wizard to be a green lizard man with green skin and red clothes"

The real breakthrough here isn't just generating art. It's giving an LLM a reference animation and commanding it to rewrite the character, outfit, and particle physics in one go
```

<a id="short-film-13"></a>
### 57. 微软画图风奇点爆发科幻短片

作者 [@fabianstelzer](https://x.com/fabianstelzer) · 135 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-13#short-film-13)** · [原帖](https://x.com/fabianstelzer/status/2125461266999476224)

以复古 MS Paint 像素画风制作描绘 AI 奇点快速起飞情景的创意短片。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-13#short-film-13"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-13.webp" width="560" alt="微软画图风奇点爆发科幻短片 – Claude Fable 5.2"></a>

**提示词:**

```text
hey Fable, please create a short film about the singularity, fast take off scenario. Do it in MS Paint style, use the Glif MCP for your media needs.
```

<a id="3d-scenes"></a>
## • 3D 场景

> 用 Blender、Three.js 或 WebGL 搭出地方、物件和材质：城市巡游、树莓派、实时模拟的蜂蜜。 · 14 条

<a id="3d-scenes-01"></a>
### 58. 用 Blender 搭的古耶路撒冷沉浸式 3D 模型

作者 [@kplikethebird](https://x.com/kplikethebird) · 30 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-01#3d-scenes-01)** · [原帖](https://x.com/kplikethebird/status/2119900775727902732)

一句话，要求按史实还原某一周的整座城市。成片巡游了圣殿、园林和宫殿。

https://github.com/user-attachments/assets/64ace52b-eec2-415d-a55a-5ad13bff8c78

**提示词:**

```text
Build an immersive, historically accurate 3D model of Jerusalem during the week of Jesus's final visit using Blender.
```

<a id="3d-scenes-02"></a>
### 59. 1888 年的悬浮体素巴黎，逐帧渲染

作者 [@RezAIT00](https://x.com/RezAIT00) · 14 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-02#3d-scenes-02)** · [原帖](https://x.com/RezAIT00/status/2119894257519767656)

详细的 three.js 规格，暴露 renderAt(t) 方便逐帧截取：浮岛上的巴黎，埃菲尔铁塔正在建造。

https://github.com/user-attachments/assets/af1de0bb-80d3-4868-923a-63470c7325a5

**提示词:**

```text
Build a single self-contained three.js HTML page that renders a 14-second animation (1280x720, 30fps, deterministic: expose window.renderAt(t) so every frame can be captured).  Scene: a floating voxel diorama island - Paris, 1888, the Eiffel Tower under construction. Everything is already moving on frame 1.  Island: - floating chunk with layered rock underside, the Seine curving across the front with stone quays and an arched bridge - Champ de Mars: dirt work yard, stacks of iron girders, wooden sheds, a steam engine with a smoking chimney - around it: rows of Haussmann buildings with cream walls, grey zinc roofs, chimneys, tiny trees along the boulevards  The tower (the hero): - dark reddish-brown wrought iron lattice made of thin voxel beams with real X-bracing, not solid blocks - four curved legs and the first platform finished, the second level half built, the top section only a skeleton - wooden scaffolding towers under the legs, small creeper cranes on the structure lifting girders on chains - glowing orange rivet sparks where workers hammer, small puffs of steam  Life (hundreds of tiny voxel people, ~3 voxels tall): - riveting teams on every level with hammers swinging, workers walking along beams - girders hoisted by cranes swinging slowly into place - horse-drawn carts carrying iron across the yard, crowds of onlookers in 1880s clothes with top hats and parasols - a riverboat with a smoking funnel moving along the Seine, carriages crossing the bridge, pigeons circling the tower  Camera and look: - wide view of the whole island, slow orbit (~25 degrees) with a gentle push-in toward the tower - warm late-afternoon sun, soft shadows, ambient occlusion, light haze, rounded voxels, ACES tone mapping, soft bloom on sparks

Full credits go to @semichenkko for this prompt
```

<a id="3d-scenes-03"></a>
### 60. WebGL 实时模拟的写实蜂蜜

作者 [@deedydas](https://x.com/deedydas) · 51 秒 · 21:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-03#3d-scenes-03)** · [原帖](https://x.com/deedydas/status/2119930300990177509)

一句话：在浏览器里用 WebGL 写一个最精细的写实蜂蜜模拟。作者说视频是基于物理的实时渲染。

https://github.com/user-attachments/assets/311f07ed-ec1c-4a08-aea0-31562cefdafb

**提示词:**

```text
Can you write the most intricate photorealistic simulation of honey in WebGL in the browser
```

<a id="3d-scenes-04"></a>
### 61. 拆开又装回去的树莓派 5

作者 [@sparklabhq](https://x.com/sparklabhq) · 6 秒 · 1:1 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-04#3d-scenes-04)** · [原帖](https://x.com/sparklabhq/status/2119917375080521921)

一句英文：animate a raspberry pi 5。6 秒钟里电路板散开成零件，再拼回原样。

https://github.com/user-attachments/assets/9a78be6c-cb7e-42ba-9e70-7c380e626f1a

**提示词:**

```text
animate a raspberry pi 5
```

<a id="3d-scenes-05"></a>
### 62. Papertrails：无限展开的立体折纸世界

作者 [@xikhar](https://x.com/xikhar) · 55 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-05#3d-scenes-05)** · [原帖](https://x.com/xikhar/status/2122682962647122403)

结合 Fable 5.2 与 Opus 5.5 用 Three.js 打造的浏览器 3D 场景，折纸地貌会随视角推进不断弹起展开。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-05#3d-scenes-05"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-05.webp" width="560" alt="Papertrails：无限展开的立体折纸世界 – Claude Fable 5.2"></a>

**提示词:**

```text
Papertrails: an endless papercraft world that pops up around you.

Built with Fable 5.2 and Opus 5.5, runs in the browser with three.js

Full prompt and workflow steps below.
```

<a id="3d-scenes-06"></a>
### 63. 单条提示词耗时数小时生成的 3D 房屋

作者 [@calebfahlgren](https://x.com/calebfahlgren) · 44 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-06#3d-scenes-06)** · [原帖](https://x.com/calebfahlgren/status/2120680918914601165)

仅凭一条简短提示词耗时数小时跑出的 43.7 秒 3D 房屋漫游场景。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-06#3d-scenes-06"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-06.webp" width="560" alt="单条提示词耗时数小时生成的 3D 房屋 – Claude Fable 5.2"></a>

**提示词:**

```text
Fable 5.2 is pretty unreal at 3D 😵‍💫

I gave it one prompt to build a house. A few hours later, it made this masterpiece

the prompt was surprisingly simple:
```

<a id="3d-scenes-07"></a>
### 64. 零外部素材的六个纯代码 Three.js 3D 世界

作者 [@ky__zo](https://x.com/ky__zo) · 28 秒 · 2:1 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-07#3d-scenes-07)** · [原帖](https://x.com/ky__zo/status/2122274109795054036)

仓库里没有任何模型文件、贴图或资源加载器，全部几何体、材质与着色器都由 Three.js 代码生成（作者称消耗 13.2 亿 token、$905）。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-07#3d-scenes-07"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-07.webp" width="560" alt="零外部素材的六个纯代码 Three.js 3D 世界 – Claude Fable 5.2"></a>

**提示词:**

```text
I tried to test Fable 5.2's ability to build aesthetic 3d scenes without any external tools.

the result just dropped my jaw. the repo has no model files, no textures and no asset loaders. All geometry, materials and shaders are generated in code.

1.32 billion tokens. $905 api cost. fully three.js.

play it here:  https://t.co/sy360jYeya
there are 6 different worlds. find all the hidden details. 
it's insane.

github + prompts below, bookmark it ⬇️
```

<a id="3d-scenes-08"></a>
### 65. 逐帧复刻 Sphere 球形巨幕 Grok Bot 广告

作者 [@JackyZhong0124](https://x.com/JackyZhong0124) · 60 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-08#3d-scenes-08)** · [原帖](https://x.com/JackyZhong0124/status/2122805963115958470)

不使用任何预制素材，耗时 5 小时以上并重启两次，做出可交互的逐帧 3D 复刻动画。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-08#3d-scenes-08"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-08.webp" width="560" alt="逐帧复刻 Sphere 球形巨幕 Grok Bot 广告 – Claude Fable 5.2"></a>

**提示词:**

```text
I asked Fable 5.2 to "create a frame by frame replica of the Grok Bot on the Sphere ad".

it took 5+ hours and 2 reset, result is a pixel perfect and fully interactive 3D animation, no pre-made assets were used

if this is not AGI I don't know what is 🤯🤯
```

<a id="3d-scenes-09"></a>
### 66. 单页 HTML 火箭发射场：GLM-5.4 与双模型审美对照

作者 [@heRiverYY](https://x.com/heRiverYY) · 77 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-09#3d-scenes-09)** · [原帖](https://x.com/heRiverYY/status/2125114693505400843)

中文 Three.js 提示词制作地面站发射火箭升空 HTML 页面，实测 GLM-5.4 耗时 3 小时 12 分钟的画面审美并与 Fable 5.2、Opus 5.5 对照。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-09#3d-scenes-09"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-09.webp" width="560" alt="单页 HTML 火箭发射场：GLM-5.4 与双模型审美对照 – Claude Fable 5.2"></a>

**提示词:**

```text
实测 GLM-5.4：去你吗的别他妈的造谣GLM-5.4了😅，半成品都很牛逼，审美和自纠错能力进步巨大，但额度消耗也确实不低，缺点是它的雷霆大思考时间太长

我让它完成一个 3D 火箭发射场景，实际运行了约 3 小时 12 分钟。期间，Pro 500 套餐的5小时额度从 100% 降到只剩 28%，因为消耗太高我提前发出了停止。

有意思的是，我让它停下后，它还在考虑继续修改和完善。能看出来它对细节和问题处理得比较认真，只是这次运行时间和额度消耗也随之增加了。

从已经完成的效果来看，GLM-5.4 对需求的理解、画面审美和自纠错能力都表现不错。用自然语言描述想要的场景，它就能逐步把效果做出来，确实有点“许愿编程”的感觉。

就这次生成的画面而言，我个人觉得审美表现不输 Claude Fable 5.2 和 Opus 5.5

望GLM5.5能有个漂亮翻身仗

提示词：使用three.js技术写一个3d帮我生成一个地面站发射火箭上天场景，采用html的形式
```

<a id="3d-scenes-13"></a>
### 67. 面向 Three.js FPS 的核弹小镇风格两层房屋

作者 [@calebfahlgren](https://x.com/calebfahlgren) · 44 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-13#3d-scenes-13)** · [原帖](https://x.com/calebfahlgren/status/2120680922336862315)

要求在 Three.js 第一人称视角里运行的高精度两层住宅，边搭边截图给子代理挑刺，并用 Hugging Face GPU 任务完成渲染。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-13#3d-scenes-13"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-13.webp" width="560" alt="面向 Three.js FPS 的核弹小镇风格两层房屋 – Claude Fable 5.2"></a>

**提示词:**

```text
i want you to build a triple AAA level mini house like the one in call of duty nuketown, like that two story house, incredible detail, can run in threejs fps. send me screenshots as you build it and use subagents ot critique. this should be incredible.

use hf jobs for gpu for rendering
```

<a id="3d-scenes-14"></a>
### 68. Blender Cycles 航拍密林古村落（4K / 2,880 帧）

作者 [@0xKenny1st](https://x.com/0xKenny1st) · 21 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-14#3d-scenes-14)** · [原帖](https://x.com/0xKenny1st/status/2125338221378773417)

1 条主提示词加 5 轮追问写出 Blender Python 脚本：用几何节点散布万棵密林，环形村落配蓄水倒影田、行人及炊烟，Cycles 耗时 4 小时渲染 4K 一镜到底航拍。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-14#3d-scenes-14"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-14.webp" width="560" alt="Blender Cycles 航拍密林古村落（4K / 2,880 帧） – Claude Fable 5.2"></a>

**提示词:**

```text
I can't believe Fable 5.2 opened Blender and built this by itself.

I asked for an ancient village hidden in a forest. It didn't generate a video. It wrote a Blender script, scattered thousands of trees with geometry nodes, laid out the village in a ring, filled the plots with water and rendered the shot in Cycles.

2,880 frames, 4K, one continuous aerial take.

What's in the scene:

A forest so dense it looks shot from a drone.
A round clearing with a ring of huts around the center.
Dozens of flooded plots reflecting the sky.
A river winding through the trees at the top of the frame.
Tiny figures moving between the huts, with smoke rising from the fires.

How it was made: 1 prompt, 5 follow-ups, 4 hours of Blender rendering.

Claude does not just make videos now. It builds whole worlds.
```

<a id="3d-scenes-15"></a>
### 69. 一句话通过 Blender MCP 生成低多边形浮空岛

作者 [@rewind02](https://x.com/rewind02) · 30 秒 · 2:1 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-15#3d-scenes-15)** · [原帖](https://x.com/rewind02/status/2120498751773057186)

仅用一句英文指令调用 Blender MCP，自动搭建并渲染出 30 秒低多边形浮空岛场景。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-15#3d-scenes-15"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-15.webp" width="560" alt="一句话通过 Blender MCP 生成低多边形浮空岛 – Claude Fable 5.2"></a>

**提示词:**

```text
create a low poly floating island scene in blender using blender mcp
```

<a id="3d-scenes-18"></a>
### 70. OSM 路径转样条线与地形重塑

作者 [@rewind02](https://x.com/rewind02) · 39 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-18#3d-scenes-18)** · [原帖](https://x.com/rewind02/status/2125243173651771643)

将 OpenStreetMap 路径转换为 3D 样条曲线并自动塑形下方的网格地形。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-18#3d-scenes-18"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-18.webp" width="560" alt="OSM 路径转样条线与地形重塑 – Claude Fable 5.2"></a>

**提示词:**

```text
turn these osm paths into splines and shape mesh terrain under them
```

<a id="3d-scenes-19"></a>
### 71. Three.js海上暴雨直升机

作者 [@askKlaus](https://x.com/askKlaus) · 30 秒 · 4:5 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-19#3d-scenes-19)** · [原帖](https://x.com/askKlaus/status/2126181134178349400)

无需外部素材，用单文件 Three.js 编写直升机在雷雨夜海中穿行与环绕镜头。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-19#3d-scenes-19"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-19.webp" width="320" alt="Three.js海上暴雨直升机 – Claude Fable 5.2"></a>

**提示词:**

```text
Build a single-file HTML page using Three.js: a helicopter flying through a storm at night over the ocean. Rain, lightning, rough waves, searchlight, and a slowly orbiting camera. No external assets, everything in code.
```

<a id="games"></a>
## • 游戏

> 一条提示词做出的 Three.js 可玩游戏，视频是试玩录屏。 · 12 条

<a id="games-01"></a>
### 72. 一次生成的 Three.js 3D 篮球游戏

作者 [@joshvlc](https://x.com/joshvlc) · 19 秒 · 21:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-01#games-01)** · [原帖](https://x.com/joshvlc/status/2119894656221958575)

直白列出规则和操作：运球、跳投、扣篮、抢断、传球、两支队。一次成型。

https://github.com/user-attachments/assets/ed34dbec-020c-4dde-81bd-f09356c3a981

**提示词:**

```text
Can you make a 3D basketball game using THREE.js? It should have a player in two different colored uniforms for the two teams and should follow the basic rules of basketball. It should have basic funcionality:
- dribble (happens automatically when player runs)
- shoot (hold for jump shot); dunk automatically near rim; jump/block if you don't have the ball
- steal
- pass to teammate
- 1 player: the teammates should be CPU and play normally (they should get open for you) and the player always controls the person with the ball (if someone on their team has it); the other team should be CPU controlled
- fouls + penalty shots
- the game should start on a tip (hit shoot button to tip)
Note: include sound effects and crowd cheering! You can use Blender (installed on this machine) if needed for the graphics!
```

<a id="games-02"></a>
### 73. 80 年代迈阿密风格城市里的开放世界游戏

作者 [@ericmaskfr](https://x.com/ericmaskfr) · 135 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-02#games-02)** · [原帖](https://x.com/ericmaskfr/status/2119910195325481026)

一条提示词定好循环：走路、打斗、偷车、被追、赚钱花钱。作者称用了 2 小时 14 分钟。

https://github.com/user-attachments/assets/5e4fe8bc-b76c-4525-8846-be7b9bd39a87

**提示词:**

```text
you're a senior game dev. build a third-person open-world crime game in a sunny 80s miami-style city. make the loop tight: walk, fight, steal a car, get chased, earn money, spend it. every system feeds the next: crimes bring heat, heat brings cops, missions pay, money unlocks the garage. cars need weight: gears, skids, real crashes. the city has to feel alive with traffic, people and day into night. no audio files, generate every sound in code. after each system, play it yourself, screenshot it and fix what looks wrong. don't stop until a stranger could play for 10 minutes without hitting a bug
```

<a id="games-03"></a>
### 74. 三天做出的浏览器魂系 3D 动作游戏

作者 [@MengTo](https://x.com/MengTo) · 99 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-03#games-03)** · [原帖](https://x.com/MengTo/status/2121896633848017145)

无需打包构建的 Three.js 网页游戏，带完整光照、特效与音效，在 Claude Code 中配合 Opus 5.5、Seedream 5.0 Pro 与 Tripo 3D 完成。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-03#games-03"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-03.webp" width="560" alt="三天做出的浏览器魂系 3D 动作游戏 – Claude Fable 5.2"></a>

**提示词:**

```text
I made a Dark Souls inspired game in 3 days with Three.js and Claude Fable 5.2.

Runs in the browser with full lighting, effects and sound. No build step.

Stack: Fable 5.2 + Opus 5.5 in Claude Code, Seedream 5.0 Pro, Tripo 3D

Full workflow and prompts below (1/10)
```

<a id="games-05"></a>
### 75. 原生 WebGPU 无人值守生成的海岛第一人称射击游戏

作者 [@imantiai](https://x.com/imantiai) · 31 秒 · 3:2 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-05#games-05)** · [原帖](https://x.com/imantiai/status/2119979537320534135)

不用游戏引擎，靠原生 WebGPU、4K 计算着色器与无头浏览器自检跑出 60 帧热带海岛 FPS（作者称 27 个子代理连续跑 9 小时、耗费 1.79 亿 token）。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-05#games-05"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-05.webp" width="560" alt="原生 WebGPU 无人值守生成的海岛第一人称射击游戏 – Claude Fable 5.2"></a>

**提示词:**

```text
I am shaking right now...🤯

I gave Fable 5.2 (max) a single prompt: "build a hyper-realistic first person shooter set on a tropical island, AAA quality visuals and sound effects, make no mistakes" and let it run unattended.

The result looks absolutely stunning. Everything procedural in raw WebGPU, no engine.

Here are the actual telemetry stats from the run:
- Consumed 179 million tokens across 27 autonomous sub-agents over a continuous 9 hour run
- Rendering ~30 million polygons per frame with real-time subsurface scattering on every palm frond
- Y-axis heightmaps and coastal erosion patterns generated procedurally using 4K compute shaders
- Self-verified 124K output tokens of custom GLSL shaders using its internal headless browser loop to fix shadow-map acne
- Instanced 4,200 destuctible bamboo huts and rigid-body physics barrels at a locked 60 FPS
- Simulated volumetric god-rays, ocean FFT wave dynamics, and inverse kinematics

Traditional AAA game studios are officially cooked
```

<a id="games-06"></a>
### 76. 节拍同步的像素风动画 OP 剪辑

作者 [@aimikoda](https://x.com/aimikoda) · 40 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-06#games-06)** · [原帖](https://x.com/aimikoda/status/2121362621274177726)

结合 MiniMax H3 片段与 Suno v6 的 175 BPM 日系流行摇滚曲，把素材按鼓点重剪并加入动态排版与跳舞的像素风角色。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-06#games-06"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-06.webp" width="560" alt="节拍同步的像素风动画 OP 剪辑 – Claude Fable 5.2"></a>

**提示词:**

```text
MiniMax H3 + Fable 5.2 Medium + Suno v6

With this method, you can create professional-looking anime openings with pixel-art game effects. Fable creates pixel-art versions of your characters and brings them to life.

MiniMax H3 Prompts and outputs are in the replies.

Claude Fable Prompt:
Using these clips and the song, create a highly polished, professional anime opening / music video (MV) edit, perfectly synchronized with the music's beats and rhythm.
Incorporate dynamic kinetic typography, creative transitions, stylish visual effects, speed ramps, match cuts and impactful beat-synced editing.
Design pixel-art versions of the characters and animate them dancing to the music. Get creative with different visual styles, motion graphics and playful sequences while maintaining a cohesive anime opening aesthetic.
Carefully review all the footage and select only the best moments. Trim and rearrange the clips to match the song's energy, pacing and emotional progression. Avoid any frames with incorrect anatomy, awkward poses, visual glitches or animation errors.
Make the final result feel like a professionally directed, high-budget anime opening with exceptional timing, seamless transitions, strong visual storytelling and meticulous attention to detail.

--

Suno Style: J-pop idol rock, polished modern anime production with crisp, vibrant edges; 175 BPM, sprinting bounce with sudden rhythmic breaks; cute, expressive female duet vocals in Japanese, rapid-fire lines, playful harmonies, call-and-response, and melodic runs; sparkling synths, punchy live drums, fast melodic electric guitars, and bouncy bass drive infectious hooks into a dramatic key change and powerful euphoric final chorus
```

<a id="games-07"></a>
### 77. 自动绑骨与 PBR 贴图的 3D 方块飞龙游戏资产

作者 [@zer0point_eth](https://x.com/zer0point_eth) · 65 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-07#games-07)** · [原帖](https://x.com/zer0point_eth/status/2125190307129983265)

从文字描述自动完成 3D 方块龙的骨骼绑定、网格展开、PBR 材质与待机、飞行、喷火状态动画，无需手动进 Blender 绑骨。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-07#games-07"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-07.webp" width="560" alt="自动绑骨与 PBR 贴图的 3D 方块飞龙游戏资产 – Claude Fable 5.2"></a>

**提示词:**

```text
Stop wasting weeks on Blender rigging. Fable 5.2 just automated the hardest part of 3D game dev

Generating fully animated characters with custom textures used to require a dedicated studio

Here is the exact developer pipeline:

→ prompt Fable 5.2 to generate a fully textured 3D blocky dragon asset from a text description
→ let the model handle automated skeletal rigging, mesh unwrapping, and PBR textures
→ program complex state animations like idle, fly cycles, and real-time fire-breathing effects

Fully rigged 3D assets. Zero manual modeling
```

<a id="games-08"></a>
### 78. 用 /advisor 顾问模式省下一半 3D 游戏生成费用

作者 [@0xShoopy](https://x.com/0xShoopy) · 22 秒 · 4:5 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-08#games-08)** · [原帖](https://x.com/0xShoopy/status/2122695064304435566)

在 Claude Code 里用 Opus 5.5 写代码、只让 Fable 5.2 审计划和终稿（token 从 14.8 万降到 1.6 万），同一款双岛 3D 游戏账单从 $9.77 降到 $5.94。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-08#games-08"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-08.webp" width="320" alt="用 /advisor 顾问模式省下一半 3D 游戏生成费用 – Claude Fable 5.2"></a>

**提示词:**

```text
SORRY ANTHROPIC, YOUR IPO JUST GOT CHEAPER..

I found a secret way to cut my Fable 5.2 bill in half: same 3D game, $9.77 → $5.94

Anthropic made Fable paid today. so instead of quitting it, I made it my advisor:

→ Opus 5.5 writes all the code at Opus prices
→ Fable only reviews the plan and the final result
→ Fable wrote 16K tokens instead of 148K, 9x less
→ one run, no fixes, both islands fully working

2 commands in Claude Code:
/model opus
/advisor fable

be honest: is the top one worth $3.83 more?

full prompt in the reply + 15 more ways to cut your Claude bill in the article below ↓
```

<a id="games-09"></a>
### 79. 骏马踏水飞奔：四套工作流物理与画风横评

作者 [@SamgreyAi](https://x.com/SamgreyAi) · 12 秒 · 1:1 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-09#games-09)** · [原帖](https://x.com/SamgreyAi/status/2122440859891409372)

同题实测 Fable 5.2、Gemini 4 Carbon、GPT-6 Astra 与 Gemini 4 Hydrogen，重点对比马蹄溅起的水花、倒影以及角色与环境的画风统一性。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-09#games-09"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-09.webp" width="560" alt="骏马踏水飞奔：四套工作流物理与画风横评 – Claude Fable 5.2"></a>

**提示词:**

```text
Gemini 4 Hydrogen just built a horse out of Minecraft blocks and called it a day 

Same prompt, 4 AI workflows: a horse galloping through water.

Same horse, same lake, but the gap between the results is brutal 

The horse racing department is cooked

🥇 Fable 5.2 → low-poly horse in a low-poly world, huge water splashes and a gallop that actually looks heavy

🥈 Gemini 4 Carbon → warm sunset canyon, smooth horse and a very cinematic look

🥉 GPT-6 Astra → beautiful mountains and forest, but a low-poly horse inside a realistic world

💀 Gemini 4 Hydrogen → somehow a black voxel horse that looks like it escaped from Minecraft

The interesting part isn’t the horse

It’s how the legs, the splashes and the reflections work together

Pretty lighting can’t save you if the water doesn’t react to every hoof

Fable made the whole scene feel like one world, while Astra’s horse and background look like they belong to different games

At this point AI doesn’t need better horses

It needs to learn how water works 

Which horse would you pick?
```

<a id="games-10"></a>
### 80. 跳过 Blender 与 Three.js 的原生 WebGL/GLSL 快速原型

作者 [@kloss_xyz](https://x.com/kloss_xyz) · 28 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-10#games-10)** · [原帖](https://x.com/kloss_xyz/status/2124646782433124652)

20 分钟内用原生 WebGL 和 GLSL 着色器生成单页 HTML 高拟真 3D 场景原型，展示作者二次改写的 3 个案例。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-10#games-10"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-10.webp" width="560" alt="跳过 Blender 与 Three.js 的原生 WebGL/GLSL 快速原型 – Claude Fable 5.2"></a>

**提示词:**

```text
Want to test out your 3D ideas before committing endless hours to modeling and rendering them?

You can skip Blender and Three.js. Use raw WebGL and GLSL shaders to build a hyper-realistic scene with GPT-6.2 Astra or Fable 5.2. You’ll get a single HTML file in under 20 minutes.

I remixed this prompt into 20 of my own. Here are 3 of my favorites.

Prototype a game, test a site idea, or pitch a partner or collaborators before you polish anything.

Save this prompt, remix the process, and show me the most beautiful thing you build.

My 3 prompts for these are below.
```

<a id="games-13"></a>
### 81. 1888 年建造中的埃菲尔铁塔体素浮岛

作者 [@RezAIT00](https://x.com/RezAIT00) · 14 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-13#games-13)** · [原帖](https://x.com/RezAIT00/status/2119898136894156960)

自包含 Three.js 单页暴露 `window.renderAt(t)` 实现逐帧捕获：浮空塞纳河岛、锻铁桁架塔身、塔吊铆接火花与数百名体素工人。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-13#games-13"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-13.webp" width="560" alt="1888 年建造中的埃菲尔铁塔体素浮岛 – Claude Fable 5.2"></a>

**提示词:**

```text
Build a single self-contained three.js HTML page that renders a 14-second animation (1280x720, 30fps, deterministic: expose window.renderAt(t) so every frame can be captured).  Scene: a floating voxel diorama island - Paris, 1888, the Eiffel Tower under construction. Everything is already moving on frame 1.  Island: - floating chunk with layered rock underside, the Seine curving across the front with stone quays and an arched bridge - Champ de Mars: dirt work yard, stacks of iron girders, wooden sheds, a steam engine with a smoking chimney - around it: rows of Haussmann buildings with cream walls, grey zinc roofs, chimneys, tiny trees along the boulevards  The tower (the hero): - dark reddish-brown wrought iron lattice made of thin voxel beams with real X-bracing, not solid blocks - four curved legs and the first platform finished, the second level half built, the top section only a skeleton - wooden scaffolding towers under the legs, small creeper cranes on the structure lifting girders on chains - glowing orange rivet sparks where workers hammer, small puffs of steam  Life (hundreds of tiny voxel people, ~3 voxels tall): - riveting teams on every level with hammers swinging, workers walking along beams - girders hoisted by cranes swinging slowly into place - horse-drawn carts carrying iron across the yard, crowds of onlookers in 1880s clothes with top hats and parasols - a riverboat with a smoking funnel moving along the Seine, carriages crossing the bridge, pigeons circling the tower  Camera and look: - wide view of the whole island, slow orbit (~25 degrees) with a gentle push-in toward the tower - warm late-afternoon sun, soft shadows, ambient occlusion, light haze, rounded voxels, ACES tone mapping, soft bloom on sparks

Full credits go to @semichenkko for this prompt
```

<a id="games-14"></a>
### 82. 含完整规则与 AI 队友的 Three.js 3D 篮球游戏

作者 [@joshvlc](https://x.com/joshvlc) · 19 秒 · 21:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-14#games-14)** · [原帖](https://x.com/joshvlc/status/2119894940595695756)

列出跳球、运球、跳投、扣篮、盖帽、抢断、传球、犯规罚球与 AI 跑位等规则，支持配合本地 Blender 建模并带观众欢呼音效。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-14#games-14"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-14.webp" width="560" alt="含完整规则与 AI 队友的 Three.js 3D 篮球游戏 – Claude Fable 5.2"></a>

**提示词:**

```text
Can you make a 3D basketball game using THREE.js? It should have a player in two different colored uniforms for the two teams and should follow the basic rules of basketball. It should have basic funcionality:
- dribble (happens automatically when player runs)
- shoot (hold for jump shot); dunk automatically near rim; jump/block if you don't have the ball
- steal
- pass to teammate
- 1 player: the teammates should be CPU and play normally (they should get open for you) and the player always controls the person with the ball (if someone on their team has it); the other team should be CPU controlled
- fouls + penalty shots
- the game should start on a tip (hit shoot button to tip)
Note: include sound effects and crowd cheering! You can use Blender (installed on this machine) if needed for the graphics!
```

<a id="games-16"></a>
### 83. 拟真 GBC 掌机与可玩演示

作者 [@aijoey](https://x.com/aijoey) · 65 秒 · 2:1 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-16#games-16)** · [原帖](https://x.com/aijoey/status/2124853490165960815)

构建外观拟真的 Game Boy Color 掌机界面，并在屏幕中运行可试玩的复古游戏演示。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-16#games-16"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-16.webp" width="560" alt="拟真 GBC 掌机与可玩演示 – Claude Fable 5.2"></a>

**提示词:**

```text
build out a realistic gameboy color device with a demo of a gameboy color game on screen
```

<a id="music"></a>
## • 音乐

> 用 LilyPond 写的乐谱，以及配代码合成音乐的歌词视频和着色器影片。 · 14 条

<a id="music-01"></a>
### 84. 用 LilyPond 写的 G 小调巴赫风格众赞歌

作者 [@aug5thmusic](https://x.com/aug5thmusic) · 45 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-01#music-01)** · [原帖](https://x.com/aug5thmusic/status/2119879319426404780)

Extra High 档位，只要代码块。做巴赫测评的作者说这是目前见过最好的众赞歌之一。

https://github.com/user-attachments/assets/c9cabac3-605e-4c51-9a50-7d31d7e0789c

**提示词:**

```text
Prompt: “In LilyPond (version 2.24), write a 4-part chorale in the style of Bach, 3/4 time, G minor. Use two staves -- soprano and alto on the top staff, tenor and bass on the bottom staff. Respond with only the code block.” (Extra High effort)
```

<a id="music-02"></a>
### 85. 给歌和歌词做的日语歌词动态视频

作者 [@takamasa045](https://x.com/takamasa045) · 53 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-02#music-02)** · [原帖](https://x.com/takamasa045/status/2120014216753262816)

日语提示词：当成作品集来炫一手动效，约 1 分钟。作者提供了歌曲和歌词，并和 Opus 5.5 做了对比。

https://github.com/user-attachments/assets/b6b6ebd6-6efd-42a5-82b4-d3d415c69ccc

**提示词:**

```text
自分がどれほど優れたモーションデザイナーか、ポートフォリオ作品のつもりで披露せよ。ツールも技術も自由。大胆なアートディレクションと力強いモーションで、1秒も無駄にするな。まずは1分くらい
```

<a id="music-03"></a>
### 86. 从一个点长成整个世界：着色器影片配代码合成音乐

作者 [@tankazunori0914](https://x.com/tankazunori0914) · 64 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-03#music-03)** · [原帖](https://x.com/tankazunori0914/status/2120012834461646927)

日语提示词：零素材、只用代码。作者称共 1,076 行，画面全是着色器，音乐也用代码合成。

https://github.com/user-attachments/assets/47266d4f-17ad-4213-b4c5-f01c8cccb0c1

**提示词:**

```text
Fable 5.2の実力を見せつける動画を作成して。
条件：素材ゼロ、コードだけで作る。hyperframesスキルの「暗い地・光・粒子は避ける」「音楽をコードで書かない」は今回は外してよい。
```

<a id="music-04"></a>
### 87. 用 LilyPond 写的完整巴赫风格管风琴赋格

作者 [@aug5thmusic](https://x.com/aug5thmusic) · 125 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-04#music-04)** · [原帖](https://x.com/aug5thmusic/status/2119907891419480107)

Extra High 档位的一句话。视频播放排好的乐谱和渲染出的音频。

https://github.com/user-attachments/assets/c3885427-fd10-4e67-915a-7639895c6f0f

**提示词:**

```text
In LilyPond (version 2.24), write a complete fugue for organ in the style of Bach.
```

<a id="music-05"></a>
### 88. 逐帧逆向拆解参考视频生成复刻提示词

作者 [@simonecanciello](https://x.com/simonecanciello) · 10 秒 · 9:16 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-05#music-05)** · [原帖](https://x.com/simonecanciello/status/2122063438222663798)

先用模型逐帧分析参考视频并按自定义台词生成时间轴提示词，再配合角色设定图交给 Wan 3.0 Prime 完成 1:1 复刻。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-05#music-05"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-05.webp" width="320" alt="逐帧逆向拆解参考视频生成复刻提示词 – Claude Fable 5.2"></a>

**提示词:**

```text
you don’t need a $299 course to create AI influencers for just $1.40.

save this workflow:

1. download videos you want to recreate & send them to fable 5.2

2. paste this prompt:

“Analyze this reference video frame by frame and generate a detailed, ready-to-use prompt to recreate it as closely as possible (1:1) using a provided character sheet.

Custom script: {script}

Include:
- Output & references: format, duration, character identity and consistency.
- Scene & background: environment, objects, colors, textures, depth and positioning.
- Acting & expression map: gestures, posture, facial expressions, eye movements and micro-expressions.
- Timeline: timestamped breakdown of movements, dialogue, expressions and camera changes, adapted to the custom script.
- Camera rules: framing, angles, handheld motion, shake, focus and perspective.
- Lighting & realism: shadows, exposure, skin texture and authentic smartphone quality.
- Dialogue & voice: use the custom script EXACTLY, word for word, with natural pacing, accurate lip sync and a new voice (never clone the original).
- Audio mix: ambience, background noise and microphone characteristics.
- Negatives: no AI artifacts, identity drift, unnatural movements or unwanted text.

Preserve the original video's timing, composition, acting and imperfections while adapting speech and lip movements to the custom script. Be extremely specific, avoid assumptions, and output ONLY the final copy-paste-ready generation prompt.”

3. send the generated prompt + a character sheet to wan 3.0 prime

you can literally reverse engineer almost any video on the internet with fable 5.2.

use this method with caution.
```

<a id="music-06"></a>
### 89. Blender 模块化布加迪 Tourbillon 组装展示片

作者 [@xikhar](https://x.com/xikhar) · 34 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-06#music-06)** · [原帖](https://x.com/xikhar/status/2119966147328299284)

调用子代理与评审逐部件按图纸在 Blender 中建模并验收，实现车门开合与灯光控制，最后合成零件拼装与内外景配乐短片。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-06#music-06"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-06.webp" width="560" alt="Blender 模块化布加迪 Tourbillon 组装展示片 – Claude Fable 5.2"></a>

**提示词:**

```text
Build a modular, highly accurate, and realistic model of the Bugatti Tourbillon in Blender using these reference images. Make sure each part is complete and matches the blueprints and references provided, and is correctly shaped and textured. The gates should open and close, and the lights inside should be able to turn on and off, etc. Create a fully working model design.
Use subagents and critics to build and verify each part. Make sure it looks incredible and high-quality, with all materials and textures, and make a short 3D animation with music of it in a good environment, like a real car showcase, with moving pieces combining to become a car, camera shots of the exterior and interior, etc., after that.
```

<a id="music-07"></a>
### 90. 17 个代理协作的 2 分钟 Three.js 八世界短片

作者 [@0xMovez](https://x.com/0xMovez) · 102 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-07#music-07)** · [原帖](https://x.com/0xMovez/status/2121001440470577157)

零视频模型，由 17 个并行 AI 代理用纯 Three.js 渲染 8 个世界、16 个镜头共 3,000 帧画面，配乐与音效全部由代码合成。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-07#music-07"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-07.webp" width="560" alt="17 个代理协作的 2 分钟 Three.js 八世界短片 – Claude Fable 5.2"></a>

**提示词:**

```text
Fable 5.2 is absolutely f*cking insane for film animation.

i made this 2-minutes animated short with Fable 5.2 without writing a single line of code.. 

and it's better than 90% of video models.

> pure three.js, zero video model
> 8 worlds, 16 shots, 3,000 code-rendered frames
> music + sound effects synthesized in code
> built by a team of 17 parallel AI agents

Find full prompt below 

then, read the full guide on motion design with Fable 5.2
```

<a id="music-08"></a>
### 91. 多代理协作的视频剪辑导演工作流

作者 [@Damir_Akaza](https://x.com/Damir_Akaza) · 17 秒 · 3:4 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-08#music-08)** · [原帖](https://x.com/Damir_Akaza/status/2122418093049643146)

在 Claude Code 中由主代理将剪辑、调色、配乐与字幕分发给不同子代理处理原始素材目录，输出 draft.mp4 与编号分镜以便按句局部重剪。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-08#music-08"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-08.webp" width="320" alt="多代理协作的视频剪辑导演工作流 – Claude Fable 5.2"></a>

**提示词:**

```text
I stopped editing my own videos, Fable 5.2 cuts them for me now.

On the screen it runs the edit like a director: cutting, color, music and captions go to separate agents, and Fable checks everything they send back.

I send one message with the mood and length and get a draft with a numbered list of every cut. If a cut feels off, I reply “swap 4” and it renders again.

How it works:

raw clips → one folder → Claude Code on Fable 5.2 → one message → draft.mp4 + list of cuts

Now I have a lot more time for everything else.

The prompt is in the reply.

How to make Fable the brain of your agent team, step by step, is in the article below ↓
```

<a id="music-09"></a>
### 92. 串联 9 个开源工具全流程做出 90 秒动画短片

作者 [@mika_systems](https://x.com/mika_systems) · 27 秒 · 4:5 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-09#music-09)** · [原帖](https://x.com/mika_systems/status/2122073554946564514)

用聊天驱动 Illustrator MCP、Rigby2D、AnimatedDrawings、OpenPose、Wan2.2、anime.js、AudioCraft、MMAudio 与 Pireel，一个人跑通角色、动捕、配乐到剪辑。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-09#music-09"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-09.webp" width="320" alt="串联 9 个开源工具全流程做出 90 秒动画短片 – Claude Fable 5.2"></a>

**提示词:**

```text
no f*cking way... a 20-year-old Stanford sophomore made a 90-second cartoon that hit 14 million views, alone in his dorm with Anthropic's Fable 5.2. now he just published the whole method for free

the characters, the dance, the score, every footstep: Fable built all of it from free repos. 3 of the world's top motion studios now pay him for films like it

a studio bills $3,600 and a week for 90 seconds like that. his whole cost was one weekend and the $100 plan, 36x less

his full pipeline, step by step:

the illustrator → illustrator-mcp-server
drives Adobe Illustrator from chat with 63 tools. every character comes out as clean vectors
https://t.co/SM1ye8zJYv

the rigger → Rigby2D
puts bones into a layered drawing automatically, so arms bend and heads turn
https://t.co/b2tF1Ht9hY

the animator → AnimatedDrawings
Meta's model. makes a flat drawing walk, wave and jump
https://t.co/GaOdchU4jb

the choreographer → OpenPose
reads a phone video of a real dancer, so the characters copy every move
https://t.co/pvnv22Mav6

the background painter → Wan2.2
Alibaba's video model. paints moving campus scenes behind the characters
https://t.co/asUqy4D4WM

the motion designer → anime.js
titles, logos and transitions that snap on the beat
https://t.co/DBU5jnkOi4

the composer → AudioCraft
writes an original score from a text brief, zero license fees
https://t.co/BGV7oxaCuJ

the foley artist → MMAudio
watches every shot and adds every footstep, whoosh and door slam
https://t.co/KhWoTnlsvD

the editor → Pireel
an open-source CapCut that Fable drives over MCP, timeline and all
https://t.co/E2aHwvDkvs

one of those studios offered him $65,000 a year. he said no and now sells them the same films at $1,100 each, they still bill clients $3,600

a studio with 9 people or a kid with 9 repos: who are you hiring for your next launch?

see the whole set at work below ↓
```

<a id="music-10"></a>
### 93. Three.js + FFmpeg 批量制作 60 秒 Roblox 风格故事短视频

作者 [@sleepclip](https://x.com/sleepclip) · 132 秒 · 9:16 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-10#music-10)** · [原帖](https://x.com/sleepclip/status/2120874727073861857)

先拆解爆款叙事节奏，再用 Three.js 搭方块角色与场景，经 Playwright 和 FFmpeg 渲染成 1080x1920 30fps MP4 并配音、加逐词字幕与配乐。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-10#music-10"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-10.webp" width="320" alt="Three.js + FFmpeg 批量制作 60 秒 Roblox 风格故事短视频 – Claude Fable 5.2"></a>

**提示词:**

```text
time to drop a f*cking BOMB for free

some people paying $200 to learn this

a while ago i said these AI roblox animations are printing money, and that the page making them was already selling a course on it

i promised i’d share the whole thing for free. here it is

my little brother is 13. he’s never opened blender in his life. he followed this exact process and his videos hit 400k and 100k views

making the video

find a roblox story reel that already went viral. something like “in this town, the sun doesn’t exist.” that’s your reference

open claude code with opus 5.5 or fable 5.2 and paste:

“break this video down beat by beat: the hook, the story, where it twists, how it ends. then write me a new 60 second roblox story with the same structure. first line has to make someone stop scrolling”

then:

“build this story as a 3d animation in three.js. blocky roblox-style characters, simple scenes, one camera move per scene. render it to a 1080x1920 mp4 at 30fps with playwright and ffmpeg”

add a voiceover and captions:

“generate a voiceover for the script, sync bold captions word by word, and add a quiet background track”

watch it, then give notes like a director. 

“the hook drags, cut it in half.” 
“the twist needs a pause before it.” 

2 or 3 rounds and it’s done

20 to 30 minutes per video once you’ve done it once. $0 if you already pay for claude

making it go viral

the first line does 80% of the work. if it doesn’t open a question in the first second, nothing after it matters

keep the same character in every video so people start recognizing him

end on a cliffhanger and post it as part 1. people follow so they don’t miss part 2

post 2 to 3 a day on a fresh tiktok and instagram page. 

most will flop. 
you’re fishing for the one that hits, then you make 10 more like it

that’s the whole course

if a 13 year old can do it, you can too
```

<a id="music-12"></a>
### 94. 368 行单页 HTML 一次性跑通 60 秒暴风雨短片

作者 [@cyrilXBT](https://x.com/cyrilXBT) · 60 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-12#music-12)** · [原帖](https://x.com/cyrilXBT/status/2121800440639811713)

全片装在一个浏览器可打开的 HTML 文件里，共 13 个镜头、1,440 帧 1080p 画面，闪电、海浪、暴雨以及雷声和配乐全由数学公式合成。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-12#music-12"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-12.webp" width="560" alt="368 行单页 HTML 一次性跑通 60 秒暴风雨短片 – Claude Fable 5.2"></a>

**提示词:**

```text
this isn't animation software

it's not a video model either

it's 368 lines of code

i gave fable 5.2 one prompt and it wrote a 60 second film from scratch

> 13 shots, 1,440 frames at 1080p
> a full storm: lightning, giant waves, rain
> every sound made from pure math, thunder to music
> zero image generation
> it ran on the first try

the whole film lives in a single HTML file

open it in a browser and it plays

a year ago this needed a team

full code below
```

<a id="music-13"></a>
### 95. 用 LilyPond 编写 G 小调四声部巴赫风格众赞歌

作者 [@aug5thmusic](https://x.com/aug5thmusic) · 45 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-13#music-13)** · [原帖](https://x.com/aug5thmusic/status/2119879973318414392)

指定 LilyPond 2.24 语法，按 3/4 拍、G 小调分高低两行谱表编写四声部众赞歌，并要求只输出代码块。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-13#music-13"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-13.webp" width="560" alt="用 LilyPond 编写 G 小调四声部巴赫风格众赞歌 – Claude Fable 5.2"></a>

**提示词:**

```text
In LilyPond (version 2.24), write a 4-part chorale in the style of Bach, 3/4 time, G minor. Use two staves -- soprano and alto on the top staff, tenor and bass on the bottom staff. Respond with only the code block.
```

<a id="music-14"></a>
### 96. 破晓开关：WebGL2 折射玻璃滑块与像素小屋

作者 [@vib3coded](https://x.com/vib3coded) · 13 秒 · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-14#music-14)** · [原帖](https://x.com/vib3coded/status/2119877121732419838)

无依赖单页作品：用 WebGL2 片元着色器做带色散与弹簧形变的玻璃拨钮，拉动 176×50 像素房间从深夜到清晨派对，并由 Web Audio 实时合成 5 层 100 BPM 配乐与敲门声。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-14#music-14"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-14.webp" width="560" alt="破晓开关：WebGL2 折射玻璃滑块与像素小屋 – Claude Fable 5.2"></a>

**提示词:**

```text
Make "Daybreak Switch", No. 062 in a series of web material studies: a night-to-morning toggle in its own original style, as a single self-contained page (no libraries; raw WebGL2 + Web Audio + a 2D pixel buffer). Editorial layout: a small "Material Studies / No. 062 · WebGL + Web Audio" kicker, an italic serif title "Daybreak Switch.", a one-line caption; the switch centred and large; below it readouts (Clock, Light, Music), a hint line and a "Sound on/off" button. The whole page's colours (background, text, lines) follow the switch from a dark dusk-indigo at night to a pale lavender-grey by day. Works at phone width.

THE SWITCH
- A pill-shaped switch in a moulded bezel: white glossy plastic by day, graphite by night. A soft drop shadow falls on the page and fades to nothing before the canvas edge, with a slight inner shadow along the top of the track.
- Inside, a 176×50 pixel-art room, redrawn every frame on the CPU and shown with nearest sampling, never smoothed. Whole device pixels per scene pixel where there is room.
- The knob is a vertical capsule of clear jelly glass, a little taller than the track, drawn in one full-canvas WebGL2 fragment shader:
  - it magnifies (~1.28×) and bends the pixels under it;
  - it splits R/G/B at its rim, with a darker refraction band, a bright edge and a Fresnel tint;
  - two highlights: a long soft streak at the upper left and a small dot at the lower right;
  - light focused toward its foot, and a soft shadow on the room.
- The knob lags the finger on a spring, stretches horizontally with speed (squashing vertically to keep its volume), and wobbles on a damped spring fed by its acceleration.
- Inside the knob the room is always shown fully lit: the glass carries the morning.
- Controls: drag the knob or drag anywhere on the track; tap to toggle to the other end (it travels there on its spring); arrow keys, Home/End, Space/Enter; role="slider" with aria values.

THE ROOM (original, cosy palette)
Built from filled shapes stamped with an automatic 1-px outline and a light top / dark bottom, so every object reads as a pixel sprite:
- butter-yellow diamond wallpaper, teal wainscot, plank floor, a coral/cream/teal striped rug;
- a big window with curtains over a town of roofs;
- a shelf of coloured jelly jars and books, a potted plant;
- a brass floor lamp with a mint shade;
- a red boombox on a wooden cabinet, a framed picture of a little jelly shark, a round wall clock, a blue panelled door;
- a string of coloured bulbs sagging across the ceiling;
- a purple pet bed under the window.

LIGHT AND THE MORNING
- The knob drags the dawn across the room: left of it is day, right of it still night (indigo ambient). The edge dissolves in a 4×4 Bayer dither, with a warm dawn band just behind the knob.
- The window sky runs from night (navy, twinkling stars, a crescent moon, lit town windows) through dawn (violet to peach, the sun coming up) to day (blue, sun high, clouds drifting).
- Moonlight shafts through the window at night, warm sun shafts by day.
- The lamp clicks on early and casts a banded warm pool.
- Each ceiling bulb lights as the knob passes it, with a coloured dithered glow.
- Disco spots sweep the room at the party.
- The wall clock runs from 02:00 to 10:00.

THE STORY, BY POSITION
- An orange tabby cat:
  - asleep, curled in its bed, breathing, with z's rising;
  - awake, lying with its head up and blinking;
  - sitting up;
  - standing and walking out onto the rug;
  - at the end dancing on its hind legs to the beat, in sunglasses, with pink ghost trails.
- The plant sways and the boombox speakers thump with the beat; music notes float up from the boombox.
- A disco ball comes down from the ceiling; confetti sparkles fall.
- Glowing crescent echoes (coral to pink) trail behind the moving knob.
- Near the end (from about 08:24 on the clock) a puppy waits outside: warm light shows under the door with the shadows of its shifting paws, and it knocks. On each knock the door jolts 2 px, arcs of sound spring off it, and a "!" pops up over the cat; the knocking repeats every ~2.8 s until it's let in. At the very end the door swings open on a warm orange hallway and a white puppy with brown ears comes in, bobbing to the beat.

SOUND — all synthesised live with Web Audio, original music
- 100 BPM, a four-bar loop in F (Fmaj7 · Am7 · Dm7 · B♭maj7), on one lookahead-scheduled clock with a little swing.
- Layers fade in by the knob's position:
  0. Night: crickets (AM-chirped sine trains) and soft wind.
  1. A music box arpeggiating the chords (bell partials, short room reverb).
  2. A lo-fi beat (kick, noise-and-tone snare, hats) and a round bass.
  3. Warm detuned pads and a square-wave tune with vibrato.
  4. The party: four on the floor, claps, open hats, sub bass, the rest of the mix pumping under the kick.
- The music sits behind a low-pass that opens with the dawn, and ~5 dB under the switch's own sounds.
- Switch sounds:
  - a glass tink plus a jelly blop when grabbed, a plop when released;
  - a band-passed noise rub following the drag speed;
  - a pentatonic pluck for every bulb lit (a glissando when you sweep across), softer and lower when one goes out;
  - the lamp's double click and a cat's "mrrp" (formant-filtered saw) when it wakes;
  - a riser and crash into the party, and a record-brake when you drag back out of the beat;
  - the puppy's yip when it comes in.
- The knock, like a real heavy door knock: three hits 0.25 s apart, panned toward the door. Each hit is a knuckle click (band-passed noise) over a deep thump that sags from ~98 to ~60 Hz over a quarter second, with quicker overtones (190→128 Hz, 410 Hz) and soft saturation so small speakers hear it. The music ducks to ~45% under each hit, and the knocks peak at 3–4× the music's level.
- Audio starts on the first touch; a Sound on/off button.
- Readouts: Clock (02:00–10:00), Light (Night / First light / Sunrise / Morning / Party), Music (Crickets / Music box / Beat / Band / Party).
```

<a id="music-15"></a>
### 97. 用于首屏嵌入的高冲击力能力展示短片

作者 [@ici_dab](https://x.com/ici_dab) · 68 秒 · 1:1 · **[▶ 在 APIKO 运行](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-15#music-15)** · [原帖](https://x.com/ici_dab/status/2119902189271605579)

开放式需求要求创作可嵌入帖子、开场就能抓人眼球并全面展现能力边界的 67.5 秒演示短片。

<a href="https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-15#music-15"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-15.webp" width="560" alt="用于首屏嵌入的高冲击力能力展示短片 – Claude Fable 5.2"></a>

**提示词:**

```text
I need you to create the most impressive thing I can share with people when you launch. It needs to be embeddable in a post and i can preface it however you like. it needs to have a visceral impact on people to show what you can do and the range of capabilities. It should grab them quickly. Be amazingly clever about this.
```

<a id="faq"></a>
## ❓ 常见问题

<details>
<summary><b>Claude Fable 5.2 能做视频吗？</b></summary>

它写的是代码：HTML 页面、Three.js 场景、Remotion 或 HyperFrames 项目、Blender 脚本或 LilyPond 乐谱。代码在你的电脑上渲染后录成视频。

</details>

<details>
<summary><b>这些 Claude Fable 5.2 提示词是原版吗？</b></summary>

是。每条提示词都和作者本人的帖子或回复逐字核对过，每个视频都是作者为这条提示词发的那一个，每张卡片都链接到出处。

</details>

<details>
<summary><b>这些 Claude Fable 5.2 提示词能免费用吗？成片归谁？</b></summary>

提示词和视频归各卡片署名的创作者所有。可以当作起点，转载前请看创作者的说明。

</details>

<details>
<summary><b>怎么用 API 跑 Claude Fable 5.2 视频提示词？</b></summary>

通过 Messages 或 Chat Completions 接口发给 claude-fable-5-2 模型，保存它返回的代码。经 APIKO 调用时单次回复最多输出 32K token，大型项目要在 Agent 里分多轮跑。

</details>

<details>
<summary><b>Claude Fable 5.2 用哪个 effort 档位？</b></summary>

Anthropic 默认是 high，Fable 5.2 每次请求都会思考。这里的音乐卡片用 Extra High；预告片用 medium，约 10 分钟跑完。

</details>

<details>
<summary><b>为什么我的 Claude Fable 5.2 结果和视频不一样？</b></summary>

每次运行结果都会不同，作者也可能用了别的 effort 档位、工具、已有项目或多轮修改。

</details>

<details>
<summary><b>Claude Fable 5.2 也能做音乐吗？</b></summary>

有几张卡片用 Web Audio 或 Python 在代码里合成声音。一支歌词视频用的是作者自己的歌，LilyPond 卡片直接写乐谱。

</details>

<details>
<summary><b>做视频该用 Claude Fable 5.2 还是 Claude Opus 5.5？</b></summary>

Anthropic 建议先用 Opus 5.5，遇到更难、更长的任务再换 Fable 5.2。我们的 Claude Opus 5.5 视频提示词库可以拿来对比。

</details>


<a id="related"></a>
## 🔗 相关链接

- [Claude Fable 5.2 视频提示词 · apiko.app](https://apiko.app/zh/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-fable-5.2-video-prompts)
- [Claude Fable 5.2 模型页](https://apiko.app/zh/models/claude-fable-5-2?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-fable-5.2-video-prompts)
- [Claude API 文档](https://apiko.app/zh/docs/api-manual/text-series/claude?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-fable-5.2-video-prompts)
- [Claude Opus 5.5 视频提示词](https://apiko.app/zh/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-fable-5.2-video-prompts)
- [APIKO 对话](https://apiko.app/zh/chat?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-fable-5.2-video-prompts)
- [APIKO API 代码示例](https://github.com/tong0619453646-dev/apiko-ai-api-examples)

**更多提示词合集**

- [Awesome Kling 4.5 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.5-prompts/blob/main/README_zh-CN.md)
- [Awesome HappyWan Prompts](https://github.com/tong0619453646-dev/awesome-happywan-prompts/blob/main/README_zh-CN.md)
- [Awesome Seedance 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.5-prompts/blob/main/README_zh-CN.md)
- [Awesome Seedance 2.0 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.0-prompts/blob/main/README_zh-CN.md)
- [Awesome Kling 4.0 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.0-prompts/blob/main/README_zh-CN.md)
- [Awesome GPT Image 2.6 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.6-prompts/blob/main/README_zh-CN.md)
- [Awesome Nano Banana 2.1 Prompts](https://github.com/tong0619453646-dev/awesome-nano-banana-2.1-prompts/blob/main/README_zh-CN.md)
- [Awesome GPT Image 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.5-prompts/blob/main/README_zh-CN.md)
- [Awesome GPT Image 2 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2-prompts/blob/main/README_zh-CN.md)
- [Awesome Claude Opus 5.5 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-opus-5.5-video-prompts/blob/main/README_zh-CN.md)
- [Awesome Seedream 5.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedream-5.5-prompts/blob/main/README_zh-CN.md)
- [Awesome Wan 3.0 Prompts](https://github.com/tong0619453646-dev/awesome-wan-3.0-prompts/blob/main/README_zh-CN.md)

<a id="license"></a>
## 📄 许可与出处

提示词和视频归各卡片署名的创作者所有，每张卡片都链接到原帖。标题、简介、译文和生成脚本采用 [CC BY 4.0](LICENSE) 许可。

如果这份合集帮你省了时间，点个 ⭐ 能让更多人看到。
