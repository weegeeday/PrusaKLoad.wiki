# PrusaKLoad

PrusaKLoad is a Klipper plugin that brings Prusa MK4S filament handling to Klipper printers. Insert filament while idle and the printer asks which material you loaded, heats the nozzle, feeds and purges filament, and asks whether the color is clear before cooling down. Before a print starts, PrusaKLoad checks the G-code material metadata against the tracked filament and warns you if they do not match.

## How It Looks

### Mainsail Web UI

![Mainsail Web UI](https://raw.githubusercontent.com/weegeeday/PrusaKLoad/main/assets/mainsail-webui.gif)

### KlipperScreen: Load and Purge Check

![KlipperScreen Load Flow](https://raw.githubusercontent.com/weegeeday/PrusaKLoad/main/assets/klipperscreen-load.gif)

### KlipperScreen: Pre-Print Material Mismatch and Swap

![KlipperScreen Material Mismatch Flow](https://raw.githubusercontent.com/weegeeday/PrusaKLoad/main/assets/klipperscreen-mismatch.gif)

### Physical Klipper LCD Menu

![Physical Klipper LCD Menu](https://raw.githubusercontent.com/weegeeday/PrusaKLoad/main/assets/printer-display-lcd.gif)

## Wiki Pages

| Page | Covers |
|---|---|
| [Installation](Installation) | Cloning the repo, `install.sh` flags, Moonraker `update_manager`, and uninstalling |
| [Configuration](Configuration) | Every `[prusa_kload]` option: sensors, load/unload kinematics, parking, hooks, timeouts, and persistence |
| [Materials and Slicers](Materials-and-Slicers) | Built-in MK4S presets, custom `[prusa_kload_material]` sections, slicer metadata parsing, and `PRINT_START` checks |
| [UI and LCD Setup](UI-and-LCD-Setup) | Mainsail, Fluidd, and KlipperScreen prompt dialogs plus physical Klipper LCD menu setup |
| [G-Code Commands](GCode-Commands) | All `PRUSA_KLOAD_*` commands, `printer.prusa_kload` status fields, and the JSON state file format |
| [Troubleshooting](Troubleshooting) | Sensor polarity, debouncing, `max_extrude_only_distance`, `min_extrude_temp`, unhomed loading, and missed mismatch checks |

## What PrusaKLoad Does

- Pushing filament into the sensor while idle opens a material picker, heats the nozzle to the preset temperature, feeds and purges filament, and asks if the purged color is clear (`Yes`, `Purge More`, `Retry`, or `Cancel`).
- Running `PRUSA_KLOAD_UNLOAD` heats to the tracked material's unload temperature (or asks which material to use when unknown), runs optional ramming and cooling strokes, retracts clear of the gears, and waits for you to pull the filament out.
- The tracked material is saved atomically to a JSON file so Klipper remembers what is loaded across restarts and power cycles.
- Before starting a print through `SDCARD_PRINT_FILE`, PrusaKLoad reads the first and last 64 KB of the G-code file for slicer material comments. If the file asks for a different material, you can swap filament (which unloads, loads the new material, and starts the print automatically), force continue, or cancel.
- Everything installs as standard `klippy/extras/` modules without modifying Klipper core files, and works across Mainsail, Fluidd, KlipperScreen, and physical Klipper `[display]` LCDs.
