# Heat and Cool Over the Chute: Print End and Nozzle Prime

## What it does

A hot nozzle oozes, so these waits happen over the chute, where the ooze falls in, rather than over the bed:

| Macro | FreeDi waits | Now |
|---|---|---|
| `PRINT_END` (also a cancel, if your cancel calls it) | at the rear centre, over the bed | over the chute |
| `PRIME_NOZZLE` (`M604`, and FreeDi's resume) | heats to 50 °C below target wherever the head is, then goes to the chute | goes to the chute first, heats there |

The head enters the chute by the stock route: X82.5 first, then down to Y324, then across to X95. FreeDi's
`GO_TO_POOP_SHOOT` comes down the X95 lane, where a drooping strand can catch the outside of the cleaner
and land on the bed. If the head is already in the chute, it doesn't move.

`PRINT_END` otherwise does what FreeDi's does: fans and heaters off, retract 4 mm if hot, then lower the bed
50 mm, motors off and beep. Before the chute move it lifts 2 mm, and to at least Z10.

## Requirements

FreeDi's `LEAVE_POOP_SHOOT`, `_Z_CLEARANCE`, `_PEI_WIPE`, `_SILICON_WIPE` and `HOME_IF_NEEDED`.

## Install

1. Copy [`plus4_chute.cfg`](./plus4_chute.cfg) and add `[include plus4_chute.cfg]` after
   `[include macros.cfg]` (and after the Happy Hare client macros, if you have them).
2. Restart Klipper.
3. Run `PRIME_NOZZLE HOTEND_TARGET_TEMP=220` with the axes homed, and watch the chute entry. Turn the
   heater off afterwards if nothing else does.

To undo: remove the include.

## With Happy Hare

- Set `variable_park_complete: -999, -999, 0, 0, 0` in `mmu_macro_vars.cfg`. Otherwise Happy Hare parks
  at the end of a print as well, and fights `PRINT_END` (by then the motors are usually off and it just
  logs "Cannot park").
- Set `variable_user_cancel_extension: "PRINT_END"` so a cancel cools over the chute too.

## Tested

Not yet on the printer. The macros load without errors.
