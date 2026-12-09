# Chute Parking for Load, Cut and Unload

## What it does

Makes Happy Hare's load and unload follow the stock order around the chute, so purge and pushback never
land on the bed:

| Step | Where the head goes |
|---|---|
| Before a load | The chute (X95 Y324): the nozzle heats there, and the purge falls into it |
| Before an unload | If the nozzle is cold, it goes to the chute and heats there first. Then, if it's in the chute, it leaves along the X95 lane, so the straight move to the cutter can't hit the chute walls |
| After filament work outside a print | Heater off; the nozzle cools sealed on the PEI pad with the part fan, then parks in the chute |
| The cut | The cutter pin at the front right (Happy Hare's `_MMU_CUT_TIP`) |
| Straight after the cut, before the pushback | The chute: the pushback extrudes the cut piece there |
| Pause | The chute, 30 mm above the print |
| Bypass load and unload (fork option) | The same as a gate load and unload |
| `MMU_COLD_PULL` (fork option) | The chute, before it heats |

The head enters the chute at X106 and leaves along X95, never diagonally: see
[Chute Entry and Exit](../chute-heat-and-cool/README.md).

## How

- `_QPLUS_PARK_MOVE`, set as Happy Hare's `user_park_move_macro`, routes every park move into the chute
  through `_QPLUS_GO_TO_CHUTE` and out of it through `_QPLUS_EXIT_CHUTE`.
- Filament never moves with a cold nozzle, and the nozzle never heats over the bed. `_QPLUS_PRE_LOAD`
  (`user_pre_load_extension`) and `_QPLUS_LEAVE_CHUTE` (`user_pre_unload_extension`) both heat over the
  chute first through `_QPLUS_HEAT_IN_CHUTE`, homing first if needed outside a print. They heat to the
  temperature picked on the screen, else the current target, else the gate's temperature, else
  `default_extruder_temp` (`_QPLUS_HEAT_TEMP`). Without this, Happy Hare heats wherever the head is.
- `_QPLUS_LEAVE_CHUTE` then leaves the chute along X95 before the cut.
- `_QPLUS_MMU_EVENT`, set as `user_mmu_event_extension`, goes to the chute on the `filament_cut` event.
  Happy Hare fires that event after the cut strikes and before the pushback.

- `_QPLUS_ACTION_CHANGED` (`user_action_changed_extension`) notices when Happy Hare goes idle after
  filament work (load, unload, tool change, gate check, NFC scan). Outside a print it then runs
  `_QPLUS_COOL_DOWN`, like `PRINT_END`: heater off, cool to 140 °C on the PEI pad, park in the chute. After
  a failure, when the filament is neither loaded nor unloaded, it only turns the heater off, since hands may
  be at the head. During a plain pause it only turns the heater off (resume reheats).
- The FreeDi screen's Load and Unload buttons (`LOAD_FILAMENT`, `UNLOAD_FILAMENT`) go through Happy Hare.
  Load selects the bypass (the rear spool) and loads it; Unload cuts and unloads whatever is loaded. The
  temperature picked on the screen is used for that heat.
- A park to the chute when the head is already there doesn't move.
- Upstream Happy Hare runs no pre-load or pre-unload macro for bypass (extruder-only) loads and unloads,
  so they never park. The fork's `extruder_only_macros: 1` (in `mmu.cfg`) runs them.
- `MMU_COLD_PULL` heats and stuffs the nozzle wherever the head is. The fork's `cold_pull_position`
  sequence variable parks it first.

You can't wrap `_MMU_CUT_TIP` itself: Happy Hare reads `_MMU_CUT_TIP_VARS` and `output_park_pos` by name.

## Requirements

[Happy Hare for the QIDI Box](../happy-hare-qidi-box-install/README.md) and
[Chute Entry and Exit](../chute-heat-and-cool/README.md). The
bypass and cold-pull parks need the fork's `plus4` branch; the rest works on upstream.

## Install

1. Copy [`plus4_hh_chute.cfg`](./plus4_hh_chute.cfg) and add `[include plus4_hh_chute.cfg]` after
   `[include mmu/optional/client_macros.cfg]` and after `[include macros.cfg]`, so its `LOAD_FILAMENT` and
   `UNLOAD_FILAMENT` replace FreeDi's.
2. In `mmu/base/mmu_macro_vars.cfg`, set:

   ```
   variable_park_toolchange           : -999, -999, 1, 5, 2   ; no chute park before the cut
   variable_park_runout               : -999, -999, 1, 5, 2
   variable_park_pause                : 95, 324, 30, 0, 2     ; pause over the chute
   variable_post_form_tip_position    : 95, 324, 0            ; chute after the cut sequence
   variable_pre_load_position         : 95, 324, 0            ; chute before a load
   variable_user_park_move_macro      : "_QPLUS_PARK_MOVE"
   variable_user_pre_load_extension   : "_QPLUS_PRE_LOAD"
   variable_user_pre_unload_extension : "_QPLUS_LEAVE_CHUTE"
   variable_user_mmu_event_extension  : "_QPLUS_MMU_EVENT"
   variable_user_action_changed_extension : "_QPLUS_ACTION_CHANGED"
   variable_cold_pull_position        : 95, 324, 0            ; chute before a cold pull (fork)
   ```

   And in `mmu/base/mmu.cfg`:

   ```
   bypass_autoload      : 0   ; the screen's Load button starts a bypass load instead
   extruder_only_macros : 1   ; fork: bypass loads and unloads park and heat too
   ```

3. Restart Klipper, then test an `MMU_LOAD` and an `MMU_UNLOAD` on one gate with the nozzle hot, and watch
   each move.

To undo: put the variables back to `-999, -999, ...` and `""`, and remove the include.

