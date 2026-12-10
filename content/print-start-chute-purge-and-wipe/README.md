# Chute Purge and Brush Wipe at Print Start

## What it does

Brings back the QIDI stock firmware's print start: purge and brush-wipe at the chute, and a cool nozzle
during leveling. FreeDi's version runs the mesh first and primes at the very end, so the nozzle goes onto
the bed hot. Here the nozzle heats to print temperature over the chute, then leaves along the X95 lane,
and the chute's edge strips the droop.

`PRINT_START BED= HOTEND= CHAMBER=` does this:

1. Lights on, part fan on, start heating the bed, home (leaving the chute first if the head is in it).
2. Set the chamber, part fan off.
3. `CLEAR_AND_FLUSH`:
   - lift to Z35 and enter the chute at X106 (see [Chute Entry and Exit](../chute-heat-and-cool/README.md));
   - heat, prime 5 mm, purge 50 mm, retract 2;
   - the stock brush-wipe pattern while cooling below 170 °C;
   - back into the chute to cool below 150 °C (stock went to the front left).
4. Wait for the bed, still over the chute, and hold the nozzle at 140 °C. With a chamber target, switch
   the chamber heater off and wait 15 s there too (that's `G29`'s pause, moved out of it).
5. Leave along X95 (`Z_TILT_ADJUST`'s first move is diagonal), then `G29` (level, mesh, touch home), and
   set the chamber back.
6. Lift to Z10, go to the chute (X106 entry), aux fan on if no chamber target, and heat to print
   temperature there.
7. `LEAVE_POOP_SHOOT` (out along X95): the chute strips the droop.
8. Set the chamber, acceleration 1000, `SET_PRINT_STATS_INFO CURRENT_LAYER=1`.

Any purge line in the slicer's start G-code runs after this. The Happy Hare profile has none: the chute
purge replaces it.

## Requirements

- [Chute Entry and Exit](../chute-heat-and-cool/README.md) (`plus4_chute.cfg`).
- FreeDi's `M141`, and a `G29` that does leveling, mesh and
  touch home. See [Cartographer Touch in PRINT_START](../cartographer-touch-print-start/README.md).
- Slicer start G-code calling `PRINT_START BED=[bed_temperature_initial_layer_single]
  HOTEND=[nozzle_temperature_initial_layer] CHAMBER=[chamber_temperature]`.

## Install

1. Copy [`plus4_start.cfg`](./plus4_start.cfg) and add `[include plus4_start.cfg]` after
   `[include macros.cfg]`. Its `PRINT_START` gcode replaces FreeDi's. FreeDi's
   `variable_force_static_mesh` stays defined but is no longer used.
2. Restart Klipper and watch the first print start: the chute entry, the wipe moves and the exit.

To undo: remove the include.

## Notes

- With the QIDI Box under Happy Hare, keep `T[initial_tool]` out of the start G-code when printing from
  the bypass. Otherwise Happy Hare loads gate 0.
- The stock wipe used to leave the PEI pad forward to Y300 and come back down the X95 lane before the
  silicone strokes. It now goes straight back to the back row and slides left into the chute.
- The quick Y318/Y322/Y308 shakes at X95 straight after the purge are kept as stock: they strip the purge
  inside the chute lane.
- The stock version's Box flush passes aren't ported, and aren't needed: Happy Hare purges every Box load
  at the chute with the slicer's flush volumes.
