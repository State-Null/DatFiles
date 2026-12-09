# Regal_REMA_Glows_Blade (Weapon-Mounted 3D Solid Blade Aura)

A bespoke **weapon-mounted 3D liquid-fire aura** companion preset to [`Regal_REMA_Glows`](../Regal_REMA_Glows) and [`Regal_REMA_Glows_Radiant`](../Regal_REMA_Glows_Radiant), covering all **665** glowing Relic (`147`, incl. `Aegis`), Mythic (`203`), Ergon (`21` — `Idris` & `Epeolatry`), Empyrean (`147`), and Stage 5 Prime (`147`, incl. `Duban`) DATs across all **7 player races** and all **16 weapon classes**.

<p align="center">
  <img src="https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_helheim.jpg" alt="Helheim Prime Stage 5 Great Sword — Weapon-Mounted 3D Blade Aura" width="460" />
</p>

<details>
<summary>Real-DAT 3D Visual Audit — All 16 Weapon Classes & Per-Race Scaling</summary>

![All 16 Weapon Classes 3D Audit](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_16_classes_3d.png)

</details>

## Key Features
* **Sculpted Per-Class 3D Aura Shells (`0x1F` + Rigid Bone-Locked `0x05`):**
  * **Swords, Great Swords, Daggers, Katanas & Great Katanas (`blade`):** Crossguard-cleared 12-sided lenticular/diamond blade shells linearly interpolated across each weapon's real `0x2A` mesh vertices, preserving flared upper silhouettes (`Epeolatry`, `Caladbolg`) while keeping dagger blades (`Twashtar`, `Vajra`, `Mandau`, `Mpu Gandring`) razor-sleek.
  * **Curved Scythes (`scythe` — `Apocalypse`, `Redemption`, `Liberator`, `Foenaria`):** Dedicated curved crescent shell sweeping directly along the sweeping scythe blade arc while leaving the wooden pole shaft untouched.
  * **Axes, Great Axes, Polearms, Clubs & Staves (`head`):** Wraps the ornate metallic axe blade, spearhead/wings, lantern (`Idris`), or crystal staff head without glowing bare wooden grips.
  * **Shields & Hand-to-Hand (`oval`):** Sheer single-sided jewel shells conforming to shield faces (`Aegis`, `Duban`, including Tarutaru's rotated shield axes) and dual-fist H2H ignition (`0x00A1` right fist + `0x00B1` left fist for `Spharai`, `Verethragna`, `Glanzfaust`, `Varga Purnikawa`).
* **Dynamic 1H Stance Transfer (`Idle Torso Aura → Drawn Blade Ignition`):**
  * **1H Melee Weapons (`415` DATs):** Display a subtle **Regal Refined** torso aura (`0x02B1`) while sheathed in town/Mog House (eliminating floating empty-hand blade artifacts), then smoothly transfer and **ignite directly onto the drawn blade** when engaged (`!w01`/`!w11`), flowing back to the idle aura when sheathed (`!w02`/`!w12`).
  * **2H Back-Mounted Weapons & Shields (`173` DATs):** Always-on 3D weapon aura that rigidly tracks the weapon both strapped to your back/arm and drawn in combat.
  * **Ranged Weapons & Instruments (`77` DATs):** Clean Regal Refined torso aura (`rwsp`/`mwsp`/`gwsp`/`ewsp`/`pwsp`) with zero texture collisions.
* **Edge-Lit Jewel Liquid-Fire & Starlight Motes:**
  * Single-sided outward shells (100% outward CW winding verified across all 665 DATs) with Fresnel-style vertex alpha: translucent velvet over flat blade faces so carved steel/runes shine through, burning rich saturated jewel color along the cutting edges, surrounded by 2-strip Gaussian-falloff wavy flame halo fins and blade-locked `0x0b34` diamond starlight motes.
  * Seamless 512×512 anisotropic streaming liquid-fire DXT3 textures (`op 0x30 = -0.032f` hilt-to-tip scroll) across all 5 canonical tiers: **Relic Gold**, **Mythic Sapphire**, **Ergon Aquamarine**, **Empyrean Crimson**, and **Prime Amethyst**.
* **Per-Race Weapon Scale Calibration:** Exact `op 0x0F` racial scaling (`em=1.00`, `ef/hm=0.96`, `mt=0.92`, `hf=0.90`, `gl=1.08`, `tr=0.62`) so Tarutaru and Galka weapons match their true racial blade dimensions.
* **Zero Texture Loss:** Inherits `77` `NextHD` and `21` `ChromaGlamour` weapon DATs verbatim.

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
