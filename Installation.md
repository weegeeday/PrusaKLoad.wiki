# Installation

PrusaKLoad installs as two Klipper extra modules (`prusa_kload.py` and `prusa_kload_material.py`) symlinked into `~/klipper/klippy/extras/`. It does not patch or modify Klipper core files.

## Prerequisites

- A working Klipper installation (Python 3)
- A filament sensor, either already configured as `[filament_switch_sensor]` / `[filament_motion_sensor]` or wired to a free MCU switch pin
- Optional: Mainsail, Fluidd, KlipperScreen, or a physical Klipper `[display]` for interactive prompts

## Standard Install

SSH into your Klipper host and run:

```bash
cd ~
git clone https://github.com/weegeeday/PrusaKLoad.git
cd PrusaKLoad
./install.sh --copy-configs
```

The installer:
1. Symlinks `klippy/extras/prusa_kload.py` and `klippy/extras/prusa_kload_material.py` into `~/klipper/klippy/extras/`.
2. Copies `config/prusa_kload.cfg` and `config/prusa_kload_menu.cfg` into `~/printer_data/config/` if they do not already exist (existing files are never overwritten).
3. Restarts `klipper.service` via `sudo systemctl restart klipper` when `systemctl` is present.

Next, include the starter config in `~/printer_data/config/printer.cfg`:

```ini
[include prusa_kload.cfg]
```

If your printer has a physical Klipper `[display]`, also include the LCD menu file:

```ini
[include prusa_kload_menu.cfg]
```

Open `prusa_kload.cfg`, set `filament_sensor` (or `switch_pin`) to match your hardware, and run `FIRMWARE_RESTART` or restart Klipper.

## `install.sh` Flags

| Flag | Default | Description |
|---|---|---|
| `-k`, `--klipper-path PATH` | `~/klipper` | Path to your Klipper source checkout (also reads `KLIPPER_PATH` env var) |
| `-c`, `--config-path PATH` | `~/printer_data/config` | Destination directory for `--copy-configs` (also reads `CONFIG_PATH` env var) |
| `--copy-configs` | Off | Copies `prusa_kload.cfg` and `prusa_kload_menu.cfg` into `CONFIG_PATH` when missing |
| `--uninstall` | Off | Removes the `prusa_kload.py` and `prusa_kload_material.py` symlinks from Klipper |
| `-h`, `--help` | Off | Prints usage information |

Example for a custom Klipper path:

```bash
./install.sh --klipper-path /home/pi/klipper --config-path /home/pi/printer_data/config --copy-configs
```

## Moonraker `update_manager` Setup

To track and update PrusaKLoad from Mainsail or Fluidd, add this block to `~/printer_data/config/moonraker.conf`:

```ini
[update_manager prusa_kload]
type: git_repo
path: ~/PrusaKLoad
origin: https://github.com/weegeeday/PrusaKLoad.git
primary_branch: main
managed_services: klipper
install_script: install.sh
```

Restart Moonraker after editing `moonraker.conf`.

## Uninstall

1. Remove `[include prusa_kload.cfg]` (and `[include prusa_kload_menu.cfg]` if added) from `printer.cfg`, and remove `[update_manager prusa_kload]` from `moonraker.conf` if present.
2. Run the uninstall flag:

```bash
cd ~/PrusaKLoad
./install.sh --uninstall
```

3. Optionally delete the cloned directory and saved state file:

```bash
rm -rf ~/PrusaKLoad
rm -f ~/printer_data/config/.prusa_kload_state.json
```
