# Known Issues

Open problems with these mods.

## Happy Hare / QIDI Box

- **The 10 mm gear tension before the cut may be unnecessary.** `variable_tension_length: 10.0` makes the
  Box gear pull the filament taut across the blade. Stock cuts fine without it. Not yet tested at 0.
- **Bypass load may not reach the extruder gears.** With the bypass selected, `MMU_LOAD` only moves the
  extruder. On the Plus4 the hall sensor sits about 45 mm above the gears, so filament fed just to the hall
  may never be gripped. The screen's Load button now uses this path too, and it is not yet tested on the
  printer. If it fails, push the filament down to the gears by hand while the load runs.
- **Untested on the printer:** heating in the chute before loads and unloads, the cool-down on the PEI pad
  after filament work, the screen's Load and Unload through Happy Hare, `G28 Z` from the chute, the new
  pause and resume, the cold-pull park, and the bypass slicer tool (`slicer_bypass_tool`, off on the
  test printer until the Happy-Hare branch `fix/slicer-bypass-review` is reviewed, merged and deployed). Tested: the X106 entry and X95 exit, `PRIME_NOZZLE`, a cold
  bypass unload with its cut, and print start and print end over the chute on a bypass print.
- **Multi-colour purging is untested at the printer.** Happy Hare purges at the chute on every load
  (`_MMU_PURGE`, `force_purge_standalone: 1`), using the slicer's flush volumes, so the stock Box flush
  passes aren't needed. The chute's capacity over a print with many changes is unknown. At print start the
  initial-tool load purges, then `CLEAR_AND_FLUSH` primes another 55 mm; the prime may be more than needed.

## General

- **Macro names must not have a digit in the middle.** Klipper reads `_PLUS4_PARK_MOVE` as command
  `_PLUS4` with a parameter. A macro calling it only gets `Unknown command` in the console and carries
  on without it. That's why these mods use the `_QPLUS_` prefix.
- **`FIRMWARE_RESTART` doesn't load new Python code.** After updating Happy Hare (or any Klipper extra),
  restart the Klipper service. Otherwise new config options are rejected as invalid.
