<p align="center"><sub><a href="#tabs">Tabs</a> — <a href="#spec">Spec</a> — <a href="#run">Running it</a> — <a href="#words">Keywords</a></sub></p>

<h1>Rimworld Menu Cheatz</h1>

[![Download Rimworld Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

**Economy, colony and map layers — the numbers that decide a campaign.**

A menu for Rimworld: economy tracking, colony or empire statistics, map overlays and quality-of-life controls, with a tab per system instead of one long list.

<a id="spec"></a>
## Spec

| | |
|---|---|
| Build | menu for a strategy game |
| Target | Rimworld on Windows 10 / 11, 64-bit |
| Architecture | External menu — game process not modified |
| Executable | `Menu.exe` |
| Config | plain text in `config/` |
| Tabs | four, eight options each |
| Edition | 2026 |
| Status | Concept build |

Strategy games hide their state across a dozen screens. Whether a colony is actually stable, or whether an empire's economy is one war away from collapse, is a calculation the interface never quite performs for you. The menu aggregates it in one place and lets you change one variable to see what happens.

<a id="tabs"></a>
## Menu tabs

<details>
<summary><b>👁️ Vision & info</b> — 8 options</summary>

- Distance markers in metres with a configurable cap
- Box thickness, fill opacity and distance fade controls
- Player boxes with health and armour bars
- Skeleton distance scaling for long-range readability
- Glow outline as an alternative to boxes
- Minimal mode — two colours, boxes only, one hotkey
- Per-element toggles — every marker is its own switch
- Skeleton rendering with joint points

</details>

<details>
<summary><b>🧰 Trainer controls</b> — 8 options</summary>

- Freeze AI with a radius limit
- God mode toggle with a damage-type breakdown
- Currency and resource editing
- Unlock helper for abilities and perks
- Teleport to map marker
- One-hit kill with a per-weapon toggle
- Infinite health, stamina and focus as separate switches
- Infinite ammo with a reserve-carryover option

</details>

<details>
<summary><b>📊 Empire & colony</b> — 8 options</summary>

- Population and happiness breakdown
- Threat and raid warnings
- Per-empire profile slots
- Map resource overlay
- Resource income and drain readout
- Diplomacy and relation tracker
- Production queue and bottleneck view
- Research progress summary

</details>

<details>
<summary><b>🎛️ Menu & profiles</b> — 8 options</summary>

- Menu opened with one key, no injection dialog
- Log viewer with severity filtering
- Portable folder layout — move it, back it up, delete it
- Config export and import as a single file
- Automatic config backup before every update
- Font size and language hints for non-English Windows
- Log rotation so long sessions stay readable
- Plain-text config files you can diff and back up

</details>

## What changed in 2026

- Menu rebuilt as a single external process — the game is read, never patched
- Tabs replaced the old flat list, with a search field across every module
- Profiles now store the whole layout instead of one tab's values
- Config split into plain-text files beside the launcher
- Panic key rebound to a single press with a full reset of every tab

<a id="run"></a>
## Running it

```text
1. Use the Download for PC button at the top of this page
2. Extract outside Program Files — the menu writes to its own config
3. Right-click Menu.exe → Run as Administrator
4. Start Rimworld and load into a practice or offline session
5. Press the menu key, enable one tab, then save the profile
```

Extract outside Program Files, launch `Menu.exe` as Administrator, start the game, press the menu key, enable one tab at a time. Save the profile once it feels right — that is what makes the next session instant.

## Files

```text
rimworld-menu-cheatz/
├── Menu.exe               # overlay host, external to the game
├── config/                # aim.ini, vision.ini, keys.ini
├── profiles/              # one file per playstyle
├── logs/                  # rotating, severity-filtered
└── media/                 # screenshots and captures
```

## Needs

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 |
      | RAM | 16 GB | 32 GB |
      | GPU | GTX 1660 Super / RX 5600 XT | RTX 3070 / RX 6800 XT |

## If it misbehaves

- **Menu does not open** → run as Administrator, check antivirus exclusions.
- **Overlay invisible** → start the menu before the game window exists.
- **Frames drop** → lower vision draw distance, disable skeletons.
- **Keys dead** → keep the game focused, check the hotkey editor for conflicts.
- **Settings lost** → the folder is read-only; move it somewhere you own.

<a id="words"></a>
## Keywords

rimworld menu cheatz, rimworld menu cheats, rimworld cheat menu, rimworld mod menu, rimworld menu, rimworld cheats, rimworld hacks, rimworld cheat panel, rimworld cheat download, rimworld menu download 2026, rimworld cheats 2026, rimworld trainer, rimworld trainer download, rimworld resource editor, rimworld resource editor download, rimworld population helper

rimworld population helper download, rimworld map overlay, rimworld map overlay download, rimworld research helper, rimworld research helper download, rimworld economy tracker, rimworld economy tracker download, rimworld esp, rimworld esp download, rimworld mod menu download, rimworld cheat panel download, rimworld external tool, rimworld external tool download, rimworld instant build, rimworld instant build download, rimworld cheat features

rimworld menu tabs, rimworld cheat overlay, rimworld external overlay, rimworld cheat config, rimworld cheat profile, rimworld menu settings, rimworld cheat guide, rimworld cheat setup, rimworld cheat tutorial, rimworld cheat not working, rimworld cheat update, rimworld cheat reddit, rimworld cheat github, rimworld cheat working, rimworld menu cheatz download, rimworld best cheats

rimworld cheat pc, rimworld cheat windows 10, rimworld cheat windows 11, rimworld cheat system requirements

[![Download Rimworld Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

<sub>Rimworld Menu Cheatz · 2026</sub>
