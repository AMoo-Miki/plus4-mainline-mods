# Pause and Resume

## What it does

Happy Hare replaces `PAUSE`, `RESUME` and `CANCEL_PRINT`. These hooks keep FreeDi's behaviour on top:

- **`_QPLUS_PAUSE`** (`user_pause_extension`): remembers the hotend target and the part-fan speed.
- **`_QPLUS_RESUME`** (`user_resume_extension`), before Happy Hare restores the position:
  - refuses to resume if Z lost its position (idle timeout);
  - if X/Y were lost, lifts 5 mm (`PRIME_NOZZLE` re-homes them);
  - if a hotend temperature was saved and filament is loaded, runs `PRIME_NOZZLE` (heat, purge at the
    chute, wipe, leave the chute), then restores the temperature and the fan.
- **`SET_PRINT_STATS_INFO`**: FreeDi turns the chamber heater off above Z260 (it blows on the bed's left
  side there). This keeps that and Happy Hare's pause-at-layer support in one macro.
- **Cancel**: set `variable_user_cancel_extension: "PRINT_END"` so a cancel runs FreeDi's end sequence.

## Requirements

[Happy Hare for the QIDI Box](../happy-hare-qidi-box-install/README.md), with FreeDi's `PAUSE`, `RESUME`,
`CANCEL_PRINT` and `SET_PRINT_STATS_INFO` commented out. For the pause park position, see
[Chute Parking](../happy-hare-chute-parking/README.md).

## Install

1. Copy [`plus4_hh_pause_resume.cfg`](./plus4_hh_pause_resume.cfg) and include it **after**
   `mmu/optional/client_macros.cfg`, so its `SET_PRINT_STATS_INFO` replaces Happy Hare's.
2. In `mmu/base/mmu_macro_vars.cfg`:

   ```
   variable_user_pause_extension  : "_QPLUS_PAUSE"
   variable_user_resume_extension : "_QPLUS_RESUME"
   variable_user_cancel_extension : "PRINT_END"
   ```

3. Restart Klipper.
