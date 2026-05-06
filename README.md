<div align="center">

# 🍉 FRUIT NINJA CV — Ultimate Edition

### A real-time, computer vision-powered browser game controlled entirely by your index finger

[![Made with JavaScript](https://img.shields.io/badge/Made%20with-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![MediaPipe Hands](https://img.shields.io/badge/MediaPipe-Hands-4285F4?style=flat-square&logo=google&logoColor=white)](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker)
[![Web Audio API](https://img.shields.io/badge/Web%20Audio-API-FF6B35?style=flat-square)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
[![No Dependencies](https://img.shields.io/badge/Dependencies-Zero-22C55E?style=flat-square)](https://github.com)
[![Single File](https://img.shields.io/badge/Single-HTML%20File-A855F7?style=flat-square)](https://github.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

<br/>

> **No controllers. No keyboard. No touch.** Just hold your index finger up to the webcam and slice.

<br/>

![Game Banner](https://img.shields.io/badge/🍉_WATERMELON-1pt-166534?style=for-the-badge)
![Game Banner](https://img.shields.io/badge/🍊_ORANGE-2pts-EA580C?style=for-the-badge)
![Game Banner](https://img.shields.io/badge/🍋_LEMON-2pts-CA8A04?style=for-the-badge)
![Game Banner](https://img.shields.io/badge/🍎_APPLE-3pts-991B1B?style=for-the-badge)
![Game Banner](https://img.shields.io/badge/🍇_GRAPES-3pts-6D28D9?style=for-the-badge)
![Game Banner](https://img.shields.io/badge/🥭_MANGO-4pts-92400E?style=for-the-badge)
![Game Banner](https://img.shields.io/badge/🍓_STRAWBERRY-5pts-DC2626?style=for-the-badge)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Live Demo](#-live-demo)
- [Features](#-features)
- [How to Play](#-how-to-play)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Game Mechanics](#-game-mechanics)
- [Difficulty System](#-difficulty-system)
- [Audio Engine](#-audio-engine)
- [Computer Vision Pipeline](#-computer-vision-pipeline)
- [Getting Started](#-getting-started)
- [Browser Compatibility](#-browser-compatibility)
- [Known Limitations](#-known-limitations)
- [Project Structure](#-project-structure)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎮 Overview

**Fruit Ninja CV** is a fully browser-native, zero-dependency game that uses your **webcam + MediaPipe Hands AI** to track your real index finger in real time. Swipe your hand fast in front of the camera to slice fruits flying across the screen — exactly like the classic mobile game, but controlled through computer vision instead of touch.

Everything runs in a single `.html` file. No server, no install, no npm, no build step. Open it in Chrome and play.

---

## 🌐 Live Demo

To run the game:

1. Download `index.html` from this repository
2. Open it in **Google Chrome** or **Microsoft Edge**
3. Allow camera permission when prompted
4. Raise your index finger ☝️ and start slicing!

> **Note:** The game requires HTTPS or `localhost` due to browser camera security policies. Opening the file directly from disk (`file://`) may work in some Chrome versions but HTTPS hosting is recommended.

---

## ✨ Features

### 🖐️ Computer Vision
- **Real-time hand tracking** via Google MediaPipe Hands (21-point hand skeleton)
- **Index fingertip detection** — only landmark #8 is used as the blade point
- **Mirrored selfie mode** — the camera feed is flipped horizontally so movements feel natural
- **Dual-speed adaptive smoothing** — fast Exponential Moving Average when moving fast, slower when still, eliminating jitter without adding input lag
- **Live webcam background** rendered at 55% opacity with brightness/contrast enhancement so you can see yourself clearly while playing

### 🍉 Fruits & Gameplay
- **7 unique fruit types** with individual point values, rarities, and sizes
- **Weighted random spawning** — rarer fruits (strawberry) appear less often
- **Realistic arc physics** — gravity, spin, horizontal drift, peak detection
- **Combo multiplier system** — slice 2+ fruits within 0.4 seconds for bonus points
- **Bomb system** — slice 3 bombs and it's game over (they appear from Level 2+)
- **Miss system** — let 3 fruits fall past you and it's game over (separate from bomb counter)

### 🎨 Graphics & Effects
- **Canvas 2D fruit rendering** — every fruit is hand-drawn with radial gradients, highlights, seeds, leaves, segment lines, and outer gloss — no image files
- **3-layer blade trail** with outer glow, mid shimmer, and bright white core
- **Electric spark particles** radiate from the fingertip during active slices
- **Pulsing cursor ring** turns gold when slicing speed is detected
- **Juice particle explosions** on every slice with fruit-matched colors
- **Fruit halves** fly apart with realistic arc physics after slicing
- **Score popups** float upward at the slice point
- **Level Up banner** with golden particle burst
- **Bomb flash** — entire screen pulses red-orange on bomb hit
- **Miss flash** — orange flash on missed fruit
- **Animated falling fruits** on the home screen background

### 🔊 Audio (100% Procedural — Web Audio API)
- **Background music** — 4-second looping procedural track with bass line, melodic arpeggio (16 notes), and pad chords
- **Slice whoosh** — sawtooth frequency sweep + noise crack layer
- **Fruit splat** — pitch-matched chime based on point value of fruit
- **Bomb explosion** — deep sub-bass boom + noise blast
- **Miss sound** — descending two-tone sting
- **Level Up fanfare** — ascending 5-note square wave melody
- **Combo chime** — stacked triangle tones
- **Game Over sting** — descending dramatic tones
- **Audio toggle** button (🔊/🔇) shown during gameplay

### 🏆 Leaderboard & Progression
- **Persistent leaderboard** stored in `localStorage` — survives page refreshes and browser restarts
- **Top 10 scores** displayed on home screen with 🥇🥈🥉 medals
- **Name entry modal** after game over — enter your name before scores are saved
- **High score tracking** with "NEW HIGH SCORE!" badge
- **5 difficulty levels** with automatic progression as score increases

### 🖥️ UI / UX
- **Home screen** with animated falling fruit background, instructions card, and live leaderboard
- **In-game HUD** — score (top-left), level badge (top-center), missed-fruit hearts + bomb counter (top-right)
- **Home button** during gameplay (exits without saving)
- **Play Again** / **Go Home** buttons on game over screen
- **Loading screen** with animated progress bar while MediaPipe initializes
- **Camera error screen** with clear messaging if permission is denied
- Fully **responsive** — scales to any browser window size

---

## 🕹️ How to Play

| Action | How |
|--------|-----|
| ☝️ **Aim** | Point your index finger at the camera |
| ⚡ **Slice** | Move your finger **fast** — speed is what triggers a cut |
| 🐢 **Miss** | Slow movement doesn't count as a slice |
| 💣 **Avoid bombs** | Slicing 3 bombs = instant game over |
| ❤️ **Don't miss fruits** | 3 missed fruits (not sliced before they fall) = game over |
| 🎯 **Combo** | Slice 2+ fruits within 0.4 seconds for a score multiplier |

**Pro tip:** You don't need to move your whole arm — wrist flicks are faster and more accurate. Keep your finger extended and make sharp, quick swipes.

---

## 🛠️ Tech Stack

| Technology | Purpose | Source |
|------------|---------|--------|
| **MediaPipe Hands** | Real-time hand landmark detection | CDN (`cdn.jsdelivr.net`) |
| **MediaPipe Camera Utils** | Webcam frame feeding to MediaPipe | CDN (`cdn.jsdelivr.net`) |
| **HTML5 Canvas 2D** | All game rendering — fruits, effects, HUD, webcam | Native browser |
| **Web Audio API** | Procedural sound synthesis — all audio generated in code | Native browser |
| **localStorage** | Leaderboard and high score persistence | Native browser |
| **Vanilla JavaScript** | All game logic — no frameworks | Native browser |
| **CSS3** | UI screens, animations, glassmorphism cards | Native browser |
| **Google Fonts** | Bangers (display) + Nunito (body) | CDN |

**Zero npm packages. Zero build tools. Zero backend.**

---

## 🏗️ Architecture

The entire game is contained in one HTML file with clearly separated sections:

```
index.html
│
├── <style>          CSS for all screens, cards, buttons, animations
│
├── HTML             5 screens (home, loading, game-over, error, name-modal)
│                    + 2 canvas elements (game + background)
│
└── <script>
    │
    ├── AUDIO ENGINE         Web Audio API — all sound synthesis
    ├── LEADERBOARD          localStorage read/write/render
    ├── CONFIG (CFG)         All tunable game constants
    ├── STATE (S)            Single mutable game state object
    ├── CANVAS SETUP         Resize handling for both canvases
    ├── BG_FRUITS            Animated home screen background fruits
    ├── FRUIT DRAWING        Canvas 2D fruit shape renderers
    ├── BOMB DRAWING         Canvas 2D bomb renderer with spark animation
    ├── MEDIAPIPE SETUP      Hands model init + Camera setup
    ├── HAND TRACKING        onHandResults + adaptive smoothing
    ├── FRUIT FACTORY        Weighted spawn + physics initialization
    ├── PHYSICS UPDATE       Gravity, rotation, bounds, despawn
    ├── COLLISION DETECTION  Point-to-line-segment distance test
    ├── DIFFICULTY MANAGER   Level progression based on score
    ├── EFFECTS ENGINE       Particles, halves, popups, banners
    ├── RENDERING            Main render loop — webcam, fruits, effects, HUD
    ├── BLADE TRAIL          3-layer trail + electric sparks + cursor
    ├── HUD DRAWING          Score, level badge, hearts, bomb counter
    ├── GAME LOOP            requestAnimationFrame orchestration
    ├── GAME STATE           startGame / endGame / goHome functions
    ├── SCREEN MANAGER       showScreen() utility
    └── EVENT HANDLERS       All button and input bindings
```

---

## ⚙️ Game Mechanics

### Fruit Spawning

Fruits spawn from the bottom edge of the screen with upward velocity, creating a natural arc trajectory:

```
Spawn X:  18%–82% of canvas width (clamped to prevent off-screen spawns)
Spawn Y:  canvas.height + 90px (just below visible area)
Velocity: vy = -(16 to 22) × speedMult, capped at -28px/frame
          vx = (-3.5 to +3.5) × min(speedMult, 1.3)
Gravity:  vy += 0.42 each frame
Spin:     -0.07 to +0.07 radians/frame
```

### Slice Detection

A slice is registered when:
1. Finger speed exceeds `9 px/frame` (the `SLICE_THRESHOLD`)
2. The **point-to-line-segment distance** from a fruit's center to the line between the previous and current finger position is less than `fruit.radius + 12px`

This line-segment test (rather than point-to-point) ensures fast swipes across a fruit are never missed even between frames.

### Fruit Halves Physics

On slice, two "half" effect objects are spawned:
- Each half flies in the opposite horizontal direction
- Inherits a fraction of the fruit's current velocity
- Rotates independently with its own spin
- Fades out over ~600ms with the same gravity

### Combo System

```
If time since last slice < 420ms:
  comboCount++
  points = basePoints × comboCount   (only if comboCount >= 2)
Else:
  comboCount = 1
```

---

## 📈 Difficulty System

The game auto-scales as your score increases:

| Level | Score | Name | Spawn Rate | Max Fruits | Bomb Chance | Speed |
|-------|-------|------|-----------|-----------|-------------|-------|
| 1 | 0–9 | **EASY** | 1 per 2.5s | 2 | 0% | 1.0× |
| 2 | 10–24 | **MEDIUM** | 1 per 1.8s | 3 | 5% | 1.1× |
| 3 | 25–49 | **HARD** | 1 per 1.2s | 4 | 12% | 1.2× |
| 4 | 50–99 | **INSANE** | 1 per 0.8s | 5 | 20% | 1.3× |
| 5 | 100+ | **LEGENDARY** | 1 per 0.52s | 7 | 25% | 1.45× |

At HARD+ levels, there's also a chance of **double spawns** (two fruits appear at once) and at LEGENDARY, **triple spawns** occur 28% of the time.

When a level transition happens, a full-screen **LEVEL UP!** banner animates with a gold particle burst and a fanfare sound plays.

---

## 🔊 Audio Engine

All audio is synthesized in real time using the **Web Audio API** — there are no audio files in this project. Every sound is built from oscillators, gain envelopes, and noise generators.

### Background Music Architecture

The background track loops every 4 seconds and is composed of three layers played simultaneously:

```
Bass Line     — 8 sine oscillator notes, one per half-beat
Melody        — 16 triangle oscillator notes (arpeggiated), one per quarter-beat  
Pad Chords    — 4 detuned sawtooth oscillators through a low-pass filter
```

### Sound Effect Design

| Sound | Technique |
|-------|-----------|
| Slice whoosh | Sawtooth sweep 2200Hz→380Hz in 100ms + bandpass noise |
| Fruit splat | Sine + triangle tones pitched to point value + noise burst |
| Bomb explosion | Sine sub-bass sweep 90Hz→28Hz + wideband noise (400ms) |
| Miss sting | Two-tone descending sine pair |
| Level up | 5-note ascending square wave melody |
| Combo chime | Stacked triangle tones per combo count |
| Game over | Descending sawtooth quartet |

---

## 🤖 Computer Vision Pipeline

```
Webcam Frame (1280×720)
       ↓
MediaPipe Camera Utils  ←── requestAnimationFrame cadence
       ↓
MediaPipe Hands Model   ←── modelComplexity:1, confidence:0.72
       ↓
21 Hand Landmarks (normalized 0–1 coordinates)
       ↓
Landmark #8 (Index Fingertip)
       ↓
Mirror X coordinate:  screenX = (1 - landmark.x) × canvas.width
Screen Y coordinate:  screenY = landmark.y × canvas.height
       ↓
Adaptive Exponential Smoothing
  rawSpeed > 18px/frame  →  alpha = 0.55  (responsive)
  rawSpeed ≤ 18px/frame  →  alpha = 0.30  (stable)
  smoothX = smoothX × (1 - alpha) + rawX × alpha
       ↓
Velocity Computation
  speed = √((smoothX - prevSX)² + (smoothY - prevSY)²)
  isSlicing = speed > SLICE_THRESHOLD (9px/frame)
       ↓
Trail Buffer (last 28 positions with timestamps)
       ↓
Collision Detection ← Fruit positions
```

### Why Exponential Smoothing?

Raw MediaPipe output contains frame-to-frame jitter of ±3–8 pixels even when holding perfectly still. A simple low-pass EMA filter suppresses this. The dual-speed variant ensures the filter doesn't add noticeable lag during fast slicing motions while remaining rock-solid when the finger is stationary.

---

## 🚀 Getting Started

### Option 1 — Just Open It (Simplest)

```bash
# Download the file
curl -O https://raw.githubusercontent.com/YOUR_USERNAME/fruit-ninja-cv/main/index.html

# Open in Chrome (macOS)
open -a "Google Chrome" index.html

# Open in Chrome (Windows)
start chrome index.html

# Open in Chrome (Linux)
google-chrome index.html
```

> ⚠️ Some Chrome security settings block camera on `file://` URLs. If camera doesn't work, use Option 2.

### Option 2 — Local HTTP Server (Recommended)

**Using Python:**
```bash
# Python 3
python -m http.server 8080

# Then open:  http://localhost:8080
```

**Using Node.js:**
```bash
npx serve .
# Then open the URL it prints
```

**Using VS Code:**
Install the [Live Server extension](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer), right-click `index.html` → **Open with Live Server**.

### Option 3 — Deploy to GitHub Pages

```bash
git init
git add index.html README.md
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/fruit-ninja-cv.git
git push -u origin main
```

Then in your GitHub repository: **Settings → Pages → Source: Deploy from branch → main → / (root)** → Save.

Your game will be live at `https://YOUR_USERNAME.github.io/fruit-ninja-cv/` in a few minutes.

---

## 🌐 Browser Compatibility

| Browser | Status | Notes |
|---------|--------|-------|
| **Google Chrome 90+** | ✅ Fully supported | Recommended |
| **Microsoft Edge 90+** | ✅ Fully supported | Chromium-based |
| **Brave** | ✅ Works | May need camera permission override |
| **Firefox** | ⚠️ Partial | MediaPipe WASM can be unstable; not recommended |
| **Safari** | ❌ Not supported | Lacks required MediaPipe WASM support |
| **Mobile Chrome (Android)** | ⚠️ Experimental | Works but performance varies by device |
| **Mobile Safari (iOS)** | ❌ Not supported | |

**Minimum specs:**
- CPU: Any dual-core processor from 2016+
- RAM: 4 GB
- Camera: Any webcam (built-in or external)
- Internet: Required only for initial load (MediaPipe + fonts via CDN)

---

## ⚠️ Known Limitations

**Camera & Detection**
- Requires good **frontal lighting** — poor lighting significantly reduces hand detection accuracy
- Only **one hand** is tracked; the first detected hand is always used
- **Dark sleeves** or backgrounds that match skin tone can confuse the model
- Detection confidence drops with fast motion blur (a natural MediaPipe limitation)

**Performance**
- MediaPipe Hands runs at **~25–30 FPS** on average hardware; the game renders at 60 FPS and interpolates
- On low-end machines, the model may drop frames — this can make slicing feel less responsive
- The `modelComplexity: 1` setting balances accuracy vs. performance; change to `0` for better performance on slow machines

**Audio**
- Web Audio API requires a **user gesture** before starting (handled by the Start Game button)
- Procedural music sounds synthetic — this is a design choice, not a bug
- No audio on iOS at all (Safari limitation)

**Gameplay**
- The slice threshold is tuned for typical webcam latency (~33ms). Very high-latency setups (USB 1.0 cameras, remote desktops) may feel unresponsive
- Fruit halves don't inherit full fruit artwork after slicing — they render as semi-circles with gradient fills

---

## 📁 Project Structure

```
fruit-ninja-cv/
│
├── index.html          ← The entire game (HTML + CSS + JS, ~1650 lines)
├── README.md           ← This file
└── LICENSE             ← MIT License
```

That's it. The whole game is one file.

**Inside `index.html`:**

```
Lines 1–400       HTML structure + CSS styling for all screens
Lines 400–530     Web Audio API engine (AUDIO module)
Lines 530–560     Leaderboard module (LB)
Lines 560–625     Game configuration (CFG)
Lines 625–660     Game state (S) + canvas setup
Lines 660–720     Background falling fruits animation (BG_FRUITS)
Lines 720–835     Fruit drawing functions (7 fruit types + bomb)
Lines 835–900     MediaPipe initialization
Lines 900–940     Hand tracking + adaptive smoothing
Lines 940–1000    Fruit factory + physics update + collision detection
Lines 1000–1100   Game logic (slice handlers, life system, difficulty)
Lines 1100–1130   Effects system (particles, halves, popups, banners)
Lines 1130–1300   Rendering engine (webcam, fruits, effects, HUD)
Lines 1300–1400   Blade trail + cursor drawing
Lines 1400–1560   Game state management (startGame, endGame, goHome)
Lines 1560–1650   Event handlers + initialization
```

---

## 🔧 Configuration Reference

Key constants you can tune in the `CFG` object at the top of the script:

```javascript
CFG.SLICE_THRESHOLD    // Min finger speed (px/frame) to register a slice. Default: 9
                       // Lower = more sensitive, Higher = requires faster swipes

CFG.SMOOTH_FAST        // Smoothing alpha when moving fast. Default: 0.55 (0–1)
CFG.SMOOTH_SLOW        // Smoothing alpha when still. Default: 0.30 (0–1)
                       // Higher alpha = more responsive but jittery

CFG.WEBCAM_OPACITY     // How visible the camera feed is. Default: 0.55 (0–1)

CFG.LIVES_START        // Missed fruit lives. Default: 3
CFG.BOMBS_MAX          // Bomb strikes before game over. Default: 3

CFG.GRAVITY            // Downward acceleration per frame. Default: 0.42

// Per-fruit rarity (controls spawn frequency)
// All rarities sum to ~1.0; lower = rarer
CFG.FRUITS[6].rarity   // Strawberry rarity. Default: 0.06 (rarest)
```

---

## 🤝 Contributing

Contributions are welcome! Here are some ideas for improvements:

**Gameplay**
- [ ] Online multiplayer (WebRTC — two players, split screen)
- [ ] Two-hand mode (both index fingers tracked simultaneously)
- [ ] Special fruit effects (freeze, score multiplier, extra life)
- [ ] Boss wave mechanics at score milestones

**Technical**
- [ ] Offline mode (Service Worker to cache MediaPipe model locally)
- [ ] Mobile-optimized UI with touch fallback when no camera
- [ ] Configurable difficulty presets (Easy/Normal/Hard)
- [ ] Replay system using recorded landmark data

**How to contribute:**

```bash
# 1. Fork the repository on GitHub
# 2. Clone your fork
git clone https://github.com/YOUR_USERNAME/fruit-ninja-cv.git

# 3. Make your changes in index.html
# 4. Test in Chrome with a local server
python -m http.server 8080

# 5. Commit and push
git add index.html
git commit -m "feat: describe your change"
git push origin main

# 6. Open a Pull Request on GitHub
```

Please keep the single-file constraint. All changes should remain in `index.html` with no external assets or build steps required.

---

## 📜 License

```
MIT License

Copyright (c) 2025

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 🙏 Acknowledgements

- [**Google MediaPipe**](https://mediapipe.dev/) — for the open-source hand landmark detection model that makes this possible
- [**Fruit Ninja**](https://www.halfbrick.com/) by Halfbrick Studios — the original game concept this project is inspired by (this is a fan/educational project)
- [**Web Audio API**](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) — Mozilla MDN documentation was invaluable for the procedural audio engine
- [**HTML5 Canvas 2D**](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API) — all game rendering without any 2D/3D libraries

---

<div align="center">

**Built with ☝️ fingers, 🎨 canvas, and 🎵 pure math**

*No images. No audio files. No frameworks. Just one HTML file and a webcam.*

⭐ **Star this repo if you had fun playing!** ⭐

</div>