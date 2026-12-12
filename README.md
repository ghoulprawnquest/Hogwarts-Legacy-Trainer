# Hogwarts Legacy Trainer

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-ea580c?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-b45309?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-4f46e5?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-16a34a?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-1d4ed8?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

*Version: 1.0.0*

---

## Overview

Welcome to the **Hogwarts Legacy Trainer** repository – an open‑source, community‑driven project that provides a flexible framework for customizing and extending the gameplay experience of *Hogwarts Legacy*. This repository does **not** contain any copyrighted game files; it only offers a set of scripts, configuration files, and documentation that enable users to modify in‑game parameters in a safe and reversible manner.

The primary goal of this project is to give players the ability to experiment with different game settings, such as character attributes, resource quantities, and event triggers, without altering the core game binaries. By leveraging a modular design and a clear configuration schema, the Trainer can be adapted to a wide variety of use‑cases – from quick testing of new builds to educational demonstrations of game‑state manipulation.

All contributions are welcome, and the project follows a strict code‑of‑conduct that promotes respectful collaboration, transparency, and adherence to the legal terms of the original game’s End‑User License Agreement (EULA).

---

## Key Features

- **Modular Architecture** – The Trainer is built around a plugin system that lets developers add or remove modules without touching the core logic. Each module is isolated, making debugging and future expansion straightforward.
- **Human‑Readable Configuration** – All tunable parameters are stored in YAML files, allowing users to edit values with any text editor. The configuration schema is validated at runtime, providing clear error messages for malformed entries.
- **Live Reload** – Changes made to the configuration files can be applied to a running instance of the game without requiring a restart, thanks to an efficient memory‑mapping and synchronization layer.
- **Cross‑Platform Support** – The Trainer runs on Windows (10/11) and Linux (via Wine) with the same binary distribution, thanks to the use of the Rust programming language and the `winit` crate for low‑level window handling.
- **Extensive Logging** – A built‑in, configurable logger records every interaction with the game’s memory space, making it easy to trace the origin of a change or to audit the sequence of operations.
- **Safety Checks** – Before applying any modification, the Trainer performs sanity checks (range validation, type verification, and checksum comparison) to avoid corrupting the game state.
- **User Interface Options** – Two UI modes are available: a lightweight command‑line interface (CLI) for power users and a simple graphical overlay built with `egui` for those who prefer point‑and‑click interaction.
- **Comprehensive Documentation** – Each module, configuration option, and public API is documented using Rustdoc and rendered automatically on the repository’s GitHub Pages site.
- **Automated Tests** – A suite of unit and integration tests ensures that new contributions do not break existing functionality. Continuous Integration (CI) runs on every pull request to guarantee stability.

---

## Configuration

All configuration files reside in the `config/` directory at the root of the repository. The primary file is `trainer.yaml`, which follows the structure described below.

### Sample `trainer.yaml`

```yaml
# trainer.yaml – Global configuration for Hogwarts Legacy Trainer
general:
 enable_overlay: true # Show or hide the graphical overlay
 log_level: "info" # Options: trace, debug, info, warn, error
 auto_reload: true # Apply changes without restarting the game

player:
 health:
    enabled: true
    base_value: 1000                # Default health points
    max_value: 5000                 # Upper bound enforced by safety checks
 mana:
    enabled: true
    base_value: 250
    max_value: 2000
 experience_multiplier: 2.0 # Multiply all earned XP by this factor

resources:
 gold:
    enabled: true
    base_value: 999999
 craft_materials:
    enabled: true
    types:
      - name: "Phoenix Feather"
        quantity: 999
      - name: "Dragon Heartstring"
        quantity: 999

quests:
 enable_skip: true # Allows instant completion of optional quests
 whitelist:
    - "The Hidden Chamber"
    - "A Tale of Two Wizards"

ui:
 theme: "dark" # Options: light, dark, system
 hotkeys:
    toggle_overlay: "F12"
    reload_config: "Ctrl+R"
```

### Configuration Guidelines

1. **Never edit the binary files** – All modifications should be performed through the YAML files. The Trainer reads these files at startup and, if `auto_reload` is enabled, monitors them for changes.
2. **Maintain proper indentation** – YAML is whitespace‑sensitive. Use two spaces per indentation level to avoid parsing errors.
3. **Respect value limits** – Each parameter includes a documented range. Attempting to set a value outside the allowed range will trigger a validation error and abort the operation.
4. **Version control** – Keep the configuration under version control (e.g., Git) to track changes and revert to a known good state if needed.
5. **Backup** – Before making large adjustments, copy the current configuration to a backup file (e.g., `trainer.yaml.bak`).

---

## Usage Steps

The following steps assume you have already cloned the repository and have a compatible build environment (Rust 1.70+ and Cargo).

### 1. Build the Trainer

```bash
# Clone the repository (if you haven't already)
git clone https://github.com/your-organization/Hogwarts-Legacy-Trainer.git
cd Hogwarts-Legacy-Trainer

# Build in release mode for optimal performance
cargo build --release
```

The compiled binary will be located at `target/release/hogwarts_legacy_trainer`.

### 2. Prepare the Game

- Launch *Hogwarts Legacy* through your preferred platform (Steam, Epic Games, etc.).
- Ensure the game is running in **windowed** or **borderless window** mode; the Trainer requires direct access to the window handle for overlay rendering.

### 3. Start the Trainer

```bash
# From the repository root, run the binary
./target/release/hogwarts_legacy_trainer --config ./config/trainer.yaml
```

You should see a console output confirming successful attachment to the game process and loading of the configuration.

### 4. Verify Operation

- If the overlay is enabled (`enable_overlay: true`), a small HUD will appear in the top‑right corner, displaying current health, mana, and gold values.
- Use the hotkey defined in `ui.hotkeys.toggle_overlay` (default **F12**) to hide or show the overlay.
- Open the command‑line interface by pressing **Ctrl+Shift+T** (default) to view a list of active modules and their status.

### 5. Adjust Settings on the Fly

Edit `config/trainer.yaml` with your preferred values. If `auto_reload` is set to `true`, the Trainer will automatically re‑parse the file and apply the new settings within a few seconds.

```bash
# Example: increase the experience multiplier
sed -i 's/experience_multiplier: 2.0/experience_multiplier: 5.0/' config/trainer.yaml
```

Watch the overlay update instantly, reflecting the new multiplier.

### 6. Shut Down

When you are finished, close the overlay (if visible) and stop the Trainer by pressing **Ctrl+C** in the terminal where it was launched. The game will continue running normally, and all changes made by the Trainer are retained only for the duration of the session.

---
