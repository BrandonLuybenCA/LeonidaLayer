# LeonidaLayer

[![License: GPL-3.0-or-later](https://img.shields.io/badge/license-GPL--3.0--or--later-blue.svg)](LICENSE)

**LeonidaLayer** is an optimized fork of [LarpCity](https://github.com/larpcity/larp) (`larp`) — a compatibility layer that runs an Xbox Series title natively on Windows from files the user supplies. Same base, same goal, one difference: this fork exists to make it **faster**.

**This repository contains no game files, code or assets.** You need your own copy of the game. It is not affiliated with or endorsed by the game's developer or publisher.

---

## What this fork is for

LarpCity already works. LeonidaLayer focuses on the three things that cost the most while playing:

1. **Shader compilation** — the first-launch compile stutter. Better caching, fewer recompiles, faster warm starts.
2. **Memory** — a lower RAM / VRAM footprint, so it runs well on more machines.
3. **Load times** — faster startup and less hitching while the game streams.

**Status: early days.** The fork is fresh and the optimization work is starting now. This is not a finished product yet — if you want to play today, use [LarpCity's releases](https://github.com/larpcity/larp/releases/latest). LeonidaLayer's own releases will land here as the work lands.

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

**B. Use a LarpCity release as the base**

Download the **FULL** zip from [LarpCity's latest release](https://github.com/larpcity/larp/releases/latest), extract it, run `configure.cmd` once (point it at your own game folder), then `series-s.cmd` (8–12 GB VRAM) or `series-x.cmd` (16 GB+ VRAM). **Wait for the shader compilation counter at the top of the window to reach 100%** — input is held until compilation finishes.

---

## Documentation Hub

The docs from upstream still apply — same layer, same setup:

| Guide | What It Covers |
|---|---|
| **[Releases — Which One Do I Download?](docs/releases.md)** | Stable vs AMD channels, FULL vs UPDATE zips, verifying SHA-256 |
| **[Setup, Quick Start & Save Migration](docs/setup-and-quickstart.md)** | Required `Larp\` folder structure, `nv-profile`, VRAM presets (`series-s` vs `series-x`), save transfers |
| **[Troubleshooting, Exit Codes & Crash Offsets](docs/troubleshooting-and-crashes.md)** | Instant fixes for `-2005270523`, `-1073741819`, `-1073740791`, `-2147483645` |
| **[Controls, Mouse & Keyboard, DualSense & Mods](docs/controls-and-input.md)** | Raw Input mouse capture, default PC keys, `controls.example.ini`, native DualSense, `mods\` loader |
| **[Community FAQ (Q&A)](docs/faq.md)** | Why RAM/FPS is better (UMA), Ray Tracing & resolution defaults, 5–10 min 8 GB crash fix, building from source |
| **[CLI & Environment Variables Reference](docs/environment-variables.md)** | Every `larp.exe` command and `LARP_*` environment switch |

---

## Fast Self-Diagnosis (Most Common Issues)

*(Full details in **[docs/troubleshooting-and-crashes.md](docs/troubleshooting-and-crashes.md)**.)*

| Symptom / Error | Cause & Fix |
|---|---|
| **`exit -2005270523`** (`0x887A0005` after loading screen) | **GPU Device Removed.** On NVIDIA, run `larp.exe nv-profile --mb 2048` (or `1024`) from **Admin PowerShell**. On 8–12 GB cards, use `series-s.cmd` and set `stream_budget = 2500` in `options.ini`. |
| **`exit -1073741819`** (`0xC0000005` on **AMD RX 9060 XT / 9070 / 9070 XT**) | If the fault is in **`amdxc64.dll`** during shader compilation, update to the newest **Windows AMD** package from the **AMD Radeon [Test]** pre-release and clear `Larp\cache` before relaunching. |
| **`exit -1073740791`** (`WaterTarget: no host copy`) | **Wrong GPU or out of VRAM.** Force `Larp\bin\larp.exe` to **High Performance** in Windows Graphics Settings, launch `series-s.cmd`, set `stream_budget = 2000` in `options.ini`. |
| **`exit -2147483645`** (`+0x3e42541` after title screen) | **Missing texture DB file.** Verify `<game_dir>\data\ttdb\graphics\ttdb_graphics.ttpf` (`34,411,776` bytes) exists. |
| **Keyboard / Mouse / Controller doesn't respond at startup** | Wait for the pipeline compilation bar at the top of the screen to finish! For DualSense/controllers, also **close Steam and DS4Windows** so they don't hijack the controller. |

---

## Reporting Bugs

```powershell
& "C:\path\to\Larp\bin\larp.exe" zip-logs
```

Attach the generated `Larp\logs\larp-logs-*.zip` along with your GPU, driver version, CPU, RAM, and launcher (`series-s` / `series-x`) in **[GitHub Issues](https://github.com/BrandonLuybenCA/LeonidaLayer/issues)**. Upstream LarpCity discussion and help live at [larpcity/larp](https://github.com/larpcity/larp/discussions).

---

## What LeonidaLayer Changes (Roadmap)

- [ ] **Shader cache v2** — persistent cache that survives between runs, fewer recompiles on warm starts.
- [ ] **Memory trim** — cut idle RAM/VRAM use so lower-spec machines hold up better.
- [ ] **Faster startup** — less work before the first frame.
- [ ] **Keep upstream in sync** — pull LarpCity fixes in regularly so this fork never goes stale.

Progress will be tracked in Issues as each piece lands.

---

## Credits & License

- **Upstream:** [LarpCity](https://github.com/larpcity/larp) (`larp`), a modified version of [VIctory](https://github.com/Marvisak/VIctory), built on CNF's original `larp` (`1c2a608`, preserved on the `stock-original` branch).
- **This fork:** LeonidaLayer — same GPL-3.0-or-later license, same "no game files" rule.
- The program and its files still use the upstream `larp.exe`, `Larp\` folder, `settings.ini` and `LARP_*` variable names for now — a rename of those is planned, not done.

**License:** GPL-3.0-or-later. See [LICENSE](LICENSE).
