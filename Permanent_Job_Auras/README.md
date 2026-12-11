# Permanent_Job_Auras (WAR & MNK Job Emotes)

> [!WARNING]
> **Experimental / Needs In-Game Testing** — Structurally verified (`0` errors across all 8 DATs via custom validator and `ximtool` round-trip parse), but still needs live in-game verification for combat, movement, emote-switching, and edge cases! Please report results or issues on [FFXIAH](https://www.ffxiah.com/forum/topic/59232/rema-glow-mods/) or GitHub Issues.

Turns the retail **Warrior (`/jobemote war`)** and **Monk (`/jobemote mnk`)** job emote auras into **continuous looping auras** across all 8 player race/gender models — while keeping the original emote animation and sound effect as one-shot activations.

---

## Installation (XIPivot)

Copy the `Permanent_Job_Auras` folder into your XIPivot `DATs` directory:

```text
Windower4/addons/XIPivot/data/DATs/Permanent_Job_Auras/
└── ROM/
    └── 259/
        ├── 82.DAT   (Hume Male)
        ├── 85.DAT   (Hume Female)
        ├── 88.DAT   (Elvaan Male)
        ├── 91.DAT   (Elvaan Female)
        ├── 94.DAT   (Tarutaru Male)
        ├── 97.DAT   (Tarutaru Female)
        ├── 100.DAT  (Mithra)
        └── 103.DAT  (Galka)
```

Enable it in-game via Windower console (or add `Permanent_Job_Auras` to `addons/XIPivot/data/settings.xml`):

```text
//pivot add Permanent_Job_Auras
```

*(If you already used a job emote in your current zone before enabling the pack, zone once so FFXI reloads `ROM/259/*.DAT`.)*

---

## How It Works

* **WAR (`/jobemote war`):** Plays the authentic retail opening pose (`motw`), roar SFX (`se0w`), and ignition burst (`casw`, frames `0..115`) **once**, then seamlessly hands off to an infinite `0x73` loop (`lopw`, `323`-frame period = exact LCM of `17` & `19`) sustaining the rising 3D rage flames (`yr05`), floating embers (`pk02`), and crimson core pulses (`glw1`/`glw2`).
* **MNK (`/jobemote mnk`):** Plays the authentic retail opening pose (`motm`), SFX (`se0m`), and ki shockwave burst (`casm`, frames `0..66`) **once**, then hands off to an infinite `0x73` loop (`lopm`, `465`-frame period) sustaining the golden chakra aura (`aur2`), crackling lightning arcs (`el03`/`el04`), rising sparks (`tb03`), swirling ground/wind rings (`sn06`/`sn07`/`sn10`), and a crossfaded golden body glow (`gl03`).
* **Clean Switching:** Running `/jobemote mnk` cleanly extinguishes an active WAR loop (`kilw`), and `/jobemote war` cleanly extinguishes an active MNK loop (`kilm`). Re-running the same emote resets cleanly without stacking density.
* **Known Limitations to Verify:**
  * Active actor emote routines reset on **zoning** (re-run `/jobemote war` or `/jobemote mnk` after zoning).
  * Needs live testing to confirm whether playing another emote (e.g. `/wave`, `/cheer`) evicts the emote DAT or keeps the loop running, and whether a dedicated "aura off" trigger or an equipment/lockstyle-attached zone-proof variant is preferred.
