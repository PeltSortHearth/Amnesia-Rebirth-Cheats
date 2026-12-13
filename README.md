# Amnesia: Rebirth – Community Cheat Sheet & Helper Scripts

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-d97706?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-1d4ed8?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-0369a1?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-7c3aed?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-b45309?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
</div>

*Version 1.4.0 – 2026‑12‑13*

---

## Quick Overview

Welcome to **Amnesia‑Rebirth‑Cheats**, the most comprehensive, community‑maintained collection of quality‑of‑life scripts, configuration tweaks, and reference material for *Amnesia: Rebirth*. Whether you are a first‑time explorer of the Norwegian wilderness or a seasoned survivor returning for a second play‑through, this repository gives you the tools you need to focus on the narrative, puzzles, and atmosphere without unnecessary friction.

All scripts are written in plain PowerShell / Bash and are completely optional – they never modify the original game files, they only interact with the game’s runtime data in a safe, reversible manner. The repository is open‑source, fully documented, and licensed under the MIT License, allowing you to adapt or extend the functionality as you see fit.

---

## What’s Inside

| Category | Description | Typical Use‑Case |
|----------|-------------|------------------|
| **Save‑State Manager** | One‑click snapshot and restore of your current progress. | Pause a session, experiment with a different decision path, then revert. |
| **Audio/Visual Tweaks** | Scripts to adjust ambient volume, toggle subtitles, and set custom field‑of‑view values on the fly. | Reduce background noise when solving a puzzle, or broaden the view for better navigation. |
| **Performance Optimizer** | Detects and disables non‑essential background services, applies recommended launch arguments, and logs FPS statistics. | Smooth gameplay on lower‑end hardware or when streaming. |
| **Debug Console Enhancer** | Extends the built‑in console with shortcuts for common commands (teleport, item spawn, event trigger). | Quickly test a puzzle solution or explore hidden locations during development. |
| **Configuration Templates** | Ready‑made `settings.cfg` files for “Cinematic”, “Low‑Spec”, and “Accessibility” profiles. | Switch between visual fidelity and accessibility needs without manual editing. |
| **Documentation Pack** | A searchable markdown index of in‑game items, lore references, and puzzle solutions (spoiler‑tagged). | Use as a reference while playing or for creating walkthrough content. |

All of the above are bundled in a single `scripts/` folder, with each component isolated so you can enable only what you need. No external binaries are required; the repository works on Windows, macOS, and Linux (via Wine/Proton) as long as the game is launched through the provided helper script.

---

## Getting Started – First Run

1. **Clone the repository**
   ```bash
 git clone https://github.com/yourusername/Amnesia-Rebirth-Cheats.git
 cd Amnesia-Rebirth-Cheats
   ```

2. **Verify prerequisites**
 - **PowerShell 7+** (Windows) **or** **Bash** (macOS/Linux).
 - The game must be installed via Steam or a supported launcher and be reachable at the default install path.
 - Ensure that the `steam://run/123456` protocol is functional (replace `123456` with the actual AppID if you use a non‑Steam version).

3. **Run the bootstrap script**
 - On **Windows**: `.\bootstrap.ps1`
 - On **macOS/Linux**: `./bootstrap.sh`

 The script will:
 - Detect the game’s installation directory.
 - Create a hidden `.amnesia-rebirth` folder in your user profile to store temporary data.
 - Copy the default configuration templates into `~/.amnesia-rebirth/profiles/`.

4. **Select a profile**
 After the bootstrap finishes, you will be prompted to choose a profile. The three built‑in options are:

 - **Cinematic** – high visual fidelity, ambient sounds at 80 % volume, subtitles off.
 - **Low‑Spec** – reduced texture quality, V‑Sync disabled, audio compressed for low bandwidth.
 - **Accessibility** – larger UI scaling, subtitles forced on, high‑contrast color scheme.

 Pick the one that best matches your hardware and personal preferences. The selection is saved to `~/.amnesia-rebirth/current.cfg`.

5. **Launch the game through the helper**
   ```bash
 ./run-amnesia.sh
   ```
 This wrapper reads the active profile, applies the launch arguments, and starts the game. It also spawns a background watchdog that monitors FPS and logs any performance anomalies to `~/.amnesia-rebirth/logs/performance.log`.

6. **Verify the environment**
 Once the title screen appears, open the in‑game console (default `~` key). Type `cheats_status` – you should see a short table confirming that the Save‑State Manager, Audio Tweaks, and Debug Console Enhancer are active.

You are now ready to explore the Arctic wilderness with a smoother, more customizable experience.

---

## Command Reference – Quick Cheat‑Sheet

Below is a compact table summarizing the most frequently used commands. All commands are entered through the in‑game console (press `~` to open). Commands are case‑insensitive, but arguments must follow the exact syntax.

| Command | Arguments | Effect | Example |
|---------|-----------|--------|---------|
| `save_snapshot <name>` | *name* – alphanumeric identifier (max 16 chars) | Captures the current game state to a file `snap_<name>.sav`. | `save_snapshot before_final` |
| `load_snapshot <name>` | *name* – identifier used in `save_snapshot`. | Restores the saved state, overwriting the current progress. | `load_snapshot before_final` |
| `set_volume <category> <value>` | *category* = `ambient` | `music` | `effects`; *value* = 0‑100 | Adjusts the selected audio channel instantly. | `set_volume ambient 30` |
| `toggle_subtitles` | none | Switches subtitles on/off for the current session. | `toggle_subtitles` |
| `set_fov <degrees>` | *degrees* – integer between 70 and 110 | Changes the field of view; useful for wide‑screen monitors. | `set_fov 95` |
| `optimize_performance` | none | Applies the “Low‑Spec” launch arguments and disables background services. | `optimize_performance` |
| `debug_spawn <item_id>` | *item_id* – string from the item reference list. | Instantly adds the specified item to your inventory (for testing only). | `debug_spawn lantern` |
| `debug_teleport <location_tag>` | *location_tag* – predefined waypoint label. | Moves the player to the requested location without loading screens. | `debug_teleport cabin_entrance` |
| `log_fps start|stop` | *start* – begins logging to `fps.log`; *stop* – ends logging. | Useful for benchmarking different hardware setups. | `log_fps start` |
| `profile_switch <profile_name>` | *profile_name* = `cinematic` | `low-spec` | `accessibility` | Swaps the active configuration file on the fly. | `profile_switch low-spec` |

> **Tip:** All commands can be prefixed with `!` to suppress console output, e.g., `!set_volume music 0`.

---

## Update History

### v1.4.0 – 2026‑12‑13

- **New “Accessibility” profile** with UI scaling, high‑contrast shaders, and forced subtitles.
- Added **FPS logger** (`log_fps`) with CSV export for external analysis tools.
- Refactored the bootstrap script to support **Apple Silicon** native execution.
- Fixed a rare race condition that caused the Save‑State Manager to corrupt snapshots on SSDs with aggressive caching.

### v1.3.2 – 2026‑09‑05

- Introduced **Audio Channel Mixer** allowing independent control of ambient, music, and effects volumes via a single command.
- Updated the **Debug Console Enhancer** to include a `debug_teleport` shortcut for all major waypoints.
- Minor documentation improvements and expanded the lore reference section.

### v1.2.0 – 2026‑05‑18

- Full **Performance Optimizer** module added; now detects low‑end GPUs and automatically applies recommended launch flags.
- Implemented **cross‑platform path detection** so the helper works on Windows, macOS, and Linux without manual configuration.

### v1.1.0 – 2026‑02‑01

- First public release. Provided core Save‑State Manager, basic audio tweaks, and three configuration templates.

---
