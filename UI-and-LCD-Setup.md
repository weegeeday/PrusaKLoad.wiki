# UI and LCD Setup

PrusaKLoad works with two display layers at the same time: interactive popup dialogs on web and touchscreen interfaces, and native Klipper `[menu]` screens on physical printer LCDs.

## Mainsail, Fluidd, and KlipperScreen

No extra UI plugins or macros are required. PrusaKLoad emits standard Klipper `action:prompt_*` messages (`action:prompt_begin`, `action:prompt_text`, `action:prompt_button`, `action:prompt_footer_button`, `action:prompt_show`, and `action:prompt_end`), which Mainsail, Fluidd, and KlipperScreen render natively as modal dialogs.

![Mainsail Web UI](https://raw.githubusercontent.com/weegeeday/PrusaKLoad/main/assets/mainsail-webui.gif)

### Dialogs Shown by PrusaKLoad

| State | Dialog Title | Actions |
|---|---|---|
| `SELECT_MATERIAL` (load) | `PrusaKLoad: Select Filament` | Material buttons in rows of 4 (`PRUSA_KLOAD_LOAD MATERIAL=<NAME>`), plus `Cancel` |
| `SELECT_MATERIAL` (unload) | `PrusaKLoad: Select Unload Material` | Material buttons in rows of 4 (`PRUSA_KLOAD_UNLOAD MATERIAL=<NAME>`), plus `Cancel` |
| `SELECT_MATERIAL` (set) | `PrusaKLoad: Set Loaded Filament` | Material buttons in rows of 4 (`PRUSA_KLOAD_SET_FILAMENT MATERIAL=<NAME>`), plus `Clear (None)` and `Cancel` |
| `CONFIRM_PURGE` | `PrusaKLoad: Purge Check (<MAT>)` | Single row: `Yes`, `Purge More`, `Retry`; footer: `Cancel` |
| `MISMATCH_PROMPT` | `PrusaKLoad: Material Mismatch!` | Single row: `Swap`, `Force`, `Cancel` |
| `WAIT_REMOVE` | `PrusaKLoad: Remove Filament` | `Done` (`PRUSA_KLOAD_UNLOAD CONFIRM=1`) and `Cancel` |
| `SWAP_WAIT_INSERT` | `PrusaKLoad: Insert <MAT>` | `Loaded / Continue` (`PRUSA_KLOAD_LOAD MATERIAL=<MAT>`) and `Cancel` |

With `override_load_unload: True` (enabled by default), `LOAD_FILAMENT` and `UNLOAD_FILAMENT` are already registered automatically so KlipperScreen and existing macro buttons work without extra config. If you also want a one-click dashboard button to change the tracked material manually, add a short macro to `printer.cfg`:

```ini
[gcode_macro SET_LOADED_FILAMENT]
gcode:
    PRUSA_KLOAD_SET_FILAMENT
```

## Physical Klipper LCD (`prusa_kload_menu.cfg`)

For printers with a Klipper `[display]` (such as a 128x64 RepRapDiscount Full Graphic, Mini12864, or 20x4 character LCD), include the companion menu file in `printer.cfg`:

```ini
[include prusa_kload_menu.cfg]
```

If you did not pass `--copy-configs` during installation, copy `config/prusa_kload_menu.cfg` into `~/printer_data/config/` first.

### What Appears on the LCD

PrusaKLoad writes short `M117` status updates (20 characters or fewer) on every state transition, such as `Load: Pick Mat`, `Heat PLA 215C`, `Color clear?`, `Pull filament out`, and `Mat: PLA!=PETG`.

A `PrusaKLoad` entry appears under the main menu whenever `[prusa_kload]` is loaded:

- `Loaded: <MATERIAL or None>` (runs `PRUSA_KLOAD_STATUS`)
- `Color Clear?` (`Yes (Color Clear)`, `Purge More`, `Retry Load`, `Cancel`), shown automatically while `state == 'CONFIRM_PURGE'`
- `Material Mismatch!` (`Swap -> <REQUESTED>`, `Force Continue`, `Cancel Print`), shown automatically while `state == 'MISMATCH_PROMPT'`
- `Pick Material` (10 built-in presets plus `Cancel`), shown automatically while `state == 'SELECT_MATERIAL'`
- `Load Filament`, `Unload Filament`, and `Set Filament` (10 built-in presets plus `Clear (None)`), always available under `PrusaKLoad`

### Adding Custom Materials to the LCD Menu

Klipper `[menu]` sections are static config entries, so `prusa_kload_menu.cfg` lists the 10 built-in presets by default. If you define a custom `[prusa_kload_material CF-PA]` section and want it selectable from the LCD, append matching entries to `prusa_kload_menu.cfg`:

```ini
[menu __main __prusa_kload __pick_material __cf_pa]
type: command
name: CF-PA
gcode: PRUSA_KLOAD_LOAD MATERIAL=CF-PA

[menu __main __prusa_kload __load __cf_pa]
type: command
name: CF-PA
gcode: PRUSA_KLOAD_LOAD MATERIAL=CF-PA

[menu __main __prusa_kload __set_filament __cf_pa]
type: command
name: CF-PA
gcode: PRUSA_KLOAD_SET_FILAMENT MATERIAL=CF-PA
```
