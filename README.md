<div align="center">

# 🌊 Stillwater

### Endless generative 3D landscapes with a scene-matched ambient soundscape

**A calm, wordless, interactive WebGL experience. Scroll, and code paints a new world, one that never repeats.**

[![Live Demo](https://img.shields.io/badge/▶_Live_Demo-ruhrabin.github.io%2Fstillwater-1f2a44?style=for-the-badge)](https://ruhrabin.github.io/stillwater/)

[![License: MIT](https://img.shields.io/badge/License-MIT-f6b39a.svg)](LICENSE)
[![Three.js](https://img.shields.io/badge/Three.js-r128-000000?logo=three.js&logoColor=white)](https://threejs.org/)
[![Web Audio API](https://img.shields.io/badge/Web_Audio_API-synthesized-6fa9c9)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
[![No build step](https://img.shields.io/badge/build-none-2e6f8e)](#-run-it-locally)
[![Made by RuHRabin](https://img.shields.io/badge/made_by-RuHRabin-8a6fd1?logo=github)](https://github.com/RuHRabin)

<img src="assets/demo.gif" alt="Stillwater demo: an alpine lake at dawn with particle text, ripples and a rising lantern, procedurally generated in WebGL" width="100%">

</div>

---

## ✨ What is Stillwater?

**Stillwater** is a generative art website and interactive 3D landing page by **[RuHRabin](https://github.com/RuHRabin)**. Every scroll reveals a new numbered landscape (golden meadows, alpine lakes, blossom groves, lavender fields, red rock canyons, snowy tundra under the northern lights, a sea of clouds), each with its own lighting, weather and sound.

Nothing is pre-rendered and there are **no image or audio files**. Terrain, skies, trees, grass, birds, music and nature sounds are all generated live in the browser with **Three.js**, custom **GLSL shaders** and the **Web Audio API**.

Your world is seeded by **your browser and the exact moment you arrive**, so no two visitors, and no two visits, see the same sequence.

> 🎧 Best with sound on. Touch the word, tap the water, scroll forever.

<p align="center">
  <img src="assets/scenes.jpg" alt="Eight procedurally generated Stillwater scenes: meadow at dusk, alpine lake at dawn, blossom grove, sea of clouds, lavender field, night forest with fireflies, ocean at dusk, wheat field" width="100%">
</p>

## 🌄 Features

- **Infinite procedural scenes.** Scroll endlessly through numbered landscapes; each one is rebuilt from the seed, so scrolling back returns you to exactly what you saw.
- **14 biomes × 6 moods.** Ocean, islands, forest lake, alpine valley, snowy peaks, desert dunes, red rock canyon, pine forest, blossom/autumn grove, wildflower meadow, wheat field, lavender rows, frozen tundra and a sea of clouds, at night, dusk, dawn, day, *dream* or *mono*.
- **Cinematic rendering.** HDR pipeline with antialiasing, planar water reflections, depth-tinted shallows and shoreline foam, soft terrain and tree shadows, lit clouds, aerial perspective, low mist, light shafts, lens flare, bloom, ACES tone mapping, colour grading, tilt-shift focus, film grain and a letterbox.
- **Living nature.** Instanced pines and broadleaf trees built from leaf and branch cards, wind-swept grass with flowers and ears of wheat, flocks of birds, fireflies, falling petals and snow, stars, the Milky Way and auroras.
- **A soundscape that matches the scene.** Surf and breaking waves, lapping lakes, layered mountain wind, rustling leaves, songbirds, gulls, hawks with canyon echo, owls, loons, frogs, crickets and bees. They crossfade with the visuals as you scroll.
- **Generative music.** A warm pad plus a sparse melody whose instrument follows the time of day: kalimba at dawn, marimba by day, piano at dusk, celesta at night, an FM bell in dream scenes.
- **Interactive particle words.** The only words on the page breathe, scatter from your pointer and play notes as you touch them.
- **Surface-aware sound effects.** Taps sound like water drops, crunching snow, sand, rustling grass or soft cloud, depending on where you are.
- **Smooth on phones.** An adaptive quality system watches the frame rate and scales pixel ratio, grass and tree density, antialiasing, reflections and light-ray samples up or down automatically. Audio uses bigger buffers and a lighter reverb on phones to avoid crackling.
- **Accessible by design.** Keyboard navigation, focus styles, labelled controls, and `prefers-reduced-motion` support.
- **Zero dependencies to install.** One `index.html` file; Three.js and fonts load from CDNs.

## 🎮 Controls

| Action | Desktop | Mobile |
| --- | --- | --- |
| Next / previous scene | Scroll wheel, `↓` `↑`, `Space`, `PgDn` `PgUp` | Swipe up / down |
| Jump to a scene | Click a number on the side rail | Tap a number |
| Scatter the word and play notes | Move the cursor across it | Drag across it |
| Harp flourish | Click the word | Tap the word |
| Ripple + lantern + sound | Click the water or ground | Tap |
| New universe | 🎲 dice button | 🎲 dice button |
| Sound on / off | Equalizer button | Equalizer button |
| Back to scene 001 | `Home` | n/a |

Browsers only allow audio after a user gesture, so sound starts on your first click, tap or key press.

## 🧠 How it works

```text
seed = hash(userAgent, language, screen, timezone, Date.now(), …)
           │
           ▼
gen(i) ──► mood · biome · palette · sun · sky · terrain · trees · grass
           birds · particles · word · chord · soundscape          (cached)
           │
           ▼
frame loop ──► blend scene ⌊s⌋ and ⌊s⌋+1 by scroll progress
           ├─► GPU: terrain heightfield (simplex fBm, ridges, terraces, valleys)
           │        water / cloud-sea shading, instanced trees + grass sharing
           │        the same height function, sky with clouds/stars/aurora
           ├─► post: bloom · light shafts · lens flare · ACES · grade · grain
           └─► Web Audio: crossfade ambience layers, schedule creature calls,
                          play generative melody
```

- **Terrain** is evaluated once per frame into a small height texture (simplex fBm, ridged mountains, canyon terraces, a valley mask that keeps the camera's path clear). The ground mesh, instanced trees, grass and a soft-shadow light map all read that *same* texture, so everything sits exactly on the ground and no vertex has to re-run the noise. The grid is denser near the camera and fitted to the view.
- **Foliage** is culled every frame, with detailed models nearby and simple ones far away. Leaf and branch textures are painted onto a canvas at startup.
- **Post effects** (bloom, light shafts) run on quarter-size and smaller copies of the frame.
- **Scene blending** happens on the GPU: both scenes' heightfields are evaluated and mixed, so mountains rise out of the sea and meadows melt into dunes.
- **Sound** is fully synthesized: filtered brown/white noise for surf, wind and leaves; FM-modulated sine phrases for birds; a convolution reverb from a generated impulse response (a light feedback reverb on phones).

## 🚀 Run it locally

No build step, no `npm install`.

```bash
git clone https://github.com/RuHRabin/stillwater.git
cd stillwater
# any static server works, for example:
python3 -m http.server 8080
# then open http://localhost:8080
```

You can also just double-click `index.html`.

## 🛠️ Customize

All the creative knobs live near the top of the `<script>` in `index.html`:

| What | Where |
| --- | --- |
| Words that appear | `WORDS` array |
| Moods and how often they appear | `MOODS` array and the mood block in `gen()` |
| Add or tune a biome | `BIOMES` object (terrain, water level, colours, trees, grass, sounds) |
| Scenes that can open the experience | `HERO` array |
| Soundscape per biome | `SP` table inside `gen()` |
| Instrument per mood | `instr` mapping inside `gen()` |
| Quality tiers | `QL` array (adaptive quality) |

Example: add a misty birch forest by copying the `forest` biome, switching `type:'pine'` to `'round'` and giving it pale leaf colours.

## 📁 Project structure

```text
stillwater/
├── index.html          # the whole experience: HTML, CSS, GLSL, JS, audio synthesis
├── favicon.ico         # site icon (16–256 px)
├── assets/
│   ├── demo.gif        # README preview
│   ├── scenes.jpg      # scene gallery
│   ├── preview.jpg     # social share image (16:9)
│   └── preview-vertical.jpg
├── robots.txt
├── sitemap.xml
├── LICENSE
└── README.md
```

## 🧩 Tech stack

- **[Three.js r128](https://threejs.org/)** with custom `ShaderMaterial`s (GLSL)
- **WebGL 2** HDR render target (falls back to 8-bit and per-vertex terrain on WebGL 1)
- **Web Audio API**: oscillators, biquad filters, convolution reverb, stereo panning, delay
- **Canvas 2D** for the particle typography
- **Google Fonts**: Cormorant Garamond, Italiana, Fraunces

## 🌍 Browser support

Recent Chrome, Edge, Firefox and Safari on desktop, Android and iOS. WebGL is required; without it, the particle words and sound still work over a dark background.

## 📸 Share it

If Stillwater gave you a calm moment, ⭐ **star the repo** and share your favourite scene number. Every visitor's world is different, so it's fun to compare.

## 📄 License

Released under the [MIT License](LICENSE) © 2026 [RuHRabin](https://github.com/RuHRabin).
Three.js is MIT-licensed; the fonts are under the SIL Open Font License.

---

<div align="center">

Made with 🌙 by **[RuHRabin](https://github.com/RuHRabin)**

<sub>generative art · procedural landscape · WebGL · Three.js · creative coding · ambient soundscape · Web Audio API · interactive 3D website · relaxing · meditation</sub>

</div>
