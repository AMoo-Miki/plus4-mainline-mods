# Chute Entry and Exit, Print End and Nozzle Prime

## What it does

The cleaner area behind the bed, from left to right:

| Part | X | Y |
|---|---|---|
| Silicone wipe pad | 58–78 | 321–324 |
| Chute (spring-loaded flap, walls at about X83–93 and 97–106) | 95 | 324.5 |
| Entry lane, the chute's right edge | 106 | — |
| PEI pad | 111–136 | 317–325 |

**Entering and leaving.** A strand hanging from the nozzle catches on the spring-loaded part of the chute
when the head comes down the X95 lane (FreeDi) or at X82.5 (stock), and gets flung onto the bed. So:

- **Enter only at X106.** From the bed: X106, back to Y324.5, then left along the back row to X95. From
  the pads, straight back to Y324.5 first, then along to X95. Nothing moves diagonally in the cleaner area.
- **Leave only along X95.** Back row, X95, then straight out to Y300. The chute edge strips the droop.
- If the nozzle is between the chute walls, where any straight move would hit them, the macros stop with
  an error instead of moving.

FreeDi's `GO_TO_POOP_SHOOT`, `LEAVE_POOP_SHOOT` and `_SILICON_WIPE` are replaced to follow these rules.
FreeDi's screen load and unload use them too. FreeDi's `LEAVE_POOP_SHOOT` had two problems: between Y318
and Y323 it may not move at all, and below Y318 it went to X95 Y300 diagonally.

**Print end.** A hot nozzle oozes. `PRINT_END` now:

1. Turns the heaters and fans off, retracts 4 mm if hot, and lifts 2 mm (to at least Z10).
2. Enters at X106 and rests the nozzle on the PEI pad, which seals it.
3. Runs the part fan at 100% and lowers the bed 50 mm while the nozzle cools below 140 °C (about a minute
   from 220 °C).
4. Slides left across the pad into the chute and parks there, then turns the motors off.

The print is reported complete once `PRINT_END` finishes, so about a minute later than before.

**Charcoal filter fan.** With air filtration on in the filament profile, Orca adds `M106 P3 S<after print
speed>` after the end G-code and never turns it off; that's left to the printer. `PRINT_END` starts a
timer that turns it off after `variable_after_print_minutes` (10) in `_QPLUS_FILTER_FAN`, unless a new
print is running. 0 leaves it running.

**`PRIME_NOZZLE`** (`M604`, and FreeDi's resume) goes to the chute first and heats there. FreeDi heated
to 50 °C below target wherever the head was.

## Requirements

FreeDi's `_Z_CLEARANCE`, `_PEI_WIPE` and `HOME_IF_NEEDED`.

## Install

1. Copy [`plus4_chute.cfg`](./plus4_chute.cfg) and add `[include plus4_chute.cfg]` after
   `[include macros.cfg]` (and after the Happy Hare client macros, if you have them).
2. Restart Klipper.
3. With the axes homed and your hand near the power switch, run `GO_TO_POOP_SHOOT` and
   `LEAVE_POOP_SHOOT`, and watch both moves.

To undo: remove the include.

## With Happy Hare

- Set `variable_park_complete: -999, -999, 0, 0, 0` in `mmu_macro_vars.cfg`. Otherwise Happy Hare parks
  at the end of a print as well, and fights `PRINT_END`.
- Set `variable_user_cancel_extension: "PRINT_END"` so a cancel cools on the pad too.

## Tested

- Print end over the chute (the version before the PEI pad), print-start waits: on a bypass print.
- The X106 entry, the PEI-pad cool-down, the filter fan timer and the new `PRIME_NOZZLE` and
  `_SILICON_WIPE`: load without errors, not yet run on the printer.
