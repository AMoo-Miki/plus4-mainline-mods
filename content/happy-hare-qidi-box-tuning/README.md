# QIDI Box Tuning: Accelerations, Cutter, Toolhead Geometry

Values measured or taken from the stock firmware, for Happy Hare on a Plus4 with one QIDI Box.

## Gear accelerations: match stock

The Box gear motor turns the spool itself, so high acceleration jerks the whole spool and can snap brittle
filament. QIDI's `box_stepper` uses 50 mm/s² for everything except the long push to the toolhead (300).
Happy Hare's speeds are fine to keep; only the accelerations change.

In `mmu/base/mmu_parameters_unit0.cfg`:

```
gear_load_accel        : 300   # stock long push (extruder_load_length_2)
gear_unload_accel      : 50    # stock unload
gear_short_move_accel  : 50    # stock slot/hub moves
```

Happy Hare uses the lower of load and unload acceleration for homing moves, `gear_load_accel` /
`gear_unload_accel` for moves over 70 mm, and `gear_short_move_accel` for the rest.

## Cutter strike: match stock

Stock `CUT_FILAMENT` strikes the pin at 50 mm/s (F3000). In `mmu_macro_vars.cfg`:

```
variable_cut_fast_move_speed : 50
```

The preset's other cutter values (pin at X304 Y20, compressed at Y4.3, blade 92 mm from the nozzle, cutter
before the extruder) work as they are.

## Toolhead geometry: where the hall sensor really is

The Plus4's hall sensor (the `extruder` entry sensor) sits about 117 mm above the nozzle, above the blade.
The preset's 22 mm from sensor to gears puts it at 94 mm, below the blade. With that value, every cut
fails Happy Hare's check with "Tip may not have been cut", even though the cut was clean. In `mmu/base/mmu.cfg`:

```
toolhead_extruder_to_nozzle : 72
toolhead_entry_to_extruder  : 45   # sensor ~117 mm from the nozzle
```

How it was measured: after a clean cut, the filament end sits about 104 mm from the nozzle (the blade at
92, plus spring-back from the 10 mm pre-cut tension). The gear then had to pull back another 12–13 mm
before the hall cleared, which puts the sensor at about 116–117 mm. At 30, the check pulled the full
20 mm it allows and the hall still saw filament. Erring long only costs a little extra purge on load.

## Bowden length

Calibrate with `MMU_CALIBRATE_BOWDEN` (gate 0 selected). On this printer the hub to the hall sensor
measured 1274.7 mm. If the first calibration pushes filament with the hall never triggering, check that the
tube into the toolhead hasn't come out.
