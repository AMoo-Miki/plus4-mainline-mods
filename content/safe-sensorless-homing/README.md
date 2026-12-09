# Safe Sensorless Homing (G28)

## What it does

FreeDi's `G28` starts every home by pushing the X motor 30 mm with `FORCE_MOVE`, which has no limits.
If the head is already near an edge, that move crashes it. This `G28` replaces it:

- **Position known:** the head first moves inside the bed with normal, limit-checked moves.
- **Position unknown:** nothing moves before homing.
- **X first, gently:** X homes left at 0.7 A, so nothing presses the cutter lever at the front right.
  Then Y homes at X45, and X again along the front edge, at QIDI's stock currents (X 0.8 A, Y 0.9 A).
- **Motors powered first:** the XY motors are enabled and allowed to settle before homing, so the jolt of
  enabling them can't read as a stall.
- **Z:** homes at the bed centre (Cartographer scan), then lifts to Z20. A full `G28` then parks at the
  rear centre, like FreeDi.
- **Partial homes:** `G28 X`, `G28 Y` and `G28 Z` work. Homing Y with X unknown also homes X first, so Y
  never homes at an unknown X near the cutter. A `G28 Z` from the chute first leaves it along X95, so
  the move to the bed centre can't cross the chute walls.

## Requirements

- FreeDi on a Plus4 (TMC2240 `stepper_x` / `stepper_y`, sensorless XY).
- A probe that homes Z through `G28 Z`, such as Cartographer.
- [Chute Entry and Exit](../chute-heat-and-cool/README.md), for `_QPLUS_EXIT_CHUTE`.

## Install

1. In `macros.cfg`, comment out FreeDi's `[gcode_macro G28]` section.
2. Copy [`plus4_g28.cfg`](./plus4_g28.cfg) next to `printer.cfg` and add `[include plus4_g28.cfg]` after
   `[include macros.cfg]`.
3. Restart Klipper. Test `G28` with your hand on the power switch, starting from the middle of the bed.

To undo: remove the include and uncomment FreeDi's section.

## Notes

- After homing Z through a probe, the Cartographer log shows a line like `probe at 153.5,162.5 is z=403.5`.
  That's normal. Mainline Klipper measures the probe from a fake start height and then subtracts it.
