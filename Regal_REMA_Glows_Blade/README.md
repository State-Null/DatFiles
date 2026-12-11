# Regal_REMA_Glows_Blade (v5.9 — True-Mesh Blade Aura & Universal Stance Transfer)

A bespoke **weapon-mounted true-mesh flame aura** companion preset to [`Regal_REMA_Glows`](../Regal_REMA_Glows) and [`Regal_REMA_Glows_Radiant`](../Regal_REMA_Glows_Radiant), covering all **665** glowing Relic (`147`, incl. `Aegis`), Mythic (`203`), Ergon (`21` — `Idris` & `Epeolatry`), Empyrean (`147`), and Stage 5 Prime (`147`, incl. `Duban`) DATs across all **7 player races** and all **16 weapon classes**.

<p align="center">
  <img src="https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_dual_daggers.jpg" alt="Dual-Wield Drawn Stance — Carnwenhan (Mythic Sapphire) and Twashtar (Empyrean Crimson)" width="760" />
</p>

| Idris (Ergon Aquamarine — 1:1 Crystal & Prongs) | Verethragna (Empyrean Crimson — Sculpted H2H Horns) |
|:---:|:---:|
| ![Idris Ergon Aquamarine](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_idris.jpg) | ![Verethragna Empyrean Crimson](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_verethragna.jpg) |

| Varga Purnikawa (Prime Amethyst — Dual-Hand Mirror Lock) | Spharai (Relic Gold — Dual-Hand Lock & Embers) |
|:---:|:---:|
| ![Varga Purnikawa Prime Amethyst](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_varga.jpg) | ![Spharai Relic Gold](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_spharai.jpg) |

| Carnwenhan (Mythic Sapphire — Drawn Close-Up) | Dual-Wield Sheathed Aura (Fire & Ice Stance Transfer) |
|:---:|:---:|
| ![Carnwenhan Mythic Sapphire](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_carnwenhan.jpg) | ![Dual-Wield Sheathed Fire and Ice](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_dual_sheathed.jpg) |

> [!TIP]
> **Own a REMA, Ergon, or Stage 5 Prime? Help Us Test All 665 DATs!**
> Because FFXI's per-race skeletons and weapon bones have subtle quirks across 7 races × 16 weapon classes, live screenshots from players are hugely valuable! Community & live testing delivered major engine breakthroughs through **v5.9**:
> - **True Dual-Hand H2H Engine Lock (`v5.9`)**: Re-anchored all 35 Hand-to-Hand DATs to retail 3D-mesh H2H weapon bones (`0x0259` right / `0x0249` left, `h12=0x0004` shells + `h12=0x0404` fist-locked embers from retail `ROM/352/99..105.DAT`), built dedicated un-mirrored `flm ` (Right) + X-mirrored `fll ` (Left) shells so asymmetric knuckle guards (`Spharai`, `Varga Purnikawa`, `Kenkonken`) wrap 1:1 on **both** hands simultaneously, masked off the interior fist grip bar, and tapered acute horn/wing tips (`Verethragna`, `Glanzfaust`).
> - **Mid-Combat Engaged Weapon Swaps & Blinks (`v5.9`)**: Fixed `auon`/`auo1` (`!in1`/`!in3`) racing with `!w01`/`!w11` via a 10-frame idle delay on `auon`/`auo1` (never killing `lpb0`/`lpb1`) paired with multi-frame cleanup sweeps (`t = 0, 5, 11, 20, 32`) in `!w01`/`!w11`, so swapping weapons or blinking mid-combat immediately ignites the drawn blade aura cleanly.
> - **Tarutaru & All-7-Race Scale Fix + Elvaan Male `0x0379` Calibration (`v5.7`)** *(huge thanks to **Asura.Miketrout** on FFXIAH for live Tarutaru Excalibur, Idris, and Burtgang captures!)*: Proved FFXI's `h12=0x0000` weapon-bone emitters natively inherit each race's skeletal weapon scale (matching retail `ROM/352/30..36.DAT`), calibrated Elvaan Male's unique `jref[44]=b52` (`1.15`) mainhand quirk to exact `1 / 1.15` (`0.0870`), and balanced single-edged curved blades (`Tizona`, scimitars, katanas).
>
> If you spot any weapon/race combo that sits slightly off (or want to share a cool shot of your weapon), **please open an Issue** with your race, weapon name, hand slot (main/off), and a screenshot!

<p align="center">
  <img src="https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_tizona_almace_wip.jpg" alt="Live REMA Testing — Almace (Empyrean Crimson) and Tizona (Mythic Sapphire, pre-v5.6 calibration)" width="760" />
</p>

<details>
<summary>Real-DAT 3D Visual Audits — 8-Weapon Close-Up &amp; All 16 Weapon Classes</summary>

### 8-Weapon Close-Up Audit (`Carnwenhan`, `Twashtar`, `Mpu Gandring`, `Helheim`, `Ragnarok`, `Verethragna`, `Apocalypse`, `Idris`)
![8-Weapon Real-DAT Close-Up Audit](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_v5_closeup.png)

### All 16 Weapon Classes &amp; Per-Race Audit
![All 16 Weapon Classes 3D Audit](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_16_classes_3d.png)

</details>

## Key Features (v5.9)

* **True `0x2A` Weapon-Mesh Extrusion + Auto-Crossguard Detection (`Part A` + `Part B`):**
  * Extrudes every individual weapon's authentic `0x2A` 3D geometry directly rather than fitting generic primitives—conforming accurately to horn-shaped & knuckle Hand-to-Hand weapons (`Verethragna`, `Spharai`, `Varga Purnikawa`, `Glanzfaust`, `Kenkonken`), curved scythe crescents (`Apocalypse`, `Redemption`, `Liberator`, `Foenaria`), ornate axe/polearm/staff/club heads (`Idris`, `Ukonvasara`, `Hvergelmir`), shield rims (`Aegis`, `Duban`), and every sword/dagger/katana profile while leaving grips, shafts, and crossguards cleanly unlit.
  * **Dual-Hand Mirrored H2H Shells (`flm ` Right + `fll ` Left on Retail `0x0259`/`0x0249`):** Builds both an un-mirrored right-hand `flm ` shell (`fr00`, `0x0259`) and an X-mirrored outward-wound left-hand `fll ` shell (`f0lh`, `0x0249`, `h12=0x0004`) plus per-hand fist-locked embers (`gp00`/`g0lh`, `h12=0x0404`), cleanly masking off the interior finger-grip bar and tapering acute horn/wing tips.
  * **Translucent Steel-Revealing Glaze (`Part A`):** 100% outward CW single-sided faces (verified across all 665 DATs) let ornate engravings and carved metal shine directly through the fire.
  * **Manifold Feathered Flame Skirts (`Part B`) & Balanced Single-Edge Blades:** Linearly subdivided 2-strip flame fins extruded along original manifold sharp edges (`alpha: peak → 42% → 0%`) using true per-triangle interior centroids so sharp curved scimitar/katana tips always flare forward cleanly, with balanced edge illumination on single-edged cutting blades (`Tizona`, katanas) as well as double-edged blades (`Excalibur`, `Burtgang`, `Almace`).
* **Universal Dynamic Stance Transfer (`588` Melee Weapons & Shields + `77` Ranged/Instruments):**
  * **Sheathed / Town Idle (`!in1`/`!in3` → `auon`/`auo1` & `!w02`/`!w12`):** Keeps sheathed blades unlit on your back and hips while projecting a velvety dormant torso mist (`wsp `) paired with whisper-fine pinpoint dormant shimmer (`sh1 `, 256×256 DXT3). Dual-wielding two different REMA tiers naturally blends both colors into a fused sheathed body aura.
  * **Drawn / Engaged & Mid-Combat Swaps (`!w01`/`!w11`):** Cleanly extinguishes the idle torso aura across scheduler channels (`0x5F` + `0x1E` with multi-frame sweep protection against late `!in1`/`auon` events during engaged swaps/blinks) and ignites the weapon-mounted 3D flame shell + drifting blade-hugging flame embers (`pi1 `), automatically returning to the serene body shimmer on sheath (`!w02`/`!w12`).
  * **Ranged Weapons & Instruments (`77` DATs):** Dedicated serene dormant torso mist + pinpoint shimmer (`rwsp`/`mwsp`/`gwsp`/`ewsp`/`pwsp` + `rshm`/`mshm`/`gshm`/`eshm`/`pshm`).
* **Blade-Calibrated Curved-Spine Floating Flame Embers (`pi1 `):**
  * Organic floating ember clusters (replacing oversized anime star bursts) with blade-length-proportional drift velocity and lifetime so dagger embers gently trail ~6–8 cm past the tip while 2H blades carry longer ember wakes.
  * Every axial ember emitter samples the weapon's real `0x2A` cross-section `(cx, cy)` at its Z station, keeping embers dead-center along curved scimitars and katanas (`Tizona`, `Kogarasumaru`, `Amanomurakumo`, `Masamune`, `Murgleis`, `Nagi`).
* **5 Bespoke Vana'diel-Native Tier Fire Palettes & Scroll Cadences:**
  * **Relic** — *Sovereign Gold* (molten solar amber-gold flame)
  * **Mythic** — *Celestial Sapphire* (3-tone deep indigo → royal sapphire → astral cyan fire)
  * **Ergon** — *Sovereign Aquamarine* (luminous sea-glass teal-cyan flame)
  * **Empyrean** — *Imperial Crimson* (forged ember crimson-orange flame, zero pink washout)
  * **Prime Stage 5** — *Sovereign Amethyst* (void-violet & regal amethyst flame)
* **Native All-7-Race Skeletal Scale Inheritance + Elvaan Male `0x0379` Fix:** Uses native `1.00×` (`op 0x0F = 0.1000`, matching retail `ROM/352/30..36.DAT`) across all 7 races (`HumeM`, `HumeF`, `ElvaanM`, `ElvaanF`, `Tarutaru`, `Mithra`, `Galka`) so FFXI's weapon-bone matrix scales every race's aura 1:1 automatically—with surgical `1 / 1.15` (`0.0870`) compensation strictly on Elvaan Male 1H Mainhand (`0x0379`, non-GKT) for Elvaan Male's unique `jref[44] = bone 52 (1.15)` animation scale.
* **Zero Texture Loss:** Inherits `77` `NextHD` and `21` `ChromaGlamour` weapon DATs verbatim (`567` retail + `77` NextHD + `21` ChromaGlamour = `665` total).

## Installation

Drop this `Regal_REMA_Glows_Blade` folder directly into:
```text
Windower4/addons/XIPivot/data/DATs/Regal_REMA_Glows_Blade
```

Add `Regal_REMA_Glows_Blade` to your XIPivot `settings.xml` **ahead of** `NextHD` / `ChromaGlamour` (enable **one** `Regal_REMA_Glows*` preset at a time):
```text
//pivot add Regal_REMA_Glows_Blade
```
Then run `//lua r xipivot` and re-equip your weapon (or zone).
