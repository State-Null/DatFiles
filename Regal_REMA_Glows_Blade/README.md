# Regal_REMA_Glows_Blade (v5.6 — True-Mesh Blade Aura & Universal Stance Transfer)

A bespoke **weapon-mounted true-mesh flame aura** companion preset to [`Regal_REMA_Glows`](../Regal_REMA_Glows) and [`Regal_REMA_Glows_Radiant`](../Regal_REMA_Glows_Radiant), covering all **665** glowing Relic (`147`, incl. `Aegis`), Mythic (`203`), Ergon (`21` — `Idris` & `Epeolatry`), Empyrean (`147`), and Stage 5 Prime (`147`, incl. `Duban`) DATs across all **7 player races** and all **16 weapon classes**.

<p align="center">
  <img src="https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_dual_daggers.jpg" alt="Dual-Wield Drawn Stance — Carnwenhan (Mythic Sapphire) and Twashtar (Empyrean Crimson)" width="760" />
</p>

| Carnwenhan (Mythic Sapphire — Drawn Close-Up) | Dual-Wield Sheathed Aura (Fire & Ice Stance Transfer) |
|:---:|:---:|
| ![Carnwenhan Mythic Sapphire](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_carnwenhan.jpg) | ![Dual-Wield Sheathed Fire and Ice](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_dual_sheathed.jpg) |

> [!TIP]
> **Own a REMA, Ergon, or Stage 5 Prime? Help Us Test All 665 DATs!**
> Because FFXI's per-race skeletons and weapon bones have subtle quirks across 7 races × 16 weapon classes, live screenshots from players are hugely valuable! In the pre-v5.6 test capture below, **Almace** (right) aligned dead-flush right out of the box while **Tizona** (left) revealed an Elvaan Male `0x0379` mainhand scale quirk—which we immediately calibrated in **v5.6** alongside curved-blade spine tracking for embers. If you spot any weapon/race combo that sits slightly off (or want to share a cool shot of your weapon), **please open an Issue** with your race, weapon name, hand slot (main/off), and a screenshot!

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

## Key Features (v5.6)

* **True `0x2A` Weapon-Mesh Extrusion + Auto-Crossguard Detection (`Part A` + `Part B`):**
  * Extrudes every individual weapon's authentic `0x2A` 3D geometry directly rather than fitting generic primitives—conforming accurately to horn-shaped Hand-to-Hand weapons (`Verethragna`, `Spharai`), curved scythe crescents (`Apocalypse`, `Redemption`, `Liberator`, `Foenaria`), ornate axe/polearm/staff/club heads (`Idris`, `Ukonvasara`, `Hvergelmir`), shield rims (`Aegis`, `Duban`), and every sword/dagger/katana profile while leaving grips, shafts, and crossguards cleanly unlit.
  * **Translucent Steel-Revealing Glaze (`Part A`):** 100% outward CW single-sided faces (verified across all 665 DATs) let ornate engravings and carved metal shine directly through the fire.
  * **Manifold Feathered Flame Skirts (`Part B`):** Linearly subdivided 2-strip flame fins extruded along original manifold sharp edges (`alpha: peak → 42% → 0%`) with smooth tip tapering, proportional weapon-length reach, and zero T-junction seam artifacts.
* **Universal Dynamic Stance Transfer (`588` Melee Weapons & Shields + `77` Ranged/Instruments):**
  * **Sheathed / Town Idle (`!in1`/`!in3` → `auon`/`auo1` & `!w02`/`!w12`):** Keeps sheathed blades unlit on your back and hips while projecting a velvety dormant torso mist (`wsp `) paired with whisper-fine pinpoint dormant shimmer (`sh1 `, 256×256 DXT3). Dual-wielding two different REMA tiers naturally blends both colors into a fused sheathed body aura.
  * **Drawn / Engaged (`!w01`/`!w11`):** Cleanly extinguishes the idle torso aura across scheduler channels (`0x5F` + `0x1E`) and ignites the weapon-mounted 3D flame shell + drifting blade-hugging flame embers (`pi1 `), automatically returning to the serene body shimmer on sheath (`!w02`/`!w12`).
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
* **Per-Race & Per-Hand Skeletal Scale Calibration:** Exact `op 0x0F` racial scaling (`em=1.00`, `ef/hm=0.96`, `mt=0.92`, `hf=0.90`, `gl=1.08`, `tr=0.62`) plus **Elvaan Male 1H Mainhand (`0x0379`) `0.805×` skeletal compensation** (matching retail Square Enix `ROM/266/76` vs `83` calibration so Elvaan Male mainhand swords, daggers, axes, and clubs hug their steel blades flush without overshooting).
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
