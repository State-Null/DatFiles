# Regal_Aeonic_Glows *(Unified Rainbow Radiance + Subtle Darkness Umbra Edition)*

> [!NOTE]
> **Status: v1.2 — Verified Across All 147 Aeonic DATs**
> Structurally verified via 12-core `xi-sandbox sweep` (`147/147` clean EOF, `0` parse errors, `0` exposed tips, `0` 2× stackers, `0` first-person culling leaks, `0` running drift fails, `100%` XIris v1.0.15 `EffectGlows`, zero file overlap with `Regal_REMA_Glows*`, and `100%` `NextHD` weapon textures preserved). Feedback & screenshots welcome on **[FFXIAH](https://www.ffxiah.com/forum/topic/59232/rema-glow-mods/)** or via a GitHub Issue!

A standalone, independently toggleable **[XIPivot](https://github.com/Darkdoom/XIPivot)** aura pack for all **16 Aeonic Weapons & Shield** (`147` active DATs across all **7 player races**, including dual-wield offhands, `Srivatsa`, and ranged/instrument weapons).

Inspired by community design concepts from **Asura.Miketrout** & **Big Cherry**, combining the **Rainbow / Prismatic Starlight** look for all 11 Radiance Aeonics with **Subtle Darkness / Abyssal Void** for all 5 Umbra Aeonics across both weapon and sheathed body auras—with zero ground rings, unified blade flow speed, sleek contour-hugging shells, and calm XIris path-traced light calibration (`0.75–0.77` power floor).

## Visual Previews *(Procedural Textures & Blade Simulation)*

| Unified Texture Sheet | Radiance & Umbra Blade Simulation |
|:---:|:---:|
| ![Unified Aeonic Textures](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/aeonic_celestial_textures.png) | ![Unified Aeonic Blade Simulation](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/aeonic_celestial_ground.png) |

## Lore-Canonical Alignment (Level 4 Ultimate Skillchains)

| Alignment | Weapon Glow & Sheathed Body Aura | Weapons (`147` DATs across all 7 races) |
|:---|:---|:---|
| **RADIANCE** *(Light SC — `98` DATs)* | **Rainbow Prismatic Starlight:** Iridescent opalescent rainbow-prismatic true-mesh blade fire (rose-quartz, astral lavender, celestial ice-cyan, seafoam, champagne-gold) + multicolored 4-point diamond starlight motes, paired with a matching subtle rainbow-prismatic sheathed body aura and calm starlight XIris bounce (`0.75–0.77` floor). | `Godhands` (H2H dual-hand mirror), `Aeneas` (M/O), `Lionheart`, `Chango`, `Heishi Shorinken` (M/O), `Dojikiri Yasutsuna`, `Tishtrya` (M/O), `Fail-Not`, `Fomalhaut`, `Marsyas`, `Srivatsa` |
| **UMBRA** *(Dark SC — `49` DATs)* | **Subtle Darkness (Abyssal Void):** True PS2 GS alpha-blended (`op 0x1E = 0x44`) obsidian-violet/crimson dark void blade shell + bone-locked rising dark shadow smoke + restrained subtle event-horizon crackle veins + cerulean/crimson void shard sparks, paired with a matching **true alpha-blended subtle darkness sheathed body aura** and whisper twilight eclipse glints. | `Sequence` (M/O), `Tri-edge` (M/O), `Anguta`, `Trishula`, `Khatvanga` |

## Key Engineering Highlights (v1.2)

* **Stance Transfer (`init` / `!w00` / `!w01` / `!w02` / `kill`):** Subtle dormant body aura while **sheathed/idle** (auto-starts via native `+0x79 |= 0x10`, with native `UPD op 0x48` First-Person culling) → cleanly extinguishes torso glow and ignites onto the drawn weapon in combat (including mid-combat weapon swaps/blinks), with zero ground rings.
* **Tight Sculpted Weapon Shells:** Form-fitting true-mesh `0x1F` shells with crossguard clearance and hollow-cutout suppression across all 12 melee models (`Dojikiri Yasutsuna`, `Heishi Shorinken`, `Trishula`, `Chango`, `Lionheart`, `Sequence`, `Aeneas`, `Godhands`, `Tri-edge`, `Anguta`, `Tishtrya`, `Khatvanga`).
* **Calm XIris v1.0.15 Light Calibration:** Calibrated additive alpha curves (`0.28` blade / `0.18` sparks) and cool celestial-opal Radiance tint so drawn Aeonics match REMA light bounce intensity (`0.75–0.77`) without washing out characters in white glare.
* **Ranged & Instrument (`Fail-Not`, `Fomalhaut`, `Marsyas`):** Subtle dormant rainbow enchantment while equipped (`init`) + prismatic starlight bursts on aim/draw/fire/sing (`lgin` / `kalg`).

## Installation

Drop the pack folder into your XIPivot directory alongside (or completely independent from) `Regal_REMA_Glows_Blade`:
```text
Windower4/addons/XIPivot/data/DATs/Regal_Aeonic_Glows
```

Enable in XIPivot (ahead of `NextHD` / `ChromaGlamour`; only enable one Aeonic pack at a time):
```text
//pivot add Regal_Aeonic_Glows
```
Then run `//lua r xipivot` and re-equip your Aeonic weapon (or zone).
