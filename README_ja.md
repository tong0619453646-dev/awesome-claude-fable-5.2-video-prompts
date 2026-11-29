<div align="center">

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=banner&utm_campaign=awesome-claude-fable-5.2-video-prompts"><img src="assets/banner.jpg" alt="Awesome Claude Fable 5.2 動画プロンプト集" width="100%"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey)](LICENSE)
[![Prompts](https://img.shields.io/badge/Prompts-91_cases-111111)](README_ja.md#menu)
[![Try Claude Fable 5.2 on APIKO](https://img.shields.io/badge/Try_Claude_Fable_5.2-on_APIKO-4F46E5)](https://apiko.app/ja/models/claude-fable-5-2?utm_source=github&utm_medium=badge&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=model_try)
[![Claude Fable 5.2 API docs](https://img.shields.io/badge/Claude_Fable_5.2-API_docs-111111)](https://apiko.app/ja/docs/api-manual/text-series/claude?utm_source=github&utm_medium=badge&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=docs)

[![🇺🇸 English](https://img.shields.io/badge/%F0%9F%87%BA%F0%9F%87%B8_English-Default-4F46E5)](README.md)
[![🇨🇳 简体中文](https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3_%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-CN.md)
[![🇹🇼 繁體中文](https://img.shields.io/badge/%F0%9F%87%B9%F0%9F%87%BC_%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-TW.md)
[![🇰🇷 한국어](https://img.shields.io/badge/%F0%9F%87%B0%F0%9F%87%B7_%ED%95%9C%EA%B5%AD%EC%96%B4-%EB%B3%B4%EA%B8%B0-4F46E5)](README_ko.md)
[![🇯🇵 日本語](https://img.shields.io/badge/%F0%9F%87%AF%F0%9F%87%B5_%E6%97%A5%E6%9C%AC%E8%AA%9E-Current-111111)](README_ja.md)

</div>

# Awesome Claude Fable 5.2 動画プロンプト集

<a id="introduction"></a>
## 🌟 はじめに

**Claude Fable 5.2 の動画プロンプト集。WebGL のスライダー、Three.js のシーン、Blender のアニメ、LilyPond の音楽まで、実際のプロンプト91件と、それで生成された動画を掲載しています。**

リリース直後の数日間に制作者が公開した Claude Fable 5.2 の動画プロンプトを集めました。どのカードにも投稿されたとおりのプロンプトと、それで生成された動画があるので、コピーして比べられます。 すべての生成動画は GitHub ページ上でそのまま再生できます。

オンラインでの検索・絞り込み： [apiko.app/claude-fable-5-2-video-prompts](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=intro).

> [!NOTE]
> プロンプトは作成者が投稿した原文のまま掲載しているため、多くは英語です。タイトルと解説は私たちが執筆しました。すべての事例に作成者と元の投稿へのリンクを記載しています。

<a id="quick-start"></a>
## 🚀 クイックスタート

**ブラウザで使う：** 各事例の **APIKO で実行** リンクから [apiko.app](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=browser) の該当ページを開き、**使う** を押すと Claude Fable 5.2 プレイグラウンドにプロンプトが入力されます。

**API で使う：** [APIKO API キー](https://apiko.app/ja/dashboard/apikeys?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=api_key) を作成し、プロンプトを Messages API に送ります。Claude が返したコードを手元で実行して動画をレンダリングします。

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

エンドポイント: `POST https://api.apiko.app/v1/messages` (プロンプトを送信)

<a id="how-to-write"></a>
## ✍️ Claude Fable 5.2 の動画プロンプトの書き方

Claude Fable 5.2 が書くのは動画ファイルではなくコードです。コードは手元のマシンでレンダリングされ、フレームとして記録されます。先に作り方を決め、プロンプトで指定してください。

- **自己完結した1ページ** · `単一の HTML ファイル + WebGL か Canvas + Web Audio + 「ライブラリなし」` — 音量スライダーのカード2枚は、素の WebGL2、Web Audio、ピクセルバッファを使った1ページを指定しています。こうしたページはブラウザで開いて画面録画できます。
- **フレームクロック付きの Three.js** · `シーン + 長さ + サイズ + fps + window.renderAt(t)` — ボクセルのパリのカードは renderAt(t) を公開し、すべてのフレームを一定のレートで記録できるようにしています。ライブ録画ではなく正確な動画が必要なときは、必ずこれを指定してください。
- **Remotion か HyperFrames** · `フレームワーク + 長さ + 何を売り込むか + プロジェクトフォルダ` — 予告編のカードは HyperFrames や Remotion を指定してプロジェクト内で実行するため、モデルは実際の製品を調べてから映像を書きます。
- **Blender と LilyPond** · `ツール + 題材 + レンダリング設定、または「コードブロックのみ」` — アニメの短編は Python から Blender で全ショットを組み、音楽のカードは LilyPond のコードだけを求めます。どちらもコードを動画にするにはツールをローカルにインストールする必要があります。
- **毎回書いておくこと** · `長さ + 解像度 + fps + effort + 自分で用意する素材` — 長さを指定したカードは、その長さどおりに仕上がりました。用意する素材（曲、歌詞、プロジェクトフォルダ、参照動画）も書いてください。ここでは5枚のカードがそれに依存しています。

**Claude Fable 5.2 の作例からわかること**

- **一文で足りることもある** UFO、ロゴアニメーション、「コードのみ」のローンチ映像は1行から生まれました。長い仕様書は、6,000文字のスライダー習作のように見た目を正確に決めたいときに使います。
- **制作者がコストを公開している** 2つのスライダーはそれぞれ $7.48 と $8.43、自作のローンチ映像は57分かかり、API 料金にして約 $21 でした。長い実行には予算を見込んでください。
- **長い作業はエージェントで回す** 60秒のローンチ映像は Opus 5.5 のサブエージェントを使い、犯罪ゲームは2時間以上かかりました。1回の API 呼び出しではなく、Claude Code などのエージェントループで実行してください。
- **effort が効く** 音楽のカードは Extra High、魔法使いの映像は high、予告編は medium でした。Fable 5.2 はすべてのリクエストで思考し、デフォルトは high です。
- **Opus 5.5 もまだ互角に近い** 2人の制作者が同じプロンプトを両方のモデルで実行し、1人は Opus 5.5 の結果を気に入りました。乗り換える前に自分のアイデアで比べてください。

<a id="menu"></a>
## 📑 目次

- [✨ モーショングラフィックス](#motion-graphics) (30)
  - [Opus 5.5 へのお別れショーリールを2つの短いプロンプトで](#motion-graphics-01)
  - [銀河、らせん、自分の名前に変わるパーティクル文字](#motion-graphics-02)
  - [水中世界へ潜っていく音量スライダー](#motion-graphics-03)
  - [中に居心地のいい部屋がある、夜から朝へのスライダー](#motion-graphics-04)
  - [クロームメタルの 3D ロゴアニメーション](#motion-graphics-05)
  - [一文で作る15秒のモーションデザイナー用ショーリール](#motion-graphics-06)
  - [音楽付き30秒のモーションデザイン作品集リール](#motion-graphics-07)
  - [まず技術、次に感情を見せるショーケース映像](#motion-graphics-08)
  - [「あなたが作れる最強の動画を見せて」](#motion-graphics-09)
  - [高校生向けのロケット工学を一発生成で](#motion-graphics-10)
  - [自転車に乗るペリカンのテストを SVG で描く](#motion-graphics-11)
  - [一方通行の信号機を Python でシミュレーション](#motion-graphics-12)
  - [氷の大聖堂ベンチマーク：速度とコスト比較](#motion-graphics-13)
  - [宮殿の絨毯を突き破るコブラ：2モデルブラインド比較](#motion-graphics-14)
  - [メモやリンクを相互リンク型ナレッジに整理するプロンプト](#motion-graphics-16)
  - [After Effects なしでチャット完結させた Vox 風ドキュメンタリー](#motion-graphics-17)
  - [コードを書かないペインティング・ハーネスのテスト結果](#motion-graphics-18)
  - [Blender も MCP も使わず純コードで作る15秒履歴書ショーリール](#motion-graphics-19)
  - [ハードコードした資金管理ルール付き1人クオンツ運用画面](#motion-graphics-20)
  - [Seedance 2.5 と組み合わせた紙人形アニメーション](#motion-graphics-21)
  - [Seedance 2.5 で一発撮りしたナイトシーン演出](#motion-graphics-22)
  - [Seedance 2.5 連携による18秒・正方形モーション映像](#motion-graphics-23)
  - [100%コードのカニ視点・海中シーン（物理課題の検証付き）](#motion-graphics-24)
  - [再利用できるスタイル指示付きの23秒アニメーション](#motion-graphics-25)
  - [11秒のカスタム UI ローディングアニメーション](#motion-graphics-26)
  - [15秒で X/Twitter 風 UI を組み上げてスクロールするデモ](#motion-graphics-27)
  - [おまかせ一文で一発生成した64秒モーショングラフィックス](#motion-graphics-28)
  - [抽出したシステムプロンプトを Opus 5.5 に載せた検証](#motion-graphics-29)
  - [本編に収まらなかった 4K モーションテスト未公開集](#motion-graphics-30)
  - [自作の油絵ツールで一筆ずつ記録する自画像タイムラプス](#motion-graphics-31)
- [🚀 ローンチ・プロモーション](#product-launch) (12)
  - [Opus 5.5 のサブエージェントで作る60秒のローンチ映像](#product-launch-01)
  - [「自分のローンチ動画を作って。コードだけで。」](#product-launch-02)
  - [HyperFrames で作る講座の SNS 向け予告編](#product-launch-03)
  - [ナレッジサイトの基調講演風プロモーション映像を1つのプロンプトで](#product-launch-04)
  - [参照動画のスタイルで作る BlewUp のローンチ動画](#product-launch-05)
  - [90度曲げても崩れない指メッシュと 4K ディテールマップ](#product-launch-06)
  - [外部リポジトリの構造解析から作った 60FPS デモ](#product-launch-07)
  - [独自スキルで作る50秒ワンカット空港シミュレーション](#product-launch-08)
  - [単一 HTML の 3D プロダクトスタジオ：Opus 5.5 との速度・費用比較](#product-launch-09)
  - [「もし月が消えたら？」アラビア語タイポ付きコード解説動画](#product-launch-10)
  - [任意の画像を動画書き出し付きピクセルアート HTML に変換](#product-launch-11)
  - [シンプルな開始テンプレートで作る20秒の製品ローンチ動画](#product-launch-12)
- [🎞️ 短編映画](#short-film) (12)
  - [ロボットに変形する蒸気機関車を 2D アニメで](#short-film-01)
  - [エリア51に UFO が着陸して人類にあいさつ](#short-film-02)
  - [小さな魔法使いが Fable 5.2 を作ってリリースする](#short-film-03)
  - [バイソンを狩るサーベルタイガー、コードのみ](#short-film-04)
  - [人類の美術史を60秒のワンカットで](#short-film-05)
  - [「936」：人生の週末を数える短編映画](#short-film-06)
  - [コンピュータグラフィックスの歴史アニメ](#short-film-07)
  - [Seedance 2.5 と組み合わせて制作した50秒短編](#short-film-08)
  - [絨毯を裂いて現れるライオン：2モデルブラインド比較](#short-film-09)
  - [1つのプロンプトで作る 4K 文字の歴史アニメーション](#short-film-10)
  - [8つの撮影ルールで組む9分割ポートレート用プロンプト設計](#short-film-11)
  - [ピクセルアートの術者・魔法同時差し替えテスト](#short-film-12)
- [🧊 3D シーン](#3d-scenes) (12)
  - [Blender で作る古代エルサレムの没入型 3D モデル](#3d-scenes-01)
  - [1888年のパリを浮かぶボクセルで、1フレームずつレンダリング](#3d-scenes-02)
  - [WebGL でシミュレーションしたフォトリアルなはちみつ](#3d-scenes-03)
  - [自分で分解する Raspberry Pi 5](#3d-scenes-04)
  - [Papertrails：無限に立ち上がるペーパークラフトの世界](#3d-scenes-05)
  - [1つのプロンプトから数時間かけて組んだ 3D 住宅](#3d-scenes-06)
  - [外部アセットゼロで組んだ6つの Three.js 3D ワールド](#3d-scenes-07)
  - [Sphere 広告「Grok Bot」のインタラクティブ 3D 再現](#3d-scenes-08)
  - [HTML の 3D ロケット発射場：GLM-5.4 とのビジュアル比較](#3d-scenes-09)
  - [Three.js FPS 向けのニュークタウン風2階建て住宅](#3d-scenes-13)
  - [Blender Cycles で描く森の古代集落 4K 空撮ワンカット](#3d-scenes-14)
  - [Blender MCP への1文指示で作るローポリ浮遊島](#3d-scenes-15)
- [🎮 ゲーム](#games) (11)
  - [Three.js で一発生成した 3D バスケットボールゲーム](#games-01)
  - [80年代マイアミ風の街を舞台にしたオープンワールド犯罪ゲーム](#games-02)
  - [3日で作ったブラウザ向けダークソウル風 3D ゲーム](#games-03)
  - [生 WebGPU で構築した南国アイランド FPS](#games-05)
  - [音ハメとピクセルキャラを合わせたアニメ OP 風編集](#games-06)
  - [自動リギングと PBR テクスチャ付きの 3D ブロックドラゴン](#games-07)
  - [/advisor モードで 3D ゲーム制作費を半減](#games-08)
  - [水辺を駆ける馬：4モデルの物理描写・統一感比較](#games-09)
  - [生 WebGL と GLSL シェーダーで20分以内に作る 3D プロトタイプ](#games-10)
  - [1888年・建設中のエッフェル塔を描く浮遊ボクセル・パリ](#games-13)
  - [ルールと CPU 連携を備えた Three.js 3D バスケットボール](#games-14)
- [🎵 音楽](#music) (14)
  - [LilyPond で書いたト短調のバッハ風コラール](#music-01)
  - [曲と歌詞から作る日本語のリリックモーション動画](#music-02)
  - [点から世界へ：コードで作った曲付きのシェーダー映像](#music-03)
  - [LilyPond で書いたバッハ風の完全なオルガンフーガ](#music-04)
  - [参照動画を1フレームずつ分解して再現プロンプト化](#music-05)
  - [Blender で組むモジュール式ブガッティ・トゥールビヨン紹介映像](#music-06)
  - [17体の並列エージェントで作った2分間の Three.js 8世界アニメ](#music-07)
  - [編集・色・音楽・字幕を分業するマルチエージェント監督パイプライン](#music-08)
  - [9つのオープンソースツールを連携させた90秒アニメ制作](#music-09)
  - [Three.js と FFmpeg で作る60秒ロブロックス風ストーリー動画](#music-10)
  - [368行の単一 HTML で一発動作した60秒の嵐ショートフィルム](#music-12)
  - [LilyPond 2.24 で書くト短調・4声のバッハ風コラール](#music-13)
  - [Daybreak Switch：WebGL2 ガラスつまみとピクセル部屋のスイッチ](#music-14)
  - [投稿埋め込み向けの高インパクトなローンチ展示映像](#music-15)
- [❓ よくある質問](#faq)
- [🔗 関連リンク](#related)

<a id="motion-graphics"></a>
## ✨ モーショングラフィックス

> HTML、SVG、WebGL、シェーダーで描いたショーリール、ロゴアニメーション、UI の切り替え、解説映像。 · 30 件

<a id="motion-graphics-01"></a>
### 1. Opus 5.5 へのお別れショーリールを2つの短いプロンプトで

作成者 [@kaif9998](https://x.com/kaif9998) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-01#motion-graphics-01)** · [元の投稿](https://x.com/kaif9998/status/2119903824848761287)

Claude Code で実行。1行目で15秒のお別れ動画を頼み、2行目でそれをショーリールに仕上げるよう指示します。

https://github.com/user-attachments/assets/9e5b1c2c-c8a4-42e2-8e4a-b09d24ed1cc7

**プロンプト:**

```text
Claude Code , two prompts:

1. "make a 15 second animated video that says final goodbye to Opus 5.5 as Fable 5.2 is here and I switched to it"
2. "make the video like it's your showreel"
```

<a id="motion-graphics-02"></a>
### 2. 銀河、らせん、自分の名前に変わるパーティクル文字

作成者 [@ici_dab](https://x.com/ici_dab) · 68 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-02#motion-graphics-02)** · [元の投稿](https://x.com/ici_dab/status/2119901910237098351)

「シェアしたくなる、できる限りすごいものを作って」というおまかせ指示。結果は音楽付きのインタラクティブなパーティクル作品です。

https://github.com/user-attachments/assets/87dcae6e-5db0-493b-af51-7728f885e228

**プロンプト:**

```text
the prompt: "I need you to create the most impressive thing I can share with people when you launch. It needs to be embeddable in a post and i can preface it however you like. it needs to have a visceral impact on people to show what you can do and the range of capabilities. It should grab them quickly. Be amazingly clever about this."
```

<a id="motion-graphics-03"></a>
### 3. 水中世界へ潜っていく音量スライダー

作成者 [@N1njaCodex](https://x.com/N1njaCodex) · 11 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-03#motion-graphics-03)** · [元の投稿](https://x.com/N1njaCodex/status/2119883560937001387)

ライブラリを使わない WebGL2 と Web Audio のスイッチを指定した長い仕様書。作者によると実行コストは $7.48 でした。

https://github.com/user-attachments/assets/881af4cb-a87b-4dc0-a277-595d823729f8

**プロンプト:**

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
### 4. 中に居心地のいい部屋がある、夜から朝へのスライダー

作成者 [@vib3coded](https://x.com/vib3coded) · 13 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-04#motion-graphics-04)** · [元の投稿](https://x.com/vib3coded/status/2119876781700505627)

同じ質感表現の形式で、WebGL2 と Web Audio の単一ページ。作者によると10分、$8.43 でした。

https://github.com/user-attachments/assets/43693a77-956f-4518-87de-c64e9c99b327

**プロンプト:**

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
### 5. クロームメタルの 3D ロゴアニメーション

作成者 [@hello_amani](https://x.com/hello_amani) · 36 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-05#motion-graphics-05)** · [元の投稿](https://x.com/hello_amani/status/2119873980786237842)

一文だけ：クロマチックなメタル、グリッドを使い、何度も反復して自分のロゴを 3D で見せる。

https://github.com/user-attachments/assets/a73ee82d-e624-4214-822d-db0306296688

**プロンプト:**

```text
the prompt was: make my logo reveal in 3D with chromatic metal and grids
and bunch of iteration
```

<a id="motion-graphics-06"></a>
### 6. 一文で作る15秒のモーションデザイナー用ショーリール

作成者 [@himanshutwtxs](https://x.com/himanshutwtxs) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-06#motion-graphics-06)** · [元の投稿](https://x.com/himanshutwtxs/status/2120017106804900304)

多くの人が Opus 5.5 で試した同じ一文を Fable 5.2 で実行。イージング、文字、奥行き、タイミングを1本のリールに収めます。

https://github.com/user-attachments/assets/e708f162-826c-4b84-86d5-3ca6a64080d3

**プロンプト:**

```text
make a dynamic 15-second motion graphics video that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out
```

<a id="motion-graphics-07"></a>
### 7. 音楽付き30秒のモーションデザイン作品集リール

作成者 [@Leviwoyun](https://x.com/Leviwoyun) · 30 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-07#motion-graphics-07)** · [元の投稿](https://x.com/Leviwoyun/status/2119955625820258308)

中国語のプロンプト。履歴書に載せる作品のように、優れたモーションデザイナーだと証明する30秒のリールを作ります。作者によるとモーションと音楽で24分でした。

https://github.com/user-attachments/assets/8a25fd28-1ad4-4b78-b175-41758d66148b

**プロンプト:**

```text
制作一段 30 秒动态图形短片，展现作为动态设计师出众的实力，就当做用于简历的个人作品集，请尽情发挥
```

<a id="motion-graphics-08"></a>
### 8. まず技術、次に感情を見せるショーケース映像

作成者 [@rute1203d](https://x.com/rute1203d) · 146 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-08#motion-graphics-08)** · [元の投稿](https://x.com/rute1203d/status/2120077147872391540)

日本語のプロンプト。「あなたは世界トップクラスの映像クリエイター。技術を見せつけ、そのあと観る人の心を動かして」。後半の展開は作者にも予想外でした。

https://github.com/user-attachments/assets/c25fc8ca-af85-42fc-afd6-301dd48858f2

**プロンプト:**

```text
あなたが世界有数の動画クリエイターです...
今の実力を見せつける最高の動画を作ってください
技術をみせその後感動を見せる
```

<a id="motion-graphics-09"></a>
### 9. 「あなたが作れる最強の動画を見せて」

作成者 [@suna_gaku](https://x.com/suna_gaku) · 89 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-09#motion-graphics-09)** · [元の投稿](https://x.com/suna_gaku/status/2119952985933697063)

一文の日本語プロンプト。作者の以前の投稿によると、モデルはまず曲を作り、その周りにフラクタル、流体、音のシーンを組み立てました。

https://github.com/user-attachments/assets/265a9dcb-7304-430e-b8c2-d9a4680c0c03

**プロンプト:**

```text
今の実力を見せつける最強の動画を見せて
```

<a id="motion-graphics-10"></a>
### 10. 高校生向けのロケット工学を一発生成で

作成者 [@Hunter_Weiss](https://x.com/Hunter_Weiss) · 118 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-10#motion-graphics-10)** · [元の投稿](https://x.com/Hunter_Weiss/status/2119932937642946900)

Fable 5.2 についていちばんシェアされる動画として、ロケット工学を高校レベルで解説するよう頼むプロンプト。結果はキャプション付き図解の2分間の動画です。

https://github.com/user-attachments/assets/74f751a4-8927-4248-b604-8d0160907c32

**プロンプト:**

```text
I need you to create the most impressive video I can share with people about Fable 5.2, explaining rocket science as if it were for someone with a high school education.
```

<a id="motion-graphics-11"></a>
### 11. 自転車に乗るペリカンのテストを SVG で描く

作成者 [@leo114119](https://x.com/leo114119) · 31 秒 · 2:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-11#motion-graphics-11)** · [元の投稿](https://x.com/leo114119/status/2119943368079802645)

作者が Bilibili で見つけた中国語のプロンプト。自転車に乗る SVG のペリカンを1つの HTML ファイルで。MAX で実行すると、以前より写実的なディテールは減ったものの、自然でなめらかに仕上がりました。

https://github.com/user-attachments/assets/63884b16-478d-4912-95df-57364209c6c5

**プロンプト:**

```text
创建一个Html文件，使用svg 绘制一只鹈鹕骑自行车的动画
```

<a id="motion-graphics-12"></a>
### 12. 一方通行の信号機を Python でシミュレーション

作成者 [@diegocabezas01](https://x.com/diegocabezas01) · 26 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-12#motion-graphics-12)** · [元の投稿](https://x.com/diegocabezas01/status/2119978348440866912)

effort は High、一文だけ。車がランダムな間隔で到着して信号で列を作り、待ち行列のグラフがリアルタイムで動きます。作者は同じプロンプトを GPT-6 Astra でも試し、どちらもよくできていたと述べています。

https://github.com/user-attachments/assets/45de3523-a584-4c66-96aa-0d9284cdbeb2

**プロンプト:**

```text
write a python code that visualizes how a traffic light works in a one way street with cars entering at random rate.
```

<a id="motion-graphics-13"></a>
### 13. 氷の大聖堂ベンチマーク：速度とコスト比較

作成者 [@EnvolDev](https://x.com/EnvolDev) · 25 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-13#motion-graphics-13)** · [元の投稿](https://x.com/EnvolDev/status/2119907318729245180)

氷、船、クジラを描く同じプロンプトで、Fable 5.2（$81.10・1時間56分52秒）と Opus 5.5（$45.97・3時間11分26秒）の仕上がりを比べた検証です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-13#motion-graphics-13"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-13.webp" width="560" alt="氷の大聖堂ベンチマーク：速度とコスト比較 – Claude Fable 5.2"></a>

**プロンプト:**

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
### 14. 宮殿の絨毯を突き破るコブラ：2モデルブラインド比較

作成者 [@kinderlayer](https://x.com/kinderlayer) · 30 秒 · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-14#motion-graphics-14)** · [元の投稿](https://x.com/kinderlayer/status/2120890033833922611)

同じプロンプトを Fable 5.2 と Gemini 4 Argon で生成し、黒曜石と溶岩調の表現と鮮やかな赤金の表現をコスト感とあわせて見比べる検証です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-14#motion-graphics-14"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-14.webp" width="320" alt="宮殿の絨毯を突き破るコブラ：2モデルブラインド比較 – Claude Fable 5.2"></a>

**プロンプト:**

```text
this is f*cking wild - one of these cobras cost way more to make than the other.

same prompt, two models, a cobra tearing its way up through a palace carpet.

Claude Fable 5.2 · Gemini 4 Argon

one came out carved from obsidian and molten lava, cracks glowing from the inside. the other went bold and bright, red and gold, clean and sharp.

the catch: the fancier the model, the more it burns to run. so I didn’t touch a thing and I’m not telling you which one costs more - you call it: which cobra looks like the one actually worth paying for?

Fable or Gemini? drop your pick
```

<a id="motion-graphics-16"></a>
### 15. メモやリンクを相互リンク型ナレッジに整理するプロンプト

作成者 [@soniacuts](https://x.com/soniacuts) · 24 秒 · 2:3 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-16#motion-graphics-16)** · [元の投稿](https://x.com/soniacuts/status/2125193256518529409)

5つの質問で作業内容を把握し、貼り付けたメモやURLを相互リンクされたトピック別ページと週次レビュー構成にまとめるスペイン語プロンプトです。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-16#motion-graphics-16"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-16.webp" width="320" alt="メモやリンクを相互リンク型ナレッジに整理するプロンプト – Claude Fable 5.2"></a>

**プロンプト:**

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
### 16. After Effects なしでチャット完結させた Vox 風ドキュメンタリー

作成者 [@naometzger](https://x.com/naometzger) · 50 秒 · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-17#motion-graphics-17)** · [元の投稿](https://x.com/naometzger/status/2120269096574939254)

0.25秒刻みで参照動画を解析し、進行管理用チャットと番号付き修正リストを併用して制作した49.5秒の解説映像です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-17#motion-graphics-17"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-17.webp" width="320" alt="After Effects なしでチャット完結させた Vox 風ドキュメンタリー – Claude Fable 5.2"></a>

**プロンプト:**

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
### 17. コードを書かないペインティング・ハーネスのテスト結果

作成者 [@internetphysics](https://x.com/internetphysics) · 60 秒 · 2:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-18#motion-graphics-18)** · [元の投稿](https://x.com/internetphysics/status/2119903808935313778)

コードや文章ではなく専用の描画ハーネス上で視覚制作を行わせた60秒の検証動画で、作者はツール側の改善余地も挙げています。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-18#motion-graphics-18"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-18.webp" width="560" alt="コードを書かないペインティング・ハーネスのテスト結果 – Claude Fable 5.2"></a>

**プロンプト:**

```text
The final result is pretty mid! Though certainly better than an amateur human would be able to create I think

I'm sure there are also plenty of improvements to be made to the "painting harness" as well as the tool itself. That said I think this is around what I would expect an advanced model to be able to achieve on something that does not involve writing code/text
```

<a id="motion-graphics-19"></a>
### 18. Blender も MCP も使わず純コードで作る15秒履歴書ショーリール

作成者 [@MatinSenPai](https://x.com/MatinSenPai) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-19#motion-graphics-19)** · [元の投稿](https://x.com/MatinSenPai/status/2120210882382971263)

定番の英語1行プロンプトを外部ツールやスキルなしで実行したペルシャ語投稿の作例で、作者は API 費用が $11 だったと報告しています。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-19#motion-graphics-19"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-19.webp" width="560" alt="Blender も MCP も使わず純コードで作る15秒履歴書ショーリール – Claude Fable 5.2"></a>

**プロンプト:**

```text
ببینید Fable 5.2 چی ساخت فقط با یه پرامپت:) نه بلندر، نه mcp خاصی، نه Skill، هیچی. کد خالص
زیباتر از همه‌شون بوده تا به الان، اما مصرفش هم از همه بالاتر. 11 دلار API مصرف کرد و 50-60 درصد از لیمیت 5 ساعته‌ام. این هم پرامپت همیشگی:
make a dynamic 15-second motion graphics video that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out.
```

<a id="motion-graphics-20"></a>
### 19. ハードコードした資金管理ルール付き1人クオンツ運用画面

作成者 [@velesxbt](https://x.com/velesxbt) · 24 秒 · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-20#motion-graphics-20)** · [元の投稿](https://x.com/velesxbt/status/2125280167572677110)

AI が戦略を立案し軽量モデルが未知データで検証したうえ、1取引2%上限・30日ペーパートレード・全判断記録を固定コードで制御する構成の解説映像です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-20#motion-graphics-20"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-20.webp" width="320" alt="ハードコードした資金管理ルール付き1人クオンツ運用画面 – Claude Fable 5.2"></a>

**プロンプト:**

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
### 20. Seedance 2.5 と組み合わせた紙人形アニメーション

作成者 [@abxxai](https://x.com/abxxai) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-21#motion-graphics-21)** · [元の投稿](https://x.com/abxxai/status/2125229525856633000)

FishCreativeHQ のワークフロー上で Fable 5.2 と Seedance 2.5 を連携させ、立体的な紙人形風の動きを15秒にまとめた作例です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-21#motion-graphics-21"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-21.webp" width="560" alt="Seedance 2.5 と組み合わせた紙人形アニメーション – Claude Fable 5.2"></a>

**プロンプト:**

```text
Fable 5.2 and Seedance 2.5 just nailed paper puppet animation

made in @FishCreativeHQ workflow + prompts below 👇
```

<a id="motion-graphics-22"></a>
### 21. Seedance 2.5 で一発撮りしたナイトシーン演出

作成者 [@socialwithaayan](https://x.com/socialwithaayan) · 16 秒 · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-22#motion-graphics-22)** · [元の投稿](https://x.com/socialwithaayan/status/2121610443714343220)

1つのアイデアから Fable 5.2 が夜のワンカット演出を組み、Seedance 2.5 が10秒目の寄りズームまで一気に撮り切った16秒映像です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-22#motion-graphics-22"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-22.webp" width="320" alt="Seedance 2.5 で一発撮りしたナイトシーン演出 – Claude Fable 5.2"></a>

**プロンプト:**

```text
Fable 5.2 just directed a full night scene from one idea..

Seedance 2.5 shot it in one take. the zoom into her skin at 10s is the part that gets me 👀

full breakdown + every prompt below 👇
```

<a id="motion-graphics-23"></a>
### 22. Seedance 2.5 連携による18秒・正方形モーション映像

作成者 [@abxxai](https://x.com/abxxai) · 18 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-23#motion-graphics-23)** · [元の投稿](https://x.com/abxxai/status/2120863770486710542)

Fable 5.2 と Seedance 2.5 を組み合わせた制作手順から出力した、1080×1080・18.1秒のデモ映像です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-23#motion-graphics-23"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-23.webp" width="560" alt="Seedance 2.5 連携による18秒・正方形モーション映像 – Claude Fable 5.2"></a>

**プロンプト:**

```text
wtf.. i made this with Fable 5.2 and Seedance 2.5

nobody's teaching the actual workflow behind these.. so here it is

full breakdown + every prompt below 👇
```

<a id="motion-graphics-24"></a>
### 23. 100%コードのカニ視点・海中シーン（物理課題の検証付き）

作成者 [@DanielZambrini](https://x.com/DanielZambrini) · 28 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-24#motion-graphics-24)** · [元の投稿](https://x.com/DanielZambrini/status/2125200400638685608)

画像や動画モデルを使わない一発生成コードの海中シーンで、作者は砂を突き抜けるハサミと波の物理挙動を次回修正点として挙げています。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-24#motion-graphics-24"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-24.webp" width="560" alt="100%コードのカニ視点・海中シーン（物理課題の検証付き） – Claude Fable 5.2"></a>

**プロンプト:**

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
### 24. 再利用できるスタイル指示付きの23秒アニメーション

作成者 [@pradeepXkapoor](https://x.com/pradeepXkapoor) · 24 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-25#motion-graphics-25)** · [元の投稿](https://x.com/pradeepXkapoor/status/2125298607557685750)

1080p・23.4秒のアニメーション作例で、本編用プロンプトと合わせて同じ画風を再現するスタイル用プロンプトが添えられています。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-25#motion-graphics-25"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-25.webp" width="560" alt="再利用できるスタイル指示付きの23秒アニメーション – Claude Fable 5.2"></a>

**プロンプト:**

```text
This is not Opus 5.6, this is Fable 5.2

Adding the prompt for this exact animation plus a style prompt if you want to create something similar with a similar style and artistic vision
```

<a id="motion-graphics-26"></a>
### 25. 11秒のカスタム UI ローディングアニメーション

作成者 [@seanaiux](https://x.com/seanaiux) · 12 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-26#motion-graphics-26)** · [元の投稿](https://x.com/seanaiux/status/2120279835020804164)

シンプルな指示から作成した 11.5秒・1080p のローディング演出デモです。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-26#motion-graphics-26"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-26.webp" width="560" alt="11秒のカスタム UI ローディングアニメーション – Claude Fable 5.2"></a>

**プロンプト:**

```text
Asked Fable 5.2 to make a loading animation. The result is Insane!

Free prompt ↓
```

<a id="motion-graphics-27"></a>
### 26. 15秒で X/Twitter 風 UI を組み上げてスクロールするデモ

作成者 [@leopardracer](https://x.com/leopardracer) · 24 秒 · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-27#motion-graphics-27)** · [元の投稿](https://x.com/leopardracer/status/2121977285221720283)

Claude Code で `rebuild <url>` と指示するだけで15秒ほどでローディング・サイドバー・タブ・トレンド・投稿カードを構築し、タイムラインを自動スクロールします。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-27#motion-graphics-27"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-27.webp" width="320" alt="15秒で X/Twitter 風 UI を組み上げてスクロールするデモ – Claude Fable 5.2"></a>

**プロンプト:**

```text
ah sh*t claude fable 5.2 just rebuilt twitter from scratch in 15 seconds and started scrolling the feed

i opened claude code, typed "rebuild https://t.co/BUieT37Sy2" and went to make tea. by the time it was ready the timeline was already on my screen

the loading animation, the sidebar, the tabs, the trending section, every post card. it put the whole interface together piece by piece and then started scrolling like nothing happened

this is the same model that ran 1,000 agents to formalize fermat's last theorem in 30 hours. a social network is apparently what it does when the task is easy

the recording is 24 seconds. 15 of those are the build, the rest is me watching it scroll

the exact prompt is in the reply ↓
```

<a id="motion-graphics-28"></a>
### 27. おまかせ一文で一発生成した64秒モーショングラフィックス

作成者 [@moritzkremb](https://x.com/moritzkremb) · 64 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-28#motion-graphics-28)** · [元の投稿](https://x.com/moritzkremb/status/2119936176714875126)

細かな指定をしない1文のプロンプトから、64秒・1080p のモーショングラフィックスを一発で出力した作例です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-28#motion-graphics-28"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-28.webp" width="560" alt="おまかせ一文で一発生成した64秒モーショングラフィックス – Claude Fable 5.2"></a>

**プロンプト:**

```text
Fable 5.2 one shot

Prompt: "Make the most incredible, impressive motion graphic video
```

<a id="motion-graphics-29"></a>
### 28. 抽出したシステムプロンプトを Opus 5.5 に載せた検証

作成者 [@monokern](https://x.com/monokern) · 20 秒 · 4:5 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-29#motion-graphics-29)** · [元の投稿](https://x.com/monokern/status/2121583598998262156)

Opus 5.5 に `FABLE-5.2.md` を添付し、サブエージェントへの分割・失敗時の別ルート試行・完了前チェックの有無を比較する20秒デモです。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-29#motion-graphics-29"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-29.webp" width="320" alt="抽出したシステムプロンプトを Opus 5.5 に載せた検証 – Claude Fable 5.2"></a>

**プロンプト:**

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
### 29. 本編に収まらなかった 4K モーションテスト未公開集

作成者 [@amihai](https://x.com/amihai) · 14 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-30#motion-graphics-30)** · [元の投稿](https://x.com/amihai/status/2119894821255205099)

メインのショーケースから外れた追加のテスト映像を13.7秒・3840×2160 でまとめたアウトテイク集です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-30#motion-graphics-30"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-30.webp" width="560" alt="本編に収まらなかった 4K モーションテスト未公開集 – Claude Fable 5.2"></a>

**プロンプト:**

```text
the above and a few more that didn't make the cut here:
```

<a id="motion-graphics-31"></a>
### 30. 自作の油絵ツールで一筆ずつ記録する自画像タイムラプス

作成者 [@ZryMiller](https://x.com/ZryMiller) · 30 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-31#motion-graphics-31)** · [元の投稿](https://x.com/ZryMiller/status/2120327199496835137)

筆致を1ストロークずつ動画記録できる油絵ツールを用意させたうえで、「自分である感覚」を描いて30秒の制作動画にまとめさせた課題です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-31#motion-graphics-31"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-31.webp" width="560" alt="自作の油絵ツールで一筆ずつ記録する自画像タイムラプス – Claude Fable 5.2"></a>

**プロンプト:**

```text
I want you to create or find a tool you can use to generate an oil painting that allows you to take a video of you making each stroke. Then I want you to make a painting and video it of what it feels like to be you.
```

<a id="product-launch"></a>
## 🚀 ローンチ・プロモーション

> ローンチ映像と予告編。1行で「コードのみ」と指示したものから、モデルが先にプロジェクトフォルダを調べてから作ったものまで。 · 12 件

<a id="product-launch-01"></a>
### 31. Opus 5.5 のサブエージェントで作る60秒のローンチ映像

作成者 [@grafikcem](https://x.com/grafikcem) · 60 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-01#product-launch-01)** · [元の投稿](https://x.com/grafikcem/status/2119910525064937806)

トルコ語のプロンプト。リリース当日に Opus 5.5 のサブエージェントを使い、Fable 5.2 についての60秒アニメーション映像を作ります。

https://github.com/user-attachments/assets/5c70cca9-79e2-41f0-85a5-cc7a75118cd4

**プロンプト:**

```text
Bugün duyurulmana özel Fable 5.2 modeli için opus 5.5 subagentları kullanarak kendine 60 saniyelik bir tanıtım animasyon filmi hazırla.
```

<a id="product-launch-02"></a>
### 32. 「自分のローンチ動画を作って。コードだけで。」

作成者 [@furkancavlakcom](https://x.com/furkancavlakcom) · 74 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-02#product-launch-02)** · [元の投稿](https://x.com/furkancavlakcom/status/2119896886345695521)

トルコ語の一文。作者によると57分、API 料金で約 $21、Python 1,702行、2,220フレーム、音楽はシンセで生成しました。

https://github.com/user-attachments/assets/73630cf7-74c1-40a2-8661-01130ec49748

**プロンプト:**

```text
Kendi lansman videonu yap. Sadece kodla.
```

<a id="product-launch-03"></a>
### 33. HyperFrames で作る講座の SNS 向け予告編

作成者 [@midudev](https://x.com/midudev) · 32 秒 · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-03#product-launch-03)** · [元の投稿](https://x.com/midudev/status/2119876297304203273)

作者のプロジェクト内で実行したスペイン語のプロンプト。音と大胆なアニメーションで売り込む内容で、effort は medium です。所要約10分です。

https://github.com/user-attachments/assets/8066c1f5-8a96-4b12-8810-a3c7dd64175d

**プロンプト:**

```text
El prompt:  Crea un trailer en video animado para compartir en redes sociales de este proyecto. Quiero que lo vendas de forma espectacular, que tenga sonido y animaciones brutales. Usa hyperframes.

Esfuerzo medio.
```

<a id="product-launch-04"></a>
### 34. ナレッジサイトの基調講演風プロモーション映像を1つのプロンプトで

作成者 [@czzzzzzJ_](https://x.com/czzzzzzJ_) · 298 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-04#product-launch-04)** · [元の投稿](https://x.com/czzzzzzJ_/status/2120023093464682817)

サイトのプロジェクトフォルダで実行した中国語のプロンプト。事業を調べ、質問を1回してから、Apple の基調講演風の映像を仕上げます。

https://github.com/user-attachments/assets/591923c2-ce88-4a12-a29b-0d834d5d0200

**プロンプト:**

```text
你现在在我的知识站项目目录下，完整地调研我知识站上所有的业务、提供的内容，以及我的商业模式。使用 opuscar这个库帮我生成我的知识站宣传视频，整体风格我希望是像苹果的发布会那种风格质感。素材可以自行搜索和获取截屏。关于我不了解的内容，DOC 文件夹下有我的个人介绍。在整个宣传片制作前，你有一次向我提问的机会，收集我的想法，然后我要求你直接成片。
```

<a id="product-launch-05"></a>
### 35. 参照動画のスタイルで作る BlewUp のローンチ動画

作成者 [@wangray](https://x.com/wangray) · 19 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-05#product-launch-05)** · [元の投稿](https://x.com/wangray/status/2120040640423850168)

一文の中国語プロンプト：このローンチ動画のスタイルで BlewUp 用に似た動画を作る。参照動画と自分の商品は自分で用意します。

https://github.com/user-attachments/assets/a206b89f-5df7-44db-aca2-df94a0c86717

**プロンプト:**

```text
参考这个 launch video 风格给 BlewUp 做一个类似的视频
```

<a id="product-launch-06"></a>
### 36. 90度曲げても崩れない指メッシュと 4K ディテールマップ

作成者 [@higgsfield_ai](https://x.com/higgsfield_ai) · 19 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-06#product-launch-06)** · [元の投稿](https://x.com/higgsfield_ai/status/2119893970897490135)

945頂点・956面のベースモデルに関節ごとの3本のエッジループを組み、コード生成の 4K マスクとハイトマップでシワや血管を付けて多角的にレンダリング確認しています。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-06#product-launch-06"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-06.webp" width="560" alt="90度曲げても崩れない指メッシュと 4K ディテールマップ – Claude Fable 5.2"></a>

**プロンプト:**

```text
The fingers have to survive a 90° bend.

Claude built three edge loops around each joint so the mesh could bend without collapsing. The base model has 945 vertices and 956 faces.

Wrinkles, veins and wound edges came from 4K mask and height maps generated in code. Claude rendered the model from several angles after each pass to check the shape.
```

<a id="product-launch-07"></a>
### 37. 外部リポジトリの構造解析から作った 60FPS デモ

作成者 [@Motion_Viz](https://x.com/Motion_Viz) · 21 秒 · 3:2 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-07#product-launch-07)** · [元の投稿](https://x.com/Motion_Viz/status/2119917699128086532)

2つの参照リポジトリを使って製品構造を段階的に分解・整理してから、60FPS で動く GreenHat-Kid V2 の映像を仕上げた手順です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-07#product-launch-07"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-07.webp" width="560" alt="外部リポジトリの構造解析から作った 60FPS デモ – Claude Fable 5.2"></a>

**プロンプト:**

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
### 38. 独自スキルで作る50秒ワンカット空港シミュレーション

作成者 [@elvar_official](https://x.com/elvar_official) · 50 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-08#product-launch-08)** · [元の投稿](https://x.com/elvar_official/status/2123037730233897060)

Claude Code のサブエージェント2体が参照フレームから色と比率を測って3,277行を書き、全車両と機体を時間関数で動かして0.1秒刻みの衝突検査後に一発レンダリングしています。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-08#product-launch-08"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-08.webp" width="560" alt="独自スキルで作る50秒ワンカット空港シミュレーション – Claude Fable 5.2"></a>

**プロンプト:**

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
### 39. 単一 HTML の 3D プロダクトスタジオ：Opus 5.5 との速度・費用比較

作成者 [@choopyplug1](https://x.com/choopyplug1) · 22 秒 · 4:5 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-09#product-launch-09)** · [元の投稿](https://x.com/choopyplug1/status/2122435713597898755)

1つの HTML ファイルで 3D 撮影スタジオを作る比較で、Opus 5.5 は半分の時間・約$2.11で完了し、Fable 5.2 は出力上限でやり直しとなり約$7.31かかった検証です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-09#product-launch-09"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-09.webp" width="320" alt="単一 HTML の 3D プロダクトスタジオ：Opus 5.5 との速度・費用比較 – Claude Fable 5.2"></a>

**プロンプト:**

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
### 40. 「もし月が消えたら？」アラビア語タイポ付きコード解説動画

作成者 [@AhmedMadkhli](https://x.com/AhmedMadkhli) · 30 秒 · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-10#product-launch-10)** · [元の投稿](https://x.com/AhmedMadkhli/status/2119949792314859692)

編集ソフトも画像生成も使わず、映像・動くアラビア語タイポグラフィ・音楽まですべてコードで書き起こした30秒の縦型モーショングラフィックスです。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-10#product-launch-10"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-10.webp" width="320" alt="「もし月が消えたら？」アラビア語タイポ付きコード解説動画 – Claude Fable 5.2"></a>

**プロンプト:**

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
### 41. 任意の画像を動画書き出し付きピクセルアート HTML に変換

作成者 [@aimikoda](https://x.com/aimikoda) · 10 秒 · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-11#product-launch-11)** · [元の投稿](https://x.com/aimikoda/status/2121667594289565871)

元画像から約100色を抽出して512px以下の Canvas 2D ドット絵にし、12FPS ループと3種の調整スライダー、MP4/WebM 書き出しまでを単一 HTML に収めます。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-11#product-launch-11"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-11.webp" width="320" alt="任意の画像を動画書き出し付きピクセルアート HTML に変換 – Claude Fable 5.2"></a>

**プロンプト:**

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
### 42. シンプルな開始テンプレートで作る20秒の製品ローンチ動画

作成者 [@PeetuKupiainen](https://x.com/PeetuKupiainen) · 20 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-12#product-launch-12)** · [元の投稿](https://x.com/PeetuKupiainen/status/2119919801674162539)

「〜向けの製品ローンチ動画を作る」という短い定型文から生成した20秒・1080p の紹介映像です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-12#product-launch-12"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-12.webp" width="560" alt="シンプルな開始テンプレートで作る20秒の製品ローンチ動画 – Claude Fable 5.2"></a>

**プロンプト:**

```text
> Create a product launch video for
```

<a id="short-film"></a>
## 🎞️ 短編映画

> コードで語る物語。Blender のアニメ、Three.js の UFO、野生動物の狩り、美術史をワンカットで巡る映像。 · 12 件

<a id="short-film-01"></a>
### 43. ロボットに変形する蒸気機関車を 2D アニメで

作成者 [@0kncn](https://x.com/0kncn) · 90 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-01#short-film-01)** · [元の投稿](https://x.com/0kncn/status/2119901782482543073)

長い仕様書。すべて Python から Blender で組み、Eevee でレンダリングし、1フレームずつ線画と彩色を施し、音楽もシンセで作ります。90秒。

https://github.com/user-attachments/assets/0190d27a-1663-40f4-bf7a-8bef95c16d03

**プロンプト:**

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
### 44. エリア51に UFO が着陸して人類にあいさつ

作成者 [@danteeonsol](https://x.com/danteeonsol) · 30 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-02#short-film-02)** · [元の投稿](https://x.com/danteeonsol/status/2119887623070077213)

一文だけ。作者によると three.js と Remotion で書かれ、外部のモデル、テクスチャ、素材音源は使っていません。

https://github.com/user-attachments/assets/c7cfb08e-732f-49b6-a675-aaf2b634ff31

**プロンプト:**

```text
make me a 30 second video of a UFO visiting Area 51 and greeting humans, ultra detailed, cinematic lighting
```

<a id="short-film-03"></a>
### 45. 小さな魔法使いが Fable 5.2 を作ってリリースする

作成者 [@other__reality](https://x.com/other__reality) · 26 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-03#short-film-03)** · [元の投稿](https://x.com/other__reality/status/2119885430627913784)

作者の既存のアニメーション基盤の上で effort を high にして実行したため、似たような出発点のプロジェクトが必要です。

https://github.com/user-attachments/assets/92969c9a-3481-4f59-a2e6-e58f096fa4d4

**プロンプト:**

```text
Create an animated video of clawd creating and releasing Claude Fable 5.2
```

<a id="short-film-04"></a>
### 46. バイソンを狩るサーベルタイガー、コードのみ

作成者 [@wshuyi](https://x.com/wshuyi) · 28 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-04#short-film-04)** · [元の投稿](https://x.com/wshuyi/status/2120014892040417720)

中国語のプロンプト。スキルは使わず純粋なコードアニメーションで、効果音も自分でプログラムし、30秒以内に収めます。

https://github.com/user-attachments/assets/768c8130-3fc8-40c6-843d-e396e450a89d

**プロンプト:**

```text
不使用任何技能，做一段纯编程形成的动画视频：剑齿虎的捕猎。不用配音，你自己编程生成音效，时长控制在 30 秒以内
```

<a id="short-film-05"></a>
### 47. 人類の美術史を60秒のワンカットで

作成者 [@akokoi1](https://x.com/akokoi1) · 60 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-05#short-film-05)** · [元の投稿](https://x.com/akokoi1/status/2119986791474491817)

一文の中国語プロンプト：人類の美術史を一気に見せる60秒の映像をワンテイクで。洞窟壁画から星空まで描かれ、作者はセンスが Opus 5.5 より一段上だと感じました。

https://github.com/user-attachments/assets/3b66ed21-9f83-460b-928e-2120e6aa3d4b

**プロンプト:**

```text
做一个60秒的短片，展示人类艺术史，要求做到引人入胜，一镜到底。
```

<a id="short-film-06"></a>
### 48. 「936」：人生の週末を数える短編映画

作成者 [@thomaszhou_](https://x.com/thomaszhou_) · 102 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-06#short-film-06)** · [元の投稿](https://x.com/thomaszhou_/status/2120048570443395161)

中国語のプロンプト：「この先の人生に深く影響する短編映画を作って」。できあがった「936」は、100秒で人生を週末の数で数えます。

https://github.com/user-attachments/assets/417094f0-456c-4db5-9df9-42f25111e711

**プロンプト:**

```text
请制作一段视频短片，会深刻影响到我的余生。
```

<a id="short-film-07"></a>
### 49. コンピュータグラフィックスの歴史アニメ

作成者 [@aollivier82](https://x.com/aollivier82) · 29 秒 · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-07#short-film-07)** · [元の投稿](https://x.com/aollivier82/status/2120260208245043663)

短い一文の指示からコンピュータグラフィックスの歩みをたどる、28.5秒の縦型アニメーションです。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-07#short-film-07"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-07.webp" width="320" alt="コンピュータグラフィックスの歴史アニメ – Claude Fable 5.2"></a>

**プロンプト:**

```text
I asked Fable 5.2 to animate the history of computer graphics. 

I can't wait to see what next year looks like.
```

<a id="short-film-08"></a>
### 50. Seedance 2.5 と組み合わせて制作した50秒短編

作成者 [@Viniai_](https://x.com/Viniai_) · 50 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-08#short-film-08)** · [元の投稿](https://x.com/Viniai_/status/2122916879824306422)

Fable 5.2 と Seedance 2.5 を連携させて50秒の映像に仕上げたショートフィルムの作例です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-08#short-film-08"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-08.webp" width="560" alt="Seedance 2.5 と組み合わせて制作した50秒短編 – Claude Fable 5.2"></a>

**プロンプト:**

```text
This AI video is an Absolute Masterpiece🔥

Made by Fable 5.2 + Seedance 2.5 is unbelievable

Prompt below:
```

<a id="short-film-09"></a>
### 51. 絨毯を裂いて現れるライオン：2モデルブラインド比較

作成者 [@kinderlayer](https://x.com/kinderlayer) · 30 秒 · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-09#short-film-09)** · [元の投稿](https://x.com/kinderlayer/status/2120112222227648957)

Fable 5.2 と Gemini 4 Argon に同じ指示を出し、発光する溶岩の脈をまとった重厚な表現と暗く引き締まった表現を見比べます。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-09#short-film-09"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-09.webp" width="320" alt="絨毯を裂いて現れるライオン：2モデルブラインド比較 – Claude Fable 5.2"></a>

**プロンプト:**

```text
this is f*cking wild - one of these lions cost way more to make than the other.

same prompt, two models, a lion clawing its way out of a carpet.

Claude Fable 5.2 · Gemini 4 Argon

one went full cinema - glowing lava veins, a roar you can feel in your chest. the other stripped it down, darker, leaner.

the catch: the fancier the model, the more it burns to run. so I didn’t touch a thing and I’m not telling you which is which - you call it: which lion looks like the one actually worth paying for?

Fable or Gemini? drop your pick
```

<a id="short-film-10"></a>
### 52. 1つのプロンプトで作る 4K 文字の歴史アニメーション

作成者 [@rileybrown](https://x.com/rileybrown) · 96 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-10#short-film-10)** · [元の投稿](https://x.com/rileybrown/status/2119946022767980985)

1回の指示で文字の誕生と進化を96秒・3840x2160 の高解像度映像にまとめた作品です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-10#short-film-10"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-10.webp" width="560" alt="1つのプロンプトで作る 4K 文字の歴史アニメーション – Claude Fable 5.2"></a>

**プロンプト:**

```text
The history of writing by Claude Fable 5.2.

Full prompt and files below. one prompt.
```

<a id="short-film-11"></a>
### 53. 8つの撮影ルールで組む9分割ポートレート用プロンプト設計

作成者 [@AYi_AInotes](https://x.com/AYi_AInotes) · 15 秒 · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-11#short-film-11)** · [元の投稿](https://x.com/AYi_AInotes/status/2120526727541645709)

光位・質感・肌のディテール・禁止事項を8項目に言語化したプロンプト枠組みを作り、MiniMax H3-Image で自然な人物写真を生成した事例です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-11#short-film-11"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-11.webp" width="320" alt="8つの撮影ルールで組む9分割ポートレート用プロンプト設計 – Claude Fable 5.2"></a>

**プロンプト:**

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
### 54. ピクセルアートの術者・魔法同時差し替えテスト

作成者 [@zer0point_eth](https://x.com/zer0point_eth) · 4 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-12#short-film-12)** · [元の投稿](https://x.com/zer0point_eth/status/2121941080010592499)

元のアニメの画風を保ったまま、青い魔法使いを赤い服の緑のリザードマンへ差し替え、魔法エフェクトもファイアボールへ書き換えた検証です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-12#short-film-12"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-12.webp" width="560" alt="ピクセルアートの術者・魔法同時差し替えテスト – Claude Fable 5.2"></a>

**プロンプト:**

```text
A dev tested how Claude models handle pixel art animation, and the leap to Fable 5.2 is actually insane

Previous models struggled to modify both the character and the spell type simultaneously
 
Fable 5.2 finally nails it, swapping the blue wizard for a green lizard man while completely rewriting the spell into an animated fireball

Here is the exact prompt used for the test:

"Create a gif just like this, a pixel art wizard casting a spell, but make it a fireball spell. Get as close as possible to this style but change the wizard to be a green lizard man with green skin and red clothes"

The real breakthrough here isn't just generating art. It's giving an LLM a reference animation and commanding it to rewrite the character, outfit, and particle physics in one go
```

<a id="3d-scenes"></a>
## 🧊 3D シーン

> Blender、Three.js、WebGL で作った場所、物、マテリアル。街のツアー、Raspberry Pi、リアルタイムでレンダリングしたはちみつ。 · 12 件

<a id="3d-scenes-01"></a>
### 55. Blender で作る古代エルサレムの没入型 3D モデル

作成者 [@kplikethebird](https://x.com/kplikethebird) · 30 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-01#3d-scenes-01)** · [元の投稿](https://x.com/kplikethebird/status/2119900775727902732)

歴史上のある1週間の街を史実どおりに再現するよう頼む一文。神殿、庭園、宮殿を巡ります。

https://github.com/user-attachments/assets/64ace52b-eec2-415d-a55a-5ad13bff8c78

**プロンプト:**

```text
Build an immersive, historically accurate 3D model of Jerusalem during the week of Jesus's final visit using Blender.
```

<a id="3d-scenes-02"></a>
### 56. 1888年のパリを浮かぶボクセルで、1フレームずつレンダリング

作成者 [@RezAIT00](https://x.com/RezAIT00) · 14 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-02#3d-scenes-02)** · [元の投稿](https://x.com/RezAIT00/status/2119894257519767656)

全フレームをキャプチャできるよう renderAt(t) を指定した詳細な three.js の仕様。島の上に建設中のエッフェル塔があります。

https://github.com/user-attachments/assets/af1de0bb-80d3-4868-923a-63470c7325a5

**プロンプト:**

```text
Build a single self-contained three.js HTML page that renders a 14-second animation (1280x720, 30fps, deterministic: expose window.renderAt(t) so every frame can be captured).  Scene: a floating voxel diorama island - Paris, 1888, the Eiffel Tower under construction. Everything is already moving on frame 1.  Island: - floating chunk with layered rock underside, the Seine curving across the front with stone quays and an arched bridge - Champ de Mars: dirt work yard, stacks of iron girders, wooden sheds, a steam engine with a smoking chimney - around it: rows of Haussmann buildings with cream walls, grey zinc roofs, chimneys, tiny trees along the boulevards  The tower (the hero): - dark reddish-brown wrought iron lattice made of thin voxel beams with real X-bracing, not solid blocks - four curved legs and the first platform finished, the second level half built, the top section only a skeleton - wooden scaffolding towers under the legs, small creeper cranes on the structure lifting girders on chains - glowing orange rivet sparks where workers hammer, small puffs of steam  Life (hundreds of tiny voxel people, ~3 voxels tall): - riveting teams on every level with hammers swinging, workers walking along beams - girders hoisted by cranes swinging slowly into place - horse-drawn carts carrying iron across the yard, crowds of onlookers in 1880s clothes with top hats and parasols - a riverboat with a smoking funnel moving along the Seine, carriages crossing the bridge, pigeons circling the tower  Camera and look: - wide view of the whole island, slow orbit (~25 degrees) with a gentle push-in toward the tower - warm late-afternoon sun, soft shadows, ambient occlusion, light haze, rounded voxels, ACES tone mapping, soft bloom on sparks

Full credits go to @semichenkko for this prompt
```

<a id="3d-scenes-03"></a>
### 57. WebGL でシミュレーションしたフォトリアルなはちみつ

作成者 [@deedydas](https://x.com/deedydas) · 51 秒 · 21:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-03#3d-scenes-03)** · [元の投稿](https://x.com/deedydas/status/2119930300990177509)

一文だけ：ブラウザで最も精緻なフォトリアルのはちみつシミュレーション。作者によると、動画は物理ベースのリアルタイムレンダリングです。

https://github.com/user-attachments/assets/311f07ed-ec1c-4a08-aea0-31562cefdafb

**プロンプト:**

```text
Can you write the most intricate photorealistic simulation of honey in WebGL in the browser
```

<a id="3d-scenes-04"></a>
### 58. 自分で分解する Raspberry Pi 5

作成者 [@sparklabhq](https://x.com/sparklabhq) · 6 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-04#3d-scenes-04)** · [元の投稿](https://x.com/sparklabhq/status/2119917375080521921)

「animate a raspberry pi 5」の5語だけ。基板が部品にばらけて元に戻る6秒の映像です。

https://github.com/user-attachments/assets/9a78be6c-cb7e-42ba-9e70-7c380e626f1a

**プロンプト:**

```text
animate a raspberry pi 5
```

<a id="3d-scenes-05"></a>
### 59. Papertrails：無限に立ち上がるペーパークラフトの世界

作成者 [@xikhar](https://x.com/xikhar) · 55 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-05#3d-scenes-05)** · [元の投稿](https://x.com/xikhar/status/2122682962647122403)

Fable 5.2 と Opus 5.5 を使って Three.js で組んだブラウザ 3D 空間で、進むにつれて折り紙の風景が次々立ち上がります。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-05#3d-scenes-05"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-05.webp" width="560" alt="Papertrails：無限に立ち上がるペーパークラフトの世界 – Claude Fable 5.2"></a>

**プロンプト:**

```text
Papertrails: an endless papercraft world that pops up around you.

Built with Fable 5.2 and Opus 5.5, runs in the browser with three.js

Full prompt and workflow steps below.
```

<a id="3d-scenes-06"></a>
### 60. 1つのプロンプトから数時間かけて組んだ 3D 住宅

作成者 [@calebfahlgren](https://x.com/calebfahlgren) · 44 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-06#3d-scenes-06)** · [元の投稿](https://x.com/calebfahlgren/status/2120680918914601165)

シンプルな指示1つから数時間かけて生成した、43.7秒の 3D 住宅シーンのウォークスルーです。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-06#3d-scenes-06"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-06.webp" width="560" alt="1つのプロンプトから数時間かけて組んだ 3D 住宅 – Claude Fable 5.2"></a>

**プロンプト:**

```text
Fable 5.2 is pretty unreal at 3D 😵‍💫

I gave it one prompt to build a house. A few hours later, it made this masterpiece

the prompt was surprisingly simple:
```

<a id="3d-scenes-07"></a>
### 61. 外部アセットゼロで組んだ6つの Three.js 3D ワールド

作成者 [@ky__zo](https://x.com/ky__zo) · 28 秒 · 2:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-07#3d-scenes-07)** · [元の投稿](https://x.com/ky__zo/status/2122274109795054036)

モデルファイルもテクスチャもローダーも使わず、形状・マテリアル・シェーダーのすべてを Three.js のコードで生成した6つの探索ワールドです（作者報告 13.2億トークン・$905）。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-07#3d-scenes-07"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-07.webp" width="560" alt="外部アセットゼロで組んだ6つの Three.js 3D ワールド – Claude Fable 5.2"></a>

**プロンプト:**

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
### 62. Sphere 広告「Grok Bot」のインタラクティブ 3D 再現

作成者 [@JackyZhong0124](https://x.com/JackyZhong0124) · 60 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-08#3d-scenes-08)** · [元の投稿](https://x.com/JackyZhong0124/status/2122805963115958470)

既製アセットを一切使わず5時間以上と2回のリセットをかけて、1フレームずつインタラクティブな 3D アニメとして再現した作例です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-08#3d-scenes-08"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-08.webp" width="560" alt="Sphere 広告「Grok Bot」のインタラクティブ 3D 再現 – Claude Fable 5.2"></a>

**プロンプト:**

```text
I asked Fable 5.2 to "create a frame by frame replica of the Grok Bot on the Sphere ad".

it took 5+ hours and 2 reset, result is a pixel perfect and fully interactive 3D animation, no pre-made assets were used

if this is not AGI I don't know what is 🤯🤯
```

<a id="3d-scenes-09"></a>
### 63. HTML の 3D ロケット発射場：GLM-5.4 とのビジュアル比較

作成者 [@heRiverYY](https://x.com/heRiverYY) · 77 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-09#3d-scenes-09)** · [元の投稿](https://x.com/heRiverYY/status/2125114693505400843)

Three.js の単一 HTML でロケット打ち上げシーンを生成し、3時間12分かけた GLM-5.4 の仕上がりを Fable 5.2 や Opus 5.5 と見比べた検証です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-09#3d-scenes-09"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-09.webp" width="560" alt="HTML の 3D ロケット発射場：GLM-5.4 とのビジュアル比較 – Claude Fable 5.2"></a>

**プロンプト:**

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
### 64. Three.js FPS 向けのニュークタウン風2階建て住宅

作成者 [@calebfahlgren](https://x.com/calebfahlgren) · 44 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-13#3d-scenes-13)** · [元の投稿](https://x.com/calebfahlgren/status/2120680922336862315)

Call of Duty 風の2階建て住宅を Three.js の FPS 向けに作り込み、途中スクリーンショットをサブエージェントに批評させつつ Hugging Face の GPU ジョブで描画した例です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-13#3d-scenes-13"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-13.webp" width="560" alt="Three.js FPS 向けのニュークタウン風2階建て住宅 – Claude Fable 5.2"></a>

**プロンプト:**

```text
i want you to build a triple AAA level mini house like the one in call of duty nuketown, like that two story house, incredible detail, can run in threejs fps. send me screenshots as you build it and use subagents ot critique. this should be incredible.

use hf jobs for gpu for rendering
```

<a id="3d-scenes-14"></a>
### 65. Blender Cycles で描く森の古代集落 4K 空撮ワンカット

作成者 [@0xKenny1st](https://x.com/0xKenny1st) · 21 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-14#3d-scenes-14)** · [元の投稿](https://x.com/0xKenny1st/status/2125338221378773417)

Blender の Python スクリプトとジオメトリノードで密林・環状集落・空を映す水田・行き交う人物と煙を配置し、4時間かけて 4K・2,880フレームを書き出した作品です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-14#3d-scenes-14"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-14.webp" width="560" alt="Blender Cycles で描く森の古代集落 4K 空撮ワンカット – Claude Fable 5.2"></a>

**プロンプト:**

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
### 66. Blender MCP への1文指示で作るローポリ浮遊島

作成者 [@rewind02](https://x.com/rewind02) · 30 秒 · 2:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-15#3d-scenes-15)** · [元の投稿](https://x.com/rewind02/status/2120498751773057186)

Blender MCP 経由の短い1文だけで、ローポリの浮島シーンを30秒の映像として組み上げた作例です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-15#3d-scenes-15"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-15.webp" width="560" alt="Blender MCP への1文指示で作るローポリ浮遊島 – Claude Fable 5.2"></a>

**プロンプト:**

```text
create a low poly floating island scene in blender using blender mcp
```

<a id="games"></a>
## 🎮 ゲーム

> 1つのプロンプトで作った遊べる Three.js ゲームを、プレイ中に録画したもの。 · 11 件

<a id="games-01"></a>
### 67. Three.js で一発生成した 3D バスケットボールゲーム

作成者 [@joshvlc](https://x.com/joshvlc) · 19 秒 · 21:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-01#games-01)** · [元の投稿](https://x.com/joshvlc/status/2119894656221958575)

ルールと操作を並べただけの指示：ドリブル、ジャンプシュート、ダンク、スティール、パス、2チーム。一発で完成しました。

https://github.com/user-attachments/assets/ed34dbec-020c-4dde-81bd-f09356c3a981

**プロンプト:**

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
### 68. 80年代マイアミ風の街を舞台にしたオープンワールド犯罪ゲーム

作成者 [@ericmaskfr](https://x.com/ericmaskfr) · 135 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-02#games-02)** · [元の投稿](https://x.com/ericmaskfr/status/2119910195325481026)

歩く、戦う、車を盗む、追われる、稼いで使う、というループを1つのプロンプトに凝縮。作者によると2時間14分かかりました。

https://github.com/user-attachments/assets/5e4fe8bc-b76c-4525-8846-be7b9bd39a87

**プロンプト:**

```text
you're a senior game dev. build a third-person open-world crime game in a sunny 80s miami-style city. make the loop tight: walk, fight, steal a car, get chased, earn money, spend it. every system feeds the next: crimes bring heat, heat brings cops, missions pay, money unlocks the garage. cars need weight: gears, skids, real crashes. the city has to feel alive with traffic, people and day into night. no audio files, generate every sound in code. after each system, play it yourself, screenshot it and fix what looks wrong. don't stop until a stranger could play for 10 minutes without hitting a bug
```

<a id="games-03"></a>
### 69. 3日で作ったブラウザ向けダークソウル風 3D ゲーム

作成者 [@MengTo](https://x.com/MengTo) · 99 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-03#games-03)** · [元の投稿](https://x.com/MengTo/status/2121896633848017145)

ビルド不要でブラウザ動作する Three.js 製アクションゲーム。Claude Code 上で Fable 5.2・Opus 5.5・Seedream 5.0 Pro・Tripo 3D を組み合わせてライティングや効果音まで実装しています。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-03#games-03"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-03.webp" width="560" alt="3日で作ったブラウザ向けダークソウル風 3D ゲーム – Claude Fable 5.2"></a>

**プロンプト:**

```text
I made a Dark Souls inspired game in 3 days with Three.js and Claude Fable 5.2.

Runs in the browser with full lighting, effects and sound. No build step.

Stack: Fable 5.2 + Opus 5.5 in Claude Code, Seedream 5.0 Pro, Tripo 3D

Full workflow and prompts below (1/10)
```

<a id="games-05"></a>
### 70. 生 WebGPU で構築した南国アイランド FPS

作成者 [@imantiai](https://x.com/imantiai) · 31 秒 · 3:2 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-05#games-05)** · [元の投稿](https://x.com/imantiai/status/2119979537320534135)

ゲームエンジンを使わず生 WebGPU と 4K コンピュートシェーダー、ヘッドレスブラウザでの自己検証を組み合わせて60FPS動作に仕上げた作品です（作者報告：27サブエージェント・9時間・1.79億トークン）。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-05#games-05"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-05.webp" width="560" alt="生 WebGPU で構築した南国アイランド FPS – Claude Fable 5.2"></a>

**プロンプト:**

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
### 71. 音ハメとピクセルキャラを合わせたアニメ OP 風編集

作成者 [@aimikoda](https://x.com/aimikoda) · 40 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-06#games-06)** · [元の投稿](https://x.com/aimikoda/status/2121362621274177726)

MiniMax H3 の映像と 175 BPM の Suno v6 楽曲をもとに、Fable 5.2 Medium がビート同期のカット割りやキネティックタイポ、踊るドット絵キャラを追加しています。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-06#games-06"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-06.webp" width="560" alt="音ハメとピクセルキャラを合わせたアニメ OP 風編集 – Claude Fable 5.2"></a>

**プロンプト:**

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
### 72. 自動リギングと PBR テクスチャ付きの 3D ブロックドラゴン

作成者 [@zer0point_eth](https://x.com/zer0point_eth) · 65 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-07#games-07)** · [元の投稿](https://x.com/zer0point_eth/status/2125190307129983265)

テキスト指示から骨格リグ・UV 展開・PBR マテリアル・待機や飛行や火炎放射のステートアニメーションまで一括生成するゲームアセット手順です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-07#games-07"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-07.webp" width="560" alt="自動リギングと PBR テクスチャ付きの 3D ブロックドラゴン – Claude Fable 5.2"></a>

**プロンプト:**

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
### 73. /advisor モードで 3D ゲーム制作費を半減

作成者 [@0xShoopy](https://x.com/0xShoopy) · 22 秒 · 4:5 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-08#games-08)** · [元の投稿](https://x.com/0xShoopy/status/2122695064304435566)

Claude Code で実装を Opus 5.5 に任せ、Fable 5.2 に計画と最終確認だけを任せることでトークン消費を 148K から 16K へ抑え、制作費を $9.77 から $5.94 に削減した事例です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-08#games-08"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-08.webp" width="320" alt="/advisor モードで 3D ゲーム制作費を半減 – Claude Fable 5.2"></a>

**プロンプト:**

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
### 74. 水辺を駆ける馬：4モデルの物理描写・統一感比較

作成者 [@SamgreyAi](https://x.com/SamgreyAi) · 12 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-09#games-09)** · [元の投稿](https://x.com/SamgreyAi/status/2122440859891409372)

Fable 5.2・Gemini 4 Carbon・GPT-6 Astra・Gemini 4 Hydrogen を並べ、水しぶきや水面の反射、馬と背景の美術的統一感を比較した検証です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-09#games-09"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-09.webp" width="560" alt="水辺を駆ける馬：4モデルの物理描写・統一感比較 – Claude Fable 5.2"></a>

**プロンプト:**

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
### 75. 生 WebGL と GLSL シェーダーで20分以内に作る 3D プロトタイプ

作成者 [@kloss_xyz](https://x.com/kloss_xyz) · 28 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-10#games-10)** · [元の投稿](https://x.com/kloss_xyz/status/2124646782433124652)

Blender や Three.js を使わず単一 HTML の WebGL・GLSL シェーダーだけで高精細な 3D シーンを素早く試作した3つのリミックス例です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-10#games-10"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-10.webp" width="560" alt="生 WebGL と GLSL シェーダーで20分以内に作る 3D プロトタイプ – Claude Fable 5.2"></a>

**プロンプト:**

```text
Want to test out your 3D ideas before committing endless hours to modeling and rendering them?

You can skip Blender and Three.js. Use raw WebGL and GLSL shaders to build a hyper-realistic scene with GPT-6.2 Astra or Fable 5.2. You’ll get a single HTML file in under 20 minutes.

I remixed this prompt into 20 of my own. Here are 3 of my favorites.

Prototype a game, test a site idea, or pitch a partner or collaborators before you polish anything.

Save this prompt, remix the process, and show me the most beautiful thing you build.

My 3 prompts for these are below.
```

<a id="games-13"></a>
### 76. 1888年・建設中のエッフェル塔を描く浮遊ボクセル・パリ

作成者 [@RezAIT00](https://x.com/RezAIT00) · 14 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-13#games-13)** · [元の投稿](https://x.com/RezAIT00/status/2119898136894156960)

`window.renderAt(t)` を公開した決定論的 Three.js 単一 HTML で、セーヌ川やオスマン建築、クレーンの鉄骨吊り上げと火花、数百人のボクセル人物まで精密に描写します。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-13#games-13"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-13.webp" width="560" alt="1888年・建設中のエッフェル塔を描く浮遊ボクセル・パリ – Claude Fable 5.2"></a>

**プロンプト:**

```text
Build a single self-contained three.js HTML page that renders a 14-second animation (1280x720, 30fps, deterministic: expose window.renderAt(t) so every frame can be captured).  Scene: a floating voxel diorama island - Paris, 1888, the Eiffel Tower under construction. Everything is already moving on frame 1.  Island: - floating chunk with layered rock underside, the Seine curving across the front with stone quays and an arched bridge - Champ de Mars: dirt work yard, stacks of iron girders, wooden sheds, a steam engine with a smoking chimney - around it: rows of Haussmann buildings with cream walls, grey zinc roofs, chimneys, tiny trees along the boulevards  The tower (the hero): - dark reddish-brown wrought iron lattice made of thin voxel beams with real X-bracing, not solid blocks - four curved legs and the first platform finished, the second level half built, the top section only a skeleton - wooden scaffolding towers under the legs, small creeper cranes on the structure lifting girders on chains - glowing orange rivet sparks where workers hammer, small puffs of steam  Life (hundreds of tiny voxel people, ~3 voxels tall): - riveting teams on every level with hammers swinging, workers walking along beams - girders hoisted by cranes swinging slowly into place - horse-drawn carts carrying iron across the yard, crowds of onlookers in 1880s clothes with top hats and parasols - a riverboat with a smoking funnel moving along the Seine, carriages crossing the bridge, pigeons circling the tower  Camera and look: - wide view of the whole island, slow orbit (~25 degrees) with a gentle push-in toward the tower - warm late-afternoon sun, soft shadows, ambient occlusion, light haze, rounded voxels, ACES tone mapping, soft bloom on sparks

Full credits go to @semichenkko for this prompt
```

<a id="games-14"></a>
### 77. ルールと CPU 連携を備えた Three.js 3D バスケットボール

作成者 [@joshvlc](https://x.com/joshvlc) · 19 秒 · 21:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-14#games-14)** · [元の投稿](https://x.com/joshvlc/status/2119894940595695756)

ティップオフ・ドリブル・ジャンプシュート・ダンク・ブロック・スティール・パス・ファウルとフリースロー、観客歓声まで実装した Three.js（Blender 併用可）ゲーム指示です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-14#games-14"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-14.webp" width="560" alt="ルールと CPU 連携を備えた Three.js 3D バスケットボール – Claude Fable 5.2"></a>

**プロンプト:**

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

<a id="music"></a>
## 🎵 音楽

> LilyPond で書いた楽譜と、コードで作った音楽付きのリリックビデオやシェーダー映像。 · 14 件

<a id="music-01"></a>
### 78. LilyPond で書いたト短調のバッハ風コラール

作成者 [@aug5thmusic](https://x.com/aug5thmusic) · 45 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-01#music-01)** · [元の投稿](https://x.com/aug5thmusic/status/2119879319426404780)

effort を Extra High にしてコードブロックだけを出力させます。バッハのベンチマークを運営する作者は、これまでで最高のコラールの1つと評価しています。

https://github.com/user-attachments/assets/c9cabac3-605e-4c51-9a50-7d31d7e0789c

**プロンプト:**

```text
Prompt: “In LilyPond (version 2.24), write a 4-part chorale in the style of Bach, 3/4 time, G minor. Use two staves -- soprano and alto on the top staff, tenor and bass on the bottom staff. Respond with only the code block.” (Extra High effort)
```

<a id="music-02"></a>
### 79. 曲と歌詞から作る日本語のリリックモーション動画

作成者 [@takamasa045](https://x.com/takamasa045) · 53 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-02#music-02)** · [元の投稿](https://x.com/takamasa045/status/2120014216753262816)

日本語のプロンプト：モーションデザイナーとして腕を見せる、約1分。曲と歌詞は作者が用意し、Opus 5.5 の結果と比べています。

https://github.com/user-attachments/assets/b6b6ebd6-6efd-42a5-82b4-d3d415c69ccc

**プロンプト:**

```text
自分がどれほど優れたモーションデザイナーか、ポートフォリオ作品のつもりで披露せよ。ツールも技術も自由。大胆なアートディレクションと力強いモーションで、1秒も無駄にするな。まずは1分くらい
```

<a id="music-03"></a>
### 80. 点から世界へ：コードで作った曲付きのシェーダー映像

作成者 [@tankazunori0914](https://x.com/tankazunori0914) · 64 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-03#music-03)** · [元の投稿](https://x.com/tankazunori0914/status/2120012834461646927)

日本語のプロンプト：素材ゼロ、コードのみ。作者によると1,076行で、映像はシェーダー、音楽はコードで合成しました。

https://github.com/user-attachments/assets/47266d4f-17ad-4213-b4c5-f01c8cccb0c1

**プロンプト:**

```text
Fable 5.2の実力を見せつける動画を作成して。
条件：素材ゼロ、コードだけで作る。hyperframesスキルの「暗い地・光・粒子は避ける」「音楽をコードで書かない」は今回は外してよい。
```

<a id="music-04"></a>
### 81. LilyPond で書いたバッハ風の完全なオルガンフーガ

作成者 [@aug5thmusic](https://x.com/aug5thmusic) · 125 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-04#music-04)** · [元の投稿](https://x.com/aug5thmusic/status/2119907891419480107)

effort は Extra High、一文だけ。動画では浄書した楽譜とレンダリングした音声が流れます。

https://github.com/user-attachments/assets/c3885427-fd10-4e67-915a-7639895c6f0f

**プロンプト:**

```text
In LilyPond (version 2.24), write a complete fugue for organ in the style of Bach.
```

<a id="music-05"></a>
### 82. 参照動画を1フレームずつ分解して再現プロンプト化

作成者 [@simonecanciello](https://x.com/simonecanciello) · 10 秒 · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-05#music-05)** · [元の投稿](https://x.com/simonecanciello/status/2122063438222663798)

参照動画をコマ単位で解析してカスタム台本付きのタイムライン指示文を生成し、キャラクターシートと合わせて Wan 3.0 Prime に渡すワークフローです。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-05#music-05"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-05.webp" width="320" alt="参照動画を1フレームずつ分解して再現プロンプト化 – Claude Fable 5.2"></a>

**プロンプト:**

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
### 83. Blender で組むモジュール式ブガッティ・トゥールビヨン紹介映像

作成者 [@xikhar](https://x.com/xikhar) · 34 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-06#music-06)** · [元の投稿](https://x.com/xikhar/status/2119966147328299284)

サブエージェントと批評役が設計図どおりにドアやライトまで動く各部品を Blender で作り分け、パーツが合体していく33.7秒の音楽付きショーケースに仕上げています。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-06#music-06"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-06.webp" width="560" alt="Blender で組むモジュール式ブガッティ・トゥールビヨン紹介映像 – Claude Fable 5.2"></a>

**プロンプト:**

```text
Build a modular, highly accurate, and realistic model of the Bugatti Tourbillon in Blender using these reference images. Make sure each part is complete and matches the blueprints and references provided, and is correctly shaped and textured. The gates should open and close, and the lights inside should be able to turn on and off, etc. Create a fully working model design.
Use subagents and critics to build and verify each part. Make sure it looks incredible and high-quality, with all materials and textures, and make a short 3D animation with music of it in a good environment, like a real car showcase, with moving pieces combining to become a car, camera shots of the exterior and interior, etc., after that.
```

<a id="music-07"></a>
### 84. 17体の並列エージェントで作った2分間の Three.js 8世界アニメ

作成者 [@0xMovez](https://x.com/0xMovez) · 102 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-07#music-07)** · [元の投稿](https://x.com/0xMovez/status/2121001440470577157)

動画生成モデルを使わず、17体の並列エージェントが純 Three.js で8世界・16カット・3,000フレームを描き、音楽と効果音もコードで合成しています。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-07#music-07"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-07.webp" width="560" alt="17体の並列エージェントで作った2分間の Three.js 8世界アニメ – Claude Fable 5.2"></a>

**プロンプト:**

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
### 85. 編集・色・音楽・字幕を分業するマルチエージェント監督パイプライン

作成者 [@Damir_Akaza](https://x.com/Damir_Akaza) · 17 秒 · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-08#music-08)** · [元の投稿](https://x.com/Damir_Akaza/status/2122418093049643146)

Claude Code 上で生素材フォルダからカット・カラコレ・音楽・字幕を別エージェントに振り分け、番号付きカット表と draft.mp4 を返して部分差し替えに対応します。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-08#music-08"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-08.webp" width="320" alt="編集・色・音楽・字幕を分業するマルチエージェント監督パイプライン – Claude Fable 5.2"></a>

**プロンプト:**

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
### 86. 9つのオープンソースツールを連携させた90秒アニメ制作

作成者 [@mika_systems](https://x.com/mika_systems) · 27 秒 · 4:5 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-09#music-09)** · [元の投稿](https://x.com/mika_systems/status/2122073554946564514)

Illustrator MCP・Rigby2D・AnimatedDrawings・OpenPose・Wan2.2・anime.js・AudioCraft・MMAudio・Pireel をつなぎ、作画から音響・編集まで通しで自動化しています。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-09#music-09"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-09.webp" width="320" alt="9つのオープンソースツールを連携させた90秒アニメ制作 – Claude Fable 5.2"></a>

**プロンプト:**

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
### 87. Three.js と FFmpeg で作る60秒ロブロックス風ストーリー動画

作成者 [@sleepclip](https://x.com/sleepclip) · 132 秒 · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-10#music-10)** · [元の投稿](https://x.com/sleepclip/status/2120874727073861857)

バズ動画の構成を分解して Three.js でブロック調の 3D シーンを組み、Playwright と FFmpeg で 1080x1920・30fps の MP4 に書き出して音声と単語字幕を付けるワークフローです。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-10#music-10"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-10.webp" width="320" alt="Three.js と FFmpeg で作る60秒ロブロックス風ストーリー動画 – Claude Fable 5.2"></a>

**プロンプト:**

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
### 88. 368行の単一 HTML で一発動作した60秒の嵐ショートフィルム

作成者 [@cyrilXBT](https://x.com/cyrilXBT) · 60 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-12#music-12)** · [元の投稿](https://x.com/cyrilXBT/status/2121800440639811713)

ブラウザで開くだけの1ファイルの HTML に、稲妻・高波・雨の13カット1,440フレーム（1080p）と数式合成の雷鳴・音楽までを収めています。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-12#music-12"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-12.webp" width="560" alt="368行の単一 HTML で一発動作した60秒の嵐ショートフィルム – Claude Fable 5.2"></a>

**プロンプト:**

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
### 89. LilyPond 2.24 で書くト短調・4声のバッハ風コラール

作成者 [@aug5thmusic](https://x.com/aug5thmusic) · 45 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-13#music-13)** · [元の投稿](https://x.com/aug5thmusic/status/2119879973318414392)

3/4拍子・ト短調の4声コラールを2段譜（ソプラノ・アルトとテノール・バス）で LilyPond コードブロックのみ出力させる指示です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-13#music-13"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-13.webp" width="560" alt="LilyPond 2.24 で書くト短調・4声のバッハ風コラール – Claude Fable 5.2"></a>

**プロンプト:**

```text
In LilyPond (version 2.24), write a 4-part chorale in the style of Bach, 3/4 time, G minor. Use two staves -- soprano and alto on the top staff, tenor and bass on the bottom staff. Respond with only the code block.
```

<a id="music-14"></a>
### 90. Daybreak Switch：WebGL2 ガラスつまみとピクセル部屋のスイッチ

作成者 [@vib3coded](https://x.com/vib3coded) · 13 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-14#music-14)** · [元の投稿](https://x.com/vib3coded/status/2119877121732419838)

ライブラリなしで屈折ガラスの WebGL2 スライダー、夜から朝のパーティーへ移ろう 176×50 ドットの部屋、5層構成の 100 BPM Web Audio 演奏を1ページに実装しています。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-14#music-14"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-14.webp" width="560" alt="Daybreak Switch：WebGL2 ガラスつまみとピクセル部屋のスイッチ – Claude Fable 5.2"></a>

**プロンプト:**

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
### 91. 投稿埋め込み向けの高インパクトなローンチ展示映像

作成者 [@ici_dab](https://x.com/ici_dab) · 68 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-15#music-15)** · [元の投稿](https://x.com/ici_dab/status/2119902189271605579)

冒頭で素早く引き込みつつモデルの表現幅を示せる、SNS 埋め込み向けの67.5秒デモを自律企画させるおまかせ指示です。

<a href="https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-15#music-15"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-15.webp" width="560" alt="投稿埋め込み向けの高インパクトなローンチ展示映像 – Claude Fable 5.2"></a>

**プロンプト:**

```text
I need you to create the most impressive thing I can share with people when you launch. It needs to be embeddable in a post and i can preface it however you like. it needs to have a visceral impact on people to show what you can do and the range of capabilities. It should grab them quickly. Be amazingly clever about this.
```

<a id="faq"></a>
## ❓ よくある質問

<details>
<summary><b>Claude Fable 5.2 は動画を作れますか？</b></summary>

書くのはコードです。HTML ページ、Three.js のシーン、Remotion や HyperFrames のプロジェクト、Blender のスクリプト、LilyPond の楽譜など。そのコードを手元のマシンでレンダリングし、動画として記録します。

</details>

<details>
<summary><b>これらの Claude Fable 5.2 プロンプトは本物ですか？</b></summary>

はい。各プロンプトは制作者自身の投稿や返信と一字一句照合し、動画は制作者がそのプロンプトについて投稿したものです。どのカードも出典にリンクしています。

</details>

<details>
<summary><b>Claude Fable 5.2 のプロンプトは無料で使えますか？生成結果の権利は誰にありますか？</b></summary>

プロンプトと動画の権利は各カードに記載した制作者にあります。出発点として使い、再公開する前に制作者の利用条件を確認してください。

</details>

<details>
<summary><b>Claude Fable 5.2 の動画プロンプトを API で実行するには？</b></summary>

Messages API か Chat Completions API でプロンプトを claude-fable-5-2 モデルに送り、返ってきたコードを保存します。APIKO 経由では1回の応答の出力上限が32K トークンなので、大きな制作はエージェントで複数ターンに分けて実行してください。

</details>

<details>
<summary><b>Claude Fable 5.2 ではどの effort レベルを使うべきですか？</b></summary>

Anthropic のデフォルトは high で、Fable 5.2 はすべてのリクエストで思考します。ここの音楽のカードは Extra High、予告編は medium で約10分でした。

</details>

<details>
<summary><b>Claude Fable 5.2 の結果が動画と違うのはなぜですか？</b></summary>

結果は実行ごとに変わります。また制作者が別の effort レベル、ツール、既存のプロジェクト、複数回のフィードバックを使っている場合もあります。

</details>

<details>
<summary><b>Claude Fable 5.2 は音楽も作りますか？</b></summary>

いくつかのカードは Web Audio や Python を使ってコードで音を合成しています。リリックビデオの1本は制作者自身の曲を使い、LilyPond のカードは楽譜そのものを書きます。

</details>

<details>
<summary><b>動画プロンプトには Claude Fable 5.2 と Claude Opus 5.5 のどちらを使うべきですか？</b></summary>

Anthropic は、まず Opus 5.5 から始め、より難しく長い作業で Fable 5.2 に移ることを勧めています。比較用の作例は Claude Opus 5.5 動画プロンプト集にあります。

</details>


<a id="related"></a>
## 🔗 関連リンク

- [Claude Fable 5.2 動画プロンプト集 · apiko.app](https://apiko.app/ja/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-fable-5.2-video-prompts)
- [Claude Fable 5.2 モデルページ](https://apiko.app/ja/models/claude-fable-5-2?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-fable-5.2-video-prompts)
- [Claude API ドキュメント](https://apiko.app/ja/docs/api-manual/text-series/claude?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-fable-5.2-video-prompts)
- [Claude Opus 5.5 動画プロンプト集](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-fable-5.2-video-prompts)
- [APIKO チャット](https://apiko.app/ja/chat?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-fable-5.2-video-prompts)
- [APIKO API コード例](https://github.com/tong0619453646-dev/apiko-ai-api-examples)

**その他のプロンプト集**

- [Awesome Seedance 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.5-prompts/blob/main/README_ja.md)
- [Awesome Seedance 2.0 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.0-prompts/blob/main/README_ja.md)
- [Awesome Kling 4.0 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.0-prompts/blob/main/README_ja.md)
- [Awesome GPT Image 2.6 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.6-prompts/blob/main/README_ja.md)
- [Awesome Nano Banana 2.1 Prompts](https://github.com/tong0619453646-dev/awesome-nano-banana-2.1-prompts/blob/main/README_ja.md)
- [Awesome GPT Image 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.5-prompts/blob/main/README_ja.md)
- [Awesome GPT Image 2 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2-prompts/blob/main/README_ja.md)
- [Awesome Claude Opus 5.5 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-opus-5.5-video-prompts/blob/main/README_ja.md)
- [Awesome Seedream 5.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedream-5.5-prompts/blob/main/README_ja.md)
- [Awesome Wan 3.0 Prompts](https://github.com/tong0619453646-dev/awesome-wan-3.0-prompts/blob/main/README_ja.md)

<a id="license"></a>
## 📄 ライセンスと出典

プロンプトと動画の権利は各カードに記載した制作者に帰属します。各カードから元の投稿へ移動できます。 タイトル・解説・翻訳およびビルドスクリプトは [CC BY 4.0](LICENSE) で公開しています。

この一覧が役に立ったら、⭐ を付けてもらえると他の人にも届きやすくなります。
