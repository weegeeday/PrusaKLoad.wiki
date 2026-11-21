# Materials and Slicers

PrusaKLoad ships with ten built-in material presets modeled after the Prusa MK4S and parses filament metadata from common slicers to catch material mismatches before a print begins.

## Built-In MK4S Material Presets

| Material | `load_temp` (C) | `unload_temp` (C) | Default `aliases` |
|---|---|---|---|
| `PLA` | `215` | `215` | `PLA+`, `PLA-CF`, `SILK PLA` |
| `PETG` | `230` | `230` | `PETG-CF`, `PET` |
| `ASA` | `260` | `260` | None |
| `ABS` | `255` | `255` | `ABS+` |
| `PC` | `275` | `275` | `PCCF`, `PC-CF` |
| `TPU` | `230` | `230` | `TPU95A` |
| `PA` | `275` | `275` | `NYLON`, `PA12`, `PA6`, `PA-CF` |
| `HIPS` | `220` | `220` | None |
| `PVB` | `215` | `215` | None |
| `FLEX` | `240` | `240` | `TPE` |

Run `PRUSA_KLOAD_LIST_MATERIALS` in the Klipper console at any time to see the active registry, temperatures, and aliases.

## Overriding Built-Ins and Adding Custom Materials

Define `[prusa_kload_material <NAME>]` sections in `prusa_kload.cfg` (or `printer.cfg`) to adjust built-in presets or add new materials. Material names and aliases are stored and matched case-insensitively.

| Option | Required | Default | Description |
|---|---|---|---|
| `load_temp` | Yes for new materials; optional for overrides | Existing preset value | Target nozzle temperature (C) during loading and purging (`> 0.0`). |
| `unload_temp` | No | `load_temp` | Target nozzle temperature (C) during unloading (`> 0.0`). When overriding `load_temp` on a built-in without setting `unload_temp`, `unload_temp` follows the new `load_temp`. |
| `purge_distance` | No | `[prusa_kload].purge_distance` | Material-specific initial purge length in mm (`>= 0.0`). |
| `load_speed` | No | `[prusa_kload].load_speed` | Material-specific load feed speed in mm/s (`> 0.0`). |
| `aliases` | No | Existing aliases (for overrides) or empty | Comma-separated list of slicer material names that resolve to this material. Setting `aliases` on a built-in replaces its default alias list, so include any defaults you want to keep. |

### Example

```ini
# Override built-in PLA with lower load/unload temp and extra aliases
[prusa_kload_material PLA]
load_temp: 210
unload_temp: 210
aliases: PLA+, PLA-CF, SILK PLA, MATTE PLA

# Add a custom carbon-fiber nylon preset
[prusa_kload_material CF-PA]
load_temp: 285
unload_temp: 285
purge_distance: 40
load_speed: 10
aliases: PAHT-CF, PA6-CF
```

Custom materials appear automatically in the Mainsail, Fluidd, and KlipperScreen material picker dialogs. If you use a physical Klipper LCD, see [UI and LCD Setup](UI-and-LCD-Setup) for adding custom menu entries to `prusa_kload_menu.cfg`.

## How Slicer Metadata Is Parsed

When `check_on_print_start: True` is enabled, PrusaKLoad wraps Klipper's `SDCARD_PRINT_FILE` command. Before starting the print, it opens the `.gcode` file in binary mode and reads only the **first 64 KB** and **last 64 KB** so large G-code files are checked in milliseconds without loading the full file into memory.

PrusaKLoad scans comment lines for these keys (case-insensitive, with `:` or `=` separators):

- `filament_type`
- `material_type`
- `material.name`
- `filament`
- `material`

### Supported Slicer Formats

| Slicer | Example G-Code Comment | Parsed Material |
|---|---|---|
| PrusaSlicer / SuperSlicer | `; filament_type = PLA` | `PLA` |
| OrcaSlicer / Bambu Studio | `; filament_type = PETG;PLA` | `PETG` (first tool) |
| Cura | `;FILAMENT_TYPE:ASA` or `;MATERIAL.NAME:ASA` | `ASA` |
| Generic / Simplify3D / IdeaMaker | `; material_type: ABS` or `; filament: TPU` | `ABS` / `TPU` |

For multi-extruder or multi-filament strings separated by `;` or `,` (such as `PETG;PLA` or `PLA,PETG`), PrusaKLoad extracts the first non-empty tool entry and strips surrounding quotes and whitespace.

### Matching Rules

- If the G-code file contains no material metadata, the check passes silently and the print starts immediately.
- If the file declares a material and `loaded_filament` is `None`, PrusaKLoad opens the mismatch dialog showing `Currently loaded: None / Unknown`.
- If both a requested material and a loaded material exist, PrusaKLoad uppercases both names and resolves them through the alias table (for example, `PLA+` resolves to `PLA`). Matching canonical names start the print immediately; different names open the mismatch dialog with Swap Filament, Force Continue, and Cancel Print.

## Optional `PRINT_START` Macro Integration

`SDCARD_PRINT_FILE` interception covers prints started from Mainsail, Fluidd, KlipperScreen, and the LCD SD menu. If you pass the filament type into a custom `PRINT_START` macro (or start prints through a workflow that bypasses `SDCARD_PRINT_FILE`), you can also call `PRUSA_KLOAD_CHECK` inside `PRINT_START`:

```ini
[gcode_macro PRINT_START]
gcode:
    {% set MATERIAL = params.MATERIAL|default("")|string %}
    {% if MATERIAL %}
        PRUSA_KLOAD_CHECK MATERIAL={MATERIAL}
    {% endif %}
    # ... rest of your PRINT_START homing, heating, and bed mesh
```

Pass the material parameter from your slicer's Start G-code.

PrusaSlicer, SuperSlicer, OrcaSlicer, and Bambu Studio:

```gcode
PRINT_START BED=[first_layer_bed_temperature] EXTRUDER=[first_layer_temperature] MATERIAL=[filament_type[0]]
```

Cura:

```gcode
PRINT_START BED={material_bed_temperature_layer_0} EXTRUDER={material_print_temperature_layer_0} MATERIAL={material_type}
```

When `PRUSA_KLOAD_CHECK` detects a mismatch while `print_stats.state` is `printing`, PrusaKLoad issues `PAUSE` and opens the mismatch prompt. Choosing **Force Continue** or finishing **Swap Filament** automatically issues `RESUME`. Choosing **Cancel Print** issues `CANCEL_PRINT`.
