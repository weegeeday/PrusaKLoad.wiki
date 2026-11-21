# Troubleshooting

## Sensor Wiring, Polarity, and Debounce

### Startup error: `cannot specify both 'filament_sensor' and 'switch_pin'` or `must specify either`
You must set exactly one sensor source in `[prusa_kload]`. Remove `switch_pin` if you are attaching to an existing `[filament_switch_sensor]` or `[filament_motion_sensor]`, or remove `filament_sensor` if you are using a standalone `switch_pin`.

### Startup error: `filament_sensor '<name>' not found`
Check that the `[filament_switch_sensor <name>]` or `[filament_motion_sensor <name>]` section is defined in your config and spelled identically. Both `filament_sensor: fsensor` and `filament_sensor: filament_switch_sensor fsensor` are valid.

### Insert and remove events are inverted
If inserting filament triggers a removal message (or pulling filament out opens the material picker), invert the pin logic with `!` on `switch_pin` (in `[prusa_kload]` for standalone mode, or in your `[filament_switch_sensor]` section for attach mode). For example, change `^PC15` to `^!PC15`, then run `FIRMWARE_RESTART`.

### Picker pops up multiple times or triggers on brief bumps
Increase `debounce_delay` (default `1.0` second) to `1.5` or `2.0`. PrusaKLoad waits for the signal to stay steady for the full `debounce_delay` before acting.

### Insert does not open the picker when idle
Run `PRUSA_KLOAD_STATUS` and check three things:
1. `loaded_filament` is already set. PrusaKLoad only auto-opens the picker on insert when `loaded_filament` is `None`. Run `PRUSA_KLOAD_CLEAR_FILAMENT` if the stored state is stale.
2. `auto_load_on_insert` is set to `False` in `[prusa_kload]`.
3. `state` is not `IDLE` (a previous prompt may still be open). Run `PRUSA_KLOAD_CANCEL` to reset.

## `max_extrude_only_distance`

PrusaKLoad reads `extruder.max_e_dist` (your `[extruder] max_extrude_only_distance`, Klipper default `50.0` mm) and automatically splits long load, purge, and unload moves into smaller `G1 E...` segments so Klipper does not reject them with `Move exceeds maximum extrusion`.

If you still see `Move exceeds maximum extrusion` during a custom `before_load_gcode` or `after_load_gcode` hook, raise `max_extrude_only_distance` in `[extruder]` (for example, `max_extrude_only_distance: 100.0`).

## `min_extrude_temp`

Before heating, PrusaKLoad checks the chosen material's `load_temp` or `unload_temp` against `[extruder] min_extrude_temp` (Klipper default `170` C). If a custom material has a temperature below `min_extrude_temp`, PrusaKLoad refuses to start and reports:

```text
PrusaKLoad: target temperature <X>C is below extruder min_extrude_temp <Y>C
```

Raise the material's `load_temp`/`unload_temp` in `[prusa_kload_material <NAME>]`, or lower `min_extrude_temp` in `[extruder]` if you intentionally print low-temperature materials.

## Unhomed Loading and Parking

By default (`auto_home_on_load: False`), PrusaKLoad never runs `G28` and never moves X, Y, or Z when required axes are unhomed. This prevents `Must home axis first` errors when you insert filament right after powering on the printer.

- If you configured `park_x`, `park_y`, or `park_z` and the toolhead does not move to the park position before loading, the printer is unhomed. Either home first or set `auto_home_on_load: True` if it is safe for your printer to home automatically with filament inserted.
- If `park_x`, `park_y`, and `park_z` are all commented out, the toolhead always stays where it is.

## Material Mismatch Not Triggering

If a print starts without warning when the wrong material is loaded, check the following in order:

1. Confirm `check_on_print_start: True` is set in `[prusa_kload]`.
2. Open the `.gcode` file and verify it contains a supported comment line (such as `; filament_type = PETG` or `;FILAMENT_TYPE:PETG`) within the first 64 KB or last 64 KB. Files with no material metadata are allowed to print without warning.
3. Run `PRUSA_KLOAD_LIST_MATERIALS` to inspect your alias mappings. If `PLA+` is aliased to `PLA`, printing a `PLA+` G-code file while `PLA` is loaded counts as a match.
4. Run `PRUSA_KLOAD_STATUS` to verify what PrusaKLoad thinks is currently loaded.
5. Check how the print is started. Automatic interception wraps `SDCARD_PRINT_FILE`, so if you start prints through a custom macro or external host that streams G-code directly instead of calling `SDCARD_PRINT_FILE`, add `PRUSA_KLOAD_CHECK MATERIAL=<mat>` to your `PRINT_START` macro (see [Materials and Slicers](Materials-and-Slicers)).

## Prompt Timed Out or Stuck State

If you walk away while a dialog is open (such as `CONFIRM_PURGE`), `prompt_timeout` (default `300` seconds) closes the dialog, turns off the hotend (`M104 S0`), and returns PrusaKLoad to `IDLE`. You can also reset out of any state immediately by running `PRUSA_KLOAD_CANCEL`.
