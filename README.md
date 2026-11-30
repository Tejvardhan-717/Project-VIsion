[README.md](https://github.com/user-attachments/files/35584743/README.md)
<p align="center">
  <img src="docs/intro.png" alt="VIsion" width="720" />
</p>

<h1 align="center">VIsion</h1>
<p align="center"><b>A console-style game launcher for Windows, built for XBOX games on PC — and built to run on modest hardware.</b></p>

<h2 align="center">🔥 PLAYABLE ON A LOW-SPEC LAPTOP 🔥</h2>
<h3 align="center">6 GB laptop GPU · 16 GB RAM · mid-range laptop CPU</h3>
<h3 align="center">15–20 FPS indoors · 10–15 FPS outdoors — natively</h3>
<h3 align="center">⚡ ~30–40 FPS indoors · ~20–30 FPS outdoors with frame generation ⚡</h3>

---

> **You need your own copy of the game.** VIsion does not include, download or share any game files.
> It points at a game folder you already have and starts it with the bundled **VIsion Engine**.
> **Your game folder is never changed** — VIsion only reads it.

## Contents

- [Performance](#performance)
- [Features](#features)
- [Install](#install)
- [First start](#first-start)
- [Settings](#settings)
- [Shader warm-up](#shader-warm-up)
- [Where things are stored](#where-things-are-stored)
- [Build from source](#build-from-source)
- [Project layout](#project-layout)
- [Third-party components](#third-party-components)
- [FAQ](#faq)

---

## Performance

Measured on the developer's laptop:

| | |
|---|---|
| **CPU** | Intel Core i5-13420H (8 cores / 12 threads, laptop) |
| **GPU** | NVIDIA GeForce RTX 4050 Laptop GPU, **6 GB** VRAM |
| **RAM** | **16 GB** |
| **OS** | Windows 11 |
| **Driver** | NVIDIA 621.40 |
| **Engine profile** | Series S profile, DLSS on |

| Scene | Native | With frame generation (2x) |
|---|---|---|
| **Indoors** | **15–20 FPS** | **~30–40 FPS shown** |
| **Outdoors** | **10–15 FPS** | **~20–30 FPS shown** |

**What frame generation does and doesn't do:** it roughly doubles the frames you *see*, so motion looks
smoother, but the game still *reacts* at the native rate. If input feels sluggish, turn it off.

**Tips for low-end PCs**

- **Use the Series S profile** (Settings → Runner). It renders at 1280×720 inside and is the best fit for 6 GB cards.
- **Run the shader warm-up once** (Home → *Warm up shaders*). It removes most stutter from shaders compiling mid-game.
- **DLSS Performance** gives the most headroom. Frame generation 2x makes motion look smoother.
- **Let VIsion close when the game starts** (the default). After a real launch VIsion exits completely, so it uses
  **0 MB RAM, 0% CPU and 0% GPU** while you play.
- **The first starts are slower.** The engine translates shaders and the driver builds pipelines, and each run
  gets smoother over the first two or three.

---

## Features

**Launcher**

- **Console-style home screen**: a tile row with the game's own cover art, a full-screen background,
  a big title and a Play button. Keyboard and controller navigation throughout (arrows / D-pad / stick,
  Enter / A, Esc / B, S / Menu).
- **Vice theme**: a sunset palette, condensed titles and neon focus, with calmer single-colour themes as well.
- **Cinematic touches**: an intro, a cover that flies into the launch card, a now-playing card, and a 3D tilt on the cover.
  A **Reduced motion** option turns all of it off.
- **Game music**: pick an audio file **you own**; it loops while the game's cover is selected.
- **Game info drawer** with folder, publisher, entry point and runner details.

**Running the game**

- **One-click Play** through the bundled **VIsion Engine**.
- **Engine options in Settings**: Series S / Series X profile, DLSS (Off / Quality / Balanced / Performance),
  a frame cap (30 / 60 / none) and frame generation (Off / 2x).
- **Safe launch**: the engine is watched for a few seconds, and if it exits straight away you see why
  (with the log) instead of a silent failure.
- **Launch logs** are written for every start (Settings → Runner → *Launch logs*).

**Lightweight**

- **3.4 MB launcher**: Rust + the system WebView2, with no Electron.
- **Resting on Home: about 0.05 CPU cores.** No animation runs at rest, and particles stop after 15 s without input.
- **Minimised: everything pauses** (animations, particles and music).
- **During play: VIsion has exited**, so it uses nothing.

---

## Install

1. Download **`VIsion-Setup.exe`** from Releases.
2. Run it. It installs **for your Windows user only, with no admin rights needed**, to
   `%LOCALAPPDATA%\Programs\VIsion`, and adds Start menu and desktop shortcuts and an *Apps & features* entry.
3. Start **VIsion**.

**Requirements:** Windows 10/11 64-bit · WebView2 runtime (built into Windows 11) · an NVIDIA RTX card for DLSS and
frame generation · your own game files.

**Uninstall:** *Apps & features → VIsion → Uninstall*, or `Uninstall VIsion.exe` in the install folder.
Your settings are kept unless you tick *Also remove my VIsion settings*.

Silent install / uninstall (for scripts):

```powershell
VIsion-Setup.exe --silent [--dir "D:\Apps\VIsion"] [--no-shortcuts] [--no-registry]
"Uninstall VIsion.exe" --silent [--keep-settings]
```

## First start

1. **Setup** asks for your game folder (the one that contains `game_scarlett_master.exe`).
   Click **Browse…** or paste a path, and VIsion checks it and shows what it found.
2. **Home** shows the game. Press **Warm up shaders** once (recommended), then **Play**.

## Settings

| Section | What's there |
|---|---|
| **Appearance** | Theme, animated or plain background, interface size |
| **Motion** | Follow Windows / Reduced / Full |
| **Sound** | Game music file, music volume, a sound when a game is added |
| **Startup** | Window mode, check the game folder on launch, start with Play selected, **close VIsion when the game starts** |
| **Game folder** | Change or forget the folder |
| **Runner** | VIsion Engine / Demo, engine program, profile, DLSS, frame cap, frame generation, **shader warm-up**, launch logs |
| **About** | Settings file, version, licences |

## Shader warm-up

**Translates every shader and pre-builds the graphics pipelines before you play, so the game doesn't stop to compile them.**

- **Home → Warm up shaders**, or Settings → Runner → *Warm up now*.
- **Warm up before playing** (on by default) runs it before each Play. It skips finished work, so later runs are short.
- **Stop** at any time and it resumes where it left off next time. *Skip & play* starts the game straight away.
- Run it again after updating VIsion or your graphics driver.

## Where things are stored

| What | Where |
|---|---|
| VIsion program and engine | `%LOCALAPPDATA%\Programs\VIsion` |
| Settings (game folder path, theme, music path, engine options) | `%APPDATA%\VIsion\settings.json` |
| Launch and warm-up logs (last 10) | `%LOCALAPPDATA%\VIsion\logs` |
| Engine caches and saves | written by the engine under your user profile |
| **Your game folder** | **read only, never written** |

---

## Build from source

Requirements: Rust (stable, MSVC toolchain) and the WebView2 runtime. The UI is plain HTML/CSS/JS, so no Node build is needed.

```powershell
cd src-tauri
cargo test                 # 26 unit tests
cargo build --release      # -> src-tauri\target\release\vision.exe
```

Build the installer (bundles the launcher, the engine, and the engine's licence and source):

```powershell
powershell -ExecutionPolicy Bypass -File tools\make-installer.ps1 -Engine <path to the engine exe> -EngineRepo <path to its source checkout>
# -> dist\VIsion-Setup.exe
```

Regenerate the app icon: `powershell -File tools\make-icon.ps1`.

## Project layout

```
src-tauri/            the launcher (Rust, Tauri 2)
  src/lib.rs          commands: settings, game folder, art, music, play, warm-up, idle detection
  src/runner.rs       GameRunner trait: DemoRunner + EngineRunner (detached launch, logs, early-exit check)
  src/warm.rs         shader/pipeline warm-up with live progress
  src/library.rs      read-only game folder validation, manifest and cover art
  src/settings.rs     settings schema, migration, sanitising
ui/                   launcher UI (HTML/CSS/JS)
installer/            VIsion Setup (Rust, Tauri 2): install / uninstall / silent mode
installer-ui/         installer UI
tools/                make-installer.ps1, make-icon.ps1
docs/                 images for this README
```

## Third-party components

- The **VIsion Engine** bundled by the installer is a build of a GPL-3.0 project. Its licence, notices and complete
  corresponding source are installed alongside it in `engine\` (`LICENSE-GPL-3.0.txt`, `README-ENGINE.txt`,
  `VIsionEngine-source.zip`).
- `engine\D3D12\D3D12Core.dll` is Microsoft's DirectX 12 Agility SDK runtime, redistributed under Microsoft's licence.
- The launcher uses Tauri, serde and rfd (MIT / Apache-2.0).
- Game names, artwork and trademarks belong to their owners. VIsion shows the artwork that ships inside **your**
  game folder and does not redistribute it.

## FAQ

**Does VIsion include the game?**
No. You need your own copy. VIsion only reads the folder you choose.

**Will it run on my PC?**
If you have a 6 GB RTX laptop GPU and 16 GB of RAM, you're in the range shown above. Lower cards may run with the
Series S profile, DLSS Performance and a 30 FPS cap, but they haven't been measured.

**Why is the first start slow or stuttery?**
Shaders are being translated and pipelines built. Run *Warm up shaders* once, and each start gets smoother.

**Does VIsion slow the game down?**
No. With the default setting it closes itself as soon as the game is running.

**Where do I report a problem?**
Open an issue and attach the newest log from `%LOCALAPPDATA%\VIsion\logs`.
