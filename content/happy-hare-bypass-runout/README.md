# Runout Detection When Printing From the Bypass

## What it does

Upstream Happy Hare turns off every runout sensor when the bypass is selected, so a bypass print never
pauses on runout. On the Plus4 the toolhead hall sensor sees bypass filament too. With `bypass_runout: 1`:

- in bypass mode, only the toolhead sensors (`extruder` / `toolhead`) are watched for runout;
- the Box's gate and hub sensors stay off, because they aren't on the bypass path. Pulling an idle spool
  out of the Box during a bypass print doesn't pause it;
- a runout pauses the print and parks the head (over the chute with
  [Chute Parking](../happy-hare-chute-parking/README.md)).

The hall sensor needs a debounce. It decides "present" from every 10 ms reading, and one noisy reading
below `hall_min_diameter` paused a real print at layer 96 of 100. Now a runout only fires if the sensor
stays empty for `hall_runout_debounce` (default 0.5 s). A dip that recovers inside that time is ignored.
The sensor state itself, and homing on it, still react at once.

## Requirements

[Happy Hare for the QIDI Box](../happy-hare-qidi-box-install/README.md) on the fork's `plus4` branch. Both
the `bypass_runout` option and the debounce are fork changes, not upstream.

## Install

1. Update `~/Happy-Hare` to the latest `plus4` and restart the Klipper **service**.
2. In `mmu/base/mmu.cfg`, below `bypass_autoload`:

   ```
   bypass_runout : 1
   ```

3. Optional, in the `[mmu_toolhead default]` section: `hall_runout_debounce: 0.5` (seconds; 0 turns it off).
4. Restart Klipper.

To undo: `bypass_runout: 0`.

## Tested

- Fork CI: unit tests for arming in bypass mode, idle gate pulls, a 0.2 s dropout (no pause) and a sustained
  runout (pauses after the debounce).
- On the printer: a bypass print paused and parked on a (noise) runout before the debounce existed. A real
  cut-filament runout hasn't been tested with the debounce yet.
