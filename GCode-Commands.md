# G-Code Commands and API

PrusaKLoad registers twelve G-code commands, exposes live status through `printer.prusa_kload`, and stores the loaded filament in a JSON file for external tools and macros.

## G-Code Command Reference

| Command | Parameters | Behavior |
|---|---|---|
| `PRUSA_KLOAD_STATUS` | None | Prints current `state`, `loaded_filament`, `target_filament`, `requested_filament`, `filament_present`, and `happy_hare` (`active`, `bypass`, or `none`) to the console. |
| `PRUSA_KLOAD_GET_FILAMENT` | None | Prints `Loaded filament: <NAME or None>`. |
| `PRUSA_KLOAD_SET_FILAMENT` | `MATERIAL=<name>` (optional) | Sets `loaded_filament` (resolved through aliases) and saves it without heating or extruding. Opens the material picker if `MATERIAL` is omitted. |
| `PRUSA_KLOAD_CLEAR_FILAMENT` | None | Clears `loaded_filament` to `None` and saves state. |
| `PRUSA_KLOAD_LIST_MATERIALS` | None | Lists every registered material with its `load_temp`, `unload_temp`, and aliases. |
| `PRUSA_KLOAD_LOAD` | `MATERIAL=<name>` (optional) | Runs the load and purge sequence for `MATERIAL`, or opens the material picker if `MATERIAL` is omitted. |
| `PRUSA_KLOAD_UNLOAD` | `MATERIAL=<name>` (optional), `CONFIRM=1` (optional) | Runs the unload sequence using `MATERIAL` or the tracked `loaded_filament` (opens a picker if unknown). Passing `CONFIRM=1` while in `WAIT_REMOVE` finalizes the unload manually if the sensor has not cleared. |
| `PRUSA_KLOAD_SWAP` | `MATERIAL=<name>` (optional) | Unloads the current filament (if loaded or detected by the sensor), waits for new filament to be inserted, and loads `MATERIAL` (or prompts if omitted). |
| `PRUSA_KLOAD_CONFIRM_PURGE` | `ACTION=YES\|PURGE_MORE\|RETRY` | Responds to the `CONFIRM_PURGE` prompt. `YES` saves the material and finishes; `PURGE_MORE` extrudes `purge_more_distance`; `RETRY` reruns the load and purge sequence. |
| `PRUSA_KLOAD_MISMATCH_ACTION` | `ACTION=SWAP\|FORCE\|CANCEL` | Responds to the `MISMATCH_PROMPT` dialog. `SWAP` unloads, loads the requested material, and starts or resumes the print; `FORCE` starts or resumes immediately; `CANCEL` discards the pending print (and calls `CANCEL_PRINT` if paused via `PRUSA_KLOAD_CHECK`). |
| `PRUSA_KLOAD_CHECK` | `MATERIAL=<name>` | Compares `MATERIAL` against `loaded_filament`. Passes silently on a match or empty string. On a mismatch during an active print, runs `PAUSE` and opens `MISMATCH_PROMPT`. |
| `PRUSA_KLOAD_CANCEL` | None | Cancels any active load, unload, swap, or prompt, closes the UI dialog, cools down (`M104 S0`) if the nozzle was heated by PrusaKLoad, runs `CANCEL_PRINT` if a `PRINT_START` check paused a print, and returns to `IDLE`. |

When `override_load_unload: True` (the default), `LOAD_FILAMENT` and `UNLOAD_FILAMENT` are also registered on `klippy:ready` as aliases for `PRUSA_KLOAD_LOAD` and `PRUSA_KLOAD_UNLOAD` (automatically passing through to Happy Hare when an active MMU is detected).

## Klipper Status Object (`printer.prusa_kload`)

Jinja2 macros, LCD menus, and Moonraker clients (`/printer/objects/query?prusa_kload`) can query `printer.prusa_kload`:

| Field | Type | Description |
|---|---|---|
| `state` | string | Current state machine state (see table below). |
| `loaded_filament` | string or `None` | Canonical name of the currently loaded filament, or `None`. |
| `target_filament` | string or `None` | Material currently being loaded, unloaded, or swapped. |
| `requested_filament` | string or `None` | Material requested by a checked G-code file or `PRUSA_KLOAD_CHECK`. |
| `pending_filename` | string or `None` | SD card filename waiting on a mismatch decision or swap. |
| `filament_present` | bool or `None` | Current filament sensor state. |
| `materials` | list of strings | Ordered list of all registered canonical material names. |
| `happy_hare_detected` | bool | `True` when Klipper's `mmu` object is detected and `happy_hare_compat` is enabled. |
| `happy_hare_active` | bool | `True` when Happy Hare is enabled and not in bypass mode (`gate != -2`). |

### Moonraker HTTP and WebSocket API

Query only `loaded_filament` over HTTP:

```bash
curl "http://<printer-ip>:7125/printer/objects/query?prusa_kload=loaded_filament"
```

Query the full `prusa_kload` status object:

```bash
curl "http://<printer-ip>:7125/printer/objects/query?prusa_kload"
```

Over Moonraker WebSocket JSON-RPC, call `printer.objects.query` (or `printer.objects.subscribe` for live updates) with:

```json
{
  "objects": {
    "prusa_kload": ["loaded_filament", "state", "happy_hare_active"]
  }
}
```

### State Values

| State | Meaning |
|---|---|
| `IDLE` | No PrusaKLoad operation is active. |
| `SELECT_MATERIAL` | Waiting for the user to pick a material (load, unload, or manual set). |
| `HEATING_LOAD` | Heating the extruder to `load_temp`. |
| `LOADING` | Feeding `load_distance` and `purge_distance`. |
| `CONFIRM_PURGE` | Waiting for `Yes`, `Purge More`, `Retry`, or `Cancel`. |
| `HEATING_UNLOAD` | Heating the extruder to `unload_temp`. |
| `UNLOADING` | Running ramming, cooling strokes, and retraction. |
| `WAIT_REMOVE` | Waiting for the filament sensor to clear after retraction. |
| `MISMATCH_PROMPT` | Waiting for `Swap Filament`, `Force Continue`, or `Cancel Print`. |
| `SWAP_WAIT_INSERT` | Waiting for new filament to be inserted during a swap. |

### Macro Example

```ini
[gcode_macro REPORT_FILAMENT]
gcode:
    {% set mat = printer.prusa_kload.loaded_filament or "None" %}
    {% set st = printer.prusa_kload.state %}
    RESPOND MSG="PrusaKLoad state: {st}, loaded: {mat}"
```

## Persistent JSON State File

PrusaKLoad writes the loaded filament to `state_file` (default `~/printer_data/config/.prusa_kload_state.json`):

```json
{
  "schema_version": 1,
  "loaded_filament": "PLA",
  "last_updated": "2026-11-21T16:20:00Z"
}
```

Writes go to `<state_file>.tmp`, call `flush()` and `os.fsync()`, and swap into place with `os.replace()` so a sudden power loss cannot leave a half-written file. If the file is missing or corrupt on boot, PrusaKLoad logs a warning and starts cleanly with `loaded_filament` set to `None`.
