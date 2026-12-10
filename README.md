# LeonidaLayer

[![License: GPL-3.0-or-later](https://img.shields.io/badge/license-GPL--3.0--or--later-blue.svg)](LICENSE)

**LeonidaLayer** (LLayer) is an optimized Xbox Series compatibility layer for Windows — it runs a title natively from files you supply. This fork exists for one reason: make it **faster**.

**This repository contains no game files, code or assets.** You need your own copy of the game. It is not affiliated with or endorsed by the game's developer or publisher.

---

## What this fork is for

The base layer already works. LeonidaLayer focuses on the three things that cost the most while playing:

1. **Shader compilation** — the first-launch compile stutter. Better caching, fewer recompiles, faster warm starts.
2. **Memory** — a lower RAM / VRAM footprint, so it runs well on more machines.
3. **Load times** — faster startup and less hitching while the game streams.

**Status: early days for this fork.** The upstream project is released — **v1.3.0 is out right now**, grab it to play today. LeonidaLayer has no releases of its own yet; its own releases will land here as the work lands.

---

## What LeonidaLayer has done so far

- **Shader cache v2** — decoded shader translations are memoized in-process, so repeat lookups skip the disk round-trip. Done, CI green.
- **Drop superseded copies** — when the game announces the same memory twice between frames and a later copy fully covers an earlier one, the dead copy is dropped before submission. Done, CI green.
- **Auto texture-drop** — when the card stays over its safe limit for about 1.5 seconds, streamed textures step down a level automatically, and step back up once things calm down. Uses the game's own texture system. Done, CI green.

Honest note: these are verified by unit tests and CI only. No FPS numbers are claimed — there is no game here to measure against. The frame-line counters show the savings when it runs for real.

---

## Quick Start

> **For now:** there are no LeonidaLayer releases yet. Two ways to run it:

**A. Build from source (this repo)**

```sh
git clone https://github.com/BrandonLuybenCA/LeonidaLayer.git
cd LeonidaLayer
cargo build --release
```

Then follow the [setup guide](docs/setup-and-quickstart.md) — point it at your own game folder (containing `game_scarlett_master.exe` and `.rpf` files), then launch via `series-s.cmd` / `series-x.cmd`.

**B. Use the upstream release as the base**

Download the **FULL** zip from the [upstream project's latest release](https://github.com/larpcity/larp/releases/latest) (**v1.3.0**), extract it, run `configure.cmd` once (point it at your own game folder), then `series-s.cmd` (8–12 GB VRAM) or `series-x.cmd` (16 GB+ VRAM). **Wait for the shader compilation counter at the top of the window to reach 100%** — input is held until compilation finishes.

---

## Documentation Hub

| Guide | What It Covers |
|---|---|
| **[Releases — Which One Do I Download?](docs/releases.md)** | Stable vs AMD channels, FULL vs UPDATE zips, verifying SHA-256 |
| **[Setup, Quick Start & Save Migration](docs/setup-and-quickstart.md)** | Required folder structure, VRAM presets (`series-s` vs `series-x`), save transfers |
| **[Troubleshooting, Exit Codes & Crash Offsets](docs/troubleshooting-and-crashes.md)** | Instant fixes for `-2005270523`, `-1073741819`, `-1073740791`, `-2147483645` |
| **[Controls, Mouse & Keyboard, DualSense & Mods](docs/controls-and-input.md)** | Raw Input mouse capture, default PC keys, `controls.example.ini`, native DualSense, `mods\` loader |
| **[Community FAQ (Q&A)](docs/faq.md)** | Why RAM/FPS is better (UMA), Ray Tracing & resolution defaults, 5–10 min 8 GB crash fix, building from source |
| **[CLI & Environment Variables Reference](docs/environment-variables.md)** | Every command and environment switch |

---

## Fast Self-Diagnosis (Most Common Issues)

*(Full details in **[docs/troubleshooting-and-crashes.md](docs/troubleshooting-and-crashes.md)**.)*

| Symptom / Error | Cause & Fix |
|---|---|
| **`exit -2005270523`** (`0x887A0005` after loading screen) | **GPU Device Removed.** On NVIDIA, run the `nv-profile` command with `--mb 2048` (or `1024`) from **Admin PowerShell**. On 8–12 GB cards, use `series-s.cmd` and set `stream_budget = 2500` in `options.ini`. |
| **`exit -1073741819`** (`0xC0000005` on **AMD RX 9060 XT / 9070 / 9070 XT**) | If the fault is in **`amdxc64.dll`** during shader compilation, update to the newest **Windows AMD** package from the **AMD Radeon [Test]** pre-release and clear the cache folder before relaunching. |
| **`exit -1073740791`** (`WaterTarget: no host copy`) | **Wrong GPU or out of VRAM.** Force the program executable to **High Performance** in Windows Graphics Settings, launch `series-s.cmd`, set `stream_budget = 2000` in `options.ini`. |
| **`exit -2147483645`** (`+0x3e42541` after title screen) | **Missing texture DB file.** Verify `<game_dir>\data\ttdb\graphics\ttdb_graphics.ttpf` (`34,411,776` bytes) exists. |
| **Keyboard / Mouse / Controller doesn't respond at startup** | Wait for the pipeline compilation bar at the top of the screen to finish! For DualSense/controllers, also **close Steam and DS4Windows** so they don't hijack the controller. |

---

## Reporting Bugs

Run the built-in `zip-logs` command from the install folder, then attach the generated logs zip along with your GPU, driver version, CPU, RAM, and launcher (`series-s` / `series-x`) in **[GitHub Issues](https://github.com/BrandonLuybenCA/LeonidaLayer/issues)**.

---

## Roadmap

Done:

- [x] **Shader cache v2** — in-process memo for decoded shader translations.
- [x] **Drop superseded copies** — dead per-frame memory copies dropped before submission.
- [x] **Auto texture-drop** — streamed textures step down automatically when the card is over its safe limit, step back up when calm.
- [x] **Faster startup** — the warm manifest survives a per-run input-script path instead of rebuilding all ~83k pipelines.
- [x] **Keep upstream in sync** — merged upstream main with our optimizations kept.

Progress is tracked in Issues as each piece lands.

---

### Quick-Reference Controls & Hotkeys

| Key | Action |
|---|---|
| `F10` | Open in-game Settings, Language & live Controls editor |
| `F7` | Toggle First-Person camera view |
| `Backspace` | Open MFG Unlocker multiplier menu (when the MFG unlocker is enabled) |

### Common Issues & Quick Fixes

- **Game fails to launch (`MSVCP140.dll` / `VCRUNTIME140.dll` missing):** Install the [Visual C++ 2015–2022 x64 Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe).
- **Black 3D screen on NVIDIA (`series-s`):** Ensure the `dlss\` folder is present next to the program executable (or set the upscaler to DLSS with its path configured).
- **Slow cold shader compilation / stutter:** Add a Windows Defender exclusion for your pipeline cache directory, or use the optional Defender cache exclusion `.bat` included in the release.

## Building from Source

Requirements: Windows 10/11 x64, Rust (`stable`), Visual Studio 2022 C++ Build Tools, and Windows 10/11 SDK.

```powershell
cargo test --workspace
cargo build --release
```

The built executable needs the runtime files from a FULL release package (Agility SDK, DLSS/FSR folders). See the [setup guide](docs/setup-and-quickstart.md) for the full runtime setup.

---

## Credits & License

- **Upstream:** the [upstream project](https://github.com/larpcity/larp) this fork is built on, itself a modified version of [VIctory](https://github.com/Marvisak/VIctory), built on CNF's original work (preserved on the `stock-original` branch).
- **This fork:** LeonidaLayer — same GPL-3.0-or-later license, same "no game files" rule.
- The program and its files still use their original upstream names for now — a rename of those is planned, not done.

**License:** GPL-3.0-or-later. See [LICENSE](LICENSE).
