# Balatro‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-65a30d?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-9333ea?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-0891b2?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-2563eb?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-ea580c?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
</div>

*Empowering players with transparent, community‑driven utilities for the Balatro card‑gaming experience.*

---

## 🎯 Design Goals

Balatro‑Cheats was conceived with a clear set of principles that guide every line of code and every contribution decision. These goals are not just a checklist—they shape the architecture, documentation, and user experience of the entire project.

| Goal | Why it matters | How we achieve it |
|------|----------------|-------------------|
| **Clarity** | Users should instantly understand what each tool does and how to enable it. | All commands, settings, and UI elements are named descriptively, with inline comments and a comprehensive manual. |
| **Modularity** | Players often want only a subset of features. | The repository is split into independent modules that can be loaded or unloaded without side‑effects. |
| **Safety** | The utilities must never corrupt a player’s save data or alter the core game binaries. | Every operation works on in‑memory data structures or on sandboxed configuration files. |
| **Cross‑Platform Compatibility** | Balatro runs on Windows, macOS, and Linux; the cheats must follow suit. | The codebase uses only portable Lua and standard libraries that exist on all supported platforms. |
| **Extensibility** | The community thrives on creativity; new helpers should be easy to add. | A well‑defined plugin API, clear hook points, and an example template are provided. |
| **Transparency** | Players deserve to know exactly what the utilities are doing. | All logic is open‑source, with exhaustive unit tests and a continuous‑integration pipeline that validates behavior on every commit. |

These goals are revisited regularly during development sprints, and any deviation must be justified in the issue tracker before merging.

---

## 📂 Project Layout

Below is a high‑level view of the repository’s structure. The tree is intentionally shallow to keep navigation simple for newcomers and seasoned contributors alike.

```
Balatro-Cheats/
├─ .github/ # CI workflows, issue templates, contribution guidelines
│ ├─ workflows/
│ │ └─ ci.yml # Runs tests on Windows/macOS/Linux
│ └─ ISSUE_TEMPLATE/
│ └─ bug_report.md
│
├─ docs/ # Human‑readable documentation
│ ├─ design.md # In‑depth discussion of architecture decisions
│ ├─ usage.md # Step‑by‑step guide for end users
│ └─ plugin_guide.md # How to write your own module
│
├─ src/ # Core source files (Lua)
│ ├─ core/ # Engine that interacts with Balatro
│ │ ├─ init.lua
│ │ └─ api.lua
│ ├─ plugins/ # Built‑in feature modules
│ │ ├─ deck_optimizer/
│ │ │ ├─ manifest.lua
│ │ │ └─ logic.lua
│ │ ├─ hand_analyzer/
│ │ │ ├─ manifest.lua
│ │ │ └─ logic.lua
│ │ └─ ui_enhancer/
│ │ ├─ manifest.lua
│ │ └─ logic.lua
│ └─ utils/ # Helper libraries used across plugins
│ ├─ logger.lua
│ └─ json.lua
│
├─ tests/ # Automated test suite
│ ├─ core/
│ │ └─ test_api.lua
│ └─ plugins/
│ ├─ test_deck_optimizer.lua
│ └─ test_hand_analyzer.lua
│
├─ .gitignore
├─ LICENSE # MIT License (see section below)
└─ README.md # This file
```

*Key points*

* **`src/core`** contains the thin abstraction layer that talks to Balatro’s runtime. It never writes to the game’s saved files.
* **`src/plugins`** holds the default set of utilities. Each plugin ships with a `manifest.lua` that declares its name, version, dependencies, and a short description.
* **`src/utils`** offers reusable components such as a logger that respects the user’s verbosity setting.
* **`tests`** mirrors the source hierarchy, making it trivial to locate the relevant test for any piece of functionality.

---

## ⚙️ How It Works

Balatro‑Cheats operates as a **runtime extension** that injects Lua scripts into the game’s sandboxed environment. The process can be broken down into three distinct phases:

### 1. Initialization

When the user launches Balatro with the `--enable-cheats` flag, the game’s startup routine scans a configurable directory (by default `~/.balatro/cheats/`). It loads `src/core/init.lua`, which performs the following actions:

| Action | Description |
|--------|-------------|
| **Configuration loading** | Reads `config.json` (or falls back to defaults). The file controls which plugins are active, logging levels, and UI preferences. |
| **Plugin discovery** | Iterates over every sub‑folder in `src/plugins`. For each folder that contains a valid `manifest.lua`, the core registers the plugin’s entry points. |
| **Safety checks** | Verifies that no plugin tries to access forbidden APIs (e.g., file system writes outside the designated config directory). The check is performed by a static analyser that runs during CI and at runtime. |

### 2. Hook Registration

Each plugin declares a set of **hooks**—named callbacks that the core will invoke at precise moments in the game loop. Common hook names include:

* `on_game_start` – called once when a new match begins.
* `on_turn_begin` – executed before the player draws a card.
* `on_hand_evaluated` – triggered after the game calculates the value of the current hand.
* `on_ui_render` – allows a plugin to draw additional widgets on the screen.

When the core loads a plugin, it reads the `manifest.lua` to obtain the list of hooks and then calls the corresponding functions from the plugin’s `logic.lua`. Because hooks are pure functions that receive only read‑only snapshots of the game state, they cannot unintentionally corrupt the underlying data.

### 3. Execution & Feedback

During normal gameplay, the core forwards the relevant state objects to each registered hook. Plugins may:

* **Analyze** the hand and output suggestions to the console or a small overlay.
* **Re‑order** a deck in memory before the next draw, respecting the “no‑save‑file‑modification” rule.
* **Highlight** cards that meet user‑defined criteria (e.g., high‑value combos).

All output is routed through the central logger (`src/utils/logger.lua`). Users can control verbosity via the `config.json` field `log_level` (`error`, `warn`, `info`, `debug`). When `debug` is enabled, the logger also timestamps each entry and includes a short stack trace for easier troubleshooting.

### Data Flow Diagram (simplified)

```
[Game Engine] ──► (exposes read‑only API) ──► [Balatro‑Cheats Core]
      ▲                                         │
      │                                         ▼
 (Hooks) ◄─────► [Plugin Logic] ◄─────► [User Config]
```

The diagram emphasizes that **data always flows outward** from the engine to the utilities; there is no path that writes back into the engine’s persistent storage.

---
