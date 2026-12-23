# DatFiles

Modular DAT overrides for Final Fantasy XI via **[XIPivot](https://github.com/Darkdoom/XIPivot)**.

## Installation

Drop any pack folder into your XIPivot directory:

```text
Windower4/addons/XIPivot/data/DATs/
├── Regal_REMA_Glows/              # Refined & Majestic 512x512 REMA/Ergon/Prime glows
├── Regal_REMA_Glows_Radiant/      # Luminous & Radiant 512x512 REMA/Ergon/Prime glows
├── Regal_REMA_Glows_Blade/        # True-Mesh Blade Flame Aura + Universal Stance Transfer (v5.9)
├── Regal_Aeonic_Glows/            # Standalone Aeonic Auras — Unified Rainbow Radiance + Subtle Darkness Umbra (16 weapons, all 7 races)
├── Regal_Aeonic_Glows_Skillchain/ # [Legacy Variant] Standalone Aeonic Auras — Retail Lv.4 Skillchain DNA Edition (ROM/348/42 & 43)
├── Regal_Ambuscade_Glows/         # v4 Living Weapon HD Remaster — 13 Stage 5 Ambuscade & 4 Unique Pulse Weapons (175 DATs, all 7 races)
├── Permanent_Job_Auras/           # Continuous /jobemote auras for 10 jobs: WAR, MNK, BLM, RDM, PLD, DRG, PUP, SCH, GEO & RUN (64 DATs, all 8 races)
├── HD_WS/                         # 4x HD Weaponskills & Skillchains
├── HD_VFX/                        # 4x HD Spells, Job Abilities, Avatars & Remaining WSs
├── HD_COMBAT/                     # 4x HD Hit Sparks, Casting Rings, Status Auras & Monster TP Moves
├── Tronmenos/
│   └── ROM3/3/82.DAT
├── GokuTrackSuit/
│   └── ROM/339/
│       ├── 25.DAT
│       └── 26.DAT
└── GalkaMechExperiment/
    └── ROM/
        ├── 363/58.DAT
        └── 372/58.DAT
```

Enable in XIPivot via in-game Windower console (or list in `addons/XIPivot/data/settings.xml`, placing glow packs ahead of `NextHD`/`ChromaGlamour`):
```text
//pivot add Regal_REMA_Glows_Blade
//pivot add Regal_Aeonic_Glows            # or Regal_Aeonic_Glows_Skillchain (pick one; zero overlap with REMA!)
//pivot add Regal_Ambuscade_Glows         # zero overlap with REMA or Aeonic!
//pivot add Permanent_Job_Auras
//pivot add HD_WS
//pivot add HD_VFX
//pivot add HD_COMBAT
//pivot add Tronmenos
//pivot add GokuTrackSuit
//pivot add GalkaMechExperiment
```

---

## Packs

### Regal_REMA_Glows, Regal_REMA_Glows_Radiant & Regal_REMA_Glows_Blade (512×512 Relic, Mythic, Ergon, Empyrean & Prime Glows)

* **Target**: All **665** glowing Relic (`147`, incl. `Aegis`), Mythic (`203`), Ergon (`21` — `Idris` & `Epeolatry`), Empyrean (`147`), and Stage 5 Prime (`147`, incl. `Duban`) DATs across all 7 races.
* **Three Companion Presets** *(install one at a time)*:
  * **[`Regal_REMA_Glows`](Regal_REMA_Glows/)** — **Refined & Majestic**: Dignified translucent liquid-ether silk plumes + pinpoint 4/8-point diamond starlight motes.
  * **[`Regal_REMA_Glows_Radiant`](Regal_REMA_Glows_Radiant/)** — **Luminous & Radiant**: Fuller weave, grander plume scale, and bolder starlight flares with fog-proof zero-alpha borders and photographic HDR shoulder rolloff.
  * **[`Regal_REMA_Glows_Blade`](Regal_REMA_Glows_Blade/)** *(v5.9)* — **True-Mesh Blade Aura & Universal Stance Transfer**: Extrudes every weapon's own `0x2A` 3D geometry into a translucent steel-revealing glaze with feathered sharp-edge flame skirts, dual-hand mirrored H2H shells (`flm ` right / `fll ` left on retail `0x0259`/`0x0249`), curved-spine-tracking embers, automatic all-7-race skeletal scale inheritance, and **universal stance transfer across all 588 melee weapons & shields** (serene dormant body shimmer when sheathed — including dual-wield color fusion → cleanly extinguishes torso glow and ignites onto the drawn weapon in combat, including mid-combat weapon swaps/blinks).
* **5 Canonical Jewel Palettes**: Sovereign Gold (**Relic**), Celestial Sapphire (**Mythic**), Sovereign Aquamarine (**Ergon**), Imperial Crimson (**Empyrean** — zero pink washout), and Sovereign Amethyst (**Prime Stage 5**), with unique per-tier 16-byte texture tags, 100% preserved `NextHD` / `ChromaGlamour` weapon model textures, and **native First-Person Body-Glow Culling (`UPD op 0x48`)** across all body-mounted glows so pressing `V` (or zooming tight into your back) cleanly fades torso mist/sparkles to zero without addons or hooks.

#### In-Game Showcase (`Regal_REMA_Glows_Blade` v5.9 — True-Mesh Blade Aura & Universal Stance Transfer)

<p align="center">
  <img src="https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_dual_daggers.jpg" alt="Dual-Wield Drawn Stance — Carnwenhan (Mythic Sapphire) &amp; Twashtar (Empyrean Crimson)" width="760" />
</p>

| Idris (Ergon Aquamarine — 1:1 Crystal & Prongs) | Verethragna (Empyrean Crimson — Sculpted H2H Horns) |
|:---:|:---:|
| ![Idris Ergon Aquamarine](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_idris.jpg) | ![Verethragna Empyrean Crimson](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_verethragna.jpg) |

| Varga Purnikawa (Prime Amethyst — Dual-Hand Mirror Lock) | Spharai (Relic Gold — Dual-Hand Lock & Embers) |
|:---:|:---:|
| ![Varga Purnikawa Prime Amethyst](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_varga.jpg) | ![Spharai Relic Gold](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_spharai.jpg) |

| Carnwenhan (Mythic Sapphire Close-Up) | Dual-Wield Sheathed Aura (Fire & Ice Stance Transfer) |
|:---:|:---:|
| ![Carnwenhan Mythic Sapphire](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_carnwenhan.jpg) | ![Dual-Wield Sheathed Fire and Ice](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_dual_sheathed.jpg) |

> [!TIP]
> **Have REMAs, Ergons, or Stage 5 Primes? Help Us Test All 665 DATs!**
> With 665 race/weapon combinations across 16 weapon classes and 7 player races, live in-game screenshots are the fastest way to catch subtle racial skeleton quirks! Community & live testing already delivered major engine breakthroughs through **v5.9**:
> - **True Dual-Hand H2H Engine Lock (`v5.9`)**: Re-anchored all 35 Hand-to-Hand DATs to retail 3D-mesh H2H weapon bones (`0x0259` right / `0x0249` left, `h12=0x0004` shells + `h12=0x0404` fist-locked embers), generated dedicated un-mirrored `flm ` (Right) + X-mirrored `fll ` (Left) shells so asymmetric knuckle guards (`Spharai`, `Varga Purnikawa`, `Kenkonken`) lock 1:1 on **both** hands simultaneously, masked off the interior fist grip bar, and tapered sharp horn/wing tips (`Verethragna`, `Glanzfaust`).
> - **Mid-Combat Engaged Weapon Swaps & Blinks (`v5.9`)**: Fixed `auon`/`auo1` (`!in1`/`!in3`) racing with `!w01`/`!w11` when swapping weapons or blinking while already engaged so the newly equipped weapon immediately ignites its blade aura without falling back to torso glow.
> - **All-7-Race Native Scale Fix & Elvaan Male `0x0379` Calibration (`v5.7`)** *(shout-out to **Asura.Miketrout** on FFXIAH for Excalibur, Idris & Burtgang Tarutaru captures!)*: Confirmed `h12=0x0000` weapon-bone emitters natively inherit each race's skeleton scale (fixing Tarutaru/Hume/Mithra/Galka scaling across the board), calibrated Elvaan Male 1H mainhand (`0x0379`) to exact `1 / 1.15` (`0.0870`), and balanced single-edged curved blades (`Tizona`, katanas).
>
> If you own a REMA on any race—especially scythes, shields, Tarutaru, Mithra, or Galka—**please open an Issue (or post on [FFXIAH](https://www.ffxiah.com/forum/topic/59232/rema-glow-mods/)) with a screenshot** of anything that looks off or awesome!

<p align="center">
  <img src="https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_tizona_almace_wip.jpg" alt="Live REMA Testing — Almace (Empyrean Crimson) and Tizona (Mythic Sapphire, pre-v5.6 calibration)" width="760" />
</p>

<details>
<summary>Real-DAT 3D Audits — 8-Weapon Close-Up &amp; All 16 Weapon Classes</summary>

| 8-Weapon High-Res Real-DAT Close-Up | All 16 Weapon Classes (Real-DAT 3D Audit) |
|:---:|:---:|
| ![8-Weapon Close-Up Audit](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_v5_closeup.png) | ![All 16 Weapon Classes 3D](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_blade_16_classes_3d.png) |

</details>

#### In-Game Showcase (`Regal_REMA_Glows_Radiant` — All 5 Tiers)

| Relic (Sovereign Gold) | Mythic (Celestial Sapphire) | Ergon (Sovereign Aquamarine) | Empyrean (Imperial Crimson) | Prime Stage 5 (Sovereign Amethyst) |
|:---:|:---:|:---:|:---:|:---:|
| ![Relic Radiant](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_radiant_relic.jpg) | ![Mythic Radiant](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_radiant_mythic.jpg) | ![Ergon Radiant](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_radiant_ergon.jpg) | ![Empyrean Radiant](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_radiant_empyrean.jpg) | ![Prime Radiant](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_radiant_prime.jpg) |

#### In-Game Showcase (`Regal_REMA_Glows` — Refined & Majestic)

| Relic (Refined) | Prime Stage 5 (Refined) |
|:---:|:---:|
| ![Relic Refined](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_refined_relic.jpg) | ![Prime Refined](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_refined_prime.jpg) |

<details>
<summary>5-Tier Texture & Sprite Comparison Sheets (Refined vs. Radiant)</summary>

| Refined & Majestic (`Regal_REMA_Glows`) | Luminous & Radiant (`Regal_REMA_Glows_Radiant`) |
|:---:|:---:|
| ![Regal REMA Glows Refined](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_rema_glows_refined.png) | ![Regal REMA Glows Radiant](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/regal_rema_glows_radiant.png) |

</details>

---

### Regal_Aeonic_Glows *(Standalone Aeonic Weapon & Body Auras — v1.2)*

> [!NOTE]
> **Status: v1.2 — Verified Across All 147 Aeonic DATs**
> Structurally verified across all **147** Aeonic DATs (`147/147` clean EOF, `0` parse errors, `0` exposed tips, `0` first-person leaks, `0` running drift fails, zero file overlap with `Regal_REMA_Glows*`, `100%` `NextHD` weapon textures preserved). Feedback & screenshots welcome on **[FFXIAH](https://www.ffxiah.com/forum/topic/59232/rema-glow-mods/)** or via a GitHub Issue!

* **Target**: All **16** Aeonic Weapons & Shield (**147** active DATs across all 7 player races in `ROM/342–345`, including dual-wield offhands, `Srivatsa`, and ranged/instrument weapons) — completely detached from `Regal_REMA_Glows*` so you can enable or disable Aeonic auras independently in XIPivot!
* **Recommended Primary Pack — [`Regal_Aeonic_Glows`](Regal_Aeonic_Glows/) *(Unified Rainbow Radiance + Subtle Darkness Umbra Edition)***:
  * **RADIANCE (`98` DATs — Light SC):** `Godhands` (dual-hand mirror), `Aeneas`, `Lionheart`, `Chango`, `Heishi Shorinken`, `Dojikiri Yasutsuna`, `Tishtrya`, `Fail-Not`, `Fomalhaut`, `Marsyas`, `Srivatsa` — iridescent **Rainbow / Prismatic Starlight** true-mesh blade fire + multicolored 4-pt starlight motes + matching subtle rainbow body aura, calibrated to a calm starlight XIris light floor (`0.75–0.77`).
  * **UMBRA (`49` DATs — Dark SC):** `Sequence`, `Tri-edge`, `Anguta`, `Trishula`, `Khatvanga` — **Subtle Darkness (Abyssal Void)** true PS2 GS alpha-blended (`op 0x1E = 0x44`) obsidian-violet/crimson blade shell + bone-locked dark shadow smoke + restrained subtle event-horizon crackle veins + void shard sparks + matching **true alpha-blended subtle darkness sheathed body aura**.
  * **Clean Weapon-Centric Stance Transfer (Zero Ground Rings):** Subtle dormant enchantment while sheathed (with native `UPD op 0x48` First-Person culling) → ignites onto tight, guard-cleared sculpted blade shells in combat, with hollow-cutout preservation (`Trishula`, `Chango`) and straightened katana/GKT tips (`Dojikiri`, `Heishi`).
* *(Optional alternate variant still available: [`Regal_Aeonic_Glows_Skillchain`](Regal_Aeonic_Glows_Skillchain/) — install **one** Aeonic pack at a time.)*

| Unified Rainbow Radiance + Subtle Darkness Umbra (`Regal_Aeonic_Glows`) | Retail Skillchain DNA Variant (`Regal_Aeonic_Glows_Skillchain`) |
|:---:|:---:|
| ![Unified Aeonic Blade Simulation](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/aeonic_celestial_ground.png) | ![Skillchain Blade Simulation](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/aeonic_skillchain_ground.png) |

<details>
<summary>Aeonic Procedural Texture Sheets</summary>

| Unified Edition Textures (`Regal_Aeonic_Glows`) | Skillchain DNA Textures (`Regal_Aeonic_Glows_Skillchain`) |
|:---:|:---:|
| ![Unified Textures](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/aeonic_celestial_textures.png) | ![Skillchain Textures](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/aeonic_skillchain_textures.png) |

</details>

---

### Regal_Ambuscade_Glows *(v4 — Living Weapon HD Remaster for Ambuscade & Unique Pulse Weapons)*

* **Target**: All **13 Stage 5 (Pulse) Ambuscade Weapons** (`126` DATs: `Karambit`, `Tauret`, `Naegling`, `Nandaka`, `Dolichenus`, `Lycurgos`, `Shining One`, `Drepanum`, `Gokotai`, `Hachimonji`, `Maxentius`, `Xoanon`, `Ullr`) plus **4 unique Classic Pulse Weapons** with no Ambuscade counterpart (`49` DATs: `Sagasinger`, `Asteria`, `Gusterion`, `Tenkomaru`) = **175 DATs** across all 7 player races (Main + Sub + Range; zero file overlap with `Regal_REMA_Glows*` or `Regal_Aeonic_Glows*`).
* **Pure HD Retail Remaster (Zero Generic Blade Shells, Zero Sheathed Glows, Zero XIris Floodlights):** Keeps 100% bare forged steel and each weapon's authentic retail VFX charm (`init = op 0x9A` so weapons stay completely dark while sheathed, authentic retail VFX subdirs preserved), upgrading all 38 sprites to silky retail-calibrated `256×256` / `512×128` / `512×256` / `512×512` DXT3 textures (fixing retail bugs like Naegling's X-axis Ferris-wheel sparks, Dolichenus's `oy01` stop typo, and Ullr's dangling `lgin -> lop1`, while inheriting `ChromaGlamour` on Ullr).
* **Full 3-Stage Living Combat Lifecycle (Main & Offhand):** Drawn Idle (`!w01`/`!w11`, adding sparse organic twinkles every `~3–4.7s` on `Maxentius`, `Gusterion`, and `Tenkomaru`) + Swing Flares (`skaz -> !wsr` / `skal -> !wsl`) + Melee Contact Impact Bursts (`ef h -> !whr` / `efhl -> !whl` alongside `hit1`, plus `eflg -> kira` on `Ullr` shot release) — see [`Regal_Ambuscade_Glows/README.md`](Regal_Ambuscade_Glows/README.md) for the full weapon breakdown.

<details>
<summary>Ambuscade &amp; Unique Pulse HD Texture Gallery (38 Retail-Calibrated DXT3 Sprites)</summary>

<p align="center">
  <img src="https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/ambuscade_pulse_hd_textures.png" alt="Regal_Ambuscade_Glows v4 HD Texture Gallery" width="760" />
</p>

</details>

---

### Permanent_Job_Auras *(10 Continuous `/jobemote` Auras — All 8 Races)*

* **Target**: **64 DATs** across all 8 player race/gender models — **WAR & MNK** (`ROM/259`), **BLM** dark wings, **RDM** crimson rose aura, **PLD** holy radiance, **DRG** dragon wings, **PUP** permanent Overload, **SCH** floating lightbulb (`ROM/259–261`), and **GEO** Moogle parts & **RUN** cyan ground rune circle (`ROM/338`). Every unrequested sibling job in shared DATs (`WHM`, `THF`, `DRK`, `NIN`, `COR`, `DNC`) stays **100% byte-for-byte retail**.
* **Changes**: Converts all 10 `/jobemote` effects into seamless `0x73`-looping auras/props (`lopw`, `lopm`, `lopb`, `lopr`, `lopp`, `lopd`, `lopq`, `lops`, `lopg`, `lopn`) after playing each emote's retail opening animation, burst, and SFX once — with cloned steady-pose crossfaded generators where needed (BLM/DRG wings, RDM/PLD halos, SCH lightbulb) and **native First-Person Culling (`UPD op 0x48` + `GEN op 0x0A`)** across all 10 jobs so pressing `V` clears your camera cleanly.
* **Status**: Structurally verified (`0` errors across all 64 DATs in `ximtool.jar`); `WAR`, `MNK`, `DRG` & `BLM` live-tested, Wave 2 (`RDM`, `PLD`, `PUP`, `SCH`, `GEO`, `RUN`) ready for live testing — see [`Permanent_Job_Auras/README.md`](Permanent_Job_Auras/README.md) for install notes and per-job details.

---

### HD Combat VFX Suite (`HD_WS` + `HD_VFX` + `HD_COMBAT`)

Modular 3-pack **4× HD (up to 512×512) 0xA1 (3TXD) DXT3** visual overhaul across **7,417** combat VFX DATs with 100% faithful retail color palettes, 2×2 Nyquist de-dithering, tile-aware padding, distance-transform alpha bleed, and 4×4 Bayer-dithered DXT3 alpha:

* **[`HD_WS`](HD_WS/)** (`1,106` DATs): All 15 Hand-to-Hand WSs, all 14 Prime/Relic WS slots, popular endgame WSs across every weapon type, and all 17 Level 1–4 Skillchain bursts (all 7 races).
* **[`HD_VFX`](HD_VFX/)** (`2,878` DATs): All Magic Spells, Job Abilities, Avatar Summons & Blood Pacts, DNC/SCH/SAM/RUN/GEO abilities, and every remaining player WS not in `HD_WS` (all 7 races; cleanly skips custom COR roll overlays).
* **[`HD_COMBAT`](HD_COMBAT/)** (`3,433` DATs): Core `ROM/0/0.DAT` melee hit sparks, criticals, guard/parry/reflect & casting rings (leaving cubemaps/torches/footprints untouched), race-specific status/job auras, recovered large-section spells/BPs, and all Monster & Boss TP move VFX across every expansion.

---

### GokuTrackSuit (Track Shirt & Track Pants - Elvaan Male)

<p align="center">
  <img src="https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/gokutracksuit_hero.png" alt="Son Goku Gi Mod for Elvaan Male" width="480" />
</p>

* **Target**: `ROM/339/25.DAT` (Body 579), `ROM/339/26.DAT` (Legs 579)
* **In-Game Lockstyle**: **Track Shirt** (`#25713`) & **Track Pants** (`#27325`)
* **Changes**: Complete Son Goku Gi costume replacement for Elvaan Male.
  - **5-Joint Leg Kinematics**: Fully weighted Shin (`joint-13`/`joint-7`), Ankle (`joint-14`/`joint-8`), and Toe (`joint-15`/`joint-9`) with Smoothstep Hermite sole curvature—zero tearing or hovering toe caps during the `/heal` kneeling animation.
  - **Zero Z-Fighting Waist Interface**: Flared blue sash ($+1.5\%$) with $6.5\,\text{mm}$ clearance over an inset waistband ($-3.0\%$) textured in matching Royal Blue.
  - **D3D8 Calibrated Shading**: Specular highlights compressed for Vana'diel sunlight; collar line contoured to Elvaan Male Face 10 hair seam.
  - **Hardware Compliant**: Strict $\le 2$ bone weights per vertex.

| In-Game Front Stance | In-Game Back (Turtle / Kai Emblem) | In-Game Kneeling Flex (`/heal`) |
|:---:|:---:|:---:|
| ![Goku Front Stance](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/gokutracksuit_front.png) | ![Goku Back Emblem](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/gokutracksuit_back.png) | ![Goku Kneeling Flex](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/gokutracksuit_kneel.png) |

---

### GalkaMechExperiment (Tarutaru Pilot Cockpit Mod - Galka)

<p align="center">
  <img src="https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/galkamech_hero.png" alt="Galka Mech Suit with Tarutaru Pilot Cockpit" width="480" />
</p>

* **Target**: `ROM/363/58.DAT` (Mithkabob Shirt `#26545` / Body 590), `ROM/372/58.DAT` (Moogle Shirt `#26546` / Body 591)
* **In-Game Lockstyle**: **Mithkabob Shirt** (`#26545`) & **Moogle Shirt** (`#26546`)
* **Changes**: Turns the Galka into a piloted mecha suit! A custom brass-bezel cockpit is cut directly into the Galka's chest cavity, revealing an authentic retail Tarutaru pilot steering the giant with twin flight control levers.
  * **Authentic Retail Geometry**: Features retail Tarutaru head (`ROM/46/98.DAT`), customized with rich anime blue hair and caramel skin, retail **Stars Cap** (`ROM/156/91.DAT`), and retail **Mithkabob Shirt** (`ROM/363/55.DAT`).
  * **Cockpit Interior**: Heavy riveted brass porthole bezel with 8 3D hex bolts, vintage analog dial gauge, warm navigation lantern, and twin flight control sticks.
  * **Modular Cockpit System**: Includes standalone 3D models (`.glb`, `.obj`, `.mtl`), texture atlas, and automated Blender script (`attach_cockpit_to_galka_body.py`) to mount the cockpit onto **any** custom Galka armor or body DAT.
  * **Hardware Skinning Compliance**: Strict Direct3D 8 $\le 2$ bone weights per vertex (`bone0038: 0.85` chest, `bone0037: 0.15` spine), 100% normalized totals.

| Galka Mech Stance | Cockpit & Pilot Close-Up | Standalone Modular Cockpit |
|:---:|:---:|:---:|
| ![Galka Mech Hero](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/galkamech_hero.png) | ![Cockpit Close](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/galkamech_pilot.png) | ![Cockpit Module](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/galkamech_module.png) |

---

### Tronmenos (Zone 37 - Temenos)
* **Target**: `ROM3/3/82.DAT`
* **Changes**: Dark floor and cyan circuit walls/pillars.

| Chamber | Hallway |
|:---:|:---:|
| ![Tronmenos Chamber](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/tronmenos_chamber.jpg) | ![Tronmenos Hallway](https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/tronmenos_hallway.jpg) |

---

## 📚 Technical Documentation
* [Cross-Engine & Topological Equipment Modding Guide](docs/CROSS_ENGINE_AND_TOPOLOGICAL_MODDING_GUIDE.md): Authoritative architectural runbook for porting foreign meshes (FFXIV, anime), Direct3D 8 $\le 2$ bone skinning, 5-joint leg kinematics, waist clearance, and diffuse baking.
* [Character Armor Rigging & Particle Generator Handbook](docs/FFXI_ARMOR_AND_PARTICLES.md): Direct3D 8 skinning limits, submesh partition laws, and particle emitter architecture.
* [FFXI DAT Engineering Technical Knowledge Dump](docs/DAT_KNOWLEDGE_DUMP.md): Raw binary offsets, bitmasks, shader equations, and DXT1 algorithms.
