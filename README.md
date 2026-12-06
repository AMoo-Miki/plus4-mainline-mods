# QIDI Plus4 on Mainline Klipper: Mods

Config changes for a QIDI Plus4 running **mainline Klipper with FreeDi**, a **Cartographer** probe and a
**QIDI Box driven by Happy Hare**. Each mod is its own folder with a README (what it does, what it needs,
how to install it, how to undo it) and the config it adds. Adopt the ones you want; most stand alone, and
each README lists what it depends on.

Laid out like the [Qidi Community Plus4 Wiki](https://github.com/qidi-community/Plus4-Wiki).

> [!WARNING]
> These are tested on one printer. Read each mod before you install it. Back up every file you change and
> keep your hands near the power switch the first time any new motion runs.

## Tested with

| Part | Version |
|---|---|
| Printer | QIDI Plus4, QIDI Box (one unit) |
| Firmware | FreeDi v2.10 (Armbian, mainline Klipper) |
| Probe | Cartographer (cartographer3d-plugin) |
| MMU software | Happy Hare v4.3.0, fork [AMoo-Miki/Happy-Hare](https://github.com/AMoo-Miki/Happy-Hare) branch `plus4` |

---

## Motion and Homing

### [Safe Sensorless Homing (G28)](./content/safe-sensorless-homing/README.md)
Replaces FreeDi's G28, which pushes the X motor 30 mm blind on every home.

## Print Start

### [Cartographer Touch in PRINT_START](./content/cartographer-touch-print-start/README.md)
Z-tilt, adaptive mesh and a Cartographer touch home in `G29`, with the nozzle cooled first.

### [Chute Purge and Brush Wipe at Print Start](./content/print-start-chute-purge-and-wipe/README.md)
The stock firmware's purge-and-wipe start, ported. Every wait happens over the chute, and leaving the chute strips the droop.

### [Chute Entry and Exit, Print End and Nozzle Prime](./content/chute-heat-and-cool/README.md)
Enter the chute only at X106 and leave only along X95, so a hanging strand never catches. `PRINT_END` cools
the nozzle sealed on the PEI pad, then parks in the chute. Needed by the other chute mods.

## QIDI Box with Happy Hare

### [Happy Hare for the QIDI Box: Install and FreeDi Integration](./content/happy-hare-qidi-box-install/README.md)
Fork, installer choices, and which FreeDi pieces to switch off. Start here for any Happy Hare mod.

### [Chute Parking for Load, Cut and Unload](./content/happy-hare-chute-parking/README.md)
Load, pushback, cold-nozzle heating and cold pulls happen over the chute, and the head enters and leaves it safely.

### [Pause and Resume](./content/happy-hare-pause-resume/README.md)
FreeDi's resume checks and nozzle prime, plus its SET_PRINT_STATS_INFO tweak, under Happy Hare.

### [QIDI Box Tuning: Accelerations, Cutter, Toolhead Geometry](./content/happy-hare-qidi-box-tuning/README.md)
Stock Box accelerations, cutter strike speed, and the hall sensor's real position.

### [Runout Detection When Printing From the Bypass](./content/happy-hare-bypass-runout/README.md)
Uses the toolhead hall sensor to pause a bypass print on runout, debounced against sensor noise.

---

## Known Issues

See [KNOWN-ISSUES.md](./KNOWN-ISSUES.md).

## License

GPL-3.0, the same as Klipper and Happy Hare. See [LICENSE](./LICENSE).
