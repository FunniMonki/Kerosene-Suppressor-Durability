# Kerosene-Suppressor-Durability

A [Kerosene](https://github.com/NaVAWU/Kerosene) addon that gives muzzle suppressors wear: every shot fired through a fitted suppressor counts against it, you get a warning when it's running low, and when it wears out it's taken off your gun until you repair it.

The game has no native durability stat for weapon parts, so this addon adds one for suppressors in Kerosene's menu.

![Version](https://img.shields.io/badge/version-1.0.2-blue)
![Kerosene](https://img.shields.io/badge/Kerosene-0.13.0--alpha-orange)

## Features

- **Finds the suppressor on the gun in your hands** — works for both Jason and Lucia, using the same inventory records Kerosene's weapon customization reads.
- **Counts shots** fired through the fitted suppressor.
- **Per-suppressor wear** — every physical suppressor (by its inventory GUID) keeps its own durability, saved between sessions.
- **Warnings** — a corner notification when durability drops to the configured percentage (25% by default).
- **Wears out** — when it reaches 0 shots left, the suppressor is removed from the gun (by default) with the game's own inventory equip call, exactly as if you'd taken the part off. It stays as an unfitted muzzle part on the weapon.
- **Worn out stays worn out** — refitting a dead suppressor won't make it work again until you repair it.
- **Repair** — *Repair Held Suppressor* restores it to full durability and tries to refit it to the gun in your hands; *Reset All Durability* restores every tracked suppressor.
- **Respects Turn Everything Off** — when Kerosene's "Turn Everything Off" is active (or the addon's own *Enabled* switch is off), nothing is counted or removed.

## Requirements

- Kerosene **0.10.0 or newer** (addon API 1.1). Developed and tested with **Kerosene 0.13.0-alpha** and ViceHook 0.10.1 on GTA VI 1.0.2.1 (Vodka).
- The addon is a single `.asi` next to `Kerosene.asi`. Nothing else needs to be patched or replaced.

## Installation

1. Download `SuppressorDurability-1.0.2.zip` from the Releases page (or clone this repo).
2. Copy **`SuppressorDurability.asi`** from the zip into your mods folder next to kerosene.asi:

   ```
   ...\Grand Theft Auto VI\Vodka\mods\
   ```

   It goes right next to `Kerosene.asi`.
3. Start the game. Kerosene loads the addon automatically; it shows up in the addon list and its page is under **Addons → Suppressor Durability**.

To uninstall, close the game and delete `SuppressorDurability.asi`. Optionally delete the addon's data folder to forget saved settings and wear:

```
...\Vodka\mods\Kerosene\addons\local.suppressor-durability\
```

## Usage

Open **Kerosene menu → Addons → Suppressor Durability**. The page has three sections:

### Settings

| Row | Default | What it does |
| --- | --- | --- |
| **Enabled** | On | Count shots through fitted suppressors and wear them out. |
| **Shots Per Suppressor** | 60 | How many shots a suppressor lasts before it wears out (5–500, step 5). |
| **Warn At** | 25% | Show a corner warning when this much durability is left (0–90%, step 5; 0 turns warnings off). |
| **Remove When Worn Out** | On | Take a worn-out suppressor off the weapon automatically. Turn off to only get notified and keep it fitted. |

These settings are saved per row by Kerosene.

### Status

| Row | Shows |
| --- | --- |
| **Held Suppressor** | The suppressor fitted to the weapon in your hands, or the worn-out one that was removed from it, or `None`. |
| **Durability** | Shots left / limit and percent, or `0 / N shots (worn out)`. |
| **Tracked Suppressors** | How many suppressors have saved wear, and how many of those are worn out. |

### Actions

| Row | What it does |
| --- | --- |
| **Repair Held Suppressor** | Resets the suppressor on the weapon in your hands to full durability and refits it if it was removed. Also clears wear if the gun in your hands has no fitted suppressor, only a removed one. |
| **Reset All Durability** | Resets every tracked suppressor to full durability. |

If *Repair Held Suppressor* can't refit the part (for example its muzzle slot is occupied, or the game refuses the fit for that weapon variant), it tells you — refit it through Kerosene's weapon parts menu.

## How it works

- **Which parts count:** muzzle-slot items named *Suppressor*, *Aftermath Suppressor* and *Deever Tech Suppressor* — 52 suppressor parts from Kerosene 0.13.0's weapon-mod catalog (generated from the game's item catalog). Compensators, muzzle brakes, thread caps, and integral (non-removable) barrel suppressors are not tracked.
- **Shot detection:** `PED::TIME_SINCE_PED_LAST_SHOT` (the timer resetting) plus the rising edge of `PED::IS_PED_SHOOTING` for the first shot of a burst, debounced to 0.03 s so one shot counts once. Only shots fired while a tracked suppressor is fitted to the weapon in your hands count.
- **Wear storage:** each suppressor is keyed by its inventory GUID, so two identical suppressors each keep their own wear. Wear is saved every 5 seconds while shooting, and immediately when a suppressor wears out, when repairing, when resetting, and when the addon shuts down.
- **Files:** Kerosene creates and manages these in the addon's data folder:
  - `Kerosene\addons\local.suppressor-durability\values.ini` — menu settings.
  - `Kerosene\addons\local.suppressor-durability\durability.ini` — plain text, one `[record]` per suppressor with saved wear (`guid`, `weapon`, `part`, `used`). Delete it while the game is closed to forget all wear.

## Notes and limitations

- The game doesn't expose suppressor state, so the addon reads your inventory the same way Kerosene's weapon customization does. If Kerosene's weapon parts fitting refuses a part for a gun (some unique variants can reject certain muzzle parts), there is nothing fitted for the addon to track.
- Repair refits the part with the game's own inventory equip call. If that fails because the slot is in use or the weapon variant refuses it, the part is still repaired and stays in the weapon's muzzle slot, unfitted — refit it manually in Kerosene's weapon parts menu.
- The warning and "worn out" notifications use Kerosene's corner notifications.
- When a worn-out suppressor is removed and the gun is in your hands, the gun is redrawn so the suppressor visibly comes off.
- The addon logs to `ViceHook.log` under `local.suppressor-durability` (search *Suppressor Durability*). For troubleshooting, diagnostic lines starting with `diag` show what the addon sees on the held weapon when the weapon changes, after *Reset All Durability*, after a failed *Repair Held Suppressor*, and every 5 seconds while no suppressor is found.

## Building from source

Everything needed is included in `source/` (the addon source, the Kerosene addon header, `build.bat`, and the ViceHook SDK headers). You need MSVC — Visual Studio 2022 or Build Tools with **Desktop development with C++**.

From the `source` folder:

```bat
build.bat
```

It produces `SuppressorDurability.asi` (exports `kerosene_addon_info`, `kerosene_addon_init`, `kerosene_addon_shutdown`; imports only `ViceHook.dll` and `KERNEL32.dll`). Copy it into `Vodka\mods\` next to `Kerosene.asi`.

## Package contents

```
SuppressorDurability-1.0.2/
├── SuppressorDurability.asi     # ready-to-use addon (x64)
├── README.md
└── source/
    ├── suppressor_durability.cpp
    ├── build.bat
    ├── include/kerosene_addon.h
    └── sdk/vicehook/            # ViceHook SDK (MIT, see LICENSE and NOTICE.md)
```

## Credits

- **Kerosene** and its addon API by [NaVAWU](https://github.com/NaVAWU) (addon API by NaVAWU, Kyuhl and contributors).
- **ViceHook SDK** by Ethan Aldrich (MIT); native ids and names from GTA VI NativeDB via ScriptHook VI (CC BY 4.0). See `source/sdk/vicehook/LICENSE` and `NOTICE.md`.
- Suppressor item hashes and inventory layout are based on Kerosene 0.13.0's weapon-mod catalog and inventory code.

## License

This addon is provided as-is for the Kerosene modding community; use it and modify it freely. Bundled ViceHook SDK files remain under their own license (`source/sdk/vicehook/LICENSE`).
