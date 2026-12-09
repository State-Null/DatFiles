# HD_WS (HD Weaponskills & Skillchains)

Crisp **4× HD (up to 512×512) 0xA1 (3TXD) DXT3** upscaled weaponskill and skillchain VFX pack for Final Fantasy XI (**1,106 DATs** across all 7 player races), with 100% faithful retail color palettes.

## Installation

Drop this `HD_WS` folder directly into:
```text
Windower4/addons/XIPivot/data/DATs/HD_WS
```

Enable in XIPivot:
```text
//pivot add HD_WS
```

## Coverage (1,106 DATs)
* **All 15 Hand-to-Hand (MNK / PUP) Weaponskills** (+ `Maru Kala`, `Final Paradise`, `Dragon Blow`).
* **All 14 Prime & Relic Weaponskill animation slots** across every weapon type.
* **Popular Endgame Weaponskills** across Sword, Great Sword, Great Axe, Axe, Dagger, Scythe, Polearm, Katana, Great Katana, Club, Staff, Archery, and Marksmanship.
* **All 17 Skillchain Bursts** (Level 1–3 including Light/Darkness + Level 4 Radiance/Umbra).
* **All 7 Player Races** (`HumeM`, `HumeF`, `ElvaanM`, `ElvaanF`, `Taru`, `Mithra`, `Galka`).

## Technical Pipeline
* **2×2 Nyquist Edge-Preserving De-Dithering:** Eliminates 2002 PS2 checkerboard alpha artifacts on glows without blurring crisp silhouettes (feathers, crescents, runes).
* **Tile-Aware Padding & Distance-Transform Color Bleed:** Zero UV seams on scrolling slash ribbons and zero dark fringe halos around alpha edges.
* **4×4 Bayer-Dithered DXT3 Alpha:** Silky smooth gradients with zero 4-bit alpha banding and full structural round-trip EOF verification on every DAT.
