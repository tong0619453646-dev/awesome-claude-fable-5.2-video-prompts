<div align="center">

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=banner&utm_campaign=awesome-claude-fable-5.2-video-prompts"><img src="assets/banner.jpg" alt="Awesome Claude Fable 5.2 影片提示詞" width="100%"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey)](LICENSE)
[![Prompts](https://img.shields.io/badge/Prompts-97_cases-111111)](README_zh-TW.md#menu)
[![Try Claude Fable 5.2 on APIKO](https://img.shields.io/badge/Try_Claude_Fable_5.2-on_APIKO-4F46E5)](https://apiko.app/zh-tw/models/claude-fable-5-2?utm_source=github&utm_medium=badge&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=model_try)
[![Claude Fable 5.2 API docs](https://img.shields.io/badge/Claude_Fable_5.2-API_docs-111111)](https://apiko.app/zh-tw/docs/api-manual/text-series/claude?utm_source=github&utm_medium=badge&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=docs)

[![🇺🇸 English](https://img.shields.io/badge/%F0%9F%87%BA%F0%9F%87%B8_English-Default-4F46E5)](README.md)
[![🇨🇳 简体中文](https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3_%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-CN.md)
[![🇹🇼 繁體中文](https://img.shields.io/badge/%F0%9F%87%B9%F0%9F%87%BC_%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-Current-111111)](README_zh-TW.md)
[![🇰🇷 한국어](https://img.shields.io/badge/%F0%9F%87%B0%F0%9F%87%B7_%ED%95%9C%EA%B5%AD%EC%96%B4-%EB%B3%B4%EA%B8%B0-4F46E5)](README_ko.md)

</div>

# Awesome Claude Fable 5.2 影片提示詞

<a id="introduction"></a>
## 🌟 簡介

**Claude Fable 5.2 影片提示詞：97 條真實提示詞和它們做出的影片，從 WebGL 滑桿、Three.js 場景到 Blender 動畫和 LilyPond 音樂。**

Claude Fable 5.2 影片提示詞，收集自發表後頭幾天創作者公開的作品。每張卡片都有作者原文提示詞和它做出的影片，可以直接複製對照。 所有成品影片都能在 GitHub 頁面上直接播放。

線上搜尋與篩選： [apiko.app/claude-fable-5-2-video-prompts](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=intro).

> [!NOTE]
> 提示詞保持作者發布時的原文，所以大多是英文；標題與簡介由我們撰寫。每則都署名作者並連結原帖。

<a id="quick-start"></a>
## 🚀 快速開始

**網頁上用：** 每則都有「在 APIKO 執行」連結，會在 [apiko.app](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=browser) 開啟這則範例；點「使用」，提示詞就會填進 Claude Fable 5.2 試用台。

**用 API：** 先建立 [APIKO API 金鑰](https://apiko.app/zh-tw/dashboard/apikeys?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=api_key)，把提示詞送到 Messages API。Claude 回傳程式碼，在你的電腦上執行它來算出影片。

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

介面: `POST https://api.apiko.app/v1/messages` (送出提示詞)

<a id="how-to-write"></a>
## ✍️ 怎麼寫 Claude Fable 5.2 影片提示詞

Claude Fable 5.2 輸出的是程式碼，不是影片檔。程式碼在你的電腦上算圖並逐格錄下來。先決定路線，並在提示詞裡寫明。

- **單一自包含頁面** · `單一 HTML + WebGL 或 Canvas + Web Audio +「不用任何函式庫」` — 兩張音量滑桿卡片要求一個頁面裡只用原生 WebGL2、Web Audio 和像素緩衝。這種頁面在瀏覽器打開就能錄影。
- **Three.js 加影格時鐘** · `場景 + 長度 + 尺寸 + 影格率 + window.renderAt(t)` — 體素巴黎那張卡要求提供 renderAt(t)，可以按固定影格率逐格擷取。影片要求精確、不能靠即時錄影時就這樣寫。
- **Remotion 或 HyperFrames** · `框架 + 長度 + 要賣什麼 + 專案目錄` — 預告片類卡片點名 HyperFrames 或 Remotion，並在專案裡執行，讓模型先讀真實的產品再寫片子。
- **Blender 和 LilyPond** · `工具 + 主題 + 算圖設定，或「只要程式碼區塊」` — 動畫短片在 Blender 裡用 Python 搭每個鏡頭；音樂卡片只要 LilyPond 程式碼。兩者都要在本機裝好對應工具，才能把程式碼變成影片。
- **每次都要寫清楚的** · `長度 + 解析度 + 影格率 + effort + 你提供的素材` — 寫了長度的卡片都拿到了對應長度。要說明你會提供哪些素材（歌曲、歌詞、專案目錄、參考影片），這裡有五張卡片依賴它們。

**這些 Claude Fable 5.2 案例說明了什麼**

- **一句話可能就夠** UFO、Logo 揭幕和「只用程式碼」的發表片都只有一句話。長規格是為了精確的效果，例如 6,000 字的滑桿研究。
- **創作者報了成本** 兩個滑桿分別花了 $7.48 和 $8.43；自製發表片跑了 57 分鐘，按 API 價約 $21。長任務要留預算。
- **大工程要用 Agent 跑** 60 秒發表片呼叫了 Opus 5.5 子代理，犯罪題材遊戲跑了兩個多小時。這類要在 Claude Code 等 Agent 裡跑，不是一次 API 呼叫。
- **effort 有影響** 音樂卡片用 Extra High，巫師短片用 high，預告片用 medium。Fable 5.2 每次請求都會思考，預設是 high。
- **Opus 5.5 依然接近** 有兩位作者在兩個模型上跑了同一條提示詞，其中一位更喜歡 Opus 5.5 的結果。換模型前先用自己的點子比一比。

<a id="menu"></a>
## 📑 目錄

- [✨ 動態設計](#motion-graphics) (31)
  - [兩句話做一支告別 Opus 5.5 的作品集短片](#motion-graphics-01)
  - [粒子文字變成星系、雙螺旋，最後拼出你的名字](#motion-graphics-02)
  - [一根潛入海底世界的音量滑桿](#motion-graphics-03)
  - [從黑夜滑到清晨的溫馨小屋開關](#motion-graphics-04)
  - [鉻金屬質感的 3D Logo 揭幕](#motion-graphics-05)
  - [一句話 15 秒動態設計師作品集](#motion-graphics-06)
  - [30 秒動態設計作品集，自帶配樂](#motion-graphics-07)
  - [先秀技術、再打動人的展示短片](#motion-graphics-08)
  - [「讓我看你現在最強的影片」](#motion-graphics-09)
  - [一次成片：講給高中生聽的火箭原理](#motion-graphics-10)
  - [鵜鶘騎腳踏車 SVG 測試](#motion-graphics-11)
  - [單行道紅綠燈的 Python 模擬](#motion-graphics-12)
  - [冰之大教堂比較測試：速度與成本](#motion-graphics-13)
  - [破毯而出的眼鏡蛇：雙模型盲測比較](#motion-graphics-14)
  - [把散落筆記整理成「第二大腦」的提示詞](#motion-graphics-16)
  - [不用 After Effects 做出 Vox 風格紀錄片](#motion-graphics-17)
  - [非程式碼繪畫工具鏈實測效果評估](#motion-graphics-18)
  - [無 Blender 無技能，純程式碼產出的 15 秒履歷作品集短片](#motion-graphics-19)
  - [帶硬編碼風控閘門的一人量化策略工作流展示](#motion-graphics-20)
  - [搭配 Seedance 2.5 製作的剪紙木偶動畫](#motion-graphics-21)
  - [單鏡頭夜景分鏡接 Seedance 2.5 一鏡到底成片](#motion-graphics-22)
  - [搭配 Seedance 2.5 製作的 18 秒方形動態短片](#motion-graphics-23)
  - [純程式碼螃蟹視角水下世界（附物理穿模檢討）](#motion-graphics-24)
  - [附帶風格範本的 23 秒風格化動畫短片](#motion-graphics-25)
  - [11 秒自訂介面載入動態](#motion-graphics-26)
  - [15 秒從零復刻並自動捲動瀏覽社群動態牆介面](#motion-graphics-27)
  - [一句開放提示詞一次產生 64 秒動態圖形短片](#motion-graphics-28)
  - [把擷取出的代理系統提示詞放進 Opus 5.5 跑複雜任務](#motion-graphics-29)
  - [早期動態實測未入選片段 4K 合集](#motion-graphics-30)
  - [自己造畫筆工具並逐筆錄製的自畫像油畫過程](#motion-graphics-31)
  - [高辨識度儀表板開發與審查閉環](#motion-graphics-35)
- [🚀 發表與宣傳](#product-launch) (13)
  - [呼叫 Opus 5.5 子代理做的 60 秒發表片](#product-launch-01)
  - [「做你自己的發表影片，只用程式碼」](#product-launch-02)
  - [用 HyperFrames 做的課程社群預告片](#product-launch-03)
  - [一條提示詞做出發表會質感的知識站宣傳片](#product-launch-04)
  - [照著參考片給 BlewUp 做的發表影片](#product-launch-05)
  - [可彎曲 90 度的手部網格與 4K 細節貼圖](#product-launch-06)
  - [借參考儲存庫結構拆解做出 60 格動畫](#product-launch-07)
  - [用自訂技能產生的 50 秒一鏡到底機場運轉](#product-launch-08)
  - [單頁 HTML 3D 產品攝影棚：Opus 5.5 速度與成本比較](#product-launch-09)
  - [「如果月球消失會怎樣？」阿拉伯語動態排版科普](#product-launch-10)
  - [把任意圖片轉成可匯出的動態像素風 HTML 頁面](#product-launch-11)
  - [極簡起手範本產生的 20 秒產品發表片](#product-launch-12)
  - [超寫實第一人稱射擊遊戲預告片](#product-launch-13)
- [🎞️ 短片](#short-film) (13)
  - [蒸汽火車變形成機器人的 2D 動畫短片](#short-film-01)
  - [UFO 降落 51 區並和人類打招呼](#short-film-02)
  - [小巫師親手造出並發表 Fable 5.2](#short-film-03)
  - [劍齒虎捕獵，純程式碼動畫](#short-film-04)
  - [一鏡到底，60 秒看完人類藝術史](#short-film-05)
  - [《936》：用週末數完一生的短片](#short-film-06)
  - [電腦圖學發展史動畫短片](#short-film-07)
  - [搭配 Seedance 2.5 製作的 50 秒短片](#short-film-08)
  - [撕開地毯躍出的獅子：雙模型盲測](#short-film-09)
  - [單條提示詞產生的 4K 文字演變史短片](#short-film-10)
  - [提煉八條寫真審美法則交給生圖模型出九宮格](#short-film-11)
  - [像素法術動畫改寫：藍袍巫師變火球蜥蜴人](#short-film-12)
  - [小畫家風格AI奇點爆發科幻短片](#short-film-13)
- [• 3D 場景](#3d-scenes) (14)
  - [用 Blender 搭的古耶路撒冷沉浸式 3D 模型](#3d-scenes-01)
  - [1888 年的懸浮體素巴黎，逐格算圖](#3d-scenes-02)
  - [WebGL 即時模擬的寫實蜂蜜](#3d-scenes-03)
  - [拆開又裝回去的樹莓派 5](#3d-scenes-04)
  - [Papertrails：無限展開的立體摺紙世界](#3d-scenes-05)
  - [單條提示詞耗時數小時產生的 3D 房屋](#3d-scenes-06)
  - [零外部素材的六個純程式碼 Three.js 3D 世界](#3d-scenes-07)
  - [逐格復刻 Sphere 球形巨幕 Grok Bot 廣告](#3d-scenes-08)
  - [單頁 HTML 火箭發射場：GLM-5.4 與雙模型審美對照](#3d-scenes-09)
  - [面向 Three.js FPS 的核彈小鎮風格兩層房屋](#3d-scenes-13)
  - [Blender Cycles 航拍密林古村落（4K / 2,880 格）](#3d-scenes-14)
  - [一句話透過 Blender MCP 產生低多邊形浮空島](#3d-scenes-15)
  - [OSM 路徑轉樣條線與地形塑形](#3d-scenes-18)
  - [Three.js海上暴雨直升機](#3d-scenes-19)
- [• 遊戲](#games) (12)
  - [一次生成的 Three.js 3D 籃球遊戲](#games-01)
  - [80 年代邁阿密風格城市裡的開放世界遊戲](#games-02)
  - [三天做出的瀏覽器魂系 3D 動作遊戲](#games-03)
  - [原生 WebGPU 無人值守產生的海島第一人稱射擊遊戲](#games-05)
  - [節拍同步的像素風動畫 OP 剪輯](#games-06)
  - [自動綁骨與 PBR 貼圖的 3D 方塊飛龍遊戲資產](#games-07)
  - [用 /advisor 顧問模式省下一半 3D 遊戲產生費用](#games-08)
  - [駿馬踏水飛奔：四套工作流物理與畫風橫評](#games-09)
  - [跳過 Blender 與 Three.js 的原生 WebGL/GLSL 快速原型](#games-10)
  - [1888 年建造中的艾菲爾鐵塔體素浮島](#games-13)
  - [含完整規則與 AI 隊友的 Three.js 3D 籃球遊戲](#games-14)
  - [擬真 GBC 掌機與可玩展示](#games-16)
- [• 音樂](#music) (14)
  - [用 LilyPond 寫的 G 小調巴赫風格聖詠](#music-01)
  - [給歌和歌詞做的日語歌詞動態影片](#music-02)
  - [從一個點長成整個世界：著色器影片配程式合成音樂](#music-03)
  - [用 LilyPond 寫的完整巴赫風格管風琴賦格](#music-04)
  - [逐格逆向拆解參考影片產生復刻提示詞](#music-05)
  - [Blender 模組化 Bugatti Tourbillon 組裝展示片](#music-06)
  - [17 個代理協作的 2 分鐘 Three.js 八世界短片](#music-07)
  - [多代理協作的影片剪輯導演工作流](#music-08)
  - [串聯 9 個開源工具全流程做出 90 秒動畫短片](#music-09)
  - [Three.js + FFmpeg 批次製作 60 秒 Roblox 風格故事短影片](#music-10)
  - [368 行單頁 HTML 一次做出 60 秒暴風雨短片](#music-12)
  - [用 LilyPond 編寫 G 小調四聲部巴哈風格聖詠](#music-13)
  - [破曉開關：WebGL2 折射玻璃滑桿與像素小屋](#music-14)
  - [用於首屏嵌入的高衝擊力能力展示短片](#music-15)
- [❓ 常見問題](#faq)
- [🔗 相關連結](#related)

<a id="motion-graphics"></a>
## ✨ 動態設計

> 作品集短片、Logo 揭幕、介面開關和科普講解，用 HTML、SVG、WebGL 和著色器畫出來。 · 31 則

<a id="motion-graphics-01"></a>
### 1. 兩句話做一支告別 Opus 5.5 的作品集短片

作者 [@kaif9998](https://x.com/kaif9998) · 15 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-01#motion-graphics-01)** · [原帖](https://x.com/kaif9998/status/2119903824848761287)

在 Claude Code 裡先要一段 15 秒告別影片，再補一句「做成作品集」。

https://github.com/user-attachments/assets/9e5b1c2c-c8a4-42e2-8e4a-b09d24ed1cc7

**提示詞:**

```text
Claude Code , two prompts:

1. "make a 15 second animated video that says final goodbye to Opus 5.5 as Fable 5.2 is here and I switched to it"
2. "make the video like it's your showreel"
```

<a id="motion-graphics-02"></a>
### 2. 粒子文字變成星系、雙螺旋，最後拼出你的名字

作者 [@ici_dab](https://x.com/ici_dab) · 68 秒 · 1:1 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-02#motion-graphics-02)** · [原帖](https://x.com/ici_dab/status/2119901910237098351)

一段開放需求：做一個最能震撼人、能直接分享的作品。結果是帶配樂的互動式粒子動畫。

https://github.com/user-attachments/assets/87dcae6e-5db0-493b-af51-7728f885e228

**提示詞:**

```text
the prompt: "I need you to create the most impressive thing I can share with people when you launch. It needs to be embeddable in a post and i can preface it however you like. it needs to have a visceral impact on people to show what you can do and the range of capabilities. It should grab them quickly. Be amazingly clever about this."
```

<a id="motion-graphics-03"></a>
### 3. 一根潛入海底世界的音量滑桿

作者 [@N1njaCodex](https://x.com/N1njaCodex) · 11 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-03#motion-graphics-03)** · [原帖](https://x.com/N1njaCodex/status/2119883560937001387)

長規格說明：純 WebGL2 + Web Audio、不用任何函式庫的開關元件。作者說這次花了 $7.48。

https://github.com/user-attachments/assets/881af4cb-a87b-4dc0-a277-595d823729f8

**提示詞:**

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
### 4. 從黑夜滑到清晨的溫馨小屋開關

作者 [@vib3coded](https://x.com/vib3coded) · 13 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-04#motion-graphics-04)** · [原帖](https://x.com/vib3coded/status/2119876781700505627)

同一套「材質研究」格式，單頁 WebGL2 + Web Audio。作者說用了 10 分鐘、$8.43。

https://github.com/user-attachments/assets/43693a77-956f-4518-87de-c64e9c99b327

**提示詞:**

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
### 5. 鉻金屬質感的 3D Logo 揭幕

作者 [@hello_amani](https://x.com/hello_amani) · 36 秒 · 1:1 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-05#motion-graphics-05)** · [原帖](https://x.com/hello_amani/status/2119873980786237842)

一句話：用鉻金屬和網格做我的 Logo 3D 揭幕，多迭代幾輪。

https://github.com/user-attachments/assets/a73ee82d-e624-4214-822d-db0306296688

**提示詞:**

```text
the prompt was: make my logo reveal in 3D with chromatic metal and grids
and bunch of iteration
```

<a id="motion-graphics-06"></a>
### 6. 一句話 15 秒動態設計師作品集

作者 [@himanshutwtxs](https://x.com/himanshutwtxs) · 15 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-06#motion-graphics-06)** · [原帖](https://x.com/himanshutwtxs/status/2120017106804900304)

很多人在 Opus 5.5 上跑過的同一句話，換成 Fable 5.2：緩動、字體、景深、節奏都在一支片裡。

https://github.com/user-attachments/assets/e708f162-826c-4b84-86d5-3ca6a64080d3

**提示詞:**

```text
make a dynamic 15-second motion graphics video that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out
```

<a id="motion-graphics-07"></a>
### 7. 30 秒動態設計作品集，自帶配樂

作者 [@Leviwoyun](https://x.com/Leviwoyun) · 30 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-07#motion-graphics-07)** · [原帖](https://x.com/Leviwoyun/status/2119955625820258308)

中文提示詞：做一支 30 秒動態圖形短片，當成履歷裡的作品集，盡情發揮。作者說動態加配樂一共花了 24 分鐘。

https://github.com/user-attachments/assets/8a25fd28-1ad4-4b78-b175-41758d66148b

**提示詞:**

```text
制作一段 30 秒动态图形短片，展现作为动态设计师出众的实力，就当做用于简历的个人作品集，请尽情发挥
```

<a id="motion-graphics-08"></a>
### 8. 先秀技術、再打動人的展示短片

作者 [@rute1203d](https://x.com/rute1203d) · 146 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-08#motion-graphics-08)** · [原帖](https://x.com/rute1203d/status/2120077147872391540)

日語提示詞：你是世界頂尖的影片創作者，先展示技術，再讓人感動。作者說後半段的走向完全沒想到。

https://github.com/user-attachments/assets/c25fc8ca-af85-42fc-afd6-301dd48858f2

**提示詞:**

```text
あなたが世界有数の動画クリエイターです...
今の実力を見せつける最高の動画を作ってください
技術をみせその後感動を見せる
```

<a id="motion-graphics-09"></a>
### 9. 「讓我看你現在最強的影片」

作者 [@suna_gaku](https://x.com/suna_gaku) · 89 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-09#motion-graphics-09)** · [原帖](https://x.com/suna_gaku/status/2119952985933697063)

一句日語提示詞。作者在前一則貼文裡說，模型先從作曲開始，再圍繞音樂做碎形、流體和聲音的畫面。

https://github.com/user-attachments/assets/265a9dcb-7304-430e-b8c2-d9a4680c0c03

**提示詞:**

```text
今の実力を見せつける最強の動画を見せて
```

<a id="motion-graphics-10"></a>
### 10. 一次成片：講給高中生聽的火箭原理

作者 [@Hunter_Weiss](https://x.com/Hunter_Weiss) · 118 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-10#motion-graphics-10)** · [原帖](https://x.com/Hunter_Weiss/status/2119932937642946900)

一條提示詞：做一支能拿去分享的 Fable 5.2 影片，用高中程度講清楚火箭原理。成片約 2 分鐘，附字幕和圖解。

https://github.com/user-attachments/assets/74f751a4-8927-4248-b604-8d0160907c32

**提示詞:**

```text
I need you to create the most impressive video I can share with people about Fable 5.2, explaining rocket science as if it were for someone with a high school education.
```

<a id="motion-graphics-11"></a>
### 11. 鵜鶘騎腳踏車 SVG 測試

作者 [@leo114119](https://x.com/leo114119) · 31 秒 · 2:1 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-11#motion-graphics-11)** · [原帖](https://x.com/leo114119/status/2119943368079802645)

作者從 B 站看到的中文提示詞：一個 HTML 檔，用 SVG 畫鵜鶘騎腳踏車。用 MAX 跑，作者覺得自然流暢，但沒有之前那些擬真細節。

https://github.com/user-attachments/assets/63884b16-478d-4912-95df-57364209c6c5

**提示詞:**

```text
创建一个Html文件，使用svg 绘制一只鹈鹕骑自行车的动画
```

<a id="motion-graphics-12"></a>
### 12. 單行道紅綠燈的 Python 模擬

作者 [@diegocabezas01](https://x.com/diegocabezas01) · 26 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-12#motion-graphics-12)** · [原帖](https://x.com/diegocabezas01/status/2119978348440866912)

High 檔位的一句話：車輛隨機抵達、在路口排隊，並即時畫出排隊長度。作者把同一句也交給 GPT-6 Astra，說兩邊都做得很好。

https://github.com/user-attachments/assets/45de3523-a584-4c66-96aa-0d9284cdbeb2

**提示詞:**

```text
write a python code that visualizes how a traffic light works in a one way street with cars entering at random rate.
```

<a id="motion-graphics-13"></a>
### 13. 冰之大教堂比較測試：速度與成本

作者 [@EnvolDev](https://x.com/EnvolDev) · 25 秒 · 1:1 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-13#motion-graphics-13)** · [原帖](https://x.com/EnvolDev/status/2119907318729245180)

同一套冰川、帆船與鯨魚場景提示詞：Fable 5.2 花費 $81.10、耗時 1 小時 56 分 52 秒，Opus 5.5 花費 $45.97、耗時 3 小時 11 分 26 秒。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-13#motion-graphics-13"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-13.webp" width="560" alt="冰之大教堂比較測試：速度與成本 – Claude Fable 5.2"></a>

**提示詞:**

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
### 14. 破毯而出的眼鏡蛇：雙模型盲測比較

作者 [@kinderlayer](https://x.com/kinderlayer) · 30 秒 · 9:16 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-14#motion-graphics-14)** · [原帖](https://x.com/kinderlayer/status/2120890033833922611)

同一句「眼鏡蛇撕裂宮殿地毯竄出」分別跑在 Fable 5.2 與 Gemini 4 Argon 上，對比黑曜石熔岩風與紅金銳利風的成片表現。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-14#motion-graphics-14"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-14.webp" width="320" alt="破毯而出的眼鏡蛇：雙模型盲測比較 – Claude Fable 5.2"></a>

**提示詞:**

```text
this is f*cking wild - one of these cobras cost way more to make than the other.

same prompt, two models, a cobra tearing its way up through a palace carpet.

Claude Fable 5.2 · Gemini 4 Argon

one came out carved from obsidian and molten lava, cracks glowing from the inside. the other went bold and bright, red and gold, clean and sharp.

the catch: the fancier the model, the more it burns to run. so I didn’t touch a thing and I’m not telling you which one costs more - you call it: which cobra looks like the one actually worth paying for?

Fable or Gemini? drop your pick
```

<a id="motion-graphics-16"></a>
### 15. 把散落筆記整理成「第二大腦」的提示詞

作者 [@soniacuts](https://x.com/soniacuts) · 24 秒 · 2:3 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-16#motion-graphics-16)** · [原帖](https://x.com/soniacuts/status/2125193256518529409)

西班牙語提示詞，先問 5 個問題釐清工作流，再把雜亂筆記與連結整理成互相連結的主題頁面並附上每週回顧結構。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-16#motion-graphics-16"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-16.webp" width="320" alt="把散落筆記整理成「第二大腦」的提示詞 – Claude Fable 5.2"></a>

**提示詞:**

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
### 16. 不用 After Effects 做出 Vox 風格紀錄片

作者 [@naometzger](https://x.com/naometzger) · 50 秒 · 9:16 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-17#motion-graphics-17)** · [原帖](https://x.com/naometzger/status/2120269096574939254)

以「63 億美元駭客案」為題的 49.5 秒直式解說，透過每 0.25 秒抽格研究參考片、PM 對話寫簡報與編號修改清單在對話裡迭代成片。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-17#motion-graphics-17"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-17.webp" width="320" alt="不用 After Effects 做出 Vox 風格紀錄片 – Claude Fable 5.2"></a>

**提示詞:**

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
### 17. 非程式碼繪畫工具鏈實測效果評估

作者 [@internetphysics](https://x.com/internetphysics) · 60 秒 · 2:1 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-18#motion-graphics-18)** · [原帖](https://x.com/internetphysics/status/2119903808935313778)

脫離程式碼與文字輸出、改用自訂「繪畫工具鏈」產出的 60 秒成果展示，作者認為已超越業餘手繪水準但工具鏈仍有調整空間。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-18#motion-graphics-18"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-18.webp" width="560" alt="非程式碼繪畫工具鏈實測效果評估 – Claude Fable 5.2"></a>

**提示詞:**

```text
The final result is pretty mid! Though certainly better than an amateur human would be able to create I think

I'm sure there are also plenty of improvements to be made to the "painting harness" as well as the tool itself. That said I think this is around what I would expect an advanced model to be able to achieve on something that does not involve writing code/text
```

<a id="motion-graphics-19"></a>
### 18. 無 Blender 無技能，純程式碼產出的 15 秒履歷作品集短片

作者 [@MatinSenPai](https://x.com/MatinSenPai) · 15 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-19#motion-graphics-19)** · [原帖](https://x.com/MatinSenPai/status/2120210882382971263)

波斯語貼文實測經典的「15 秒動態設計師履歷作品集」一句英文提示詞，不用任何 MCP 或外部技能，作者稱 API 花費約 $11。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-19#motion-graphics-19"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-19.webp" width="560" alt="無 Blender 無技能，純程式碼產出的 15 秒履歷作品集短片 – Claude Fable 5.2"></a>

**提示詞:**

```text
ببینید Fable 5.2 چی ساخت فقط با یه پرامپت:) نه بلندر، نه mcp خاصی، نه Skill، هیچی. کد خالص
زیباتر از همه‌شون بوده تا به الان، اما مصرفش هم از همه بالاتر. 11 دلار API مصرف کرد و 50-60 درصد از لیمیت 5 ساعته‌ام. این هم پرامپت همیشگی:
make a dynamic 15-second motion graphics video that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out.
```

<a id="motion-graphics-20"></a>
### 19. 帶硬編碼風控閘門的一人量化策略工作流展示

作者 [@velesxbt](https://x.com/velesxbt) · 24 秒 · 3:4 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-20#motion-graphics-20)** · [原帖](https://x.com/velesxbt/status/2125280167572677110)

單頁架構展示：高階模型提出策略、小模型做樣本外回測，再由固定程式碼強制執行單筆 2% 部位上限、30 天模擬盤與全鏈路日誌。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-20#motion-graphics-20"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-20.webp" width="320" alt="帶硬編碼風控閘門的一人量化策略工作流展示 – Claude Fable 5.2"></a>

**提示詞:**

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
### 20. 搭配 Seedance 2.5 製作的剪紙木偶動畫

作者 [@abxxai](https://x.com/abxxai) · 15 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-21#motion-graphics-21)** · [原帖](https://x.com/abxxai/status/2125229525856633000)

在 FishCreativeHQ 工作流中結合 Fable 5.2 與 Seedance 2.5 產出的 15 秒紙偶定格質感動畫。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-21#motion-graphics-21"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-21.webp" width="560" alt="搭配 Seedance 2.5 製作的剪紙木偶動畫 – Claude Fable 5.2"></a>

**提示詞:**

```text
Fable 5.2 and Seedance 2.5 just nailed paper puppet animation

made in @FishCreativeHQ workflow + prompts below 👇
```

<a id="motion-graphics-22"></a>
### 21. 單鏡頭夜景分鏡接 Seedance 2.5 一鏡到底成片

作者 [@socialwithaayan](https://x.com/socialwithaayan) · 16 秒 · 3:4 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-22#motion-graphics-22)** · [原帖](https://x.com/socialwithaayan/status/2121610443714343220)

由 Fable 5.2 依單一構想拆分夜景分鏡並交由 Seedance 2.5 一鏡拍攝，第 10 秒流暢推近皮膚特寫。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-22#motion-graphics-22"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-22.webp" width="320" alt="單鏡頭夜景分鏡接 Seedance 2.5 一鏡到底成片 – Claude Fable 5.2"></a>

**提示詞:**

```text
Fable 5.2 just directed a full night scene from one idea..

Seedance 2.5 shot it in one take. the zoom into her skin at 10s is the part that gets me 👀

full breakdown + every prompt below 👇
```

<a id="motion-graphics-23"></a>
### 22. 搭配 Seedance 2.5 製作的 18 秒方形動態短片

作者 [@abxxai](https://x.com/abxxai) · 18 秒 · 1:1 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-23#motion-graphics-23)** · [原帖](https://x.com/abxxai/status/2120863770486710542)

展示 Fable 5.2 搭配 Seedance 2.5 工作流產生的 1080×1080 方形動態短片（完整拆解見原貼文回覆）。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-23#motion-graphics-23"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-23.webp" width="560" alt="搭配 Seedance 2.5 製作的 18 秒方形動態短片 – Claude Fable 5.2"></a>

**提示詞:**

```text
wtf.. i made this with Fable 5.2 and Seedance 2.5

nobody's teaching the actual workflow behind these.. so here it is

full breakdown + every prompt below 👇
```

<a id="motion-graphics-24"></a>
### 23. 純程式碼螃蟹視角水下世界（附物理穿模檢討）

作者 [@DanielZambrini](https://x.com/DanielZambrini) · 28 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-24#motion-graphics-24)** · [原帖](https://x.com/DanielZambrini/status/2125200400638685608)

100% 純程式碼一次產生的水下螃蟹視角短片，作者指出蟹鉗穿透沙地與海浪物理回饋仍需第二輪修正。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-24#motion-graphics-24"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-24.webp" width="560" alt="純程式碼螃蟹視角水下世界（附物理穿模檢討） – Claude Fable 5.2"></a>

**提示詞:**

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
### 24. 附帶風格範本的 23 秒風格化動畫短片

作者 [@pradeepXkapoor](https://x.com/pradeepXkapoor) · 24 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-25#motion-graphics-25)** · [原帖](https://x.com/pradeepXkapoor/status/2125298607557685750)

時長 23.4 秒的 1080p 風格化動畫展示，作者配套提供了成片提示詞及可複用的藝術風格提示詞。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-25#motion-graphics-25"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-25.webp" width="560" alt="附帶風格範本的 23 秒風格化動畫短片 – Claude Fable 5.2"></a>

**提示詞:**

```text
This is not Opus 5.6, this is Fable 5.2

Adding the prompt for this exact animation plus a style prompt if you want to create something similar with a similar style and artistic vision
```

<a id="motion-graphics-26"></a>
### 25. 11 秒自訂介面載入動態

作者 [@seanaiux](https://x.com/seanaiux) · 12 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-26#motion-graphics-26)** · [原帖](https://x.com/seanaiux/status/2120279835020804164)

根據簡短提示詞產生的 11.5 秒 1080p UI 載入過場動態展示。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-26#motion-graphics-26"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-26.webp" width="560" alt="11 秒自訂介面載入動態 – Claude Fable 5.2"></a>

**提示詞:**

```text
Asked Fable 5.2 to make a loading animation. The result is Insane!

Free prompt ↓
```

<a id="motion-graphics-27"></a>
### 26. 15 秒從零復刻並自動捲動瀏覽社群動態牆介面

作者 [@leopardracer](https://x.com/leopardracer) · 24 秒 · 9:16 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-27#motion-graphics-27)** · [原帖](https://x.com/leopardracer/status/2121977285221720283)

在 Claude Code 裡只輸入一句 `rebuild <url>`，15 秒內逐塊拼出載入動畫、側邊欄、分頁、熱門榜與貼文卡片並開始捲動動態牆。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-27#motion-graphics-27"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-27.webp" width="320" alt="15 秒從零復刻並自動捲動瀏覽社群動態牆介面 – Claude Fable 5.2"></a>

**提示詞:**

```text
ah sh*t claude fable 5.2 just rebuilt twitter from scratch in 15 seconds and started scrolling the feed

i opened claude code, typed "rebuild https://t.co/BUieT37Sy2" and went to make tea. by the time it was ready the timeline was already on my screen

the loading animation, the sidebar, the tabs, the trending section, every post card. it put the whole interface together piece by piece and then started scrolling like nothing happened

this is the same model that ran 1,000 agents to formalize fermat's last theorem in 30 hours. a social network is apparently what it does when the task is easy

the recording is 24 seconds. 15 of those are the build, the rest is me watching it scroll

the exact prompt is in the reply ↓
```

<a id="motion-graphics-28"></a>
### 27. 一句開放提示詞一次產生 64 秒動態圖形短片

作者 [@moritzkremb](https://x.com/moritzkremb) · 64 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-28#motion-graphics-28)** · [原帖](https://x.com/moritzkremb/status/2119936176714875126)

僅輸入一句不設限的動態圖形要求，一次做出 64 秒 1080p 完整動態序列。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-28#motion-graphics-28"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-28.webp" width="560" alt="一句開放提示詞一次產生 64 秒動態圖形短片 – Claude Fable 5.2"></a>

**提示詞:**

```text
Fable 5.2 one shot

Prompt: "Make the most incredible, impressive motion graphic video
```

<a id="motion-graphics-29"></a>
### 28. 把擷取出的代理系統提示詞放進 Opus 5.5 跑複雜任務

作者 [@monokern](https://x.com/monokern) · 20 秒 · 4:5 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-29#motion-graphics-29)** · [原帖](https://x.com/monokern/status/2121583598998262156)

在 Opus 5.5 對話中掛載 `FABLE-5.2.md`，實測其拆分子任務給子代理、工具報錯自動換路與完工前自檢的行為差異。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-29#motion-graphics-29"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-29.webp" width="320" alt="把擷取出的代理系統提示詞放進 Opus 5.5 跑複雜任務 – Claude Fable 5.2"></a>

**提示詞:**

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
### 29. 早期動態實測未入選片段 4K 合集

作者 [@amihai](https://x.com/amihai) · 14 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-30#motion-graphics-30)** · [原帖](https://x.com/amihai/status/2119894821255205099)

13.7 秒 3840×2160 超高畫質合集，收錄主展示片未採用的數段動態試驗片段。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-30#motion-graphics-30"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-30.webp" width="560" alt="早期動態實測未入選片段 4K 合集 – Claude Fable 5.2"></a>

**提示詞:**

```text
the above and a few more that didn't make the cut here:
```

<a id="motion-graphics-31"></a>
### 30. 自己造畫筆工具並逐筆錄製的自畫像油畫過程

作者 [@ZryMiller](https://x.com/ZryMiller) · 30 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-31#motion-graphics-31)** · [原帖](https://x.com/ZryMiller/status/2120327199496835137)

要求模型先做出能記錄每一筆觸的油畫工具，再用它畫出一幅表達「身為自己是什麼感覺」的作品並匯出 30 秒繪畫影片。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-31#motion-graphics-31"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-31.webp" width="560" alt="自己造畫筆工具並逐筆錄製的自畫像油畫過程 – Claude Fable 5.2"></a>

**提示詞:**

```text
I want you to create or find a tool you can use to generate an oil painting that allows you to take a video of you making each stroke. Then I want you to make a painting and video it of what it feels like to be you.
```

<a id="motion-graphics-35"></a>
### 31. 高辨識度儀表板開發與審查閉環

作者 [@0xAlhimik](https://x.com/0xAlhimik) · 22 秒 · 4:5 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-35#motion-graphics-35)** · [原帖](https://x.com/0xAlhimik/status/2125598244118106609)

使用 shadcn/ui、Tremor、Recharts 與 cmdk 建構前端儀表板，並在交付前執行設計審查修復。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-35#motion-graphics-35"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-35.webp" width="320" alt="高辨識度儀表板開發與審查閉環 – Claude Fable 5.2"></a>

**提示詞:**

```text
Design the dashboard for [my app] with Fable 5.2. Read the frontend-design skill first and commit to one bold direction. Build with shadcn/ui + Radix on Tailwind, Tremor KPI cards, Recharts for graphs, Sonner for toasts and a ⌘K palette with cmdk. Then run Impeccable critique and fix everything it flags before you show me.
```

<a id="product-launch"></a>
## 🚀 發表與宣傳

> 發表片和預告片，從一句「只用程式碼」到讓模型先調研整個專案目錄。 · 13 則

<a id="product-launch-01"></a>
### 32. 呼叫 Opus 5.5 子代理做的 60 秒發表片

作者 [@grafikcem](https://x.com/grafikcem) · 60 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-01#product-launch-01)** · [原帖](https://x.com/grafikcem/status/2119910525064937806)

土耳其語提示詞：在發表當天，用 Opus 5.5 子代理給 Fable 5.2 做一支 60 秒動畫宣傳片。

https://github.com/user-attachments/assets/5c70cca9-79e2-41f0-85a5-cc7a75118cd4

**提示詞:**

```text
Bugün duyurulmana özel Fable 5.2 modeli için opus 5.5 subagentları kullanarak kendine 60 saniyelik bir tanıtım animasyon filmi hazırla.
```

<a id="product-launch-02"></a>
### 33. 「做你自己的發表影片，只用程式碼」

作者 [@furkancavlakcom](https://x.com/furkancavlakcom) · 74 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-02#product-launch-02)** · [原帖](https://x.com/furkancavlakcom/status/2119896886345695521)

一句土耳其語。作者說用了 57 分鐘、按 API 價約 $21、1,702 行 Python、2,220 格，音樂也是合成的。

https://github.com/user-attachments/assets/73630cf7-74c1-40a2-8661-01130ec49748

**提示詞:**

```text
Kendi lansman videonu yap. Sadece kodla.
```

<a id="product-launch-03"></a>
### 34. 用 HyperFrames 做的課程社群預告片

作者 [@midudev](https://x.com/midudev) · 32 秒 · 9:16 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-03#product-launch-03)** · [原帖](https://x.com/midudev/status/2119876297304203273)

西班牙語提示詞，在作者自己的專案裡執行：要有聲音、動畫要炸，medium 檔位，約 10 分鐘。

https://github.com/user-attachments/assets/8066c1f5-8a96-4b12-8810-a3c7dd64175d

**提示詞:**

```text
El prompt:  Crea un trailer en video animado para compartir en redes sociales de este proyecto. Quiero que lo vendas de forma espectacular, que tenga sonido y animaciones brutales. Usa hyperframes.

Esfuerzo medio.
```

<a id="product-launch-04"></a>
### 35. 一條提示詞做出發表會質感的知識站宣傳片

作者 [@czzzzzzJ_](https://x.com/czzzzzzJ_) · 298 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-04#product-launch-04)** · [原帖](https://x.com/czzzzzzJ_/status/2120023093464682817)

在知識站專案目錄裡執行：先調研業務，只問一輪問題，然後直接成片，風格像蘋果發表會。

https://github.com/user-attachments/assets/591923c2-ce88-4a12-a29b-0d834d5d0200

**提示詞:**

```text
你现在在我的知识站项目目录下，完整地调研我知识站上所有的业务、提供的内容，以及我的商业模式。使用 opuscar这个库帮我生成我的知识站宣传视频，整体风格我希望是像苹果的发布会那种风格质感。素材可以自行搜索和获取截屏。关于我不了解的内容，DOC 文件夹下有我的个人介绍。在整个宣传片制作前，你有一次向我提问的机会，收集我的想法，然后我要求你直接成片。
```

<a id="product-launch-05"></a>
### 36. 照著參考片給 BlewUp 做的發表影片

作者 [@wangray](https://x.com/wangray) · 19 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-05#product-launch-05)** · [原帖](https://x.com/wangray/status/2120040640423850168)

一句中文提示詞：參考這支 launch video 的風格，給 BlewUp 做一支類似的影片。參考影片和產品要自己準備。

https://github.com/user-attachments/assets/a206b89f-5df7-44db-aca2-df94a0c86717

**提示詞:**

```text
参考这个 launch video 风格给 BlewUp 做一个类似的视频
```

<a id="product-launch-06"></a>
### 37. 可彎曲 90 度的手部網格與 4K 細節貼圖

作者 [@higgsfield_ai](https://x.com/higgsfield_ai) · 19 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-06#product-launch-06)** · [原帖](https://x.com/higgsfield_ai/status/2119893970897490135)

純程式碼建構 945 頂點、956 面的手部模型，每個關節加三圈循環邊，並用 4K 遮罩與高度圖產生皺紋、血管與傷口邊緣，每輪多角度算圖檢查。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-06#product-launch-06"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-06.webp" width="560" alt="可彎曲 90 度的手部網格與 4K 細節貼圖 – Claude Fable 5.2"></a>

**提示詞:**

```text
The fingers have to survive a 90° bend.

Claude built three edge loops around each joint so the mesh could bend without collapsing. The base model has 945 vertices and 956 faces.

Wrinkles, veins and wound edges came from 4K mask and height maps generated in code. Claude rendered the model from several angles after each pass to check the shape.
```

<a id="product-launch-07"></a>
### 38. 借參考儲存庫結構拆解做出 60 格動畫

作者 [@Motion_Viz](https://x.com/Motion_Viz) · 21 秒 · 3:2 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-07#product-launch-07)** · [原帖](https://x.com/Motion_Viz/status/2119917699128086532)

透過多步結構拆解提示詞引導模型先分析參考儲存庫與產品細節再輸出報告與方案，最終實現 60 FPS 流暢執行。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-07#product-launch-07"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-07.webp" width="560" alt="借參考儲存庫結構拆解做出 60 格動畫 – Claude Fable 5.2"></a>

**提示詞:**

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
### 39. 用自訂技能產生的 50 秒一鏡到底機場運轉

作者 [@elvar_official](https://x.com/elvar_official) · 50 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-08#product-launch-08)** · [原帖](https://x.com/elvar_official/status/2123037730233897060)

兩個 Claude Code 子代理依參考影格取色並寫出 3,277 行程式碼，讓拖車、貨車與客機依時間函式精準對齊軌跡，算圖前每 0.1 秒做一次碰撞檢查。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-08#product-launch-08"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-08.webp" width="560" alt="用自訂技能產生的 50 秒一鏡到底機場運轉 – Claude Fable 5.2"></a>

**提示詞:**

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
### 40. 單頁 HTML 3D 產品攝影棚：Opus 5.5 速度與成本比較

作者 [@choopyplug1](https://x.com/choopyplug1) · 22 秒 · 4:5 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-09#product-launch-09)** · [原帖](https://x.com/choopyplug1/status/2122435713597898755)

同題一次產生單檔 HTML 3D 產品展台：Opus 5.5 用一半時間完成（約 $2.11），Fable 5.2 觸發輸出上限重跑後花費約 $7.31。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-09#product-launch-09"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-09.webp" width="320" alt="單頁 HTML 3D 產品攝影棚：Opus 5.5 速度與成本比較 – Claude Fable 5.2"></a>

**提示詞:**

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
### 41. 「如果月球消失會怎樣？」阿拉伯語動態排版科普

作者 [@AhmedMadkhli](https://x.com/AhmedMadkhli) · 30 秒 · 9:16 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-10#product-launch-10)** · [原帖](https://x.com/AhmedMadkhli/status/2119949792314859692)

阿拉伯語提示詞從單一發想出發，用純程式碼畫出畫面、驅動阿拉伯語動態文字並合成配樂，30 秒成片不用剪輯軟體。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-10#product-launch-10"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-10.webp" width="320" alt="「如果月球消失會怎樣？」阿拉伯語動態排版科普 – Claude Fable 5.2"></a>

**提示詞:**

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
### 42. 把任意圖片轉成可匯出的動態像素風 HTML 頁面

作者 [@aimikoda](https://x.com/aimikoda) · 10 秒 · 3:4 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-11#product-launch-11)** · [原帖](https://x.com/aimikoda/status/2121667594289565871)

單頁 HTML 內的 Canvas 2D 動畫：從原圖取樣約 100 色鋪成不超過 512px 網格，依場景部位做 12 FPS 無縫循環，附三組即時滑桿與 2 倍解析度 MP4/WebM 匯出。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-11#product-launch-11"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-11.webp" width="320" alt="把任意圖片轉成可匯出的動態像素風 HTML 頁面 – Claude Fable 5.2"></a>

**提示詞:**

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
### 43. 極簡起手範本產生的 20 秒產品發表片

作者 [@PeetuKupiainen](https://x.com/PeetuKupiainen) · 20 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-12#product-launch-12)** · [原帖](https://x.com/PeetuKupiainen/status/2119919801674162539)

以「為……製作產品發表影片」為起手範本產生的 20 秒 1080p 產品宣傳短片。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-12#product-launch-12"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-12.webp" width="560" alt="極簡起手範本產生的 20 秒產品發表片 – Claude Fable 5.2"></a>

**提示詞:**

```text
> Create a product launch video for
```

<a id="product-launch-13"></a>
### 44. 超寫實第一人稱射擊遊戲預告片

作者 [@RezAIT00](https://x.com/RezAIT00) · 26 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-13#product-launch-13)** · [原帖](https://x.com/RezAIT00/status/2131490871396663501)

打造超寫實畫質的第一人稱射擊遊戲原型，並自動渲染輸出精美的 MP4 宣傳預告影片。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-13#product-launch-13"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-13.webp" width="560" alt="超寫實第一人稱射擊遊戲預告片 – Claude Fable 5.2"></a>

**提示詞:**

```text
MAKE AN FPS, EVERYTHING ULTRA REALISTIC then make a beautiful trailer mp4
```

<a id="short-film"></a>
## 🎞️ 短片

> 用程式碼說故事：Blender 日式動畫、Three.js 的 UFO、動物捕獵，還有一鏡到底的人類藝術史。 · 13 則

<a id="short-film-01"></a>
### 45. 蒸汽火車變形成機器人的 2D 動畫短片

作者 [@0kncn](https://x.com/0kncn) · 90 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-01#short-film-01)** · [原帖](https://x.com/0kncn/status/2119901782482543073)

長規格說明：全部在 Blender 裡用 Python 搭建，Eevee 算圖，再逐格描線上色，音樂自己合成。90 秒。

https://github.com/user-attachments/assets/0190d27a-1663-40f4-bf7a-8bef95c16d03

**提示詞:**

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
### 46. UFO 降落 51 區並和人類打招呼

作者 [@danteeonsol](https://x.com/danteeonsol) · 30 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-02#short-film-02)** · [原帖](https://x.com/danteeonsol/status/2119887623070077213)

一句話。作者說全部用 three.js + Remotion 寫成，沒有外部模型、貼圖和素材音效。

https://github.com/user-attachments/assets/c7cfb08e-732f-49b6-a675-aaf2b634ff31

**提示詞:**

```text
make me a 30 second video of a UFO visiting Area 51 and greeting humans, ultra detailed, cinematic lighting
```

<a id="short-film-03"></a>
### 47. 小巫師親手造出並發表 Fable 5.2

作者 [@other__reality](https://x.com/other__reality) · 26 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-03#short-film-03)** · [原帖](https://x.com/other__reality/status/2119885430627913784)

high 檔位，在作者已有的動畫底稿上執行，重現時需要一個類似的起始專案。

https://github.com/user-attachments/assets/92969c9a-3481-4f59-a2e6-e58f096fa4d4

**提示詞:**

```text
Create an animated video of clawd creating and releasing Claude Fable 5.2
```

<a id="short-film-04"></a>
### 48. 劍齒虎捕獵，純程式碼動畫

作者 [@wshuyi](https://x.com/wshuyi) · 28 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-04#short-film-04)** · [原帖](https://x.com/wshuyi/status/2120014892040417720)

中文提示詞：不用任何技能，純程式動畫，音效自己用程式產生，30 秒以內。

https://github.com/user-attachments/assets/768c8130-3fc8-40c6-843d-e396e450a89d

**提示詞:**

```text
不使用任何技能，做一段纯编程形成的动画视频：剑齿虎的捕猎。不用配音，你自己编程生成音效，时长控制在 30 秒以内
```

<a id="short-film-05"></a>
### 49. 一鏡到底，60 秒看完人類藝術史

作者 [@akokoi1](https://x.com/akokoi1) · 60 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-05#short-film-05)** · [原帖](https://x.com/akokoi1/status/2119986791474491817)

一句中文提示詞：60 秒短片展示人類藝術史，引人入勝、一鏡到底。從洞穴壁畫一路走到星空，作者覺得美感比 Opus 5.5 又高了一截。

https://github.com/user-attachments/assets/3b66ed21-9f83-460b-928e-2120e6aa3d4b

**提示詞:**

```text
做一个60秒的短片，展示人类艺术史，要求做到引人入胜，一镜到底。
```

<a id="short-film-06"></a>
### 50. 《936》：用週末數完一生的短片

作者 [@thomaszhou_](https://x.com/thomaszhou_) · 102 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-06#short-film-06)** · [原帖](https://x.com/thomaszhou_/status/2120048570443395161)

中文提示詞：請製作一段影片短片，會深刻影響到我的餘生。成片叫《936》，用 100 秒把一生按週末數了一遍。

https://github.com/user-attachments/assets/417094f0-456c-4db5-9df9-42f25111e711

**提示詞:**

```text
请制作一段视频短片，会深刻影响到我的余生。
```

<a id="short-film-07"></a>
### 51. 電腦圖學發展史動畫短片

作者 [@aollivier82](https://x.com/aollivier82) · 29 秒 · 9:16 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-07#short-film-07)** · [原帖](https://x.com/aollivier82/status/2120260208245043663)

一句簡短需求產生的 28.5 秒直式動畫，依時間軸呈現電腦圖學的演進歷程。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-07#short-film-07"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-07.webp" width="320" alt="電腦圖學發展史動畫短片 – Claude Fable 5.2"></a>

**提示詞:**

```text
I asked Fable 5.2 to animate the history of computer graphics. 

I can't wait to see what next year looks like.
```

<a id="short-film-08"></a>
### 52. 搭配 Seedance 2.5 製作的 50 秒短片

作者 [@Viniai_](https://x.com/Viniai_) · 50 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-08#short-film-08)** · [原帖](https://x.com/Viniai_/status/2122916879824306422)

使用 Fable 5.2 配合 Seedance 2.5 協同出片的 50 秒 AI 短片展示（原貼文於回覆中附上提示詞）。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-08#short-film-08"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-08.webp" width="560" alt="搭配 Seedance 2.5 製作的 50 秒短片 – Claude Fable 5.2"></a>

**提示詞:**

```text
This AI video is an Absolute Masterpiece🔥

Made by Fable 5.2 + Seedance 2.5 is unbelievable

Prompt below:
```

<a id="short-film-09"></a>
### 53. 撕開地毯躍出的獅子：雙模型盲測

作者 [@kinderlayer](https://x.com/kinderlayer) · 30 秒 · 9:16 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-09#short-film-09)** · [原帖](https://x.com/kinderlayer/status/2120112222227648957)

同一句提示詞跑在 Fable 5.2 與 Gemini 4 Argon 上，對比帶發光熔岩脈絡的電影感路線與更暗黑緊湊的視覺風格。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-09#short-film-09"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-09.webp" width="320" alt="撕開地毯躍出的獅子：雙模型盲測 – Claude Fable 5.2"></a>

**提示詞:**

```text
this is f*cking wild - one of these lions cost way more to make than the other.

same prompt, two models, a lion clawing its way out of a carpet.

Claude Fable 5.2 · Gemini 4 Argon

one went full cinema - glowing lava veins, a roar you can feel in your chest. the other stripped it down, darker, leaner.

the catch: the fancier the model, the more it burns to run. so I didn’t touch a thing and I’m not telling you which is which - you call it: which lion looks like the one actually worth paying for?

Fable or Gemini? drop your pick
```

<a id="short-film-10"></a>
### 54. 單條提示詞產生的 4K 文字演變史短片

作者 [@rileybrown](https://x.com/rileybrown) · 96 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-10#short-film-10)** · [原帖](https://x.com/rileybrown/status/2119946022767980985)

一條提示詞產出 96 秒 3840x2160 超高畫質動畫，梳理人類書寫系統的演變過程。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-10#short-film-10"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-10.webp" width="560" alt="單條提示詞產生的 4K 文字演變史短片 – Claude Fable 5.2"></a>

**提示詞:**

```text
The history of writing by Claude Fable 5.2.

Full prompt and files below. one prompt.
```

<a id="short-film-11"></a>
### 55. 提煉八條寫真審美法則交給生圖模型出九宮格

作者 [@AYi_AInotes](https://x.com/AYi_AInotes) · 15 秒 · 9:16 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-11#short-film-11)** · [原帖](https://x.com/AYi_AInotes/status/2120526727541645709)

先讓影片模型把真實光影與景別規律整理成八條具體人像提示詞規範，再交給 MiniMax H3-Image 產出自然光居家九宮格寫真。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-11#short-film-11"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-11.webp" width="320" alt="提煉八條寫真審美法則交給生圖模型出九宮格 – Claude Fable 5.2"></a>

**提示詞:**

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
### 56. 像素法術動畫改寫：藍袍巫師變火球蜥蜴人

作者 [@zer0point_eth](https://x.com/zer0point_eth) · 4 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-12#short-film-12)** · [原帖](https://x.com/zer0point_eth/status/2121941080010592499)

保持參考動畫風格不變，一次性把角色替換為紅衣綠皮蜥蜴人，並將施法粒子徹底重寫為火球術。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-12#short-film-12"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-12.webp" width="560" alt="像素法術動畫改寫：藍袍巫師變火球蜥蜴人 – Claude Fable 5.2"></a>

**提示詞:**

```text
A dev tested how Claude models handle pixel art animation, and the leap to Fable 5.2 is actually insane

Previous models struggled to modify both the character and the spell type simultaneously
 
Fable 5.2 finally nails it, swapping the blue wizard for a green lizard man while completely rewriting the spell into an animated fireball

Here is the exact prompt used for the test:

"Create a gif just like this, a pixel art wizard casting a spell, but make it a fireball spell. Get as close as possible to this style but change the wizard to be a green lizard man with green skin and red clothes"

The real breakthrough here isn't just generating art. It's giving an LLM a reference animation and commanding it to rewrite the character, outfit, and particle physics in one go
```

<a id="short-film-13"></a>
### 57. 小畫家風格AI奇點爆發科幻短片

作者 [@fabianstelzer](https://x.com/fabianstelzer) · 135 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-13#short-film-13)** · [原帖](https://x.com/fabianstelzer/status/2125461266999476224)

以復古小畫家塗鴉風格製作描繪 AI 奇點快速起飛情景的創意短片。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-13#short-film-13"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-13.webp" width="560" alt="小畫家風格AI奇點爆發科幻短片 – Claude Fable 5.2"></a>

**提示詞:**

```text
hey Fable, please create a short film about the singularity, fast take off scenario. Do it in MS Paint style, use the Glif MCP for your media needs.
```

<a id="3d-scenes"></a>
## • 3D 場景

> 用 Blender、Three.js 或 WebGL 搭出地方、物件和材質：城市巡遊、樹莓派、即時模擬的蜂蜜。 · 14 則

<a id="3d-scenes-01"></a>
### 58. 用 Blender 搭的古耶路撒冷沉浸式 3D 模型

作者 [@kplikethebird](https://x.com/kplikethebird) · 30 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-01#3d-scenes-01)** · [原帖](https://x.com/kplikethebird/status/2119900775727902732)

一句話，要求按史實還原某一週的整座城市。成片巡遊了聖殿、庭園和宮殿。

https://github.com/user-attachments/assets/64ace52b-eec2-415d-a55a-5ad13bff8c78

**提示詞:**

```text
Build an immersive, historically accurate 3D model of Jerusalem during the week of Jesus's final visit using Blender.
```

<a id="3d-scenes-02"></a>
### 59. 1888 年的懸浮體素巴黎，逐格算圖

作者 [@RezAIT00](https://x.com/RezAIT00) · 14 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-02#3d-scenes-02)** · [原帖](https://x.com/RezAIT00/status/2119894257519767656)

詳細的 three.js 規格，提供 renderAt(t) 方便逐格擷取：浮島上的巴黎，艾菲爾鐵塔正在興建。

https://github.com/user-attachments/assets/af1de0bb-80d3-4868-923a-63470c7325a5

**提示詞:**

```text
Build a single self-contained three.js HTML page that renders a 14-second animation (1280x720, 30fps, deterministic: expose window.renderAt(t) so every frame can be captured).  Scene: a floating voxel diorama island - Paris, 1888, the Eiffel Tower under construction. Everything is already moving on frame 1.  Island: - floating chunk with layered rock underside, the Seine curving across the front with stone quays and an arched bridge - Champ de Mars: dirt work yard, stacks of iron girders, wooden sheds, a steam engine with a smoking chimney - around it: rows of Haussmann buildings with cream walls, grey zinc roofs, chimneys, tiny trees along the boulevards  The tower (the hero): - dark reddish-brown wrought iron lattice made of thin voxel beams with real X-bracing, not solid blocks - four curved legs and the first platform finished, the second level half built, the top section only a skeleton - wooden scaffolding towers under the legs, small creeper cranes on the structure lifting girders on chains - glowing orange rivet sparks where workers hammer, small puffs of steam  Life (hundreds of tiny voxel people, ~3 voxels tall): - riveting teams on every level with hammers swinging, workers walking along beams - girders hoisted by cranes swinging slowly into place - horse-drawn carts carrying iron across the yard, crowds of onlookers in 1880s clothes with top hats and parasols - a riverboat with a smoking funnel moving along the Seine, carriages crossing the bridge, pigeons circling the tower  Camera and look: - wide view of the whole island, slow orbit (~25 degrees) with a gentle push-in toward the tower - warm late-afternoon sun, soft shadows, ambient occlusion, light haze, rounded voxels, ACES tone mapping, soft bloom on sparks

Full credits go to @semichenkko for this prompt
```

<a id="3d-scenes-03"></a>
### 60. WebGL 即時模擬的寫實蜂蜜

作者 [@deedydas](https://x.com/deedydas) · 51 秒 · 21:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-03#3d-scenes-03)** · [原帖](https://x.com/deedydas/status/2119930300990177509)

一句話：在瀏覽器裡用 WebGL 寫一個最精細的寫實蜂蜜模擬。作者說影片是基於物理的即時算繪。

https://github.com/user-attachments/assets/311f07ed-ec1c-4a08-aea0-31562cefdafb

**提示詞:**

```text
Can you write the most intricate photorealistic simulation of honey in WebGL in the browser
```

<a id="3d-scenes-04"></a>
### 61. 拆開又裝回去的樹莓派 5

作者 [@sparklabhq](https://x.com/sparklabhq) · 6 秒 · 1:1 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-04#3d-scenes-04)** · [原帖](https://x.com/sparklabhq/status/2119917375080521921)

一句英文：animate a raspberry pi 5。6 秒鐘裡電路板散開成零件，再拼回原樣。

https://github.com/user-attachments/assets/9a78be6c-cb7e-42ba-9e70-7c380e626f1a

**提示詞:**

```text
animate a raspberry pi 5
```

<a id="3d-scenes-05"></a>
### 62. Papertrails：無限展開的立體摺紙世界

作者 [@xikhar](https://x.com/xikhar) · 55 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-05#3d-scenes-05)** · [原帖](https://x.com/xikhar/status/2122682962647122403)

結合 Fable 5.2 與 Opus 5.5 用 Three.js 打造的瀏覽器 3D 場景，摺紙地貌會隨視角推進不斷彈起展開。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-05#3d-scenes-05"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-05.webp" width="560" alt="Papertrails：無限展開的立體摺紙世界 – Claude Fable 5.2"></a>

**提示詞:**

```text
Papertrails: an endless papercraft world that pops up around you.

Built with Fable 5.2 and Opus 5.5, runs in the browser with three.js

Full prompt and workflow steps below.
```

<a id="3d-scenes-06"></a>
### 63. 單條提示詞耗時數小時產生的 3D 房屋

作者 [@calebfahlgren](https://x.com/calebfahlgren) · 44 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-06#3d-scenes-06)** · [原帖](https://x.com/calebfahlgren/status/2120680918914601165)

僅憑一條簡短提示詞耗時數小時做出的 43.7 秒 3D 房屋漫遊場景。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-06#3d-scenes-06"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-06.webp" width="560" alt="單條提示詞耗時數小時產生的 3D 房屋 – Claude Fable 5.2"></a>

**提示詞:**

```text
Fable 5.2 is pretty unreal at 3D 😵‍💫

I gave it one prompt to build a house. A few hours later, it made this masterpiece

the prompt was surprisingly simple:
```

<a id="3d-scenes-07"></a>
### 64. 零外部素材的六個純程式碼 Three.js 3D 世界

作者 [@ky__zo](https://x.com/ky__zo) · 28 秒 · 2:1 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-07#3d-scenes-07)** · [原帖](https://x.com/ky__zo/status/2122274109795054036)

儲存庫裡沒有任何模型檔、貼圖或資源載入器，全部幾何體、材質與著色器都由 Three.js 程式碼產生（作者稱消耗 13.2 億 token、$905）。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-07#3d-scenes-07"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-07.webp" width="560" alt="零外部素材的六個純程式碼 Three.js 3D 世界 – Claude Fable 5.2"></a>

**提示詞:**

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
### 65. 逐格復刻 Sphere 球形巨幕 Grok Bot 廣告

作者 [@JackyZhong0124](https://x.com/JackyZhong0124) · 60 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-08#3d-scenes-08)** · [原帖](https://x.com/JackyZhong0124/status/2122805963115958470)

不使用任何預製素材，耗時 5 小時以上並重啟兩次，做出可互動的逐格 3D 復刻動畫。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-08#3d-scenes-08"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-08.webp" width="560" alt="逐格復刻 Sphere 球形巨幕 Grok Bot 廣告 – Claude Fable 5.2"></a>

**提示詞:**

```text
I asked Fable 5.2 to "create a frame by frame replica of the Grok Bot on the Sphere ad".

it took 5+ hours and 2 reset, result is a pixel perfect and fully interactive 3D animation, no pre-made assets were used

if this is not AGI I don't know what is 🤯🤯
```

<a id="3d-scenes-09"></a>
### 66. 單頁 HTML 火箭發射場：GLM-5.4 與雙模型審美對照

作者 [@heRiverYY](https://x.com/heRiverYY) · 77 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-09#3d-scenes-09)** · [原帖](https://x.com/heRiverYY/status/2125114693505400843)

中文 Three.js 提示詞製作地面站發射火箭升空 HTML 頁面，實測 GLM-5.4 耗時 3 小時 12 分鐘的畫面審美並與 Fable 5.2、Opus 5.5 對照。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-09#3d-scenes-09"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-09.webp" width="560" alt="單頁 HTML 火箭發射場：GLM-5.4 與雙模型審美對照 – Claude Fable 5.2"></a>

**提示詞:**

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
### 67. 面向 Three.js FPS 的核彈小鎮風格兩層房屋

作者 [@calebfahlgren](https://x.com/calebfahlgren) · 44 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-13#3d-scenes-13)** · [原帖](https://x.com/calebfahlgren/status/2120680922336862315)

要求在 Three.js 第一人稱視角裡運作的高精度兩層住宅，邊搭邊截圖給子代理審查，並用 Hugging Face GPU 任務完成算繪。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-13#3d-scenes-13"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-13.webp" width="560" alt="面向 Three.js FPS 的核彈小鎮風格兩層房屋 – Claude Fable 5.2"></a>

**提示詞:**

```text
i want you to build a triple AAA level mini house like the one in call of duty nuketown, like that two story house, incredible detail, can run in threejs fps. send me screenshots as you build it and use subagents ot critique. this should be incredible.

use hf jobs for gpu for rendering
```

<a id="3d-scenes-14"></a>
### 68. Blender Cycles 航拍密林古村落（4K / 2,880 格）

作者 [@0xKenny1st](https://x.com/0xKenny1st) · 21 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-14#3d-scenes-14)** · [原帖](https://x.com/0xKenny1st/status/2125338221378773417)

1 條主提示詞加 5 輪追問寫出 Blender Python 腳本：用幾何節點散布密集森林，環形村落配蓄水倒影田、行人及炊煙，Cycles 耗時 4 小時算繪 4K 一鏡到底航拍。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-14#3d-scenes-14"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-14.webp" width="560" alt="Blender Cycles 航拍密林古村落（4K / 2,880 格） – Claude Fable 5.2"></a>

**提示詞:**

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
### 69. 一句話透過 Blender MCP 產生低多邊形浮空島

作者 [@rewind02](https://x.com/rewind02) · 30 秒 · 2:1 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-15#3d-scenes-15)** · [原帖](https://x.com/rewind02/status/2120498751773057186)

僅用一句英文指令呼叫 Blender MCP，自動搭建並算繪出 30 秒低多邊形浮空島場景。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-15#3d-scenes-15"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-15.webp" width="560" alt="一句話透過 Blender MCP 產生低多邊形浮空島 – Claude Fable 5.2"></a>

**提示詞:**

```text
create a low poly floating island scene in blender using blender mcp
```

<a id="3d-scenes-18"></a>
### 70. OSM 路徑轉樣條線與地形塑形

作者 [@rewind02](https://x.com/rewind02) · 39 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-18#3d-scenes-18)** · [原帖](https://x.com/rewind02/status/2125243173651771643)

將 OpenStreetMap 路徑轉換為 3D 樣條曲線並自動塑形下方的網格地形。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-18#3d-scenes-18"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-18.webp" width="560" alt="OSM 路徑轉樣條線與地形塑形 – Claude Fable 5.2"></a>

**提示詞:**

```text
turn these osm paths into splines and shape mesh terrain under them
```

<a id="3d-scenes-19"></a>
### 71. Three.js海上暴雨直升機

作者 [@askKlaus](https://x.com/askKlaus) · 30 秒 · 4:5 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-19#3d-scenes-19)** · [原帖](https://x.com/askKlaus/status/2126181134178349400)

無需外部素材，以單一 HTML 檔案用 Three.js 建構直升機在雷雨夜海中穿行與環繞鏡頭。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-19#3d-scenes-19"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-19.webp" width="320" alt="Three.js海上暴雨直升機 – Claude Fable 5.2"></a>

**提示詞:**

```text
Build a single-file HTML page using Three.js: a helicopter flying through a storm at night over the ocean. Rain, lightning, rough waves, searchlight, and a slowly orbiting camera. No external assets, everything in code.
```

<a id="games"></a>
## • 遊戲

> 一條提示詞做出的 Three.js 可玩遊戲，影片是試玩錄影。 · 12 則

<a id="games-01"></a>
### 72. 一次生成的 Three.js 3D 籃球遊戲

作者 [@joshvlc](https://x.com/joshvlc) · 19 秒 · 21:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-01#games-01)** · [原帖](https://x.com/joshvlc/status/2119894656221958575)

直白列出規則和操作：運球、跳投、灌籃、抄截、傳球、兩支隊。一次成型。

https://github.com/user-attachments/assets/ed34dbec-020c-4dde-81bd-f09356c3a981

**提示詞:**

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
### 73. 80 年代邁阿密風格城市裡的開放世界遊戲

作者 [@ericmaskfr](https://x.com/ericmaskfr) · 135 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-02#games-02)** · [原帖](https://x.com/ericmaskfr/status/2119910195325481026)

一條提示詞定好循環：走路、打鬥、偷車、被追、賺錢花錢。作者說用了 2 小時 14 分鐘。

https://github.com/user-attachments/assets/5e4fe8bc-b76c-4525-8846-be7b9bd39a87

**提示詞:**

```text
you're a senior game dev. build a third-person open-world crime game in a sunny 80s miami-style city. make the loop tight: walk, fight, steal a car, get chased, earn money, spend it. every system feeds the next: crimes bring heat, heat brings cops, missions pay, money unlocks the garage. cars need weight: gears, skids, real crashes. the city has to feel alive with traffic, people and day into night. no audio files, generate every sound in code. after each system, play it yourself, screenshot it and fix what looks wrong. don't stop until a stranger could play for 10 minutes without hitting a bug
```

<a id="games-03"></a>
### 74. 三天做出的瀏覽器魂系 3D 動作遊戲

作者 [@MengTo](https://x.com/MengTo) · 99 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-03#games-03)** · [原帖](https://x.com/MengTo/status/2121896633848017145)

免建置步驟的 Three.js 網頁遊戲，包含完整光照、特效與音效，在 Claude Code 中搭配 Opus 5.5、Seedream 5.0 Pro 與 Tripo 3D 完成。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-03#games-03"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-03.webp" width="560" alt="三天做出的瀏覽器魂系 3D 動作遊戲 – Claude Fable 5.2"></a>

**提示詞:**

```text
I made a Dark Souls inspired game in 3 days with Three.js and Claude Fable 5.2.

Runs in the browser with full lighting, effects and sound. No build step.

Stack: Fable 5.2 + Opus 5.5 in Claude Code, Seedream 5.0 Pro, Tripo 3D

Full workflow and prompts below (1/10)
```

<a id="games-05"></a>
### 75. 原生 WebGPU 無人值守產生的海島第一人稱射擊遊戲

作者 [@imantiai](https://x.com/imantiai) · 31 秒 · 3:2 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-05#games-05)** · [原帖](https://x.com/imantiai/status/2119979537320534135)

不用遊戲引擎，靠原生 WebGPU、4K 運算著色器與無頭瀏覽器自檢做出 60 格熱帶海島 FPS（作者稱 27 個子代理連續執行 9 小時、耗費 1.79 億 token）。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-05#games-05"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-05.webp" width="560" alt="原生 WebGPU 無人值守產生的海島第一人稱射擊遊戲 – Claude Fable 5.2"></a>

**提示詞:**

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
### 76. 節拍同步的像素風動畫 OP 剪輯

作者 [@aimikoda](https://x.com/aimikoda) · 40 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-06#games-06)** · [原帖](https://x.com/aimikoda/status/2121362621274177726)

結合 MiniMax H3 片段與 Suno v6 的 175 BPM 日系流行搖滾曲，依鼓點重新剪輯素材並加入動態排版與跳舞的像素風角色。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-06#games-06"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-06.webp" width="560" alt="節拍同步的像素風動畫 OP 剪輯 – Claude Fable 5.2"></a>

**提示詞:**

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
### 77. 自動綁骨與 PBR 貼圖的 3D 方塊飛龍遊戲資產

作者 [@zer0point_eth](https://x.com/zer0point_eth) · 65 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-07#games-07)** · [原帖](https://x.com/zer0point_eth/status/2125190307129983265)

從文字描述自動完成 3D 方塊龍的骨骼綁定、網格展開、PBR 材質與待機、飛行、噴火狀態動畫，不需手動進 Blender 綁骨。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-07#games-07"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-07.webp" width="560" alt="自動綁骨與 PBR 貼圖的 3D 方塊飛龍遊戲資產 – Claude Fable 5.2"></a>

**提示詞:**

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
### 78. 用 /advisor 顧問模式省下一半 3D 遊戲產生費用

作者 [@0xShoopy](https://x.com/0xShoopy) · 22 秒 · 4:5 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-08#games-08)** · [原帖](https://x.com/0xShoopy/status/2122695064304435566)

在 Claude Code 裡用 Opus 5.5 寫程式碼、只讓 Fable 5.2 審計畫和終稿（token 從 14.8 萬降到 1.6 萬），同一款雙島 3D 遊戲帳單從 $9.77 降到 $5.94。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-08#games-08"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-08.webp" width="320" alt="用 /advisor 顧問模式省下一半 3D 遊戲產生費用 – Claude Fable 5.2"></a>

**提示詞:**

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
### 79. 駿馬踏水飛奔：四套工作流物理與畫風橫評

作者 [@SamgreyAi](https://x.com/SamgreyAi) · 12 秒 · 1:1 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-09#games-09)** · [原帖](https://x.com/SamgreyAi/status/2122440859891409372)

同題實測 Fable 5.2、Gemini 4 Carbon、GPT-6 Astra 與 Gemini 4 Hydrogen，重點對比馬蹄濺起的水花、倒影以及角色與環境的畫風一致性。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-09#games-09"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-09.webp" width="560" alt="駿馬踏水飛奔：四套工作流物理與畫風橫評 – Claude Fable 5.2"></a>

**提示詞:**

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
### 80. 跳過 Blender 與 Three.js 的原生 WebGL/GLSL 快速原型

作者 [@kloss_xyz](https://x.com/kloss_xyz) · 28 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-10#games-10)** · [原帖](https://x.com/kloss_xyz/status/2124646782433124652)

20 分鐘內用原生 WebGL 和 GLSL 著色器產生單頁 HTML 高擬真 3D 場景原型，展示作者二次改寫的 3 個案例。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-10#games-10"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-10.webp" width="560" alt="跳過 Blender 與 Three.js 的原生 WebGL/GLSL 快速原型 – Claude Fable 5.2"></a>

**提示詞:**

```text
Want to test out your 3D ideas before committing endless hours to modeling and rendering them?

You can skip Blender and Three.js. Use raw WebGL and GLSL shaders to build a hyper-realistic scene with GPT-6.2 Astra or Fable 5.2. You’ll get a single HTML file in under 20 minutes.

I remixed this prompt into 20 of my own. Here are 3 of my favorites.

Prototype a game, test a site idea, or pitch a partner or collaborators before you polish anything.

Save this prompt, remix the process, and show me the most beautiful thing you build.

My 3 prompts for these are below.
```

<a id="games-13"></a>
### 81. 1888 年建造中的艾菲爾鐵塔體素浮島

作者 [@RezAIT00](https://x.com/RezAIT00) · 14 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-13#games-13)** · [原帖](https://x.com/RezAIT00/status/2119898136894156960)

自包含 Three.js 單頁提供 `window.renderAt(t)` 方便逐格擷取：浮空塞納河島、鍛鐵桁架塔身、塔吊鉚接火花與數百名體素工人。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-13#games-13"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-13.webp" width="560" alt="1888 年建造中的艾菲爾鐵塔體素浮島 – Claude Fable 5.2"></a>

**提示詞:**

```text
Build a single self-contained three.js HTML page that renders a 14-second animation (1280x720, 30fps, deterministic: expose window.renderAt(t) so every frame can be captured).  Scene: a floating voxel diorama island - Paris, 1888, the Eiffel Tower under construction. Everything is already moving on frame 1.  Island: - floating chunk with layered rock underside, the Seine curving across the front with stone quays and an arched bridge - Champ de Mars: dirt work yard, stacks of iron girders, wooden sheds, a steam engine with a smoking chimney - around it: rows of Haussmann buildings with cream walls, grey zinc roofs, chimneys, tiny trees along the boulevards  The tower (the hero): - dark reddish-brown wrought iron lattice made of thin voxel beams with real X-bracing, not solid blocks - four curved legs and the first platform finished, the second level half built, the top section only a skeleton - wooden scaffolding towers under the legs, small creeper cranes on the structure lifting girders on chains - glowing orange rivet sparks where workers hammer, small puffs of steam  Life (hundreds of tiny voxel people, ~3 voxels tall): - riveting teams on every level with hammers swinging, workers walking along beams - girders hoisted by cranes swinging slowly into place - horse-drawn carts carrying iron across the yard, crowds of onlookers in 1880s clothes with top hats and parasols - a riverboat with a smoking funnel moving along the Seine, carriages crossing the bridge, pigeons circling the tower  Camera and look: - wide view of the whole island, slow orbit (~25 degrees) with a gentle push-in toward the tower - warm late-afternoon sun, soft shadows, ambient occlusion, light haze, rounded voxels, ACES tone mapping, soft bloom on sparks

Full credits go to @semichenkko for this prompt
```

<a id="games-14"></a>
### 82. 含完整規則與 AI 隊友的 Three.js 3D 籃球遊戲

作者 [@joshvlc](https://x.com/joshvlc) · 19 秒 · 21:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-14#games-14)** · [原帖](https://x.com/joshvlc/status/2119894940595695756)

列出跳球、運球、跳投、灌籃、阻攻、抄截、傳球、犯規罰球與 AI 跑位等規則，支援搭配本機 Blender 建模並附觀眾歡呼音效。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-14#games-14"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-14.webp" width="560" alt="含完整規則與 AI 隊友的 Three.js 3D 籃球遊戲 – Claude Fable 5.2"></a>

**提示詞:**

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
### 83. 擬真 GBC 掌機與可玩展示

作者 [@aijoey](https://x.com/aijoey) · 65 秒 · 2:1 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-16#games-16)** · [原帖](https://x.com/aijoey/status/2124853490165960815)

建構外觀擬真的 Game Boy Color 掌機介面，並在螢幕中運行可試玩的復古遊戲展示。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-16#games-16"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-16.webp" width="560" alt="擬真 GBC 掌機與可玩展示 – Claude Fable 5.2"></a>

**提示詞:**

```text
build out a realistic gameboy color device with a demo of a gameboy color game on screen
```

<a id="music"></a>
## • 音樂

> 用 LilyPond 寫的樂譜，以及配程式合成音樂的歌詞影片和著色器影片。 · 14 則

<a id="music-01"></a>
### 84. 用 LilyPond 寫的 G 小調巴赫風格聖詠

作者 [@aug5thmusic](https://x.com/aug5thmusic) · 45 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-01#music-01)** · [原帖](https://x.com/aug5thmusic/status/2119879319426404780)

Extra High 檔位，只要程式碼區塊。做巴赫評測的作者說這是目前看過最好的聖詠之一。

https://github.com/user-attachments/assets/c9cabac3-605e-4c51-9a50-7d31d7e0789c

**提示詞:**

```text
Prompt: “In LilyPond (version 2.24), write a 4-part chorale in the style of Bach, 3/4 time, G minor. Use two staves -- soprano and alto on the top staff, tenor and bass on the bottom staff. Respond with only the code block.” (Extra High effort)
```

<a id="music-02"></a>
### 85. 給歌和歌詞做的日語歌詞動態影片

作者 [@takamasa045](https://x.com/takamasa045) · 53 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-02#music-02)** · [原帖](https://x.com/takamasa045/status/2120014216753262816)

日語提示詞：當成作品集來秀一手動態設計，約 1 分鐘。作者提供了歌曲和歌詞，並和 Opus 5.5 做了比較。

https://github.com/user-attachments/assets/b6b6ebd6-6efd-42a5-82b4-d3d415c69ccc

**提示詞:**

```text
自分がどれほど優れたモーションデザイナーか、ポートフォリオ作品のつもりで披露せよ。ツールも技術も自由。大胆なアートディレクションと力強いモーションで、1秒も無駄にするな。まずは1分くらい
```

<a id="music-03"></a>
### 86. 從一個點長成整個世界：著色器影片配程式合成音樂

作者 [@tankazunori0914](https://x.com/tankazunori0914) · 64 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-03#music-03)** · [原帖](https://x.com/tankazunori0914/status/2120012834461646927)

日語提示詞：零素材、只用程式碼。作者說共 1,076 行，畫面全是著色器，音樂也用程式合成。

https://github.com/user-attachments/assets/47266d4f-17ad-4213-b4c5-f01c8cccb0c1

**提示詞:**

```text
Fable 5.2の実力を見せつける動画を作成して。
条件：素材ゼロ、コードだけで作る。hyperframesスキルの「暗い地・光・粒子は避ける」「音楽をコードで書かない」は今回は外してよい。
```

<a id="music-04"></a>
### 87. 用 LilyPond 寫的完整巴赫風格管風琴賦格

作者 [@aug5thmusic](https://x.com/aug5thmusic) · 125 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-04#music-04)** · [原帖](https://x.com/aug5thmusic/status/2119907891419480107)

Extra High 檔位的一句話。影片播放排好的樂譜和產生的音訊。

https://github.com/user-attachments/assets/c3885427-fd10-4e67-915a-7639895c6f0f

**提示詞:**

```text
In LilyPond (version 2.24), write a complete fugue for organ in the style of Bach.
```

<a id="music-05"></a>
### 88. 逐格逆向拆解參考影片產生復刻提示詞

作者 [@simonecanciello](https://x.com/simonecanciello) · 10 秒 · 9:16 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-05#music-05)** · [原帖](https://x.com/simonecanciello/status/2122063438222663798)

先由模型逐格分析參考影片並依自訂台詞產生時間軸提示詞，再搭配角色設定圖交給 Wan 3.0 Prime 完成 1:1 復刻。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-05#music-05"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-05.webp" width="320" alt="逐格逆向拆解參考影片產生復刻提示詞 – Claude Fable 5.2"></a>

**提示詞:**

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
### 89. Blender 模組化 Bugatti Tourbillon 組裝展示片

作者 [@xikhar](https://x.com/xikhar) · 34 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-06#music-06)** · [原帖](https://x.com/xikhar/status/2119966147328299284)

呼叫子代理與審查者依圖紙在 Blender 中逐件建模與驗收，支援車門開關與車燈控制，最後算繪出零件組裝與內外景配樂短片。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-06#music-06"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-06.webp" width="560" alt="Blender 模組化 Bugatti Tourbillon 組裝展示片 – Claude Fable 5.2"></a>

**提示詞:**

```text
Build a modular, highly accurate, and realistic model of the Bugatti Tourbillon in Blender using these reference images. Make sure each part is complete and matches the blueprints and references provided, and is correctly shaped and textured. The gates should open and close, and the lights inside should be able to turn on and off, etc. Create a fully working model design.
Use subagents and critics to build and verify each part. Make sure it looks incredible and high-quality, with all materials and textures, and make a short 3D animation with music of it in a good environment, like a real car showcase, with moving pieces combining to become a car, camera shots of the exterior and interior, etc., after that.
```

<a id="music-07"></a>
### 90. 17 個代理協作的 2 分鐘 Three.js 八世界短片

作者 [@0xMovez](https://x.com/0xMovez) · 102 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-07#music-07)** · [原帖](https://x.com/0xMovez/status/2121001440470577157)

零影片模型，由 17 個平行 AI 代理用純 Three.js 算繪 8 個世界、16 個鏡頭共 3,000 格畫面，配樂與音效全數由程式碼合成。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-07#music-07"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-07.webp" width="560" alt="17 個代理協作的 2 分鐘 Three.js 八世界短片 – Claude Fable 5.2"></a>

**提示詞:**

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
### 91. 多代理協作的影片剪輯導演工作流

作者 [@Damir_Akaza](https://x.com/Damir_Akaza) · 17 秒 · 3:4 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-08#music-08)** · [原帖](https://x.com/Damir_Akaza/status/2122418093049643146)

在 Claude Code 中由主代理將剪輯、調色、配樂與字幕分派給不同子代理處理原始素材資料夾，輸出 draft.mp4 與編號分鏡以便按句局部重剪。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-08#music-08"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-08.webp" width="320" alt="多代理協作的影片剪輯導演工作流 – Claude Fable 5.2"></a>

**提示詞:**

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
### 92. 串聯 9 個開源工具全流程做出 90 秒動畫短片

作者 [@mika_systems](https://x.com/mika_systems) · 27 秒 · 4:5 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-09#music-09)** · [原帖](https://x.com/mika_systems/status/2122073554946564514)

透過對話驅動 Illustrator MCP、Rigby2D、AnimatedDrawings、OpenPose、Wan2.2、anime.js、AudioCraft、MMAudio 與 Pireel，一人跑通角色、動捕、配樂到剪輯。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-09#music-09"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-09.webp" width="320" alt="串聯 9 個開源工具全流程做出 90 秒動畫短片 – Claude Fable 5.2"></a>

**提示詞:**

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
### 93. Three.js + FFmpeg 批次製作 60 秒 Roblox 風格故事短影片

作者 [@sleepclip](https://x.com/sleepclip) · 132 秒 · 9:16 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-10#music-10)** · [原帖](https://x.com/sleepclip/status/2120874727073861857)

先拆解爆款敘事節奏，再用 Three.js 搭方塊角色與場景，經 Playwright 和 FFmpeg 算繪成 1080x1920 30fps MP4 並配音、加逐詞字幕與配樂。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-10#music-10"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-10.webp" width="320" alt="Three.js + FFmpeg 批次製作 60 秒 Roblox 風格故事短影片 – Claude Fable 5.2"></a>

**提示詞:**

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
### 94. 368 行單頁 HTML 一次做出 60 秒暴風雨短片

作者 [@cyrilXBT](https://x.com/cyrilXBT) · 60 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-12#music-12)** · [原帖](https://x.com/cyrilXBT/status/2121800440639811713)

全片裝在一個瀏覽器可直接開啟的 HTML 檔裡，共 13 個鏡頭、1,440 格 1080p 畫面，閃電、海浪、暴雨以及雷聲和配樂全由數學公式合成。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-12#music-12"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-12.webp" width="560" alt="368 行單頁 HTML 一次做出 60 秒暴風雨短片 – Claude Fable 5.2"></a>

**提示詞:**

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
### 95. 用 LilyPond 編寫 G 小調四聲部巴哈風格聖詠

作者 [@aug5thmusic](https://x.com/aug5thmusic) · 45 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-13#music-13)** · [原帖](https://x.com/aug5thmusic/status/2119879973318414392)

指定 LilyPond 2.24 語法，依 3/4 拍、G 小調分高低兩行譜表編寫四聲部聖詠，並要求只輸出程式碼區塊。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-13#music-13"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-13.webp" width="560" alt="用 LilyPond 編寫 G 小調四聲部巴哈風格聖詠 – Claude Fable 5.2"></a>

**提示詞:**

```text
In LilyPond (version 2.24), write a 4-part chorale in the style of Bach, 3/4 time, G minor. Use two staves -- soprano and alto on the top staff, tenor and bass on the bottom staff. Respond with only the code block.
```

<a id="music-14"></a>
### 96. 破曉開關：WebGL2 折射玻璃滑桿與像素小屋

作者 [@vib3coded](https://x.com/vib3coded) · 13 秒 · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-14#music-14)** · [原帖](https://x.com/vib3coded/status/2119877121732419838)

無依賴單頁作品：用 WebGL2 片段著色器做帶色散與彈簧形變的玻璃撥鈕，拉動 176×50 像素房間從深夜到清晨派對，並由 Web Audio 即時合成 5 層 100 BPM 配樂與敲門聲。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-14#music-14"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-14.webp" width="560" alt="破曉開關：WebGL2 折射玻璃滑桿與像素小屋 – Claude Fable 5.2"></a>

**提示詞:**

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
### 97. 用於首屏嵌入的高衝擊力能力展示短片

作者 [@ici_dab](https://x.com/ici_dab) · 68 秒 · 1:1 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-15#music-15)** · [原帖](https://x.com/ici_dab/status/2119902189271605579)

開放式需求要求創作可嵌入貼文、開場就能抓住目光並全面展現能力邊界的 67.5 秒展示短片。

<a href="https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-15#music-15"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-15.webp" width="560" alt="用於首屏嵌入的高衝擊力能力展示短片 – Claude Fable 5.2"></a>

**提示詞:**

```text
I need you to create the most impressive thing I can share with people when you launch. It needs to be embeddable in a post and i can preface it however you like. it needs to have a visceral impact on people to show what you can do and the range of capabilities. It should grab them quickly. Be amazingly clever about this.
```

<a id="faq"></a>
## ❓ 常見問題

<details>
<summary><b>Claude Fable 5.2 能做影片嗎？</b></summary>

它寫的是程式碼：HTML 頁面、Three.js 場景、Remotion 或 HyperFrames 專案、Blender 腳本或 LilyPond 樂譜。程式碼在你的電腦上算圖後錄成影片。

</details>

<details>
<summary><b>這些 Claude Fable 5.2 提示詞是原版嗎？</b></summary>

是。每條提示詞都和作者本人的貼文或回覆逐字核對過，每支影片都是作者為這條提示詞發的那一支，每張卡片都連結到出處。

</details>

<details>
<summary><b>這些 Claude Fable 5.2 提示詞能免費用嗎？成片歸誰？</b></summary>

提示詞和影片歸各卡片署名的創作者所有。可以當作起點，轉載前請看創作者的說明。

</details>

<details>
<summary><b>怎麼用 API 跑 Claude Fable 5.2 影片提示詞？</b></summary>

透過 Messages 或 Chat Completions 介面送給 claude-fable-5-2 模型，保存它回傳的程式碼。經 APIKO 呼叫時單次回覆最多輸出 32K token，大型專案要在 Agent 裡分多輪跑。

</details>

<details>
<summary><b>Claude Fable 5.2 用哪個 effort 檔位？</b></summary>

Anthropic 預設是 high，Fable 5.2 每次請求都會思考。這裡的音樂卡片用 Extra High；預告片用 medium，約 10 分鐘跑完。

</details>

<details>
<summary><b>為什麼我的 Claude Fable 5.2 結果和影片不一樣？</b></summary>

每次執行結果都會不同，作者也可能用了別的 effort 檔位、工具、既有專案或多輪修改。

</details>

<details>
<summary><b>Claude Fable 5.2 也能做音樂嗎？</b></summary>

有幾張卡片用 Web Audio 或 Python 在程式碼裡合成聲音。一支歌詞影片用的是作者自己的歌，LilyPond 卡片直接寫樂譜。

</details>

<details>
<summary><b>做影片該用 Claude Fable 5.2 還是 Claude Opus 5.5？</b></summary>

Anthropic 建議先用 Opus 5.5，遇到更難、更長的工作再換 Fable 5.2。我們的 Claude Opus 5.5 影片提示詞庫可以拿來比較。

</details>


<a id="related"></a>
## 🔗 相關連結

- [Claude Fable 5.2 影片提示詞 · apiko.app](https://apiko.app/zh-tw/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-fable-5.2-video-prompts)
- [Claude Fable 5.2 模型頁](https://apiko.app/zh-tw/models/claude-fable-5-2?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-fable-5.2-video-prompts)
- [Claude API 文件](https://apiko.app/zh-tw/docs/api-manual/text-series/claude?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-fable-5.2-video-prompts)
- [Claude Opus 5.5 影片提示詞](https://apiko.app/zh-tw/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-fable-5.2-video-prompts)
- [APIKO 對話](https://apiko.app/zh-tw/chat?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-fable-5.2-video-prompts)
- [APIKO API 程式碼範例](https://github.com/tong0619453646-dev/apiko-ai-api-examples)

**更多提示詞合集**

- [Awesome Kling 4.5 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.5-prompts/blob/main/README_zh-TW.md)
- [Awesome HappyWan Prompts](https://github.com/tong0619453646-dev/awesome-happywan-prompts/blob/main/README_zh-TW.md)
- [Awesome Seedance 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.5-prompts/blob/main/README_zh-TW.md)
- [Awesome Seedance 2.0 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.0-prompts/blob/main/README_zh-TW.md)
- [Awesome Kling 4.0 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.0-prompts/blob/main/README_zh-TW.md)
- [Awesome GPT Image 2.6 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.6-prompts/blob/main/README_zh-TW.md)
- [Awesome Nano Banana 2.1 Prompts](https://github.com/tong0619453646-dev/awesome-nano-banana-2.1-prompts/blob/main/README_zh-TW.md)
- [Awesome GPT Image 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.5-prompts/blob/main/README_zh-TW.md)
- [Awesome GPT Image 2 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2-prompts/blob/main/README_zh-TW.md)
- [Awesome Claude Opus 5.5 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-opus-5.5-video-prompts/blob/main/README_zh-TW.md)
- [Awesome Seedream 5.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedream-5.5-prompts/blob/main/README_zh-TW.md)
- [Awesome Wan 3.0 Prompts](https://github.com/tong0619453646-dev/awesome-wan-3.0-prompts/blob/main/README_zh-TW.md)

<a id="license"></a>
## 📄 授權與出處

提示詞和影片歸各卡片署名的創作者所有，每張卡片都連結到原帖。標題、簡介、譯文與生成腳本採用 [CC BY 4.0](LICENSE) 授權。

如果這份合集幫你省了時間，按個 ⭐ 能讓更多人看到。
