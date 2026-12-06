# Known Issues

Open problems with these mods.

## Happy Hare / QIDI Box

- **Untested: stock-route chute entry for Happy Hare parks.** Happy Hare's chute parks used to enter down
  the X95 lane, where a drooping strand could catch the outside of the cleaner. They now use the stock
  route. It's deployed, but hasn't run through a load or unload yet.
- **The 10 mm gear tension before the cut may be unnecessary.** `variable_tension_length: 10.0` makes the
  Box gear pull the filament taut across the blade. Stock cuts fine without it. Not yet tested at 0.
- **Bypass load doesn't reach the extruder gears.** With the bypass selected, `MMU_LOAD` only moves the
  extruder. On the Plus4 the hall sensor sits about 45 mm above the gears, so filament fed just to the hall
  is never gripped. Workaround: load bypass filament with FreeDi's `LOAD_FILAMENT` (screen) and purge at the
  chute. (The missing chute park is fixed by the fork's `extruder_only_macros`, not yet tested on the
  printer.)
- **Untested: the chute waits.** Print end, cancel, `PRIME_NOZZLE`, the print-start bed and chamber waits,
  cold-nozzle unloads, bypass parks and cold-pull parks all moved to the chute. They load without errors but
  haven't run on the printer yet.
- **The cut fragment is forgotten across a Klipper restart.** After a restart, Happy Hare purges only its
  default residual on the next load, not the ~62 mm piece left by the last cut.
- **No Box flush at print start.** The stock `CLEAR_AND_FLUSH` flush passes need the stock `CLEAR_FLUSH`,
  which is gone. Multi-colour print start isn't designed yet.

## General

- **Macro names must not contain digits.** Klipper treats `NAME4_SUFFIX` as command `NAME4` with a
  parameter, so `_PLUS4_PARK_MOVE` is an unknown command and is silently skipped. That's why these mods
  use the `_QPLUS_` prefix.
- **`FIRMWARE_RESTART` doesn't load new Python code.** After updating Happy Hare (or any Klipper extra),
  restart the Klipper service. Otherwise new config options are rejected as invalid.
