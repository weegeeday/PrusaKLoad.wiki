<p align="center">
  <img src="https://raw.githubusercontent.com/weegeeday/PrusaKLoad/main/assets/Logo.png" alt="PrusaKLoad" width="460">
</p>

PrusaKLoad is a Klipper plugin that brings Prusa MK4S filament handling to Klipper printers. Insert filament while idle and the printer asks which material you loaded, heats the nozzle, feeds and purges filament, and asks whether the color is clear before cooling down. Before a print starts, PrusaKLoad checks the G-code material metadata against the tracked filament and warns you if they do not match.

## How It Looks

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Mainsail and Fluidd</strong><br>
      <img src="https://raw.githubusercontent.com/weegeeday/PrusaKLoad/main/assets/mainsail-webui.gif" alt="Mainsail Web UI" width="100%">
    </td>
    <td width="50%" valign="top">
      <strong>Physical Klipper LCD</strong><br>
      <img src="https://raw.githubusercontent.com/weegeeday/PrusaKLoad/main/assets/printer-display-lcd.gif" alt="Physical Klipper LCD Menu" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>KlipperScreen (Load Flow)</strong><br>
      <img src="https://raw.githubusercontent.com/weegeeday/PrusaKLoad/main/assets/klipperscreen-load.gif" alt="KlipperScreen Load Flow" width="100%">
    </td>
    <td width="50%" valign="top">
      <strong>KlipperScreen (Material Mismatch)</strong><br>
      <img src="https://raw.githubusercontent.com/weegeeday/PrusaKLoad/main/assets/klipperscreen-mismatch.gif" alt="KlipperScreen Material Mismatch Flow" width="100%">
    </td>
  </tr>
</table>

## Wiki Pages

| Page | Covers |
|---|---|
| [Installation](Installation) | Cloning the repo, `install.sh` flags, Moonraker `update_manager`, and uninstalling |
| [Configuration](Configuration) | Every `[prusa_kload]` option: sensors, load/unload kinematics, parking, hooks, timeouts, Happy Hare compatibility, and persistence |
| [Materials and Slicers](Materials-and-Slicers) | Built-in MK4S presets, custom `[prusa_kload_material]` sections, slicer metadata parsing, and `PRINT_START` checks |
| [UI and LCD Setup](UI-and-LCD-Setup) | Mainsail, Fluidd, and KlipperScreen prompt dialogs plus physical Klipper LCD menu setup |
| [G-Code Commands](GCode-Commands) | All `PRUSA_KLOAD_*` commands, `LOAD_FILAMENT`/`UNLOAD_FILAMENT` overrides, Moonraker HTTP/WebSocket API, `printer.prusa_kload` status fields, and the JSON state file |
| [Troubleshooting](Troubleshooting) | Sensor polarity, debouncing, `max_extrude_only_distance`, `min_extrude_temp`, unhomed loading, and missed mismatch checks |

## What PrusaKLoad Does

- Pushing filament into the sensor while idle opens a material picker, heats the nozzle to the preset temperature, feeds and purges filament, and asks if the purged color is clear (`Yes`, `Purge More`, `Retry`, or `Cancel`).
- Running `UNLOAD_FILAMENT` or `PRUSA_KLOAD_UNLOAD` heats to the tracked material's unload temperature (or asks which material to use when unknown), runs optional ramming and cooling strokes, retracts clear of the gears, and waits for you to pull the filament out.
- Standard `LOAD_FILAMENT` and `UNLOAD_FILAMENT` commands are automatically overridden on startup (configurable via `override_load_unload`) so built-in KlipperScreen and web UI buttons use PrusaKLoad out of the box.
- The tracked material is saved atomically to a JSON file and exposed via `printer.prusa_kload` so Klipper, macros, and Moonraker API clients can read it across restarts.
- Before starting a print through `SDCARD_PRINT_FILE`, PrusaKLoad reads the first and last 64 KB of the G-code file for slicer material comments. If the file asks for a different material, you can swap filament (which unloads, loads the new material, and starts the print automatically), force continue, or cancel.
- If Happy Hare (`[mmu]`) is installed, PrusaKLoad detects it automatically, logs a console notice, stands down while the MMU is active, and wakes up automatically when you switch Happy Hare to bypass or disabled mode.
