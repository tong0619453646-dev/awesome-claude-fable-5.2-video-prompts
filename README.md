<div align="center">

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=banner&utm_campaign=awesome-claude-fable-5.2-video-prompts"><img src="assets/banner.jpg" alt="Awesome Claude Fable 5.2 Video Prompts" width="100%"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey)](LICENSE)
[![Prompts](https://img.shields.io/badge/Prompts-97_cases-111111)](README.md#menu)
[![Try Claude Fable 5.2 on APIKO](https://img.shields.io/badge/Try_Claude_Fable_5.2-on_APIKO-4F46E5)](https://apiko.app/models/claude-fable-5-2?utm_source=github&utm_medium=badge&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=model_try)
[![Claude Fable 5.2 API docs](https://img.shields.io/badge/Claude_Fable_5.2-API_docs-111111)](https://apiko.app/docs/api-manual/text-series/claude?utm_source=github&utm_medium=badge&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=docs)

[![🇺🇸 English](https://img.shields.io/badge/%F0%9F%87%BA%F0%9F%87%B8_English-Current-111111)](README.md)
[![🇨🇳 简体中文](https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3_%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-CN.md)
[![🇹🇼 繁體中文](https://img.shields.io/badge/%F0%9F%87%B9%F0%9F%87%BC_%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-TW.md)
[![🇰🇷 한국어](https://img.shields.io/badge/%F0%9F%87%B0%F0%9F%87%B7_%ED%95%9C%EA%B5%AD%EC%96%B4-%EB%B3%B4%EA%B8%B0-4F46E5)](README_ko.md)

</div>

# Awesome Claude Fable 5.2 Video Prompts

<a id="introduction"></a>
## 🌟 Introduction

**Claude Fable 5.2 video prompts: 97 real prompts with the videos they made, from WebGL sliders and Three.js scenes to Blender anime and LilyPond music.**

Claude Fable 5.2 video prompts collected from creators in the first days after launch. Every card has the exact prompt the creator posted and the video it produced, so you can copy one and compare. Every result video plays right here on GitHub.

Search and filter them on [apiko.app/claude-fable-5-2-video-prompts](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=intro).

> [!NOTE]
> Each prompt is kept exactly as its author posted it, so most are in English; titles and descriptions are ours. Every case credits the author and links to the original post.

<a id="quick-start"></a>
## 🚀 Quick start

**In the browser:** every case has a **Run on APIKO** link. It opens the example on [apiko.app](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=browser); press **Use** there to load the prompt into the Claude Fable 5.2 playground.

**With the API:** create an [APIKO API key](https://apiko.app/dashboard/apikeys?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=api_key) and send the prompt to the Messages API. Claude replies with code; run it on your machine to render the video.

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

Endpoints: `POST https://api.apiko.app/v1/messages` (send a prompt)

<a id="how-to-write"></a>
## ✍️ How to write Claude Fable 5.2 video prompts

Claude Fable 5.2 writes code, not video files. The code is rendered on your machine and captured as frames. Decide the route first and name it in the prompt.

- **One self-contained page** · `Single HTML file + WebGL or Canvas + Web Audio + "no libraries"` — The two volume-slider cards ask for one page with raw WebGL2, Web Audio and a pixel buffer. A page like this can be opened in a browser and screen-recorded.
- **Three.js with a frame clock** · `Scene + length + size + fps + window.renderAt(t)` — The voxel Paris card exposes renderAt(t) so every frame can be captured at a fixed rate. Ask for it whenever the video has to be exact rather than a live recording.
- **Remotion or HyperFrames** · `Framework + length + what to sell + project folder` — Trailer cards name HyperFrames or Remotion and run inside the project, so the model reads the real product before it writes the film.
- **Blender and LilyPond** · `Tool + subject + render settings, or "only the code block"` — The anime short builds every shot in Blender from Python; the music cards ask for LilyPond code only. Both need the tool installed locally to turn the code into a video.
- **What to state every time** · `Length + resolution + fps + effort + assets you supply` — Cards that gave a length got it. Say which assets you bring (a song, lyrics, a project folder, a reference video), because five cards here depend on them.

**What the Claude Fable 5.2 examples show**

- **One sentence can be enough** The UFO, the logo reveal and the "code only" launch film came from one line. Long specs are for exact looks, like the 6,000-character slider studies.
- **Creators report the cost** The two sliders cost $7.48 and $8.43, and the self-made launch film about $21 at API prices over 57 minutes. Budget for long runs.
- **Long work runs as an agent** The 60-second launch film used Opus 5.5 subagents and the crime game took over two hours. Run these in Claude Code or another agent loop, not one API call.
- **Effort matters** The music cards used Extra High, the wizard film high, the trailer medium. Fable 5.2 thinks on every request and defaults to high.
- **Opus 5.5 is still close** Two creators ran the same prompt on both models and one preferred the Opus 5.5 result. Compare on your own idea before switching.

<a id="menu"></a>
## 📑 Menu

- [✨ Motion graphics](#motion-graphics) (31)
  - [Two short prompts for a goodbye showreel to Opus 5.5](#motion-graphics-01)
  - [Particle letters that become a galaxy, a helix and your name](#motion-graphics-02)
  - [A volume slider that dives into an underwater world](#motion-graphics-03)
  - [A night-to-morning slider with a cozy room inside](#motion-graphics-04)
  - [A chrome-metal 3D logo reveal](#motion-graphics-05)
  - [The one-line 15-second motion designer showreel](#motion-graphics-06)
  - [A 30-second motion design portfolio reel with its own music](#motion-graphics-07)
  - [A showcase film: technique first, then the feelings](#motion-graphics-08)
  - ["Show me the strongest video you can make"](#motion-graphics-09)
  - [Rocket science for a high-school audience, in one shot](#motion-graphics-10)
  - [The pelican-on-a-bicycle test, drawn in SVG](#motion-graphics-11)
  - [A traffic light on a one-way street, simulated in Python](#motion-graphics-12)
  - [Cathedral of Ice benchmark: speed vs. cost](#motion-graphics-13)
  - [Cobra bursting through a palace carpet: blind test](#motion-graphics-14)
  - [Second-brain knowledge organizer prompt](#motion-graphics-16)
  - [Vox-style documentary on a $6.3B hack, no After Effects](#motion-graphics-17)
  - [Non-code painting harness evaluation clip](#motion-graphics-18)
  - [Pure-code 15-second motion designer résumé showreel](#motion-graphics-19)
  - [Single-page algorithmic trading setup with risk guardrails](#motion-graphics-20)
  - [Paper-puppet animation with Seedance 2.5](#motion-graphics-21)
  - [One-take night scene directed into Seedance 2.5](#motion-graphics-22)
  - [Square-format motion clip paired with Seedance 2.5](#motion-graphics-23)
  - [Underwater crab POV in 100% code (with physics critique)](#motion-graphics-24)
  - [Stylized 23-second animation with reusable style prompt](#motion-graphics-25)
  - [Custom 11-second UI loading animation](#motion-graphics-26)
  - [Rebuilding and scrolling an X/Twitter UI in 15 seconds](#motion-graphics-27)
  - [One-shot 64-second open-brief motion graphics reel](#motion-graphics-28)
  - [Running an extracted agent system prompt inside Opus 5.5](#motion-graphics-29)
  - [4K outtakes reel from early motion-graphics runs](#motion-graphics-30)
  - [Stroke-by-stroke oil painting self-portrait video](#motion-graphics-31)
  - [Bold React Dashboard Build With Critique Loop](#motion-graphics-35)
- [🚀 Launch and promo](#product-launch) (13)
  - [A 60-second launch film made with Opus 5.5 subagents](#product-launch-01)
  - ["Make your own launch video. Code only."](#product-launch-02)
  - [A social trailer for a course, built with HyperFrames](#product-launch-03)
  - [A keynote-style promo film for a knowledge site, one prompt](#product-launch-04)
  - [A launch video for BlewUp, styled after a reference](#product-launch-05)
  - [90-degree bending finger mesh with 4K detail maps](#product-launch-06)
  - [GreenHat-Kid V2 running at 60 FPS via repo dissection](#product-launch-07)
  - [50-second one-take airport simulation via custom skill](#product-launch-08)
  - [Single-HTML 3D product studio: Opus 5.5 speed vs. cost](#product-launch-09)
  - ["What if the Moon disappeared?" with Arabic motion type](#product-launch-10)
  - [Turn any image into an interactive pixel-art HTML page](#product-launch-11)
  - [20-second product launch video from a starter prompt](#product-launch-12)
  - [Ultra-Realistic FPS Game Trailer Generator](#product-launch-13)
- [🎞️ Short film](#short-film) (13)
  - [A steam locomotive that turns into a robot, as 2D anime](#short-film-01)
  - [A UFO lands at Area 51 and greets humans](#short-film-02)
  - [A little wizard creates and releases Fable 5.2](#short-film-03)
  - [A sabertooth cat hunts a bison, code only](#short-film-04)
  - [Human art history in one 60-second continuous shot](#short-film-05)
  - ["936": a short film that counts the weekends of a life](#short-film-06)
  - [Animated history of computer graphics](#short-film-07)
  - [50-second AI short film paired with Seedance 2.5](#short-film-08)
  - [Lion clawing out of a carpet: two-model blind test](#short-film-09)
  - [4K animated history of writing from one prompt](#short-film-10)
  - [Nine-grid natural-light portrait prompt framework](#short-film-11)
  - [Pixel-art spell swap: blue wizard to fireball lizard man](#short-film-12)
  - [MS Paint Style Singularity Short Film](#short-film-13)
- [• 3D scenes](#3d-scenes) (14)
  - [An immersive 3D model of ancient Jerusalem in Blender](#3d-scenes-01)
  - [A floating voxel Paris of 1888, rendered frame by frame](#3d-scenes-02)
  - [Photorealistic honey, simulated in WebGL](#3d-scenes-03)
  - [A Raspberry Pi 5 that takes itself apart](#3d-scenes-04)
  - [Papertrails: an endless pop-up papercraft world](#3d-scenes-05)
  - [Detailed 3D house built from a single prompt](#3d-scenes-06)
  - [Six procedural Three.js worlds with zero external assets](#3d-scenes-07)
  - [Interactive 3D replica of the Grok Bot Sphere ad](#3d-scenes-08)
  - [3D rocket launch site in HTML: GLM-5.4 visual benchmark](#3d-scenes-09)
  - [Nuketown-style two-story house for Three.js FPS](#3d-scenes-13)
  - [Ancient forest village rendered in Blender Cycles (4K)](#3d-scenes-14)
  - [Low-poly floating island via Blender MCP](#3d-scenes-15)
  - [OSM Paths to Spline Terrain Shaping](#3d-scenes-18)
  - [Single-File Three.js Storm Helicopter Over Ocean](#3d-scenes-19)
- [• Games](#games) (12)
  - [A one-shot 3D basketball game in Three.js](#games-01)
  - [An open-world crime game in an 80s Miami-style city](#games-02)
  - [Browser Dark Souls-style 3D game in three days](#games-03)
  - [Procedural tropical-island FPS in raw WebGPU](#games-05)
  - [Beat-synced anime opening with animated pixel-art sprites](#games-06)
  - [Auto-rigged 3D blocky dragon with PBR textures and fire](#games-07)
  - [Using /advisor mode to cut 3D game build cost in half](#games-08)
  - [Horse galloping through water: 4-model physics comparison](#games-09)
  - [Rapid 3D scene prototyping in raw WebGL and GLSL](#games-10)
  - [1888 voxel Paris with Eiffel Tower under construction](#games-13)
  - [Full-rules 3D basketball game in Three.js](#games-14)
  - [Playable Game Boy Color Device Demo](#games-16)
- [• Music](#music) (14)
  - [A Bach-style chorale in G minor, written in LilyPond](#music-01)
  - [A Japanese lyric motion video from a song and its lyrics](#music-02)
  - [From a point to a world: a shader film with a coded song](#music-03)
  - [A complete organ fugue in the style of Bach, in LilyPond](#music-04)
  - [Frame-by-frame reference video reverse engineering](#music-05)
  - [Modular Bugatti Tourbillon assembly showcase in Blender](#music-06)
  - [Two-minute 8-world Three.js animated film with coded audio](#music-07)
  - [Multi-agent director pipeline for rough-cut editing](#music-08)
  - [90-second animated short built across 9 open-source repos](#music-09)
  - [60-second Roblox-style story reels via Three.js and FFmpeg](#music-10)
  - [60-second storm film in 368 lines of HTML](#music-12)
  - [Bach-style 4-part chorale in G minor via LilyPond](#music-13)
  - [Daybreak Switch: WebGL2 glass knob and pixel-art room](#music-14)
  - [Open brief for a fast-hook, embeddable launch showcase](#music-15)
- [❓ FAQ](#faq)
- [🔗 Related](#related)

<a id="motion-graphics"></a>
## ✨ Motion graphics

> Showreels, logo reveals, UI switches and explainers drawn in HTML, SVG, WebGL and shaders. · 31 cases

<a id="motion-graphics-01"></a>
### 1. Two short prompts for a goodbye showreel to Opus 5.5

by [@kaif9998](https://x.com/kaif9998) · 15s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-01#motion-graphics-01)** · [Original post](https://x.com/kaif9998/status/2119903824848761287)

Run in Claude Code: one line asks for a 15-second farewell video, a second line asks to make it a showreel.

https://github.com/user-attachments/assets/9e5b1c2c-c8a4-42e2-8e4a-b09d24ed1cc7

**Prompt:**

```text
Claude Code , two prompts:

1. "make a 15 second animated video that says final goodbye to Opus 5.5 as Fable 5.2 is here and I switched to it"
2. "make the video like it's your showreel"
```

<a id="motion-graphics-02"></a>
### 2. Particle letters that become a galaxy, a helix and your name

by [@ici_dab](https://x.com/ici_dab) · 68s · 1:1 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-02#motion-graphics-02)** · [Original post](https://x.com/ici_dab/status/2119901910237098351)

An open brief: make the most impressive shareable thing you can. The result is an interactive particle piece with its own music.

https://github.com/user-attachments/assets/87dcae6e-5db0-493b-af51-7728f885e228

**Prompt:**

```text
the prompt: "I need you to create the most impressive thing I can share with people when you launch. It needs to be embeddable in a post and i can preface it however you like. it needs to have a visceral impact on people to show what you can do and the range of capabilities. It should grab them quickly. Be amazingly clever about this."
```

<a id="motion-graphics-03"></a>
### 3. A volume slider that dives into an underwater world

by [@N1njaCodex](https://x.com/N1njaCodex) · 11s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-03#motion-graphics-03)** · [Original post](https://x.com/N1njaCodex/status/2119883560937001387)

A long spec for a WebGL2 and Web Audio switch with no libraries. The author reports $7.48 for the run.

https://github.com/user-attachments/assets/881af4cb-a87b-4dc0-a277-595d823729f8

**Prompt:**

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
### 4. A night-to-morning slider with a cozy room inside

by [@vib3coded](https://x.com/vib3coded) · 13s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-04#motion-graphics-04)** · [Original post](https://x.com/vib3coded/status/2119876781700505627)

Same material-study format: one self-contained page in WebGL2 and Web Audio. The author reports 10 minutes and $8.43.

https://github.com/user-attachments/assets/43693a77-956f-4518-87de-c64e9c99b327

**Prompt:**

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
### 5. A chrome-metal 3D logo reveal

by [@hello_amani](https://x.com/hello_amani) · 36s · 1:1 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-05#motion-graphics-05)** · [Original post](https://x.com/hello_amani/status/2119873980786237842)

One sentence: reveal my logo in 3D with chromatic metal, grids and many iterations.

https://github.com/user-attachments/assets/a73ee82d-e624-4214-822d-db0306296688

**Prompt:**

```text
the prompt was: make my logo reveal in 3D with chromatic metal and grids
and bunch of iteration
```

<a id="motion-graphics-06"></a>
### 6. The one-line 15-second motion designer showreel

by [@himanshutwtxs](https://x.com/himanshutwtxs) · 15s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-06#motion-graphics-06)** · [Original post](https://x.com/himanshutwtxs/status/2120017106804900304)

The same sentence many people ran on Opus 5.5, now on Fable 5.2: easing, type, depth and timing in one reel.

https://github.com/user-attachments/assets/e708f162-826c-4b84-86d5-3ca6a64080d3

**Prompt:**

```text
make a dynamic 15-second motion graphics video that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out
```

<a id="motion-graphics-07"></a>
### 7. A 30-second motion design portfolio reel with its own music

by [@Leviwoyun](https://x.com/Leviwoyun) · 30s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-07#motion-graphics-07)** · [Original post](https://x.com/Leviwoyun/status/2119955625820258308)

Chinese prompt: a 30-second reel that proves you are an outstanding motion designer, made like a résumé portfolio piece. The author reports 24 minutes for the motion and the music.

https://github.com/user-attachments/assets/8a25fd28-1ad4-4b78-b175-41758d66148b

**Prompt:**

```text
制作一段 30 秒动态图形短片，展现作为动态设计师出众的实力，就当做用于简历的个人作品集，请尽情发挥
```

<a id="motion-graphics-08"></a>
### 8. A showcase film: technique first, then the feelings

by [@rute1203d](https://x.com/rute1203d) · 146s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-08#motion-graphics-08)** · [Original post](https://x.com/rute1203d/status/2120077147872391540)

Japanese prompt: you are one of the world's top video creators; show off your technique, then move the viewer. The author did not expect the turn in the second half.

https://github.com/user-attachments/assets/c25fc8ca-af85-42fc-afd6-301dd48858f2

**Prompt:**

```text
あなたが世界有数の動画クリエイターです...
今の実力を見せつける最高の動画を作ってください
技術をみせその後感動を見せる
```

<a id="motion-graphics-09"></a>
### 9. "Show me the strongest video you can make"

by [@suna_gaku](https://x.com/suna_gaku) · 89s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-09#motion-graphics-09)** · [Original post](https://x.com/suna_gaku/status/2119952985933697063)

A one-line Japanese prompt. In an earlier post the author says the model started by composing the song, then built fractals, fluid and sound scenes around it.

https://github.com/user-attachments/assets/265a9dcb-7304-430e-b8c2-d9a4680c0c03

**Prompt:**

```text
今の実力を見せつける最強の動画を見せて
```

<a id="motion-graphics-10"></a>
### 10. Rocket science for a high-school audience, in one shot

by [@Hunter_Weiss](https://x.com/Hunter_Weiss) · 118s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-10#motion-graphics-10)** · [Original post](https://x.com/Hunter_Weiss/status/2119932937642946900)

One prompt asks for the most shareable video about Fable 5.2 that explains rocket science at a high-school level. The result is two minutes of captioned diagrams.

https://github.com/user-attachments/assets/74f751a4-8927-4248-b604-8d0160907c32

**Prompt:**

```text
I need you to create the most impressive video I can share with people about Fable 5.2, explaining rocket science as if it were for someone with a high school education.
```

<a id="motion-graphics-11"></a>
### 11. The pelican-on-a-bicycle test, drawn in SVG

by [@leo114119](https://x.com/leo114119) · 31s · 2:1 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-11#motion-graphics-11)** · [Original post](https://x.com/leo114119/status/2119943368079802645)

A Chinese prompt the author found on Bilibili: one HTML file with an SVG pelican riding a bicycle. Run on MAX, it came out natural and smooth, with less realistic detail than earlier attempts.

https://github.com/user-attachments/assets/63884b16-478d-4912-95df-57364209c6c5

**Prompt:**

```text
创建一个Html文件，使用svg 绘制一只鹈鹕骑自行车的动画
```

<a id="motion-graphics-12"></a>
### 12. A traffic light on a one-way street, simulated in Python

by [@diegocabezas01](https://x.com/diegocabezas01) · 26s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-12#motion-graphics-12)** · [Original post](https://x.com/diegocabezas01/status/2119978348440866912)

One sentence at High effort: cars arrive at a random rate and queue at the light, with a live chart of the queue. The author ran the same prompt on GPT-6 Astra and says both did a great job.

https://github.com/user-attachments/assets/45de3523-a584-4c66-96aa-0d9284cdbeb2

**Prompt:**

```text
write a python code that visualizes how a traffic light works in a one way street with cars entering at random rate.
```

<a id="motion-graphics-13"></a>
### 13. Cathedral of Ice benchmark: speed vs. cost

by [@EnvolDev](https://x.com/EnvolDev) · 25s · 1:1 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-13#motion-graphics-13)** · [Original post](https://x.com/EnvolDev/status/2119907318729245180)

Side-by-side run on the same ice, ship, and whale scene comparing Fable 5.2 ($81.10, 1h 56m 52s) against Opus 5.5 ($45.97, 3h 11m 26s).

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-13#motion-graphics-13"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-13.webp" width="560" alt="Cathedral of Ice benchmark: speed vs. cost – Claude Fable 5.2"></a>

**Prompt:**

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
### 14. Cobra bursting through a palace carpet: blind test

by [@kinderlayer](https://x.com/kinderlayer) · 30s · 9:16 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-14#motion-graphics-14)** · [Original post](https://x.com/kinderlayer/status/2120890033833922611)

Same prompt run on Fable 5.2 and Gemini 4 Argon, pitting an obsidian-and-lava cobra against a red-and-gold version to judge visual value vs. cost.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-14#motion-graphics-14"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-14.webp" width="320" alt="Cobra bursting through a palace carpet: blind test – Claude Fable 5.2"></a>

**Prompt:**

```text
this is f*cking wild - one of these cobras cost way more to make than the other.

same prompt, two models, a cobra tearing its way up through a palace carpet.

Claude Fable 5.2 · Gemini 4 Argon

one came out carved from obsidian and molten lava, cracks glowing from the inside. the other went bold and bright, red and gold, clean and sharp.

the catch: the fancier the model, the more it burns to run. so I didn’t touch a thing and I’m not telling you which one costs more - you call it: which cobra looks like the one actually worth paying for?

Fable or Gemini? drop your pick
```

<a id="motion-graphics-16"></a>
### 15. Second-brain knowledge organizer prompt

by [@soniacuts](https://x.com/soniacuts) · 24s · 2:3 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-16#motion-graphics-16)** · [Original post](https://x.com/soniacuts/status/2125193256518529409)

Spanish prompt that interviews you in five questions, turns pasted notes and links into cross-linked topic pages, and answers strictly from your saved archive.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-16#motion-graphics-16"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-16.webp" width="320" alt="Second-brain knowledge organizer prompt – Claude Fable 5.2"></a>

**Prompt:**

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
### 16. Vox-style documentary on a $6.3B hack, no After Effects

by [@naometzger](https://x.com/naometzger) · 50s · 9:16 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-17#motion-graphics-17)** · [Original post](https://x.com/naometzger/status/2120269096574939254)

Built purely in chat by sampling reference frames every 0.25s, separating brief writing into a PM chat, and iterating via numbered fix lists.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-17#motion-graphics-17"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-17.webp" width="320" alt="Vox-style documentary on a $6.3B hack, no After Effects – Claude Fable 5.2"></a>

**Prompt:**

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
### 17. Non-code painting harness evaluation clip

by [@internetphysics](https://x.com/internetphysics) · 60s · 2:1 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-18#motion-graphics-18)** · [Original post](https://x.com/internetphysics/status/2119903808935313778)

60-second output testing a visual painting harness without writing code or text, noted by the author as better than amateur work with room to refine the harness.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-18#motion-graphics-18"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-18.webp" width="560" alt="Non-code painting harness evaluation clip – Claude Fable 5.2"></a>

**Prompt:**

```text
The final result is pretty mid! Though certainly better than an amateur human would be able to create I think

I'm sure there are also plenty of improvements to be made to the "painting harness" as well as the tool itself. That said I think this is around what I would expect an advanced model to be able to achieve on something that does not involve writing code/text
```

<a id="motion-graphics-19"></a>
### 18. Pure-code 15-second motion designer résumé showreel

by [@MatinSenPai](https://x.com/MatinSenPai) · 15s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-19#motion-graphics-19)** · [Original post](https://x.com/MatinSenPai/status/2120210882382971263)

Persian post running the classic one-line 15-second showreel prompt with zero Blender, MCP, or skills; the author reports $11 API cost.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-19#motion-graphics-19"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-19.webp" width="560" alt="Pure-code 15-second motion designer résumé showreel – Claude Fable 5.2"></a>

**Prompt:**

```text
ببینید Fable 5.2 چی ساخت فقط با یه پرامپت:) نه بلندر، نه mcp خاصی، نه Skill، هیچی. کد خالص
زیباتر از همه‌شون بوده تا به الان، اما مصرفش هم از همه بالاتر. 11 دلار API مصرف کرد و 50-60 درصد از لیمیت 5 ساعته‌ام. این هم پرامپت همیشگی:
make a dynamic 15-second motion graphics video that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out.
```

<a id="motion-graphics-20"></a>
### 19. Single-page algorithmic trading setup with risk guardrails

by [@velesxbt](https://x.com/velesxbt) · 24s · 3:4 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-20#motion-graphics-20)** · [Original post](https://x.com/velesxbt/status/2125280167572677110)

Motion overview of a one-person fund workflow where AI proposes strategies, cheaper models backtest out-of-sample, and fixed code caps risk at 2% with 30-day paper trading.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-20#motion-graphics-20"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-20.webp" width="320" alt="Single-page algorithmic trading setup with risk guardrails – Claude Fable 5.2"></a>

**Prompt:**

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
### 20. Paper-puppet animation with Seedance 2.5

by [@abxxai](https://x.com/abxxai) · 15s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-21#motion-graphics-21)** · [Original post](https://x.com/abxxai/status/2125229525856633000)

15-second tactile paper-puppet motion clip built with Fable 5.2 and Seedance 2.5 inside a FishCreativeHQ workflow.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-21#motion-graphics-21"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-21.webp" width="560" alt="Paper-puppet animation with Seedance 2.5 – Claude Fable 5.2"></a>

**Prompt:**

```text
Fable 5.2 and Seedance 2.5 just nailed paper puppet animation

made in @FishCreativeHQ workflow + prompts below 👇
```

<a id="motion-graphics-22"></a>
### 21. One-take night scene directed into Seedance 2.5

by [@socialwithaayan](https://x.com/socialwithaayan) · 16s · 3:4 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-22#motion-graphics-22)** · [Original post](https://x.com/socialwithaayan/status/2121610443714343220)

Fable 5.2 scripts a single-take night shot from one concept and Seedance 2.5 renders the 16-second clip with a close zoom at 10 seconds.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-22#motion-graphics-22"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-22.webp" width="320" alt="One-take night scene directed into Seedance 2.5 – Claude Fable 5.2"></a>

**Prompt:**

```text
Fable 5.2 just directed a full night scene from one idea..

Seedance 2.5 shot it in one take. the zoom into her skin at 10s is the part that gets me 👀

full breakdown + every prompt below 👇
```

<a id="motion-graphics-23"></a>
### 22. Square-format motion clip paired with Seedance 2.5

by [@abxxai](https://x.com/abxxai) · 18s · 1:1 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-23#motion-graphics-23)** · [Original post](https://x.com/abxxai/status/2120863770486710542)

18.1-second 1080x1080 video demonstration from a combined Fable 5.2 and Seedance 2.5 workflow.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-23#motion-graphics-23"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-23.webp" width="560" alt="Square-format motion clip paired with Seedance 2.5 – Claude Fable 5.2"></a>

**Prompt:**

```text
wtf.. i made this with Fable 5.2 and Seedance 2.5

nobody's teaching the actual workflow behind these.. so here it is

full breakdown + every prompt below 👇
```

<a id="motion-graphics-24"></a>
### 23. Underwater crab POV in 100% code (with physics critique)

by [@DanielZambrini](https://x.com/DanielZambrini) · 28s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-24#motion-graphics-24)** · [Original post](https://x.com/DanielZambrini/status/2125200400638685608)

One-shot pure-code underwater scene from a crab's perspective; the author notes claw-sand clipping and incoming wave physics as targets for a second pass.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-24#motion-graphics-24"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-24.webp" width="560" alt="Underwater crab POV in 100% code (with physics critique) – Claude Fable 5.2"></a>

**Prompt:**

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
### 24. Stylized 23-second animation with reusable style prompt

by [@pradeepXkapoor](https://x.com/pradeepXkapoor) · 24s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-25#motion-graphics-25)** · [Original post](https://x.com/pradeepXkapoor/status/2125298607557685750)

23.4-second 1080p stylized animation clip shared alongside both its scene prompt and an accompanying artistic-style prompt.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-25#motion-graphics-25"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-25.webp" width="560" alt="Stylized 23-second animation with reusable style prompt – Claude Fable 5.2"></a>

**Prompt:**

```text
This is not Opus 5.6, this is Fable 5.2

Adding the prompt for this exact animation plus a style prompt if you want to create something similar with a similar style and artistic vision
```

<a id="motion-graphics-26"></a>
### 25. Custom 11-second UI loading animation

by [@seanaiux](https://x.com/seanaiux) · 12s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-26#motion-graphics-26)** · [Original post](https://x.com/seanaiux/status/2120279835020804164)

Short prompt generating a fluid 11.5-second 1080p loading animation loop.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-26#motion-graphics-26"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-26.webp" width="560" alt="Custom 11-second UI loading animation – Claude Fable 5.2"></a>

**Prompt:**

```text
Asked Fable 5.2 to make a loading animation. The result is Insane!

Free prompt ↓
```

<a id="motion-graphics-27"></a>
### 26. Rebuilding and scrolling an X/Twitter UI in 15 seconds

by [@leopardracer](https://x.com/leopardracer) · 24s · 9:16 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-27#motion-graphics-27)** · [Original post](https://x.com/leopardracer/status/2121977285221720283)

Single `rebuild <url>` command in Claude Code constructs the loading state, sidebar, tabs, trending panel, and feed cards in ~15 seconds, then auto-scrolls the timeline.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-27#motion-graphics-27"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-27.webp" width="320" alt="Rebuilding and scrolling an X/Twitter UI in 15 seconds – Claude Fable 5.2"></a>

**Prompt:**

```text
ah sh*t claude fable 5.2 just rebuilt twitter from scratch in 15 seconds and started scrolling the feed

i opened claude code, typed "rebuild https://t.co/BUieT37Sy2" and went to make tea. by the time it was ready the timeline was already on my screen

the loading animation, the sidebar, the tabs, the trending section, every post card. it put the whole interface together piece by piece and then started scrolling like nothing happened

this is the same model that ran 1,000 agents to formalize fermat's last theorem in 30 hours. a social network is apparently what it does when the task is easy

the recording is 24 seconds. 15 of those are the build, the rest is me watching it scroll

the exact prompt is in the reply ↓
```

<a id="motion-graphics-28"></a>
### 27. One-shot 64-second open-brief motion graphics reel

by [@moritzkremb](https://x.com/moritzkremb) · 64s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-28#motion-graphics-28)** · [Original post](https://x.com/moritzkremb/status/2119936176714875126)

Single open sentence (`Make the most incredible, impressive motion graphic video`) left to run into a 64-second 1080p sequence.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-28#motion-graphics-28"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-28.webp" width="560" alt="One-shot 64-second open-brief motion graphics reel – Claude Fable 5.2"></a>

**Prompt:**

```text
Fable 5.2 one shot

Prompt: "Make the most incredible, impressive motion graphic video
```

<a id="motion-graphics-29"></a>
### 28. Running an extracted agent system prompt inside Opus 5.5

by [@monokern](https://x.com/monokern) · 20s · 4:5 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-29#motion-graphics-29)** · [Original post](https://x.com/monokern/status/2121583598998262156)

Attaches `FABLE-5.2.md` to Opus 5.5 on verifiable coding tasks to trigger subagent splitting, fallback routes on tool failure, and pre-completion checks.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-29#motion-graphics-29"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-29.webp" width="320" alt="Running an extracted agent system prompt inside Opus 5.5 – Claude Fable 5.2"></a>

**Prompt:**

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
### 29. 4K outtakes reel from early motion-graphics runs

by [@amihai](https://x.com/amihai) · 14s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-30#motion-graphics-30)** · [Original post](https://x.com/amihai/status/2119894821255205099)

13.7-second 3840x2160 compilation of extra motion clips that were cut from the main showcase.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-30#motion-graphics-30"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-30.webp" width="560" alt="4K outtakes reel from early motion-graphics runs – Claude Fable 5.2"></a>

**Prompt:**

```text
the above and a few more that didn't make the cut here:
```

<a id="motion-graphics-31"></a>
### 30. Stroke-by-stroke oil painting self-portrait video

by [@ZryMiller](https://x.com/ZryMiller) · 30s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-31#motion-graphics-31)** · [Original post](https://x.com/ZryMiller/status/2120327199496835137)

Prompt asking the model to build or find an oil-painting tool that records every brushstroke, then paint and capture a 30-second video of "what it feels like to be you."

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-31#motion-graphics-31"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-31.webp" width="560" alt="Stroke-by-stroke oil painting self-portrait video – Claude Fable 5.2"></a>

**Prompt:**

```text
I want you to create or find a tool you can use to generate an oil painting that allows you to take a video of you making each stroke. Then I want you to make a painting and video it of what it feels like to be you.
```

<a id="motion-graphics-35"></a>
### 31. Bold React Dashboard Build With Critique Loop

by [@0xAlhimik](https://x.com/0xAlhimik) · 22s · 4:5 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-35#motion-graphics-35)** · [Original post](https://x.com/0xAlhimik/status/2125598244118106609)

Directs a full dashboard build using shadcn/ui, Radix, Tremor, Recharts, cmdk, and a self-critique polish pass.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=motion-graphics-35#motion-graphics-35"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/motion-graphics-35.webp" width="320" alt="Bold React Dashboard Build With Critique Loop – Claude Fable 5.2"></a>

**Prompt:**

```text
Design the dashboard for [my app] with Fable 5.2. Read the frontend-design skill first and commit to one bold direction. Build with shadcn/ui + Radix on Tailwind, Tremor KPI cards, Recharts for graphs, Sonner for toasts and a ⌘K palette with cmdk. Then run Impeccable critique and fix everything it flags before you show me.
```

<a id="product-launch"></a>
## 🚀 Launch and promo

> Launch films and trailers, from a one-line "code only" brief to a project folder the model researches first. · 13 cases

<a id="product-launch-01"></a>
### 32. A 60-second launch film made with Opus 5.5 subagents

by [@grafikcem](https://x.com/grafikcem) · 60s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-01#product-launch-01)** · [Original post](https://x.com/grafikcem/status/2119910525064937806)

Turkish prompt: on launch day, use Opus 5.5 subagents to make a 60-second animated film about Fable 5.2.

https://github.com/user-attachments/assets/5c70cca9-79e2-41f0-85a5-cc7a75118cd4

**Prompt:**

```text
Bugün duyurulmana özel Fable 5.2 modeli için opus 5.5 subagentları kullanarak kendine 60 saniyelik bir tanıtım animasyon filmi hazırla.
```

<a id="product-launch-02"></a>
### 33. "Make your own launch video. Code only."

by [@furkancavlakcom](https://x.com/furkancavlakcom) · 74s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-02#product-launch-02)** · [Original post](https://x.com/furkancavlakcom/status/2119896886345695521)

One Turkish sentence. The author reports 57 minutes, about $21 at API prices, 1,702 lines of Python, 2,220 frames and synthesized music.

https://github.com/user-attachments/assets/73630cf7-74c1-40a2-8661-01130ec49748

**Prompt:**

```text
Kendi lansman videonu yap. Sadece kodla.
```

<a id="product-launch-03"></a>
### 34. A social trailer for a course, built with HyperFrames

by [@midudev](https://x.com/midudev) · 32s · 9:16 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-03#product-launch-03)** · [Original post](https://x.com/midudev/status/2119876297304203273)

Spanish prompt run inside the author's project: sell it with sound and bold animation, medium effort. About 10 minutes.

https://github.com/user-attachments/assets/8066c1f5-8a96-4b12-8810-a3c7dd64175d

**Prompt:**

```text
El prompt:  Crea un trailer en video animado para compartir en redes sociales de este proyecto. Quiero que lo vendas de forma espectacular, que tenga sonido y animaciones brutales. Usa hyperframes.

Esfuerzo medio.
```

<a id="product-launch-04"></a>
### 35. A keynote-style promo film for a knowledge site, one prompt

by [@czzzzzzJ_](https://x.com/czzzzzzJ_) · 298s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-04#product-launch-04)** · [Original post](https://x.com/czzzzzzJ_/status/2120023093464682817)

Chinese prompt run in the site's project folder: research the business, ask one round of questions, then deliver an Apple-keynote style film.

https://github.com/user-attachments/assets/591923c2-ce88-4a12-a29b-0d834d5d0200

**Prompt:**

```text
你现在在我的知识站项目目录下，完整地调研我知识站上所有的业务、提供的内容，以及我的商业模式。使用 opuscar这个库帮我生成我的知识站宣传视频，整体风格我希望是像苹果的发布会那种风格质感。素材可以自行搜索和获取截屏。关于我不了解的内容，DOC 文件夹下有我的个人介绍。在整个宣传片制作前，你有一次向我提问的机会，收集我的想法，然后我要求你直接成片。
```

<a id="product-launch-05"></a>
### 36. A launch video for BlewUp, styled after a reference

by [@wangray](https://x.com/wangray) · 19s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-05#product-launch-05)** · [Original post](https://x.com/wangray/status/2120040640423850168)

A one-line Chinese prompt: make a similar video for BlewUp in the style of this launch video. You bring the reference video and your own product.

https://github.com/user-attachments/assets/a206b89f-5df7-44db-aca2-df94a0c86717

**Prompt:**

```text
参考这个 launch video 风格给 BlewUp 做一个类似的视频
```

<a id="product-launch-06"></a>
### 37. 90-degree bending finger mesh with 4K detail maps

by [@higgsfield_ai](https://x.com/higgsfield_ai) · 19s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-06#product-launch-06)** · [Original post](https://x.com/higgsfield_ai/status/2119893970897490135)

Code-generated 945-vertex, 956-face hand rig with three edge loops per joint, 4K mask/height maps for wrinkles and veins, and multi-angle verification renders.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-06#product-launch-06"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-06.webp" width="560" alt="90-degree bending finger mesh with 4K detail maps – Claude Fable 5.2"></a>

**Prompt:**

```text
The fingers have to survive a 90° bend.

Claude built three edge loops around each joint so the mesh could bend without collapsing. The base model has 945 vertices and 956 faces.

Wrinkles, veins and wound edges came from 4K mask and height maps generated in code. Claude rendered the model from several angles after each pass to check the shape.
```

<a id="product-launch-07"></a>
### 38. GreenHat-Kid V2 running at 60 FPS via repo dissection

by [@Motion_Viz](https://x.com/Motion_Viz) · 21s · 3:2 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-07#product-launch-07)** · [Original post](https://x.com/Motion_Viz/status/2119917699128086532)

Multi-step prompt referencing two external repositories to analyze product structure and produce a 60 FPS animated showcase.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-07#product-launch-07"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-07.webp" width="560" alt="GreenHat-Kid V2 running at 60 FPS via repo dissection – Claude Fable 5.2"></a>

**Prompt:**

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
### 39. 50-second one-take airport simulation via custom skill

by [@elvar_official](https://x.com/elvar_official) · 50s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-08#product-launch-08)** · [Original post](https://x.com/elvar_official/status/2123037730233897060)

Two Claude Code subagents write 3,277 lines matching reference frames and hex colors, drive vehicles along deterministic time paths, and run 0.1s collision checks before rendering.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-08#product-launch-08"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-08.webp" width="560" alt="50-second one-take airport simulation via custom skill – Claude Fable 5.2"></a>

**Prompt:**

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
### 40. Single-HTML 3D product studio: Opus 5.5 speed vs. cost

by [@choopyplug1](https://x.com/choopyplug1) · 22s · 4:5 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-09#product-launch-09)** · [Original post](https://x.com/choopyplug1/status/2122435713597898755)

One-run comparison building a 3D product studio in one HTML file: Opus 5.5 finished in half the time for ~$2.11, whereas Fable 5.2 hit the output limit and restarted at ~$7.31.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-09#product-launch-09"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-09.webp" width="320" alt="Single-HTML 3D product studio: Opus 5.5 speed vs. cost – Claude Fable 5.2"></a>

**Prompt:**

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
### 41. "What if the Moon disappeared?" with Arabic motion type

by [@AhmedMadkhli](https://x.com/AhmedMadkhli) · 30s · 9:16 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-10#product-launch-10)** · [Original post](https://x.com/AhmedMadkhli/status/2119949792314859692)

30-second vertical motion graphic from one idea, with visuals, animated Arabic typography, and soundtrack all written in code.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-10#product-launch-10"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-10.webp" width="320" alt="&quot;What if the Moon disappeared?&quot; with Arabic motion type – Claude Fable 5.2"></a>

**Prompt:**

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
### 42. Turn any image into an interactive pixel-art HTML page

by [@aimikoda](https://x.com/aimikoda) · 10s · 3:4 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-11#product-launch-11)** · [Original post](https://x.com/aimikoda/status/2121667594289565871)

Self-contained Canvas 2D page sampling ~100 colors on a <=512px grid, adding a seamless 12 FPS loop, three real-time motion sliders, and MP4/WebM export.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-11#product-launch-11"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-11.webp" width="320" alt="Turn any image into an interactive pixel-art HTML page – Claude Fable 5.2"></a>

**Prompt:**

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
### 43. 20-second product launch video from a starter prompt

by [@PeetuKupiainen](https://x.com/PeetuKupiainen) · 20s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-12#product-launch-12)** · [Original post](https://x.com/PeetuKupiainen/status/2119919801674162539)

Minimal one-line product-launch prompt template producing a 20-second 1080p launch clip.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-12#product-launch-12"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-12.webp" width="560" alt="20-second product launch video from a starter prompt – Claude Fable 5.2"></a>

**Prompt:**

```text
> Create a product launch video for
```

<a id="product-launch-13"></a>
### 44. Ultra-Realistic FPS Game Trailer Generator

by [@RezAIT00](https://x.com/RezAIT00) · 26s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-13#product-launch-13)** · [Original post](https://x.com/RezAIT00/status/2131490871396663501)

Generates a photorealistic first-person shooter prototype and renders a polished MP4 launch trailer showcasing its gameplay.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=product-launch-13#product-launch-13"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/product-launch-13.webp" width="560" alt="Ultra-Realistic FPS Game Trailer Generator – Claude Fable 5.2"></a>

**Prompt:**

```text
MAKE AN FPS, EVERYTHING ULTRA REALISTIC then make a beautiful trailer mp4
```

<a id="short-film"></a>
## 🎞️ Short film

> Stories told in code: Blender anime, a Three.js UFO, a wildlife hunt and a one-take tour of art history. · 13 cases

<a id="short-film-01"></a>
### 45. A steam locomotive that turns into a robot, as 2D anime

by [@0kncn](https://x.com/0kncn) · 90s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-01#short-film-01)** · [Original post](https://x.com/0kncn/status/2119901782482543073)

A long spec: build everything in Blender from Python, render in Eevee, ink and paint each frame, and synthesize the music. 90 seconds.

https://github.com/user-attachments/assets/0190d27a-1663-40f4-bf7a-8bef95c16d03

**Prompt:**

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
### 46. A UFO lands at Area 51 and greets humans

by [@danteeonsol](https://x.com/danteeonsol) · 30s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-02#short-film-02)** · [Original post](https://x.com/danteeonsol/status/2119887623070077213)

One sentence. The author says it was written in three.js and Remotion with no imported models, textures or stock audio.

https://github.com/user-attachments/assets/c7cfb08e-732f-49b6-a675-aaf2b634ff31

**Prompt:**

```text
make me a 30 second video of a UFO visiting Area 51 and greeting humans, ultra detailed, cinematic lighting
```

<a id="short-film-03"></a>
### 47. A little wizard creates and releases Fable 5.2

by [@other__reality](https://x.com/other__reality) · 26s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-03#short-film-03)** · [Original post](https://x.com/other__reality/status/2119885430627913784)

Run at high effort on top of the author's existing animation base, so you need a similar starting project.

https://github.com/user-attachments/assets/92969c9a-3481-4f59-a2e6-e58f096fa4d4

**Prompt:**

```text
Create an animated video of clawd creating and releasing Claude Fable 5.2
```

<a id="short-film-04"></a>
### 48. A sabertooth cat hunts a bison, code only

by [@wshuyi](https://x.com/wshuyi) · 28s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-04#short-film-04)** · [Original post](https://x.com/wshuyi/status/2120014892040417720)

Chinese prompt: no skills, pure code animation, program your own sound effects, under 30 seconds.

https://github.com/user-attachments/assets/768c8130-3fc8-40c6-843d-e396e450a89d

**Prompt:**

```text
不使用任何技能，做一段纯编程形成的动画视频：剑齿虎的捕猎。不用配音，你自己编程生成音效，时长控制在 30 秒以内
```

<a id="short-film-05"></a>
### 49. Human art history in one 60-second continuous shot

by [@akokoi1](https://x.com/akokoi1) · 60s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-05#short-film-05)** · [Original post](https://x.com/akokoi1/status/2119986791474491817)

A one-line Chinese prompt: a gripping 60-second film of human art history, in a single take. It runs from cave paintings to a starfield; the author found its taste a step above Opus 5.5.

https://github.com/user-attachments/assets/3b66ed21-9f83-460b-928e-2120e6aa3d4b

**Prompt:**

```text
做一个60秒的短片，展示人类艺术史，要求做到引人入胜，一镜到底。
```

<a id="short-film-06"></a>
### 50. "936": a short film that counts the weekends of a life

by [@thomaszhou_](https://x.com/thomaszhou_) · 102s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-06#short-film-06)** · [Original post](https://x.com/thomaszhou_/status/2120048570443395161)

Chinese prompt: make a short film that will deeply affect the rest of my life. The result, titled 936, counts a life in weekends over 100 seconds.

https://github.com/user-attachments/assets/417094f0-456c-4db5-9df9-42f25111e711

**Prompt:**

```text
请制作一段视频短片，会深刻影响到我的余生。
```

<a id="short-film-07"></a>
### 51. Animated history of computer graphics

by [@aollivier82](https://x.com/aollivier82) · 29s · 9:16 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-07#short-film-07)** · [Original post](https://x.com/aollivier82/status/2120260208245043663)

One-line brief turning the evolution of computer graphics into a 28.5-second vertical animation.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-07#short-film-07"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-07.webp" width="320" alt="Animated history of computer graphics – Claude Fable 5.2"></a>

**Prompt:**

```text
I asked Fable 5.2 to animate the history of computer graphics. 

I can't wait to see what next year looks like.
```

<a id="short-film-08"></a>
### 52. 50-second AI short film paired with Seedance 2.5

by [@Viniai_](https://x.com/Viniai_) · 50s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-08#short-film-08)** · [Original post](https://x.com/Viniai_/status/2122916879824306422)

Two-model workflow combining Fable 5.2 for planning/prompting with Seedance 2.5 for 50 seconds of video generation.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-08#short-film-08"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-08.webp" width="560" alt="50-second AI short film paired with Seedance 2.5 – Claude Fable 5.2"></a>

**Prompt:**

```text
This AI video is an Absolute Masterpiece🔥

Made by Fable 5.2 + Seedance 2.5 is unbelievable

Prompt below:
```

<a id="short-film-09"></a>
### 53. Lion clawing out of a carpet: two-model blind test

by [@kinderlayer](https://x.com/kinderlayer) · 30s · 9:16 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-09#short-film-09)** · [Original post](https://x.com/kinderlayer/status/2120112222227648957)

Same prompt on Fable 5.2 and Gemini 4 Argon: one renders glowing lava veins and dramatic scale, while the other takes a darker, leaner direction.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-09#short-film-09"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-09.webp" width="320" alt="Lion clawing out of a carpet: two-model blind test – Claude Fable 5.2"></a>

**Prompt:**

```text
this is f*cking wild - one of these lions cost way more to make than the other.

same prompt, two models, a lion clawing its way out of a carpet.

Claude Fable 5.2 · Gemini 4 Argon

one went full cinema - glowing lava veins, a roar you can feel in your chest. the other stripped it down, darker, leaner.

the catch: the fancier the model, the more it burns to run. so I didn’t touch a thing and I’m not telling you which is which - you call it: which lion looks like the one actually worth paying for?

Fable or Gemini? drop your pick
```

<a id="short-film-10"></a>
### 54. 4K animated history of writing from one prompt

by [@rileybrown](https://x.com/rileybrown) · 96s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-10#short-film-10)** · [Original post](https://x.com/rileybrown/status/2119946022767980985)

Single-prompt 96-second animation rendered at 3840x2160 tracing how writing systems evolved.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-10#short-film-10"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-10.webp" width="560" alt="4K animated history of writing from one prompt – Claude Fable 5.2"></a>

**Prompt:**

```text
The history of writing by Claude Fable 5.2.

Full prompt and files below. one prompt.
```

<a id="short-film-11"></a>
### 55. Nine-grid natural-light portrait prompt framework

by [@AYi_AInotes](https://x.com/AYi_AInotes) · 15s · 9:16 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-11#short-film-11)** · [Original post](https://x.com/AYi_AInotes/status/2120526727541645709)

Uses Fable 5.2 to distill an 8-rule photography prompt spec (lighting, framing, skin texture, negative list) for MiniMax H3-Image generation.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-11#short-film-11"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-11.webp" width="320" alt="Nine-grid natural-light portrait prompt framework – Claude Fable 5.2"></a>

**Prompt:**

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
### 56. Pixel-art spell swap: blue wizard to fireball lizard man

by [@zer0point_eth](https://x.com/zer0point_eth) · 4s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-12#short-film-12)** · [Original post](https://x.com/zer0point_eth/status/2121941080010592499)

Reference-style animation rewrite that replaces both the character (green lizard man in red robes) and the particle effect (fireball spell) while keeping the original look.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-12#short-film-12"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-12.webp" width="560" alt="Pixel-art spell swap: blue wizard to fireball lizard man – Claude Fable 5.2"></a>

**Prompt:**

```text
A dev tested how Claude models handle pixel art animation, and the leap to Fable 5.2 is actually insane

Previous models struggled to modify both the character and the spell type simultaneously
 
Fable 5.2 finally nails it, swapping the blue wizard for a green lizard man while completely rewriting the spell into an animated fireball

Here is the exact prompt used for the test:

"Create a gif just like this, a pixel art wizard casting a spell, but make it a fireball spell. Get as close as possible to this style but change the wizard to be a green lizard man with green skin and red clothes"

The real breakthrough here isn't just generating art. It's giving an LLM a reference animation and commanding it to rewrite the character, outfit, and particle physics in one go
```

<a id="short-film-13"></a>
### 57. MS Paint Style Singularity Short Film

by [@fabianstelzer](https://x.com/fabianstelzer) · 135s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-13#short-film-13)** · [Original post](https://x.com/fabianstelzer/status/2125461266999476224)

Requests a short animated film depicting a fast-takeoff AI singularity scenario in nostalgic MS Paint aesthetics.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=short-film-13#short-film-13"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/short-film-13.webp" width="560" alt="MS Paint Style Singularity Short Film – Claude Fable 5.2"></a>

**Prompt:**

```text
hey Fable, please create a short film about the singularity, fast take off scenario. Do it in MS Paint style, use the Glif MCP for your media needs.
```

<a id="3d-scenes"></a>
## • 3D scenes

> Places, objects and materials built in Blender, Three.js or WebGL: a city tour, a Raspberry Pi and real-time honey. · 14 cases

<a id="3d-scenes-01"></a>
### 58. An immersive 3D model of ancient Jerusalem in Blender

by [@kplikethebird](https://x.com/kplikethebird) · 30s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-01#3d-scenes-01)** · [Original post](https://x.com/kplikethebird/status/2119900775727902732)

One sentence asking for a historically accurate city during one week in its history. The tour shows the Temple, gardens and palaces.

https://github.com/user-attachments/assets/64ace52b-eec2-415d-a55a-5ad13bff8c78

**Prompt:**

```text
Build an immersive, historically accurate 3D model of Jerusalem during the week of Jesus's final visit using Blender.
```

<a id="3d-scenes-02"></a>
### 59. A floating voxel Paris of 1888, rendered frame by frame

by [@RezAIT00](https://x.com/RezAIT00) · 14s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-02#3d-scenes-02)** · [Original post](https://x.com/RezAIT00/status/2119894257519767656)

A detailed three.js spec with renderAt(t) so every frame can be captured: the Eiffel Tower under construction on an island.

https://github.com/user-attachments/assets/af1de0bb-80d3-4868-923a-63470c7325a5

**Prompt:**

```text
Build a single self-contained three.js HTML page that renders a 14-second animation (1280x720, 30fps, deterministic: expose window.renderAt(t) so every frame can be captured).  Scene: a floating voxel diorama island - Paris, 1888, the Eiffel Tower under construction. Everything is already moving on frame 1.  Island: - floating chunk with layered rock underside, the Seine curving across the front with stone quays and an arched bridge - Champ de Mars: dirt work yard, stacks of iron girders, wooden sheds, a steam engine with a smoking chimney - around it: rows of Haussmann buildings with cream walls, grey zinc roofs, chimneys, tiny trees along the boulevards  The tower (the hero): - dark reddish-brown wrought iron lattice made of thin voxel beams with real X-bracing, not solid blocks - four curved legs and the first platform finished, the second level half built, the top section only a skeleton - wooden scaffolding towers under the legs, small creeper cranes on the structure lifting girders on chains - glowing orange rivet sparks where workers hammer, small puffs of steam  Life (hundreds of tiny voxel people, ~3 voxels tall): - riveting teams on every level with hammers swinging, workers walking along beams - girders hoisted by cranes swinging slowly into place - horse-drawn carts carrying iron across the yard, crowds of onlookers in 1880s clothes with top hats and parasols - a riverboat with a smoking funnel moving along the Seine, carriages crossing the bridge, pigeons circling the tower  Camera and look: - wide view of the whole island, slow orbit (~25 degrees) with a gentle push-in toward the tower - warm late-afternoon sun, soft shadows, ambient occlusion, light haze, rounded voxels, ACES tone mapping, soft bloom on sparks

Full credits go to @semichenkko for this prompt
```

<a id="3d-scenes-03"></a>
### 60. Photorealistic honey, simulated in WebGL

by [@deedydas](https://x.com/deedydas) · 51s · 21:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-03#3d-scenes-03)** · [Original post](https://x.com/deedydas/status/2119930300990177509)

One sentence: the most intricate photorealistic honey simulation in the browser. The author says the video is a physics-based real-time render.

https://github.com/user-attachments/assets/311f07ed-ec1c-4a08-aea0-31562cefdafb

**Prompt:**

```text
Can you write the most intricate photorealistic simulation of honey in WebGL in the browser
```

<a id="3d-scenes-04"></a>
### 61. A Raspberry Pi 5 that takes itself apart

by [@sparklabhq](https://x.com/sparklabhq) · 6s · 1:1 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-04#3d-scenes-04)** · [Original post](https://x.com/sparklabhq/status/2119917375080521921)

Five words: animate a raspberry pi 5. Six seconds of the board breaking into parts and coming back together.

https://github.com/user-attachments/assets/9a78be6c-cb7e-42ba-9e70-7c380e626f1a

**Prompt:**

```text
animate a raspberry pi 5
```

<a id="3d-scenes-05"></a>
### 62. Papertrails: an endless pop-up papercraft world

by [@xikhar](https://x.com/xikhar) · 55s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-05#3d-scenes-05)** · [Original post](https://x.com/xikhar/status/2122682962647122403)

Interactive browser 3D world built with Three.js where folded paper landscapes pop up as you move through them, made with Fable 5.2 and Opus 5.5.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-05#3d-scenes-05"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-05.webp" width="560" alt="Papertrails: an endless pop-up papercraft world – Claude Fable 5.2"></a>

**Prompt:**

```text
Papertrails: an endless papercraft world that pops up around you.

Built with Fable 5.2 and Opus 5.5, runs in the browser with three.js

Full prompt and workflow steps below.
```

<a id="3d-scenes-06"></a>
### 63. Detailed 3D house built from a single prompt

by [@calebfahlgren](https://x.com/calebfahlgren) · 44s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-06#3d-scenes-06)** · [Original post](https://x.com/calebfahlgren/status/2120680918914601165)

43.7-second walkthrough of a multi-hour 3D house scene generated from one concise prompt.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-06#3d-scenes-06"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-06.webp" width="560" alt="Detailed 3D house built from a single prompt – Claude Fable 5.2"></a>

**Prompt:**

```text
Fable 5.2 is pretty unreal at 3D 😵‍💫

I gave it one prompt to build a house. A few hours later, it made this masterpiece

the prompt was surprisingly simple:
```

<a id="3d-scenes-07"></a>
### 64. Six procedural Three.js worlds with zero external assets

by [@ky__zo](https://x.com/ky__zo) · 28s · 2:1 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-07#3d-scenes-07)** · [Original post](https://x.com/ky__zo/status/2122274109795054036)

Every geometry, material, and shader across six playable 3D worlds is generated purely in Three.js code with no model files or asset loaders (1.32B tokens, $905 reported).

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-07#3d-scenes-07"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-07.webp" width="560" alt="Six procedural Three.js worlds with zero external assets – Claude Fable 5.2"></a>

**Prompt:**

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
### 65. Interactive 3D replica of the Grok Bot Sphere ad

by [@JackyZhong0124](https://x.com/JackyZhong0124) · 60s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-08#3d-scenes-08)** · [Original post](https://x.com/JackyZhong0124/status/2122805963115958470)

Frame-by-frame interactive 3D reconstruction built from scratch with zero pre-made assets across 5+ hours and two resets.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-08#3d-scenes-08"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-08.webp" width="560" alt="Interactive 3D replica of the Grok Bot Sphere ad – Claude Fable 5.2"></a>

**Prompt:**

```text
I asked Fable 5.2 to "create a frame by frame replica of the Grok Bot on the Sphere ad".

it took 5+ hours and 2 reset, result is a pixel perfect and fully interactive 3D animation, no pre-made assets were used

if this is not AGI I don't know what is 🤯🤯
```

<a id="3d-scenes-09"></a>
### 66. 3D rocket launch site in HTML: GLM-5.4 visual benchmark

by [@heRiverYY](https://x.com/heRiverYY) · 77s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-09#3d-scenes-09)** · [Original post](https://x.com/heRiverYY/status/2125114693505400843)

Chinese Three.js single-HTML rocket launch scene testing GLM-5.4 over a 3h 12m run and comparing its visual polish against Fable 5.2 and Opus 5.5.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-09#3d-scenes-09"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-09.webp" width="560" alt="3D rocket launch site in HTML: GLM-5.4 visual benchmark – Claude Fable 5.2"></a>

**Prompt:**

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
### 67. Nuketown-style two-story house for Three.js FPS

by [@calebfahlgren](https://x.com/calebfahlgren) · 44s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-13#3d-scenes-13)** · [Original post](https://x.com/calebfahlgren/status/2120680922336862315)

Spec asking for a high-detail two-story house running in Three.js FPS mode, sending progress screenshots to critique subagents and using Hugging Face GPU jobs to render.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-13#3d-scenes-13"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-13.webp" width="560" alt="Nuketown-style two-story house for Three.js FPS – Claude Fable 5.2"></a>

**Prompt:**

```text
i want you to build a triple AAA level mini house like the one in call of duty nuketown, like that two story house, incredible detail, can run in threejs fps. send me screenshots as you build it and use subagents ot critique. this should be incredible.

use hf jobs for gpu for rendering
```

<a id="3d-scenes-14"></a>
### 68. Ancient forest village rendered in Blender Cycles (4K)

by [@0xKenny1st](https://x.com/0xKenny1st) · 21s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-14#3d-scenes-14)** · [Original post](https://x.com/0xKenny1st/status/2125338221378773417)

Writes a Blender Python script scattering geometry-node trees, laying out a ring of huts with flooded plots, figures, and fire smoke across 2,880 4K aerial frames.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-14#3d-scenes-14"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-14.webp" width="560" alt="Ancient forest village rendered in Blender Cycles (4K) – Claude Fable 5.2"></a>

**Prompt:**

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
### 69. Low-poly floating island via Blender MCP

by [@rewind02](https://x.com/rewind02) · 30s · 2:1 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-15#3d-scenes-15)** · [Original post](https://x.com/rewind02/status/2120498751773057186)

Single-sentence prompt driving Blender through Blender MCP to build and animate a 30-second low-poly floating island.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-15#3d-scenes-15"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-15.webp" width="560" alt="Low-poly floating island via Blender MCP – Claude Fable 5.2"></a>

**Prompt:**

```text
create a low poly floating island scene in blender using blender mcp
```

<a id="3d-scenes-18"></a>
### 70. OSM Paths to Spline Terrain Shaping

by [@rewind02](https://x.com/rewind02) · 39s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-18#3d-scenes-18)** · [Original post](https://x.com/rewind02/status/2125243173651771643)

Converts OpenStreetMap path data into 3D splines and sculpts the underlying mesh terrain automatically.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-18#3d-scenes-18"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-18.webp" width="560" alt="OSM Paths to Spline Terrain Shaping – Claude Fable 5.2"></a>

**Prompt:**

```text
turn these osm paths into splines and shape mesh terrain under them
```

<a id="3d-scenes-19"></a>
### 71. Single-File Three.js Storm Helicopter Over Ocean

by [@askKlaus](https://x.com/askKlaus) · 30s · 4:5 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-19#3d-scenes-19)** · [Original post](https://x.com/askKlaus/status/2126181134178349400)

Generates a self-contained Three.js HTML scene of a helicopter flying through lightning, rain, and ocean waves.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=3d-scenes-19#3d-scenes-19"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/3d-scenes-19.webp" width="320" alt="Single-File Three.js Storm Helicopter Over Ocean – Claude Fable 5.2"></a>

**Prompt:**

```text
Build a single-file HTML page using Three.js: a helicopter flying through a storm at night over the ocean. Rain, lightning, rough waves, searchlight, and a slowly orbiting camera. No external assets, everything in code.
```

<a id="games"></a>
## • Games

> Playable Three.js games from one prompt, recorded while someone plays. · 12 cases

<a id="games-01"></a>
### 72. A one-shot 3D basketball game in Three.js

by [@joshvlc](https://x.com/joshvlc) · 19s · 21:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-01#games-01)** · [Original post](https://x.com/joshvlc/status/2119894656221958575)

A plain list of rules and controls: dribble, jump shot, dunk, steal, pass, two teams. Built in one shot.

https://github.com/user-attachments/assets/ed34dbec-020c-4dde-81bd-f09356c3a981

**Prompt:**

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
### 73. An open-world crime game in an 80s Miami-style city

by [@ericmaskfr](https://x.com/ericmaskfr) · 135s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-02#games-02)** · [Original post](https://x.com/ericmaskfr/status/2119910195325481026)

A tight loop in one prompt: walk, fight, steal a car, get chased, earn and spend. The author reports 2 hours 14 minutes.

https://github.com/user-attachments/assets/5e4fe8bc-b76c-4525-8846-be7b9bd39a87

**Prompt:**

```text
you're a senior game dev. build a third-person open-world crime game in a sunny 80s miami-style city. make the loop tight: walk, fight, steal a car, get chased, earn money, spend it. every system feeds the next: crimes bring heat, heat brings cops, missions pay, money unlocks the garage. cars need weight: gears, skids, real crashes. the city has to feel alive with traffic, people and day into night. no audio files, generate every sound in code. after each system, play it yourself, screenshot it and fix what looks wrong. don't stop until a stranger could play for 10 minutes without hitting a bug
```

<a id="games-03"></a>
### 74. Browser Dark Souls-style 3D game in three days

by [@MengTo](https://x.com/MengTo) · 99s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-03#games-03)** · [Original post](https://x.com/MengTo/status/2121896633848017145)

Zero-build Three.js action RPG with full lighting, combat effects, and audio, built in Claude Code using Fable 5.2, Opus 5.5, Seedream 5.0 Pro, and Tripo 3D.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-03#games-03"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-03.webp" width="560" alt="Browser Dark Souls-style 3D game in three days – Claude Fable 5.2"></a>

**Prompt:**

```text
I made a Dark Souls inspired game in 3 days with Three.js and Claude Fable 5.2.

Runs in the browser with full lighting, effects and sound. No build step.

Stack: Fable 5.2 + Opus 5.5 in Claude Code, Seedream 5.0 Pro, Tripo 3D

Full workflow and prompts below (1/10)
```

<a id="games-05"></a>
### 75. Procedural tropical-island FPS in raw WebGPU

by [@imantiai](https://x.com/imantiai) · 31s · 3:2 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-05#games-05)** · [Original post](https://x.com/imantiai/status/2119979537320534135)

Single-prompt unattended run using raw WebGPU, 4K compute shaders, headless-browser self-verification, and instanced physics at 60 FPS (author reports 27 subagents, 9 hours, 179M tokens).

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-05#games-05"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-05.webp" width="560" alt="Procedural tropical-island FPS in raw WebGPU – Claude Fable 5.2"></a>

**Prompt:**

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
### 76. Beat-synced anime opening with animated pixel-art sprites

by [@aimikoda](https://x.com/aimikoda) · 40s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-06#games-06)** · [Original post](https://x.com/aimikoda/status/2121362621274177726)

Combines MiniMax H3 clips and a 175 BPM Suno v6 J-pop track, while Fable 5.2 Medium handles beat-synced cuts, kinetic typography, and dancing pixel-art characters.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-06#games-06"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-06.webp" width="560" alt="Beat-synced anime opening with animated pixel-art sprites – Claude Fable 5.2"></a>

**Prompt:**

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
### 77. Auto-rigged 3D blocky dragon with PBR textures and fire

by [@zer0point_eth](https://x.com/zer0point_eth) · 65s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-07#games-07)** · [Original post](https://x.com/zer0point_eth/status/2125190307129983265)

Text-to-3D game asset pipeline automating skeletal rigging, mesh unwrapping, PBR materials, and state animations (idle, fly, fire-breathing).

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-07#games-07"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-07.webp" width="560" alt="Auto-rigged 3D blocky dragon with PBR textures and fire – Claude Fable 5.2"></a>

**Prompt:**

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
### 78. Using /advisor mode to cut 3D game build cost in half

by [@0xShoopy](https://x.com/0xShoopy) · 22s · 4:5 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-08#games-08)** · [Original post](https://x.com/0xShoopy/status/2122695064304435566)

Runs `/model opus` for code generation and `/advisor fable` for plan and final review in Claude Code, cutting cost from $9.77 to $5.94 on a two-island 3D game.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-08#games-08"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-08.webp" width="320" alt="Using /advisor mode to cut 3D game build cost in half – Claude Fable 5.2"></a>

**Prompt:**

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
### 79. Horse galloping through water: 4-model physics comparison

by [@SamgreyAi](https://x.com/SamgreyAi) · 12s · 1:1 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-09#games-09)** · [Original post](https://x.com/SamgreyAi/status/2122440859891409372)

Compares Fable 5.2, Gemini 4 Carbon, GPT-6 Astra, and Gemini 4 Hydrogen on water splashes, reflections, and style consistency across horse and terrain.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-09#games-09"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-09.webp" width="560" alt="Horse galloping through water: 4-model physics comparison – Claude Fable 5.2"></a>

**Prompt:**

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
### 80. Rapid 3D scene prototyping in raw WebGL and GLSL

by [@kloss_xyz](https://x.com/kloss_xyz) · 28s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-10#games-10)** · [Original post](https://x.com/kloss_xyz/status/2124646782433124652)

Skips Blender and Three.js to generate single-HTML hyper-realistic shader scenes in under 20 minutes for quick game or site pitches (3 remixes shown).

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-10#games-10"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-10.webp" width="560" alt="Rapid 3D scene prototyping in raw WebGL and GLSL – Claude Fable 5.2"></a>

**Prompt:**

```text
Want to test out your 3D ideas before committing endless hours to modeling and rendering them?

You can skip Blender and Three.js. Use raw WebGL and GLSL shaders to build a hyper-realistic scene with GPT-6.2 Astra or Fable 5.2. You’ll get a single HTML file in under 20 minutes.

I remixed this prompt into 20 of my own. Here are 3 of my favorites.

Prototype a game, test a site idea, or pitch a partner or collaborators before you polish anything.

Save this prompt, remix the process, and show me the most beautiful thing you build.

My 3 prompts for these are below.
```

<a id="games-13"></a>
### 81. 1888 voxel Paris with Eiffel Tower under construction

by [@RezAIT00](https://x.com/RezAIT00) · 14s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-13#games-13)** · [Original post](https://x.com/RezAIT00/status/2119898136894156960)

Deterministic Three.js HTML page exposing `window.renderAt(t)`: floating Seine island, wrought-iron tower lattice, cranes, glowing rivet sparks, and hundreds of tiny voxel people.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-13#games-13"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-13.webp" width="560" alt="1888 voxel Paris with Eiffel Tower under construction – Claude Fable 5.2"></a>

**Prompt:**

```text
Build a single self-contained three.js HTML page that renders a 14-second animation (1280x720, 30fps, deterministic: expose window.renderAt(t) so every frame can be captured).  Scene: a floating voxel diorama island - Paris, 1888, the Eiffel Tower under construction. Everything is already moving on frame 1.  Island: - floating chunk with layered rock underside, the Seine curving across the front with stone quays and an arched bridge - Champ de Mars: dirt work yard, stacks of iron girders, wooden sheds, a steam engine with a smoking chimney - around it: rows of Haussmann buildings with cream walls, grey zinc roofs, chimneys, tiny trees along the boulevards  The tower (the hero): - dark reddish-brown wrought iron lattice made of thin voxel beams with real X-bracing, not solid blocks - four curved legs and the first platform finished, the second level half built, the top section only a skeleton - wooden scaffolding towers under the legs, small creeper cranes on the structure lifting girders on chains - glowing orange rivet sparks where workers hammer, small puffs of steam  Life (hundreds of tiny voxel people, ~3 voxels tall): - riveting teams on every level with hammers swinging, workers walking along beams - girders hoisted by cranes swinging slowly into place - horse-drawn carts carrying iron across the yard, crowds of onlookers in 1880s clothes with top hats and parasols - a riverboat with a smoking funnel moving along the Seine, carriages crossing the bridge, pigeons circling the tower  Camera and look: - wide view of the whole island, slow orbit (~25 degrees) with a gentle push-in toward the tower - warm late-afternoon sun, soft shadows, ambient occlusion, light haze, rounded voxels, ACES tone mapping, soft bloom on sparks

Full credits go to @semichenkko for this prompt
```

<a id="games-14"></a>
### 82. Full-rules 3D basketball game in Three.js

by [@joshvlc](https://x.com/joshvlc) · 19s · 21:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-14#games-14)** · [Original post](https://x.com/joshvlc/status/2119894940595695756)

Covers tip-off, auto-dribble, jump shots, dunks, blocks, steals, passes, CPU teammates/opponents, fouls, and crowd audio, with optional Blender graphics.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-14#games-14"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-14.webp" width="560" alt="Full-rules 3D basketball game in Three.js – Claude Fable 5.2"></a>

**Prompt:**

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
### 83. Playable Game Boy Color Device Demo

by [@aijoey](https://x.com/aijoey) · 65s · 2:1 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-16#games-16)** · [Original post](https://x.com/aijoey/status/2124853490165960815)

Creates a realistic interactive Game Boy Color handheld housing with a playable retro game running on screen.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=games-16#games-16"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/games-16.webp" width="560" alt="Playable Game Boy Color Device Demo – Claude Fable 5.2"></a>

**Prompt:**

```text
build out a realistic gameboy color device with a demo of a gameboy color game on screen
```

<a id="music"></a>
## • Music

> Scores written in LilyPond and lyric or shader films with music made in code. · 14 cases

<a id="music-01"></a>
### 84. A Bach-style chorale in G minor, written in LilyPond

by [@aug5thmusic](https://x.com/aug5thmusic) · 45s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-01#music-01)** · [Original post](https://x.com/aug5thmusic/status/2119879319426404780)

Ask for only the code block at Extra High effort. The author, who runs a Bach benchmark, calls it one of the best chorales so far.

https://github.com/user-attachments/assets/c9cabac3-605e-4c51-9a50-7d31d7e0789c

**Prompt:**

```text
Prompt: “In LilyPond (version 2.24), write a 4-part chorale in the style of Bach, 3/4 time, G minor. Use two staves -- soprano and alto on the top staff, tenor and bass on the bottom staff. Respond with only the code block.” (Extra High effort)
```

<a id="music-02"></a>
### 85. A Japanese lyric motion video from a song and its lyrics

by [@takamasa045](https://x.com/takamasa045) · 53s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-02#music-02)** · [Original post](https://x.com/takamasa045/status/2120014216753262816)

Japanese prompt: show off as a motion designer, about one minute. The author supplied the song and lyrics and compared it with Opus 5.5.

https://github.com/user-attachments/assets/b6b6ebd6-6efd-42a5-82b4-d3d415c69ccc

**Prompt:**

```text
自分がどれほど優れたモーションデザイナーか、ポートフォリオ作品のつもりで披露せよ。ツールも技術も自由。大胆なアートディレクションと力強いモーションで、1秒も無駄にするな。まずは1分くらい
```

<a id="music-03"></a>
### 86. From a point to a world: a shader film with a coded song

by [@tankazunori0914](https://x.com/tankazunori0914) · 64s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-03#music-03)** · [Original post](https://x.com/tankazunori0914/status/2120012834461646927)

Japanese prompt: zero assets, code only. The author reports 1,076 lines, pictures from shaders and music synthesized in code.

https://github.com/user-attachments/assets/47266d4f-17ad-4213-b4c5-f01c8cccb0c1

**Prompt:**

```text
Fable 5.2の実力を見せつける動画を作成して。
条件：素材ゼロ、コードだけで作る。hyperframesスキルの「暗い地・光・粒子は避ける」「音楽をコードで書かない」は今回は外してよい。
```

<a id="music-04"></a>
### 87. A complete organ fugue in the style of Bach, in LilyPond

by [@aug5thmusic](https://x.com/aug5thmusic) · 125s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-04#music-04)** · [Original post](https://x.com/aug5thmusic/status/2119907891419480107)

One sentence at Extra High effort. The video plays the engraved score with the rendered audio.

https://github.com/user-attachments/assets/c3885427-fd10-4e67-915a-7639895c6f0f

**Prompt:**

```text
In LilyPond (version 2.24), write a complete fugue for organ in the style of Bach.
```

<a id="music-05"></a>
### 88. Frame-by-frame reference video reverse engineering

by [@simonecanciello](https://x.com/simonecanciello) · 10s · 9:16 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-05#music-05)** · [Original post](https://x.com/simonecanciello/status/2122063438222663798)

Workflow that turns a reference clip into a timestamped 1:1 generation prompt with a custom script, then pairs it with a character sheet in Wan 3.0 Prime.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-05#music-05"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-05.webp" width="320" alt="Frame-by-frame reference video reverse engineering – Claude Fable 5.2"></a>

**Prompt:**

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
### 89. Modular Bugatti Tourbillon assembly showcase in Blender

by [@xikhar](https://x.com/xikhar) · 34s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-06#music-06)** · [Original post](https://x.com/xikhar/status/2119966147328299284)

Subagents and critics build and verify each blueprint-matched car part in Blender—working doors, lights, and interior—then render a 33.7-second assembly film with music.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-06#music-06"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-06.webp" width="560" alt="Modular Bugatti Tourbillon assembly showcase in Blender – Claude Fable 5.2"></a>

**Prompt:**

```text
Build a modular, highly accurate, and realistic model of the Bugatti Tourbillon in Blender using these reference images. Make sure each part is complete and matches the blueprints and references provided, and is correctly shaped and textured. The gates should open and close, and the lights inside should be able to turn on and off, etc. Create a fully working model design.
Use subagents and critics to build and verify each part. Make sure it looks incredible and high-quality, with all materials and textures, and make a short 3D animation with music of it in a good environment, like a real car showcase, with moving pieces combining to become a car, camera shots of the exterior and interior, etc., after that.
```

<a id="music-07"></a>
### 90. Two-minute 8-world Three.js animated film with coded audio

by [@0xMovez](https://x.com/0xMovez) · 102s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-07#music-07)** · [Original post](https://x.com/0xMovez/status/2121001440470577157)

17 parallel agents render 3,000 frames across 8 worlds and 16 shots in pure Three.js, with music and sound effects synthesized in code.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-07#music-07"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-07.webp" width="560" alt="Two-minute 8-world Three.js animated film with coded audio – Claude Fable 5.2"></a>

**Prompt:**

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
### 91. Multi-agent director pipeline for rough-cut editing

by [@Damir_Akaza](https://x.com/Damir_Akaza) · 17s · 3:4 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-08#music-08)** · [Original post](https://x.com/Damir_Akaza/status/2122418093049643146)

Claude Code splits cutting, color, music, and captions across subagents from a raw-clips folder, returning `draft.mp4` and a numbered cut list for quick swap revisions.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-08#music-08"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-08.webp" width="320" alt="Multi-agent director pipeline for rough-cut editing – Claude Fable 5.2"></a>

**Prompt:**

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
### 92. 90-second animated short built across 9 open-source repos

by [@mika_systems](https://x.com/mika_systems) · 27s · 4:5 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-09#music-09)** · [Original post](https://x.com/mika_systems/status/2122073554946564514)

Orchestrates Illustrator MCP, Rigby2D, AnimatedDrawings, OpenPose, Wan2.2, anime.js, AudioCraft, MMAudio, and Pireel into a full 2D cartoon pipeline.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-09#music-09"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-09.webp" width="320" alt="90-second animated short built across 9 open-source repos – Claude Fable 5.2"></a>

**Prompt:**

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
### 93. 60-second Roblox-style story reels via Three.js and FFmpeg

by [@sleepclip](https://x.com/sleepclip) · 132s · 9:16 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-10#music-10)** · [Original post](https://x.com/sleepclip/status/2120874727073861857)

Breaks down a viral story reel, builds blocky 3D scenes in Three.js, renders 1080x1920 30fps MP4 with Playwright and FFmpeg, and adds voiceover and word-by-word captions.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-10#music-10"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-10.webp" width="320" alt="60-second Roblox-style story reels via Three.js and FFmpeg – Claude Fable 5.2"></a>

**Prompt:**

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
### 94. 60-second storm film in 368 lines of HTML

by [@cyrilXBT](https://x.com/cyrilXBT) · 60s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-12#music-12)** · [Original post](https://x.com/cyrilXBT/status/2121800440639811713)

Single self-contained HTML file rendering 13 shots and 1,440 frames at 1080p—lightning, waves, rain, and math-synthesized thunder and music—on the first try.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-12#music-12"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-12.webp" width="560" alt="60-second storm film in 368 lines of HTML – Claude Fable 5.2"></a>

**Prompt:**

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
### 95. Bach-style 4-part chorale in G minor via LilyPond

by [@aug5thmusic](https://x.com/aug5thmusic) · 45s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-13#music-13)** · [Original post](https://x.com/aug5thmusic/status/2119879973318414392)

LilyPond 2.24 prompt requesting a 3/4 time G-minor chorale across soprano/alto and tenor/bass staves, returning only the score code block.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-13#music-13"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-13.webp" width="560" alt="Bach-style 4-part chorale in G minor via LilyPond – Claude Fable 5.2"></a>

**Prompt:**

```text
In LilyPond (version 2.24), write a 4-part chorale in the style of Bach, 3/4 time, G minor. Use two staves -- soprano and alto on the top staff, tenor and bass on the bottom staff. Respond with only the code block.
```

<a id="music-14"></a>
### 96. Daybreak Switch: WebGL2 glass knob and pixel-art room

by [@vib3coded](https://x.com/vib3coded) · 13s · 16:9 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-14#music-14)** · [Original post](https://x.com/vib3coded/status/2119877121732419838)

Zero-library single page combining a refractive WebGL2 jelly-glass slider, a 176x50 pixel room transitioning from night to a party, and a 5-layer live 100 BPM Web Audio score.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-14#music-14"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-14.webp" width="560" alt="Daybreak Switch: WebGL2 glass knob and pixel-art room – Claude Fable 5.2"></a>

**Prompt:**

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
### 97. Open brief for a fast-hook, embeddable launch showcase

by [@ici_dab](https://x.com/ici_dab) · 68s · 1:1 · **[▶ Run on APIKO](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-15#music-15)** · [Original post](https://x.com/ici_dab/status/2119902189271605579)

Asks the model to invent an embeddable 67.5-second piece with immediate visual impact that demonstrates its full range of capabilities.

<a href="https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-fable-5.2-video-prompts&utm_content=music-15#music-15"><img src="https://media.apiko.app/prompts/claude-fable-5-2-video-prompts/music-15.webp" width="560" alt="Open brief for a fast-hook, embeddable launch showcase – Claude Fable 5.2"></a>

**Prompt:**

```text
I need you to create the most impressive thing I can share with people when you launch. It needs to be embeddable in a post and i can preface it however you like. it needs to have a visceral impact on people to show what you can do and the range of capabilities. It should grab them quickly. Be amazingly clever about this.
```

<a id="faq"></a>
## ❓ FAQ

<details>
<summary><b>Can Claude Fable 5.2 make a video?</b></summary>

It writes the code: an HTML page, a Three.js scene, a Remotion or HyperFrames project, a Blender script or a LilyPond score. That code is rendered on your machine and captured as a video.

</details>

<details>
<summary><b>Are these Claude Fable 5.2 prompts the real ones?</b></summary>

Yes. Each prompt was checked word for word against the creator's own post or reply, and each video is the one the creator posted for it. Every card links to the source.

</details>

<details>
<summary><b>Are these Claude Fable 5.2 prompts free to use, and who owns the results?</b></summary>

The prompts and videos belong to the creators credited on each card. Use them as a starting point and check the creator's terms before republishing.

</details>

<details>
<summary><b>How do I run a Claude Fable 5.2 video prompt with the API?</b></summary>

Send it to the claude-fable-5-2 model through the Messages or Chat Completions API and save the code it returns. Through APIKO one response is capped at 32K output tokens, so large builds should run in an agent over several turns.

</details>

<details>
<summary><b>Which effort level should I use with Claude Fable 5.2?</b></summary>

Anthropic's default is high, and Fable 5.2 thinks on every request. The music cards here used Extra High; the trailer ran at medium in about ten minutes.

</details>

<details>
<summary><b>Why is my Claude Fable 5.2 result different from the video?</b></summary>

Results vary between runs, and creators may have used another effort level, tools, an existing project or several rounds of feedback.

</details>

<details>
<summary><b>Does Claude Fable 5.2 make the music too?</b></summary>

Several cards synthesize sound in code with Web Audio or Python. One lyric video used the creator's own song, and the LilyPond cards write the score itself.

</details>

<details>
<summary><b>Should I use Claude Fable 5.2 or Claude Opus 5.5 for video prompts?</b></summary>

Anthropic suggests starting with Opus 5.5 and moving to Fable 5.2 for harder, longer work. Our Claude Opus 5.5 video prompts library has examples to compare.

</details>


<a id="related"></a>
## 🔗 Related

- [Claude Fable 5.2 Video Prompts · apiko.app](https://apiko.app/claude-fable-5-2-video-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-fable-5.2-video-prompts)
- [Claude Fable 5.2 model page](https://apiko.app/models/claude-fable-5-2?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-fable-5.2-video-prompts)
- [Claude API docs](https://apiko.app/docs/api-manual/text-series/claude?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-fable-5.2-video-prompts)
- [Claude Opus 5.5 video prompts](https://apiko.app/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-fable-5.2-video-prompts)
- [APIKO chat](https://apiko.app/chat?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-fable-5.2-video-prompts)
- [Code examples for the APIKO API](https://github.com/tong0619453646-dev/apiko-ai-api-examples)

**More prompt collections**

- [Awesome Kling 4.5 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.5-prompts)
- [Awesome HappyWan Prompts](https://github.com/tong0619453646-dev/awesome-happywan-prompts)
- [Awesome Seedance 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.5-prompts)
- [Awesome Seedance 2.0 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.0-prompts)
- [Awesome Kling 4.0 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.0-prompts)
- [Awesome GPT Image 2.6 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.6-prompts)
- [Awesome Nano Banana 2.1 Prompts](https://github.com/tong0619453646-dev/awesome-nano-banana-2.1-prompts)
- [Awesome GPT Image 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.5-prompts)
- [Awesome GPT Image 2 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2-prompts)
- [Awesome Claude Opus 5.5 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-opus-5.5-video-prompts)
- [Awesome Seedream 5.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedream-5.5-prompts)
- [Awesome Wan 3.0 Prompts](https://github.com/tong0619453646-dev/awesome-wan-3.0-prompts)

<a id="license"></a>
## 📄 License and credits

Prompts and videos belong to the creators credited on each card, and every card links to the original post. Titles, descriptions, translations and the build scripts are released under [CC BY 4.0](LICENSE).

If this list saves you time, a ⭐ helps others find it.
