# Regal_Aeonic_Glows *(In Testing — Celestial Eclipse Edition)*

> [!WARNING]
> **Status: In Testing (v1.0-beta)**
> Structurally verified across all **147** Aeonic DATs (`ERRORS=0`, zero file overlap with `Regal_REMA_Glows*`, 100% `NextHD` weapon textures preserved), now open for live in-game verification! Please test and share screenshots/feedback on **[FFXIAH](https://www.ffxiah.com/forum/topic/59232/rema-glow-mods/)** or via a GitHub Issue—especially ground-ring height & shadow darkness under XIris/dgVoodoo, sheathed `init` idle trigger behavior, and ranged/H2H alignment across races.

A standalone, independently toggleable **[XIPivot](https://github.com/Darkdoom/XIPivot)** aura pack for all **16 Aeonic Weapons & Shield** (`147` active DATs across all **7 player races**, including dual-wield offhands, `Srivatsa`, and ranged/instrument weapons).

> **Looking for the Retail Lv. 4 Skillchain texture aesthetic?** Check out our companion standalone edition: **[`Regal_Aeonic_Glows_Skillchain`](../Regal_Aeonic_Glows_Skillchain/)** *(install **one** Aeonic pack at a time!)*.

Inspired by community design concepts from **Asura.Miketrout** (*Radiance: Prismatic Starlight* & *Umbra: Silver & Shadow*) and **Big Cherry** (*subtle dormant artifact enchantment → full engaged release with Umbra's inverted shadow ground eclipse*).

## Visual Previews *(Procedural Textures & Ground Eclipse Simulation)*

| Celestial Eclipse Texture Sheet | Ground Eclipse & Halo Simulation |
|:---:|:---:|
| ![Celestial Textures](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/aeonic_celestial_textures.png) | ![Celestial Ground Simulation](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/aeonic_celestial_ground.png) |

## Lore-Canonical Alignment (Level 4 Ultimate Skillchains)

| Alignment | Visual Theme | Weapons (`147` DATs across all 7 races) |
|:---|:---|:---|
| **RADIANCE** *(Light SC — `98` DATs)* | **Prismatic Starlight**: Iridescent opalescent pearl-diamond blade fire + multicolored 4-point celestial starlight motes + rotating luminous prismatic ground halo beneath your feet | `Godhands` (H2H dual-hand mirror), `Aeneas` (M/O), `Lionheart`, `Chango`, `Heishi Shorinken` (M/O), `Dojikiri Yasutsuna`, `Tishtrya` (M/O), `Fail-Not`, `Fomalhaut`, `Marsyas`, `Srivatsa` |
| **UMBRA** *(Dark SC — `49` DATs)* | **Inverted Eclipse (Silver & Shadow)**: Blazing moonlit platinum-silver blade aura (the weapon casts pure light!) + pale silver eclipse sparks + **true D3D8 alpha-blended swirling dark obsidian shadow ring** (`0x0B0C`) on the ground surrounding an **additive luminous silver inner core** (`0x0B14`) directly beneath your feet (inverting your shadow into light!) + curling dark shadow mist (`0x0E3C`) | `Sequence` (M/O), `Tri-edge` (M/O), `Anguta`, `Trishula`, `Khatvanga` |

## Stance Behavior

* **Sheathed / Idle (`init` / `!w00` / `!w02`):** Projects a **subtle, whisper-light dormant enchantment** resonating gently around the wielder (with native FFXI `UPD op 0x48` First-Person culling so body mist & sparkles vanish cleanly when pressing `V`).
* **Engaged / Drawn (`!w01` / `!w11`, incl. mid-combat swaps & blinks):** Cuts loose — cleanly extinguishes the subtle idle shimmer and unleashes the full 3D weapon-mounted true-mesh aura, orbiting prismatic/silver sparks, and rotating ground eclipse/starlight halo (`h10 = 0x0171`), with First-Person culling also applied to Umbra's dark body mist (`dk00`).
* **Ranged & Instrument (`Fail-Not`, `Fomalhaut`, `Marsyas`):** Subtle dormant prismatic shimmer while equipped (`init`) + bright prismatic starlight bursts on aim/draw/fire/sing (`lgin` / `kalg`).
* **Clean Unequip (`kill`):** Immediately cleans up all loops and ground/body/weapon emitters on unequip.

## Installation

Drop **one** Aeonic pack folder into your XIPivot directory alongside (or completely independent from) `Regal_REMA_Glows_Blade`:
```text
Windower4/addons/XIPivot/data/DATs/Regal_Aeonic_Glows
```

Enable in XIPivot (ahead of `NextHD` / `ChromaGlamour`; do not enable both Aeonic packs simultaneously):
```text
//pivot add Regal_Aeonic_Glows
```
Then run `//lua r xipivot` and re-equip your Aeonic weapon (or zone).
