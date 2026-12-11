# Permanent_Job_Auras (WAR, MNK, BLM & DRG Job Emotes)

> [!NOTE]
> **Live-Test Verified (`WAR`, `MNK`, `DRG`) & Updated (`BLM`):** Confirmed continuous across **engaged ↔ unengaged**, **`/sitchair`**, and other emotes (e.g. **`/wave`**). Cleared by **zoning** or a **model-blink gear swap** (so blinking a weapon/gear piece doubles as an instant off-switch, or use DressUp blink-prevention to keep your aura active through swaps). Fixed BLM's `0x19` entry-0 sentinel so dark wings lock cleanly at max spread size instead of slowly re-growing each cycle!

Turns the retail **Warrior (`/jobemote war`)**, **Monk (`/jobemote mnk`)**, **Black Mage (`/jobemote blm`)**, and **Dragoon (`/jobemote drg`)** job emote auras/wings into **continuous looping effects** across all 8 player race/gender models — while keeping each emote's opening animation, burst, and sound effects as one-shot activations.

---

## Installation (XIPivot)

Copy the `Permanent_Job_Auras` folder into your XIPivot `DATs` directory:

```text
Windower4/addons/XIPivot/data/DATs/Permanent_Job_Auras/
└── ROM/
    ├── 259/   (WAR/MNK all 8 races + HumeM BLM & DRG)
    ├── 260/   (HumeF, Elvaan, Tarutaru, Mithra BLM & DRG)
    └── 261/   (Galka BLM & DRG)
```

| Job Emotes | Races Covered | DAT Paths |
|---|---|---|
| **WAR & MNK** | All 8 races/genders | `ROM/259/{82, 85, 88, 91, 94, 97, 100, 103}.DAT` |
| **BLM** *(Dark Wings)* | All 8 races/genders | `ROM/259/111`, `ROM/260/{6, 29, 52, 75, 98, 121}`, `ROM/261/16.DAT` |
| **DRG** *(Dragon Wings)* | All 8 races/genders | `ROM/259/116`, `ROM/260/{11, 34, 57, 80, 103, 126}`, `ROM/261/21.DAT` |

Enable it in-game via Windower console (or add `Permanent_Job_Auras` to `addons/XIPivot/data/settings.xml`):

```text
//pivot add Permanent_Job_Auras
```

*(If you already used a job emote in your current zone before enabling the pack, zone once so FFXI reloads the `ROM/259–261` DATs.)*

---

## How Each Job Emote Works

* **WAR (`/jobemote war`):** Plays the authentic retail opening pose (`motw`), roar SFX (`se0w`), and ignition burst (`casw`, frames `0..115`) **once**, then seamlessly hands off to an infinite `0x73` loop (`lopw`, `323`-frame period = exact LCM of `17` & `19`) sustaining the rising 3D rage flames (`yr05`), floating embers (`pk02`), and crimson core pulses (`glw1`/`glw2`).
* **MNK (`/jobemote mnk`):** Plays the authentic retail opening pose (`motm`), SFX (`se0m`), and ki shockwave burst (`casm`, frames `0..66`) **once**, then seamlessly hands off to an infinite `0x73` loop (`lopm`, `465`-frame period) sustaining the golden chakra aura (`aur2`), crackling lightning arcs (`el03`/`el04`), rising sparks (`tb03`), swirling ground/wind rings (`sn06`/`sn07`/`sn10`), and a crossfaded golden body glow (`gl03`).
* **BLM (`/jobemote blm`):** Plays the authentic retail pose (`motb`), SFX (`se00`), full dark-wing unfurl/flap (`wng1`/`wng2`), and feather shower (`hn01..04`) **once**, then hands off at `t=560` to an infinite `0x73` loop (`lopb`, `564`-frame period) spawning cloned steady-pose dark wings (`wnl1`/`wnl2`) locked in full spread posture (`wlf3=1.0`, preserving each race's exact native scale) with a seamless alpha crossfade (`wlca`) so the wings stay open continuously without shrinking or re-flapping. *(Sibling WHM emote in the same DAT is untouched.)*
* **DRG (`/jobemote drg`):** Plays the authentic retail opening burst (`cst2` + SFX `5168` and one-shot `1057` chime) **once** with zero animation lock, while immediately running an infinite `0x73` loop (`lopd`, `561`-frame period = `17×33 = 11×51`) sustaining crossfaded glowing dragon wings (`wnl1`/`wnl2` + `wial`), shimmering wing pulses (`win3`/`win4`), core back glow (`grw1`), and rising dragon sparks/motes (`ghb1`/`ghb2`/`tbb1`) with zero looping audio. *(Sibling NIN emote in the same DAT is untouched.)*

### Verified Live Behavior
* **Persists across:** combat engagement/disengagement, walking/running, `/sitchair`, and other emotes (`/wave`, etc.).
* **Turns off on:** zoning or a model-blink gear/weapon change (doubles as a quick manual off-switch; enable blink-blocking in DressUp if you want the aura to survive weapon/armor swaps).
* **Clean switching:** Running `/jobemote war` ↔ `/jobemote mnk` cross-cancels cleanly; re-running any of the 4 emotes resets cleanly without stacking density.
