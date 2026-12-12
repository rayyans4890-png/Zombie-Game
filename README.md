# DREADWAVE

> **10 Waves. Two Final Bosses. One Chance to Survive.**

![Unity](https://img.shields.io/badge/Unity-6-black?logo=unity)
![CSharp](https://img.shields.io/badge/Language-C%23-purple)
![Platform](https://img.shields.io/badge/Platform-Windows%20x64-blue)
![Version](https://img.shields.io/badge/Version-1.0-brightgreen)
![HDRP](https://img.shields.io/badge/Graphics-HDRP-orange)
![Genre](https://img.shields.io/badge/Genre-Survival%20Horror-darkred)

**DREADWAVE** is a single-player, first-person zombie survival shooter developed using Unity 6 and the High Definition Render Pipeline (HDRP).

Survive increasingly difficult waves of infected enemies, unlock new equipment, encounter powerful bosses and uncover what lies beyond an abandoned industrial warehouse.

---

## 📋 Project Overview

| Information | Details |
|---|---|
| Developer | rAyynS34 |
| Version | 1.0 |
| Genre | FPS, Survival, Horror |
| Development Started | November 29, 2026 |
| Version 1.0 Completed | December 12, 2026 |
| Development Period | 14 Calendar Days |
| Engine | Unity 6000.6.1f1 |
| Programming Language | C# |
| Rendering Pipeline | HDRP 17.6.0 |
| Platform | Windows 64-bit |
| Game Modes | 2 |
| Survival Waves | 10 |
| Warehouse Enemies | 191 |
| Enemy Classifications | 6 |
| Playable Weapons | 4 |
| Complete Development Workspace | ~26 GB |
| Compressed Game Size | ~287 MiB |

---

## 📖 About The Game

You find yourself trapped inside an abandoned industrial warehouse surrounded by the infected.

The gates are sealed. Your equipment is limited. Every passing wave introduces increasingly dangerous enemies, forcing you to adapt to an escalating fight for survival.

Survive all ten waves, overcome the final encounter and discover what remains outside the warehouse.

**The opening of the gates is only the beginning.**

---

## 🎮 Game Modes

### 🩸 FIGHT

The main survival experience.

- 10 progressively difficult waves
- Automatic equipment progression
- Six enemy classifications
- Special enemy abilities
- Multiple boss encounters
- Double-boss finale
- Outdoor enemy encounters
- Additional endgame objectives
- Hidden equipment cache
- Post-victory ambush

### 🌲 EXPLORE

A free-roaming experience designed for exploration.

- Open warehouse gates
- Access to all four weapons
- Unrestricted environmental exploration
- No scheduled survival waves
- Day and night environments

---

## 🌊 Wave Progression

The campaign features 191 scheduled enemies across ten handcrafted waves.

| Wave | Enemies | Progression |
|:---:|:---:|---|
| 01 | 10 | Introduction |
| 02 | 12 | Increased difficulty |
| 03 | 14 | First equipment unlock |
| 04 | 16 | Escalating difficulty |
| 05 | 18 | Mid-game survival |
| 06 | 20 | Increased pressure |
| 07 | 20 | Boss encounter and upgrade |
| 08 | 24 | Advanced survival |
| 09 | 25 | Boss and final equipment unlock |
| 10 | 32 | Double-boss finale |
| **Total** | **191** | **Warehouse campaign** |

Each wave is separated by a seven-second preparation period. Additional outdoor encounters and endgame enemies are separate from the main campaign.

---

## 🧟 Enemy AI & Behavior

DREADWAVE features six enemy classifications with individual attributes and behaviors.

| Classification | Role |
|---|---|
| Weak | Introductory infected |
| Common | Standard infected |
| Dangerous | Advanced enemy |
| Elite | High-threat infected |
| First Boss | Major encounter |
| Final Boss | Highest-tier encounter |

### AI Features

- NavMesh-based navigation
- Dynamic player pursuit
- Individual enemy profiles
- Multiple attack animations
- Spawn and death animations
- Group spawning
- Damage reactions
- Enemy object pooling
- Special ability management

### Special Enemy Abilities

- Ground Slam
- Charging Attacks
- Acid Projectiles
- Fire and Acid Hazards
- Rage Behavior
- Ability Preparation and Recovery

---

## 🔫 Equipment & Progression

| Equipment | Availability |
|---|---|
| Starting Pistol | Wave 1 |
| Scoped Carbine | Wave 3 |
| M4 Carbine | Wave 7 |
| Heavy Scoped Rifle | Wave 9 |

### Gameplay Features

- Individual first-person animations
- Equipment switching
- Scope overlays
- Ammunition management
- Custom reload animations
- Synchronized sound effects
- Hit detection and visual feedback
- Custom hand positioning
- Fingerless glove models
- Equipment unlock notifications

---

## 🌍 Environment & World Design

### 🏭 The Warehouse

An enclosed industrial environment featuring atmospheric lighting, multiple enemy spawn locations and functional gates.

### 🌲 The Woodland

An outdoor environment featuring dense vegetation, trees, grass, blended terrain textures, atmospheric fog and distant environmental silhouettes.

### 🏚️ The Industrial Site

An additional explorable location featuring abandoned buildings, garages, interior environments, staircases, interactive objects and additional encounters.

### 🌗 Day & Night

Players can switch between daytime and nighttime environments, changing the atmosphere and visual experience.

---

## 🏆 Endgame

<details>
<summary><strong>⚠️ Click to reveal endgame spoilers</strong></summary>

After surviving the tenth wave and defeating both final bosses, the warehouse gates open.

The player must explore the surrounding woodland and investigate an abandoned industrial building.

### Objectives

1. Escape the warehouse.
2. Investigate the industrial site.
3. Clear the building.
4. Discover the upstairs cache.
5. Collect the reward.
6. Survive or escape the resulting ambush.

The endgame introduces additional exploration, equipment rewards and a final unexpected encounter.

</details>

---

## 🖥️ User Interface

### In-Game HUD

- Health and player status
- Wave progression
- Remaining enemy counter
- Equipment and ammunition display
- Low-ammunition warnings
- Reload progress
- Wave countdowns
- Boss announcements
- Objective tracking
- Interaction prompts
- Victory and game-over notifications

### Menus

- Main Menu
- Fight and Explore
- Pause Menu
- Graphics Settings
- Audio Settings
- Restart Functionality

---

## 🎵 Audio Systems

DREADWAVE includes dedicated audio management for gameplay, environmental presentation and menu interaction.

- Background soundtracks
- Gameplay sound effects
- Animation-synchronized audio
- Enemy audio feedback
- Environmental sounds
- Reward sound effects
- Independent Master, Music and Effects volume controls

---

## ⚙️ Graphics & Customization

| Setting | Available Options |
|---|---|
| Graphics Quality | Quality, Medium, Performance |
| Resolution | Configurable |
| Display Mode | Fullscreen / Windowed |
| VSync | Enabled / Disabled |
| Field of View | Adjustable |
| Motion | Adjustable |
| Environment | Day / Night |
| Audio | Independent volume controls |

---

## 🎮 Controls

| Input | Action |
|---|---|
| `W A S D` | Movement |
| `Mouse` | Camera Movement |
| `Left Ctrl` | Sprint |
| `Left Shift` | Crouch |
| `Space` | Jump |
| `Mouse Wheel` | Equipment Selection |
| `1–4` | Equipment Slots |
| `R` | Restart After Death |
| `E` | Interact |
| `Esc` | Pause / Resume |

Additional gameplay controls are included in the downloadable game's README.

---

## 🚀 Performance Optimization

Multiple optimization techniques were implemented throughout development.

- Enemy object pooling
- Mesh instancing
- Level of Detail (LOD)
- Environmental culling
- Texture compression
- Shared texture atlases
- Terrain detail optimization
- Configurable shadow quality
- Navigation mesh optimization
- Reusable gameplay objects

### Recorded Performance

| Test | Recorded Result |
|---|---:|
| GPU | RTX 3050 Laptop 6GB |
| Resolution | 1366 × 768 |
| Graphics Preset | Performance |
| Outdoor Scenes | 211–249 FPS |
| Survival Waves 1–7 | 132–181 FPS |
| Unity Allocated Memory | 615–645 MiB |
| Restart Stress Tests | 16 |
| Pooled Enemy Actors | 26 |

> Performance figures represent specific development test conditions. Actual performance varies depending on hardware, resolution and gameplay conditions.

---

## 🧪 Testing & Quality Assurance

The game underwent multiple rounds of automated gameplay testing, performance measurement, visual inspection and release verification.

### Automated Campaign Results

| Test | Result |
|---|---:|
| Waves Completed | 10/10 |
| Enemies Defeated | 191 |
| Total Recorded Damage | 44,490 |
| Successful Hits | 521 |
| Recorded Headshots | 341 |
| Forced Wave Skips | 0 |
| Artificial Health Refills | 0 |
| Final Encounter | ✅ Passed |
| Gate Opening | ✅ Passed |
| Outdoor Spawning | ✅ Passed |
| Death and Restart | ✅ Passed |

### Additional Verification

- ✅ Equipment animations
- ✅ Audio synchronization
- ✅ Graphics presets
- ✅ Day and night transitions
- ✅ Enemy navigation
- ✅ Health and damage processing
- ✅ Equipment progression
- ✅ Pause and resume functionality
- ✅ Restart stability
- ✅ Cache interaction
- ✅ Ambush escape conditions
- ✅ Build extraction and integrity

A reference scan covered **912 scene objects and 32 prefabs**, with no missing scripts or broken visible serialized references found within the tested scope.

---

## 📅 Development History

DREADWAVE was developed over approximately two weeks through multiple iterations, development checkpoints, recovery builds and testing sessions.

| Date | Development Milestone |
|---|---|
| November 29 | Navigation, spawning and combat development |
| November 30 | Audio improvements and gameplay feedback |
| December 1 | Soundtracks, outfits and animation refinement |
| Early December | Gameplay expansion and menu development |
| December 7–9 | Recovery checkpoints and woodland refinement |
| December 10 | Standalone Windows release builds |
| December 12 | Industrial site, endgame, optimization and final release verification |

**Total documented development period — 14 calendar days.**

---

## 💻 System Requirements

### Requirements

- Windows 64-bit
- DirectX 11 or DirectX 12
- HDRP-compatible graphics hardware
- Compute shader support
- 500 MB available storage
- Keyboard and mouse

### Tested Hardware

| Component | Specification |
|---|---|
| Processor | Intel Core i5-13420H |
| Memory | 16 GB RAM |
| Graphics | NVIDIA RTX 3050 Laptop GPU |
| Video Memory | 6 GB |
| Rendering API | Direct3D 12 |

Minimum hardware specifications have not been independently established.

---

## 📦 Installation

1. Download the Windows release ZIP.
2. Extract the entire archive.
3. Open the extracted folder.
4. Launch `DREADWAVE.exe`.
5. Configure your settings.
6. Select Fight or Explore.

Keep all extracted files together.

**Unity Editor is not required to play.**

### Troubleshooting

If DirectX 12 encounters startup problems, try the following launch option:

```text
-force-d3d11
```

---

## 🛠️ Opening The Source Project

### Requirements

- Unity Hub
- Unity Editor 6000.6.1f1
- Windows Build Support
- HDRP 17.6.0
- Compatible C# development environment

### Setup

1. Extract the complete source project.
2. Open Unity Hub.
3. Select **Add project from disk**.
4. Select the `My project` folder.
5. Open it using the matching Unity Editor version.
6. Allow Unity to import assets and packages.
7. Open the main scene.

```text
Assets/Scenes/SampleScene.unity
```

8. Enter Play Mode.

---

## 📁 Project Structure

```text
Zombie game/
│
├── My project/
│   ├── Assets/
│   │   ├── Scripts/
│   │   ├── Scenes/
│   │   ├── Industrial Site/
│   │   ├── Warehouse Survival/
│   │   ├── Woodland/
│   │   ├── Resources/
│   │   └── Settings/
│   ├── Packages/
│   └── ProjectSettings/
│
├── Release/
├── Windows build/
├── Launch QA/
├── Optimization QA/
├── Combat QA/
├── Industrial site QA/
├── Endgame QA/
├── Gameplay Expansion QA/
├── Development Checkpoints
└── Recovery Backups
```

The complete development workspace contains approximately **45,000 files** and **26 GB** of source assets, development checkpoints, testing evidence, recovery snapshots and release packages.

---

## 📌 Known Limitations

- Windows is the currently supported platform.
- Multiplayer is unavailable.
- Controller support has not been verified.
- Performance testing has been limited to specific hardware.
- Minimum hardware specifications remain unconfirmed.
- Extended memory endurance testing remains incomplete.
- Some third-party asset permissions require verification.

---

## 🔮 Potential Future Updates

- [ ] Additional Maps
- [ ] Endless Survival Mode
- [ ] New Enemy Variants
- [ ] Additional Bosses
- [ ] Cooperative Multiplayer
- [ ] Achievement System
- [ ] Player Statistics
- [ ] Difficulty Selection
- [ ] Controller Support
- [ ] Expanded Storyline
- [ ] Further Performance Optimization
- [ ] Steam Integration

These are potential future improvements without a confirmed release schedule.

---

## 🙏 Credits

### Game Development & Creative Direction

**rAyynS34**

### Development Assistance

OpenAI Codex — Programming assistance, debugging, optimization, testing and development support.

### Game Engine

Unity Technologies

### Third-Party Environmental Assets

- Hrvoje Wächter — Old Industrial Building
- Yury Misiyuk — Old Garage
- Renafox — Old Rusty Car
- Mehdi Shahsavan — Chest_11MB

Additional acknowledgements and applicable license notices are included in the distribution's `Licenses` directory.

---

## 📜 Licensing

This repository is intended for private development, preservation and backup.

Third-party models, textures, animations, music, fonts and other resources remain subject to their respective licenses.

The project includes Creative Commons Attribution and Attribution-NonCommercial content. Additional asset permissions require verification before wider redistribution or commercial publication.

---

## 👤 Developer

**rAyynS34**

[![itch.io](https://img.shields.io/badge/itch.io-Developer%20Profile-FA5C5C?logo=itch.io&logoColor=white)](https://rayyns34.itch.io/)

---

<div align="center">

# DREADWAVE

**Survive the warehouse. Discover what lies beyond.**

*Version 1.0 • December 2026*

Developed by **rAyynS34**

</div>
