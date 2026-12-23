# Regal_Ambuscade_Glows *(v4 — Living Weapon HD Remaster)*

> [!NOTE]
> **Status: Ready for Testing (v4)**
> Verified across all **175** DATs (`175/175` clean EOF · `0` parse errors · `0` alpha overdrive · `0` timeline anomalies · `0` XIris floodlights · `0` sheathed glow leaks · zero file overlap with `Regal_REMA_Glows*` or `Regal_Aeonic_Glows*`).

A standalone **[XIPivot](https://github.com/Darkdoom/XIPivot)** HD remaster for all **13 Stage 5 (Pulse) Ambuscade Weapons** plus **4 unique Classic Pulse Weapons** that have no Ambuscade counterpart (`175` active DATs across all **7 player races**, Main + Sub + Range).

## Design Philosophy

* **100% Bare Forged Steel — Zero Generic Blade Shells:** Preserves each weapon's authentic retail Pulse identity (molten forge flames, crackling lightning, tumbling stone, dark void smoke, rising ocean bubbles, rainbow prism, diamond starlight, feathered wind scarves) upgraded to silky `256×256` / `512×128` / `512×256` / `512×512` DXT3 textures.
* **Zero Sheathed / Body Glows (`init = op 0x9A`):** Every weapon stays **100% dark while sheathed** on the hip or back.
* **Zero XIris `0.75` Floodlights:** Preserves each weapon's authentic retail VFX subdirectory (`00sw`, `60kn`, `05kb`, `01ka`, `06ro`, etc.) rather than `aura`, keeping stock XIris REMA lamps exclusive to REMAs/Aeonics.
* **Full 3-Stage Living Combat Lifecycle (Main & Offhand):**
  * **Drawn Idle (`!w01` / `!w11`):** Authentic HD drawn weapon effects, plus organic sparse drawn-idle twinkles (`~3–4.7s` cadence) on retail swing-only weapons (`Maxentius`, `Gusterion`, `Tenkomaru`).
  * **On Swing (`skaz -> !wsr` / `skal -> !wsl`):** Tailored elemental swing flares across all 16 melee weapons while keeping 100% of retail swing audio and retail `!wsr` bursts intact.
  * **On Melee Contact (`ef h -> !whr` / `efhl -> !whl`):** Crisp `6–12f` elemental impact bursts right alongside retail `hit1` whenever a swing connects (`Ullr` sparkles on both draw/aim `kalg` and arrow release `eflg`).

## HD Texture Gallery *(38 Unique Retail-Calibrated DXT3 Sprites)*

<p align="center">
  <img src="https://github.com/State-Null/DatFiles/raw/main/.github/screenshots/ambuscade_pulse_hd_textures.png" alt="Regal_Ambuscade_Glows v4 HD Texture Gallery" width="760" />
</p>

## Included Weapons (`17` Weapons · `175` DATs Across All 7 Races)

### All 13 Stage 5 Ambuscade Weapons (`126` DATs)

| Weapon | Slots | Visual Upgrade |
|:---|:---|:---|
| **Karambit** | Main (`478`) | HD curling retail S-flames, silky full-radius hearth orb + claw swing & contact flares |
| **Tauret** | Main / Sub (`847`) | Razor-crisp `512×512` HD forked cyan lightning & sparks + snappy lightning swing & hit |
| **Naegling** | Main / Sub (`848`) | Airy `0x44` alpha-blended HD emerald wind vortex + dainty Z-axis blade-helix sparks (fixes retail Ferris-wheel orbit) + wind swing & hit |
| **Nandaka** | Main (`849`) | Silky billowing cryo mist, crisp hexagonal frost crystals & ice rings + frost swing & hit |
| **Dolichenus** | Main / Sub (`850`) | Zero-stipple silky mineral dust + chiseled faceted rock shards (fixes retail `!w02`/`!w00` `oy01` stop bug) + stone swing & hit |
| **Lycurgos** | Main (`851`) | Exact retail-fitted smooth `256×256` `(1,1)` molten forge radials + HD curling flames + forge swing & hit |
| **Shining One** | Main (`852`) | Seamless `512×256` HD violet thunder wave + electric cyan plasma orbs + thunder swing & hit |
| **Drepanum** | Main (`853`) | Silky curling abyssal shadow smoke + anti-aliased white disc for crisp pitch-black soot + amethyst sparks + void swing & hit |
| **Gokotai** | Main / Sub (`854`) | Zero-scanline `512×128` feathered silver-celadon silk wind ribbon + flourish swing & hit |
| **Hachimonji** | Main (`855`) | Glassy translucent HD rising ocean bubbles + silky sea mist + splash swing & hit |
| **Maxentius** | Main / Sub (`856`) | Razor-crisp 45° diamond starlight bursts on swing (`!wsr`/`!wsl`), hit contact (`!whr`/`!whl`), & sparse drawn-idle twinkles (`!w01`/`!w11`) |
| **Xoanon** | Main (`857`) | Silky curling abyssal void smoke + black soot + amethyst sparks + void swing & hit |
| **Ullr** | Range (`145`) | Inherits `ChromaGlamour` bow model/texture + HD 45° starlight on draw/aim (`kalg`) & shot release (`eflg`) + fixes retail dangling `lgin -> lop1` |

### 4 Unique Classic Pulse Weapons (`49` DATs — No Ambuscade Counterpart)

| Weapon | Slots | Visual Upgrade |
|:---|:---|:---|
| **Sagasinger** | Main / Sub (`528`) | Airy alpha-blended twilight sapphire-violet mist vortices + sapphire swing & hit |
| **Asteria** | Main / Sub (`541`) | Rich iridescent stained-glass rainbow prism (`flm0`) + refined pearl radial core (`gl01`, eliminates whiteout) + golden 45° starlight swing & hit |
| **Gusterion** | Main / Sub (`594`) | Zero-scanline `512×128` feathered crimson-gold crescent ribbon on swing, hit contact, & sparse drawn-idle breeze |
| **Tenkomaru** | Main (`602`) | `512×256` & `256×256` HD 3D storm-blue katana lightning on swing, thunder contact snap, & sparse static drawn-idle crackle |

## Installation

Drop the pack folder into your XIPivot directory:
```text
Windower4/addons/XIPivot/data/DATs/Regal_Ambuscade_Glows
```

Enable in XIPivot (ahead of `NextHD` / `ChromaGlamour`; zero overlap with `Regal_REMA_Glows*` or `Regal_Aeonic_Glows*`):
```text
//pivot add Regal_Ambuscade_Glows
```
Then run `//lua r xipivot` and re-equip your weapon (or zone).
