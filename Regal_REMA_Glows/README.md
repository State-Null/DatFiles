# Regal_REMA_Glows (Refined & Majestic)

Bespoke **512×512 0xA1 (3TXD) DXT3** regal weapon & shield glow overhaul covering all **665** glowing Relic, Mythic, Ergon, Empyrean, and Stage 5 Prime DATs across all 7 player races.

| Relic (Sovereign Gold) | Prime Stage 5 (Sovereign Amethyst) |
|:---:|:---:|
| ![Relic Refined](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_refined_relic.jpg) | ![Prime Refined](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_refined_prime.jpg) |

<p align="center">
  <img src="https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_rema_glows_refined.png" alt="Regal REMA Glows — Refined & Majestic 5-Tier Preview" width="760" />
</p>

## Installation

Drop this `Regal_REMA_Glows` folder directly into:
```text
Windower4/addons/XIPivot/data/DATs/Regal_REMA_Glows
```

Add `Regal_REMA_Glows` to your XIPivot `settings.xml` **ahead of** `NextHD` / `ChromaGlamour` (all existing HD weapon model textures from `NextHD` and `ChromaGlamour` are preserved inside these DATs), or load via:
```text
//pivot add Regal_REMA_Glows
```
Then run `//lua r xipivot` and re-equip your weapon (or zone).

> Looking for a bolder, fuller aura? Try the companion preset **[`Regal_REMA_Glows_Radiant`](../Regal_REMA_Glows_Radiant)** (*Luminous & Radiant*) — install only one of the two at a time.

## Coverage (665 DATs across all 7 races)

| Tier | Weapons & Shields | Count | Palette | Texture Tags |
| :--- | :--- | :---: | :--- | :--- |
| **Relic (Sovereign Gold)** | All 15 Relics + `Aegis` + offhands | 147 | Champagne-ivory → 24k sovereign gold → antique bronze-amber | `eff rflm` / `eff rpi1` |
| **Mythic (Celestial Sapphire)** | All 20 Mythics + offhands | 203 | Diamond-white → royal celestial azure → midnight sapphire | `eff mflm` / `eff mpi1` |
| **Ergon (Sovereign Aquamarine)** | `Idris` (main/offhand) & `Epeolatry` | 21 | Diamond-aqua → Adoulin aquamarine → deep abyssal teal | `eff gflm` / `eff gpi1` |
| **Empyrean (Imperial Crimson)** | All 15 Empyreans + offhands | 147 | White-gold tip → molten scarlet → royal ruby-crimson → velvet garnet | `eff eflm` / `eff epi1` |
| **Prime Stage 5 (Sovereign Amethyst)** | All 15 Stage 5 Primes + `Duban` + offhands | 147 | Starlight-amethyst → imperial violet → deep obsidian-indigo | `eff pflm` / `eff ppi1` |

## Highlights
* **Bespoke 512×512 Sprites:** Replaces muddy 64×64 retail wisps (`eff flmy`/`flmb`) and flat circular motes (`eff pi1`) with velvety liquid-ether silk plumes and pinpoint 4/8-point diamond starlight motes.
* **Zero Cross-Tier Collision:** Unique 16-byte texture tags per tier prevent texture clashes when dual-wielding mixed tiers or standing near other players.
* **True Multi-Stop Jewel Ramps:** Neutralizes retail `0x05` flat color-crush so Empyrean stays imperial crimson (zero pink washout) and Ergon glows authentic Adoulin aquamarine.
* **HD Weapon Preservation:** Inherits existing `NextHD` (`77`) and `ChromaGlamour` (`21`) weapon model textures intact.
