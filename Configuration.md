# Configuration

PrusaKLoad is configured through a `[prusa_kload]` section in `printer.cfg` or an included file such as `prusa_kload.cfg`. Material presets and custom materials use separate `[prusa_kload_material <NAME>]` sections documented in [Materials and Slicers](Materials-and-Slicers).

## Sensor Configuration

You must configure either `filament_sensor` or `switch_pin`. Specifying both, or specifying neither, raises a Klipper configuration error at startup.

| Option | Type | Default | Description |
|---|---|---|---|
| `filament_sensor` | string | `None` | Existing `[filament_switch_sensor <name>]` or `[filament_motion_sensor <name>]` section to attach to. Accepts either the full section name (`filament_switch_sensor fsensor`) or the short name (`fsensor`). |
| `switch_pin` | string | `None` | Standalone MCU switch pin (supports Klipper modifiers such as `^`, `!`, `~`). Use this when you do not have a separate filament sensor section. |
| `debounce_delay` | float | `1.0` | Seconds the sensor state must remain stable before triggering an insert or remove event (`>= 0.0`). |

### Attach Mode vs. Standalone `switch_pin`

Attach mode (`filament_sensor:`) is recommended when you already have a `[filament_switch_sensor]` or `[filament_motion_sensor]` configured for mid-print runout detection. PrusaKLoad hooks the sensor's `runout_helper.note_filament_present` method without disabling `pause_on_runout`, `runout_gcode`, or `insert_gcode`. While `print_stats.state` is `printing`, PrusaKLoad ignores all sensor transitions so Klipper's native runout handling works normally.

Standalone mode (`switch_pin:`) registers the pin directly through Klipper's `buttons` module. Use it if you only want idle insert/remove automation and do not define a `[filament_switch_sensor]` section.

```ini
# Option A: Attach to an existing sensor (recommended)
[prusa_kload]
filament_sensor: filament_switch_sensor fsensor
debounce_delay: 1.0

# Option B: Standalone switch pin
# [prusa_kload]
# switch_pin: ^!PC15
# debounce_delay: 1.0
```

## Load, Purge, and Unload Kinematics

| Option | Type | Default | Constraint | Description |
|---|---|---|---|---|
| `load_distance` | float | `50.0` | `> 0.0` | Distance (mm) to feed filament from the sensor/gears down to the nozzle melt zone. |
| `load_speed` | float | `15.0` | `> 0.0` | Default feed speed (mm/s) during loading. Can be overridden per material. |
| `purge_distance` | float | `30.0` | `>= 0.0` | Initial purge extrusion distance (mm) after loading (`0` skips initial purge). Can be overridden per material. |
| `purge_more_distance` | float | `20.0` | `> 0.0` | Extra extrusion distance (mm) when you choose **Purge More**. |
| `purge_speed` | float | `4.0` | `> 0.0` | Extrusion speed (mm/s) used for initial purge and **Purge More**. |
| `unload_distance` | float | `80.0` | `> 0.0` | Retraction distance (mm) during unload to clear the extruder gears. |
| `unload_speed` | float | `20.0` | `> 0.0` | Retraction speed (mm/s) for `unload_distance`. |
| `ramming_distance` | float | `10.0` | `>= 0.0` | Forward push and immediate retract distance (mm) before unloading to shape the filament tip (`0` disables ramming). |
| `ramming_speed` | float | `15.0` | `> 0.0` | Speed (mm/s) used for ramming and cooling strokes. |
| `cooling_moves` | int | `1` | `>= 0` | Number of short back-and-forth cooling strokes after ramming (`0` disables). Each stroke moves `min(5.0, unload_distance * 0.25)` mm forward and back. |

PrusaKLoad automatically splits long extrusion or retraction moves into chunks no larger than `[extruder] max_extrude_only_distance`, switches to relative extrusion (`M83`) for the move, and restores absolute extrusion (`M82`) afterward if it was active.

## Parking and G-Code Hooks

| Option | Type | Default | Description |
|---|---|---|---|
| `park_x` | float | `None` | Optional X coordinate (mm) to move the toolhead to before loading or unloading. |
| `park_y` | float | `None` | Optional Y coordinate (mm) to move the toolhead to before loading or unloading. |
| `park_z` | float | `None` | Optional minimum Z height (mm). Lifts to `park_z` if current Z is lower (or after auto-homing). |
| `park_speed` | float | `100.0` | Travel speed (mm/s) for parking moves (`> 0.0`). |
| `auto_home_on_load` | bool | `False` | When `True`, runs `G28` if any required parking axis is unhomed. When `False`, stays in place safely if unhomed. |
| `before_load_gcode` | template | `""` | G-code template run after parking and before heating for a load. |
| `after_load_gcode` | template | `""` | G-code template run after you confirm **Yes (Color Clear)** on a load. |
| `before_unload_gcode` | template | `""` | G-code template run after parking and before heating for an unload. |
| `after_unload_gcode` | template | `""` | G-code template run after filament removal completes an unload. |

If `park_x`, `park_y`, and `park_z` are all omitted, PrusaKLoad never moves X, Y, or Z.

```ini
[prusa_kload]
filament_sensor: fsensor
park_x: 10.0
park_y: 10.0
park_z: 30.0
park_speed: 100.0
auto_home_on_load: False

before_load_gcode:
    SET_LED LED=status RED=1.0 GREEN=0.5 BLUE=0.0
after_load_gcode:
    SET_LED LED=status RED=0.0 GREEN=1.0 BLUE=0.0
```

## Thermal Safety and Timeouts

| Option | Type | Default | Description |
|---|---|---|---|
| `cooldown_after_load` | bool | `True` | Sends `M104 S0` after load confirmation. Always skipped when immediately starting or resuming a pending print after a mismatch swap. |
| `cooldown_after_unload` | bool | `True` | Sends `M104 S0` after unload completes. Skipped when transitioning directly into a swap load. |
| `prompt_timeout` | float | `300.0` | Seconds before an unanswered prompt cancels, closes the dialog, turns off the hotend (`M104 S0`), and returns to `IDLE` (`0` disables timeout). |

## Behavior and Persistence

| Option | Type | Default | Description |
|---|---|---|---|
| `auto_load_on_insert` | bool | `True` | Opens the material picker automatically when filament is inserted while idle and `loaded_filament` is `None`. |
| `clear_on_remove` | bool | `True` | Clears `loaded_filament` to `None` and saves state when filament is pulled out while idle. |
| `check_on_print_start` | bool | `True` | Wraps `SDCARD_PRINT_FILE` to compare G-code material metadata against `loaded_filament`. |
| `override_load_unload` | bool | `True` | Registers or safely wraps `LOAD_FILAMENT` and `UNLOAD_FILAMENT` on `klippy:ready` so KlipperScreen and dashboard buttons use PrusaKLoad without colliding with existing user macros. |
| `happy_hare_compat` | bool | `True` | Auto-detects Happy Hare (`[mmu]`). Stands down while MMU is active and wakes up automatically in bypass (`gate == -2`) or disabled (`enabled == False`) mode. |
| `state_file` | string | `~/printer_data/config/.prusa_kload_state.json` | File path (supports `~` expansion) for persistent JSON storage of the loaded material. |

## Happy Hare (MMU) Compatibility

When `happy_hare_compat: True` (the default) and a `[mmu]` section is present on the printer:

- PrusaKLoad logs a startup notice in the Klipper console and exposes `happy_hare_detected: True` and `happy_hare_active` on `printer.prusa_kload`.
- While Happy Hare is active (`enabled == True` and `gate != -2`), PrusaKLoad ignores sensor edges, skips JSON persistence, lets `SDCARD_PRINT_FILE` pass straight through to Happy Hare's own `MMU_START_CHECK`, forwards `LOAD_FILAMENT` and `UNLOAD_FILAMENT` to Happy Hare's original handlers, and blocks manual `PRUSA_KLOAD_LOAD`, `UNLOAD`, `SWAP`, `CHECK`, `SET_FILAMENT`, and `CLEAR_FILAMENT` commands with a console warning.
- When you switch Happy Hare into bypass mode (`gate == -2`) or disable the MMU (`enabled == False`), PrusaKLoad automatically activates for single-spool loading, tracking, `LOAD_FILAMENT`/`UNLOAD_FILAMENT`, and pre-print mismatch checks.

## Full Starter Configuration

```ini
[prusa_kload]
filament_sensor: filament_switch_sensor fsensor
debounce_delay: 1.0

load_distance: 50.0
load_speed: 15.0
purge_distance: 30.0
purge_more_distance: 20.0
purge_speed: 4.0
unload_distance: 80.0
unload_speed: 20.0
ramming_distance: 10.0
ramming_speed: 15.0
cooling_moves: 1

cooldown_after_load: True
cooldown_after_unload: True
prompt_timeout: 300.0

auto_load_on_insert: True
clear_on_remove: True
check_on_print_start: True
override_load_unload: True
happy_hare_compat: True
state_file: ~/printer_data/config/.prusa_kload_state.json
```
