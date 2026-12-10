# Happy Hare for the QIDI Box: Install and FreeDi Integration

## What it does

Runs the QIDI Box from Happy Hare on a FreeDi Plus4, in place of QIDI's closed `box_stepper`. The Box keeps
QIDI's stock firmware: Happy Hare drives it over USB, so no Box flash is needed, and the RFID readers stay
on QIDI's firmware.

All the other Happy Hare mods here build on this one.

## Which Happy Hare

Use the fork [AMoo-Miki/Happy-Hare](https://github.com/AMoo-Miki/Happy-Hare), branch `plus4`. It's
upstream `development` plus:

- the Plus4 toolhead preset (upstream PR #1586): hall-sensor extruder endstop, cutter at X304 Y20,
  toolhead distances;
- runout detection when printing from the bypass, with a debounced hall sensor (see
  [Bypass Runout](../happy-hare-bypass-runout/README.md));
- Moonraker update-manager entries pointing at the fork, so updates follow it;
- the Box dryer's AHT sensor on the hardware `i2c3` bus (stock QIDI Box firmware has no software I2C);
- an optional slicer tool for the bypass (`slicer_bypass_tool: 1` in `mmu.cfg`; untested, see
  [KNOWN-ISSUES](../../KNOWN-ISSUES.md)). The tool after the last
  gate (`T4` with one Box) selects the bypass, as on stock. Switching from a gate to the bypass unloads
  the gate, then pauses if the bypass is empty. Switching from the bypass to a gate unloads the bypass and
  pauses so you can pull its filament out of the toolhead path. A loaded bypass stays loaded at print end.

## Install

1. Back up `printer.cfg`, `macros.cfg` and `moonraker.conf`.
2. Clone the fork on the printer (`git clone -b plus4 https://github.com/AMoo-Miki/Happy-Hare ~/Happy-Hare`)
   and run `./install.sh -i`. In menuconfig, choose the QIDI Box with the Plus4 toolhead.
3. **Hall pins: use `Toolhead:PA2` / `Toolhead:PA3`.** The preset's `PA2` / `PA3` is right for stock QIDI
   firmware, where the toolhead is the default MCU. On FreeDi the default MCU is the mainboard, and its
   PA2 / PA3 are the buzzer and power pins.
4. In `printer.cfg`, comment out `[hall_filament_width_sensor]`. Happy Hare now owns those pins.
5. In `macros.cfg`, comment out FreeDi's `PAUSE`, `RESUME`, `CANCEL_PRINT` and `SET_PRINT_STATS_INFO`.
   Happy Hare's `client_macros.cfg` provides its own. FreeDi's resume behaviour comes back through
   [Pause and Resume](../happy-hare-pause-resume/README.md).
6. Include order in `printer.cfg`: Happy Hare's `mmu/base/*.cfg` and `mmu/macros/*.cfg` at the top,
   `mmu/optional/client_macros.cfg` after `macros.cfg`, then these mods' files after that.
7. Restart the Klipper **service** (not just `FIRMWARE_RESTART`, which keeps old Python code loaded).
8. Run `MMU_CALIBRATE_BOWDEN` once with gate 0 selected. On the Plus4 the bowden from the Box hub to the
   toolhead is about 1275 mm.

## Notes

- FreeDi's `macros.cfg` still has `DISABLE_ALL_SENSOR` / `ENABLE_ALL_SENSOR`, which call the old hall
  sensor commands. Don't call them from slicer G-code any more: Happy Hare manages the sensors.
- Start G-code: `MMU_START_SETUP ...`, `MMU_START_CHECK`, `MMU_START_LOAD_INITIAL_TOOL`, then
  `PRINT_START`. End G-code: `MMU_END` before `PRINT_END`. Change filament: `T[next_extruder]`. With the
  bypass tool on, add one more filament in the slicer for the bypass.
- QIDI's slicer printer profile sends `T[initial_tool]` in the start G-code and `UNLOAD_FILAMENT` at the
  end. Under Happy Hare, `T0` loads gate 0, and with the
  [chute parking](../happy-hare-chute-parking/README.md) mod `UNLOAD_FILAMENT` goes through Happy Hare.
  Review your start and end G-code before the first print.
