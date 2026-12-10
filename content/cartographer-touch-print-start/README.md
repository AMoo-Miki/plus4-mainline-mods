# Cartographer Touch in PRINT_START

## What it does

Replaces FreeDi's `G29` with one that levels, meshes and sets Z with Cartographer touch:

1. Turns the chamber heater off during the mesh (waits 15 s if it was on), and restores it after.
2. Homes if needed, then `Z_TILT_ADJUST` and `G28 Z`.
3. `BED_MESH_CALIBRATE ADAPTIVE=1 ADAPTIVE_MARGIN=5`.
4. `_CARTO_TOUCH_READY`: Cartographer touch refuses when the nozzle temperature or its target is above
   150 °C, so if either is above 145 °C it turns the heater off and runs the part fan until the nozzle is
   below.
5. `CARTOGRAPHER_TOUCH_HOME` sets the exact Z from the nozzle touching the bed.

It also replaces FreeDi's `CALIBRATE_Z_OFFSET`, which calls `PROBE_CALIBRATE` (gone with `[probe]`), with
one that runs `CARTOGRAPHER_TOUCH_CALIBRATE` after leveling.

## Requirements

- Cartographer with the cartographer3d-plugin and a calibrated touch model.
- `[z_tilt]` configured (FreeDi has it). Its `points` are nozzle positions, so shift them by the
  Cartographer's `x_offset`/`y_offset` if the coil can't reach them.
- `homing_retract_dist: 0` on `[stepper_z]` (the plugin requires it).

## Install

1. In `macros.cfg`, comment out FreeDi's `[gcode_macro G29]` and `[gcode_macro CALIBRATE_Z_OFFSET]`. (The
   test printer has the same macros edited in place in `macros.cfg` instead.)
2. Copy [`plus4_carto.cfg`](./plus4_carto.cfg) and `[include plus4_carto.cfg]` after `macros.cfg`.
3. Call `G29` from `PRINT_START` once the bed is at temperature. The
   [chute purge and wipe](../print-start-chute-purge-and-wipe/README.md) mod does this.

To undo: remove the include and uncomment FreeDi's `G29` and `CALIBRATE_Z_OFFSET`.
