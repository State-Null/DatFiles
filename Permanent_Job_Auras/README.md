# Permanent_Job_Auras (10 Continuous `/jobemote` Auras — All 8 Races)

> [!NOTE]
> **Live-Test Verified (`WAR`, `MNK`, `DRG`, `BLM`) & New Wave 2 (`RDM`, `PLD`, `PUP`, `SCH`, `GEO`, `RUN` — needs live testing!):**
> Confirmed continuous across **engaged ↔ unengaged**, **`/sitchair`**, and other emotes (e.g. **`/wave`**). Cleared by **zoning** or a **model-blink gear swap** (so blinking a weapon/gear piece doubles as an instant off-switch, or use DressUp blink-prevention to keep your aura active through swaps).
>
> **Zero Sibling Leak Guarantee:** Where two jobs share one retail DAT file, every unrequested sibling job (`WHM`, `THF`, `DRK`, `NIN`, `COR`, `DNC`) has both its subdirectory and root `em00`/`em01` routine preserved **100% byte-for-byte identical to retail**.

Turns **10** retail `/jobemote` visual effects (**WAR**, **MNK**, **BLM**, **RDM**, **PLD**, **DRG**, **PUP**, **SCH**, **GEO**, **RUN**) into **continuous looping auras/props** across all **8 player race/gender models** (**64 DATs total**) — while keeping each emote's opening animation, burst, and sound effects as one-shot activations.

---

## Installation (XIPivot)

Copy the `Permanent_Job_Auras` folder into your XIPivot `DATs` directory:

```text
Windower4/addons/XIPivot/data/DATs/Permanent_Job_Auras/
└── ROM/
    ├── 259/   (WAR/MNK all 8 races + HumeM BLM/RDM/PLD/DRG/PUP/SCH)
    ├── 260/   (HumeF, Elvaan, Tarutaru, Mithra BLM/RDM/PLD/DRG/PUP/SCH)
    ├── 261/   (Mithra PUP/SCH + Galka BLM/RDM/PLD/DRG/PUP/SCH)
    └── 338/   (GEO/RUN all 8 races)
```

| Job Emotes | Effect Looped | Sibling in Same DAT | Races | DAT Paths |
|---|---|---|---|---|
| **WAR & MNK** | Rage Flames / Chakra Aura & Lightning | *(both looped)* | All 8 | `ROM/259/{82, 85, 88, 91, 94, 97, 100, 103}.DAT` |
| **BLM** | Spread Dark Wings | `WHM` *(100% vanilla)* | All 8 | `ROM/259/111`, `ROM/260/{6, 29, 52, 75, 98, 121}`, `ROM/261/16.DAT` |
| **RDM** | Crimson Aura, Shimmer & Swirling Rose Petals | `THF` *(100% vanilla)* | All 8 | `ROM/259/112`, `ROM/260/{7, 30, 53, 76, 99, 122}`, `ROM/261/17.DAT` |
| **PLD** | Golden-Blue Holy Radiance & Sanctuary Waves | `DRK` *(100% vanilla)* | All 8 | `ROM/259/113`, `ROM/260/{8, 31, 54, 77, 100, 123}`, `ROM/261/18.DAT` |
| **DRG** | Glowing Dragon Wings & Rising Sparks | `NIN` *(100% vanilla)* | All 8 | `ROM/259/116`, `ROM/260/{11, 34, 57, 80, 103, 126}`, `ROM/261/21.DAT` |
| **PUP** | Permanent Overload (Red Glow, Smoke & Sparks) | `COR` *(100% vanilla)* | All 8 | `ROM/259/118`, `ROM/260/{13, 36, 59, 82, 105}`, `ROM/261/{0, 23}.DAT` |
| **SCH** | Floating Glowing Lightbulb Overhead | `DNC` *(100% vanilla)* | All 8 | `ROM/259/119`, `ROM/260/{14, 37, 60, 83, 106}`, `ROM/261/{1, 24}.DAT` |
| **GEO & RUN** | Moogle Pom-Pom/Ears/Wings / Cyan Ground Rune Circle | *(both looped)* | All 8 | `ROM/338/{97, 100, 103, 106, 109, 112, 115, 118}.DAT` |

Enable it in-game via Windower console (or add `Permanent_Job_Auras` to `addons/XIPivot/data/settings.xml`):

```text
//pivot add Permanent_Job_Auras
```

*(If you already used a job emote in your current zone before enabling the pack, zone once so FFXI reloads the emote DATs. Want only specific jobs? You can safely delete any DAT group you don't want—each row in the table above is self-contained.)*

---

## How Each Job Emote Works

* **WAR (`/jobemote war`):** Plays the retail opening pose (`motw`), roar SFX (`se0w`), and ignition burst (`casw`) **once**, then seamlessly hands off to `lopw` (`323`-frame period = exact LCM of `17` & `19`) sustaining rising 3D rage flames (`yr05`), floating embers (`pk02`), and crimson core pulses (`glw1`/`glw2`).
* **MNK (`/jobemote mnk`):** Plays the retail opening pose (`motm`), SFX (`se0m`), and ki shockwave burst (`casm`) **once**, then hands off to `lopm` (`465`-frame period) sustaining the golden chakra aura (`aur2`), crackling lightning arcs (`el03`/`el04`), rising sparks (`tb03`), swirling ground/wind rings (`sn06`/`sn07`/`sn10`), and crossfaded golden glow (`gl03`).
* **BLM (`/jobemote blm`):** Plays the retail pose (`motb`), SFX (`se00`), dark-wing unfurl/flap (`wng1`/`wng2`), and feather shower (`hn01..04`) **once**, then hands off at `t=560` to `lopb` (`564`-frame period) spawning steady-pose dark wings (`wnl1`/`wnl2`) locked at full spread size (via FFXI's `0x19` entry-0 sentinel + `op 0x0F` scale lock) with a seamless alpha crossfade (`wlca`).
* **RDM (`/jobemote rdm`):** Plays the retail two-stage flourish (`mw1?`/`mw2?`), rose petal burst (`ros1`), flash (`pp02`), and one-shot SFX (`9170`, `2185` cut off cleanly at `t=520`) **once**, then hands off at `t=84` to `lopr` (`570`-frame period = `15×38` & `19×30`) sustaining crossfaded crimson core glow (`ppl0` + `p0cl`), shimmer (`pp01`), sparkles (`kir0`), magic hex (`hex0`), flourish (`bar0`), and swirling rose petals (`ros0`/`ros2`).
* **PLD (`/jobemote pld`):** Plays the holy chime SFX (`6046`, cleanly stopped at `t=120`) **once** with zero animation lock, while immediately running `lopp` (`465`-frame period = `15×31`) sustaining crossfaded golden-blue holy halo (`grl2` + `grla`), translucent sanctuary ring (`dsc1`), pulsing holy radiance (`grw1`/`gny1`), rising golden waves (`snk1`), and sparkling stars (`kr01`).
* **DRG (`/jobemote drg`):** Plays the retail opening burst (`cst2` + SFX `5168` and one-shot `1057` chime) **once** with zero animation lock, while running `lopd` (`561`-frame period = `17×33 = 11×51`) sustaining crossfaded glowing dragon wings (`wnl1`/`wnl2` + `wial`), wing shimmer (`win3`/`win4`), back glow (`grw1`), and rising sparks (`ghb1`/`ghb2`/`tbb1`).
* **PUP (`/jobemote pup`):** Plays the full retail Overload sequence (red glow, steam blasts `sm01..03`, smoke, sparks, and one-shot SFX `seca`) **once**, then hands off at `t=600` to `lopq` (`600`-frame period) keeping your character permanently Overloaded with red overheat glow & cheek blush (`gl01`/`gl02`/`gl03`/`gl04`), continuously billowing black smoke (`bm01`/`bm02`), and periodic silent short-circuit zaps (`el01`/`el03`/`tb01`/`tb02`).
* **SCH (`/jobemote sch`):** Plays the retail `"ding!"` SFX (`1014`), cartoon bounce-in lightbulb (`den1`), halo (`pp01`), and ignition flashes (`g000`/`g003`) **once**, skips the pop-out flash (`g004`), and hands off at `t=139` to `lops` (`136`-frame period) locking a steady floating lightbulb (`dnl1` locked at `y=-0.4`, scale `0.24`) and warm-yellow glowing halo (`ppl1`, scale `0.46`) overhead with seamless crossfades and zero re-bouncing.
* **GEO (`/jobemote geo`):** Plays the full retail Luopan bell pose (`mot1`/`eff0`) and transformation poof clouds (`bom0`/`bom1`) **once**, then hands off to `lopg` (`572`-frame period) keeping the Moogle pom-pom (`bol0`), ears (`mim0`/`mim1`), nose (`nos0`), and bat wings (`hane`) solid opaque continuously.
* **RUN (`/jobemote run`):** Plays the exact retail rune-carving pose (`rn0?`), SFX (`4020`), and opening rune burst **once**, then hands off at `t=140` to `lopn` (`417`-frame period = `3×139`) sustaining the glowing cyan ground rune circle (`moj1`/`ghi1`/`rg01`/`pp01`/`pp02`/`rgm1`/`obi2`) and rising cyan sparks (`tub1`). *(Per retail FFXI, the ground rune circle stays planted in world space where cast—standing still keeps it lit permanently under you, and walking away leaves the old circle glowing for ~7 seconds before planting a fresh one at your new spot.)*

### Behavior & Lighting Notes
* **Persists across:** combat engagement/disengagement, walking/running, `/sitchair`, and other emotes (`/wave`, etc.).
* **Native First-Person Culling (`UPD op 0x48` + `GEN op 0x0A`):** Pressing `V` (or zooming tightly into your character) natively fades all 10 job emote auras cleanly to zero within `2.0 m` (smoothly returning `2.0..2.6 m` in Third Person) with zero addons or memory hooks—while persistent single-spawn props (wings, lightbulb, Moogle parts) stay silently refreshed behind the scenes so they reappear instantly when exiting First Person.
* **Turns off on:** zoning or a model-blink gear/weapon change (doubles as a quick manual off-switch; enable blink-blocking in DressUp if you want the aura to survive weapon/armor swaps).
* **Clean switching:** Shared pairs (`WAR` ↔ `MNK` and `GEO` ↔ `RUN`) cross-cancel cleanly; re-running any of the 10 emotes resets cleanly without stacking density.
* **XIris Path-Traced Lighting:** All 10 emotes preserve their authentic retail directory tags (never piggybacking on weapon `'aura'` channels). Upstream dynamic lighting support for job emote auras is tracked at [`KraturLabs/XIris#221`](https://github.com/KraturLabs/XIris/issues/221).
