# Regal_Aeonic_Glows_Skillchain *(In Testing — Retail Lv. 4 Skillchain DNA Edition)*

> [!WARNING]
> **Status: In Testing (v1.0-beta)**
> Structurally verified across all **147** Aeonic DATs (`ERRORS=0`, zero file overlap with `Regal_REMA_Glows*`, unique `eff     as*`/`ak*` texture tags, 100% `NextHD` weapon textures preserved), now open for live in-game verification! Please test and share screenshots/feedback on **[FFXIAH](https://www.ffxiah.com/forum/topic/59232/rema-glow-mods/)** or via a GitHub Issue—especially ground-ring height & shadow darkness under XIris/dgVoodoo, sheathed `init` idle trigger behavior, and weapon contour alignment across races.

A standalone, independently toggleable **[XIPivot](https://github.com/Darkdoom/XIPivot)** aura pack for all **16 Aeonic Weapons & Shield** (`147` active DATs across all **7 player races**), engineered directly from the visual DNA of Square Enix's retail Level 4 Skillchain DATs (**`ROM/348/42.DAT` Radiance** & **`ROM/348/43.DAT` Umbra**).

> **Prefer softer opalescent pearl-prism & pure silver/obsidian aesthetics?** Check out our companion standalone edition: **[`Regal_Aeonic_Glows`](../Regal_Aeonic_Glows/)** *(install **one** Aeonic pack at a time!)*.

## Visual Previews *(Retail Lv. 4 Skillchain DNA Textures & Ground Eclipse Simulation)*

| Skillchain DNA Texture Sheet | Ground Eclipse & Halo Simulation |
|:---:|:---:|
| ![Skillchain DNA Textures](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/aeonic_skillchain_textures.png) | ![Skillchain DNA Ground Simulation](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/aeonic_skillchain_ground.png) |

## Retail Lv. 4 Skillchain Visual DNA (`ROM/348/42.DAT` & `ROM/348/43.DAT`)

| Alignment | Retail Skillchain DNA | Weapons (`147` DATs across all 7 races) |
|:---|:---|:---|
| **RADIANCE** *(Light SC — `98` DATs)* | **Diamond-Prism & Escha Light Refraction (`ren_alt2*`)**: Flowing vertical diamond-white **spectral aurora curtains** with true optical RGB chromatic dispersion (`snc1`), gossamer silk caustics (`aur1`), razor-sharp **45° diagonal X-star diamond glints** with icy lens bars (`krp1` + `glg1`), and a rotating ground halo of **smooth rainbow lens-flare refraction arcs** (`fle1`) framed by **Escha geometric light rings** (`mgm1`) | `Godhands` (H2H dual-hand mirror), `Aeneas` (M/O), `Lionheart`, `Chango`, `Heishi Shorinken` (M/O), `Dojikiri Yasutsuna`, `Tishtrya` (M/O), `Fail-Not`, `Fomalhaut`, `Marsyas`, `Srivatsa` |
| **UMBRA** *(Dark SC — `49` DATs)* | **Abyssal Lunar-Cobalt Eclipse (`ren_drk2*`)**: Blazing moonlit-silver blade laced with retail Umbra's signature **lunar-cobalt / midnight-indigo caustic web** (`aus1`) and subtle black-hole chromatic shear (`line`), blinding white crystal shards rimmed in **cold abyssal cerulean-blue** (`hk01`), a **true D3D8 alpha-blended pitch-obsidian ground shadow ring** (`0x0B0C`) & body mist (`0x0E3C`) bruised with **deep twilight-violet & dark crimson-indigo** (`aungs`), and an **additive inverted lunar-silver & crackling cobalt caustic core** (`0x0B14`) right where your shadow falls | `Sequence` (M/O), `Tri-edge` (M/O), `Anguta`, `Trishula`, `Khatvanga` |

## Stance Behavior

* **Sheathed / Idle (`init` / `!w00` / `!w02`):** Subtle dormant enchantment echoing each skillchain's palette (diamond-cyan aurora silk for Radiance; lunar-indigo caustic whisper for Umbra), with native FFXI `UPD op 0x48` First-Person culling so body mist & sparkles vanish cleanly when pressing `V`.
* **Engaged / Drawn (`!w01` / `!w11`, incl. mid-combat swaps & blinks):** Full release — extinguishes the dormant idle shimmer and ignites the 3D true-mesh weapon aura, skillchain sparks, and rotating ground eclipse/refraction halo (`h10 = 0x0171`), with First-Person culling also applied to Umbra's dark body mist (`dk00`).
* **Ranged & Instrument (`Fail-Not`, `Fomalhaut`, `Marsyas`):** Subtle dormant shimmer on equip (`init`) + crisp diagonal X-star Radiance bursts on aim/draw/fire/sing (`lgin` / `kalg`).
* **Clean Unequip (`kill`):** Immediately cancels all loops and ground/body/weapon emitters on unequip.

## Installation

Drop **one** Aeonic pack folder into your XIPivot directory alongside (or completely independent from) `Regal_REMA_Glows_Blade`:
```text
Windower4/addons/XIPivot/data/DATs/Regal_Aeonic_Glows_Skillchain
```

Enable in XIPivot (ahead of `NextHD` / `ChromaGlamour`; do not enable both Aeonic packs simultaneously):
```text
//pivot add Regal_Aeonic_Glows_Skillchain
```
Then run `//lua r xipivot` and re-equip your Aeonic weapon (or zone).
