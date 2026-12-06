# Chute Parking for Load, Cut and Unload

## What it does

Makes Happy Hare's load and unload follow the stock order around the chute, so purge and pushback never
land on the bed:

| Step | Where the head goes |
|---|---|
| Before a load | The chute (X95 Y324): the purge falls into it |
| Before an unload | If it's in the chute, it leaves along the X95 lane first, so the straight move to the cutter can't hit the chute walls |
| The cut | The cutter pin at the front right (Happy Hare's `_MMU_CUT_TIP`) |
| Straight after the cut, before the pushback | The chute: the pushback extrudes the cut piece there |
| Pause | The chute, 30 mm above the print |

The head enters the chute by the stock route: X82.5 first, then down to Y324, then across to X95. It leaves
along the X95 lane (FreeDi's `LEAVE_POOP_SHOOT`). Neither move is ever diagonal. Entering down the X95 lane
(FreeDi's `GO_TO_POOP_SHOOT`) let a drooping strand catch the outside of the cleaner and fling it onto the bed.

## How

- `_QPLUS_PARK_MOVE`, set as Happy Hare's `user_park_move_macro`, routes every park move into the chute
  through `_QPLUS_MOVE_TO_TRASH` (stock route) and out of it along the X95 lane.
- `_QPLUS_LEAVE_CHUTE`, set as `user_pre_unload_extension`, leaves the chute before the cut.
- `_QPLUS_MMU_EVENT`, set as `user_mmu_event_extension`, goes to the chute on the `filament_cut` event.
  Happy Hare fires that event after the cut strikes and before the pushback.

You can't wrap `_MMU_CUT_TIP` itself: Happy Hare reads `_MMU_CUT_TIP_VARS` and `output_park_pos` by name.

## Requirements

[Happy Hare for the QIDI Box](../happy-hare-qidi-box-install/README.md), FreeDi's `GO_TO_POOP_SHOOT` and
`LEAVE_POOP_SHOOT`.

## Install

1. Copy [`plus4_hh_chute.cfg`](./plus4_hh_chute.cfg) and add `[include plus4_hh_chute.cfg]` after
   `[include mmu/optional/client_macros.cfg]`.
2. In `mmu/base/mmu_macro_vars.cfg`, set:

   ```
   variable_park_toolchange           : -999, -999, 1, 5, 2   ; no chute park before the cut
   variable_park_runout               : -999, -999, 1, 5, 2
   variable_park_pause                : 95, 324, 30, 0, 2     ; pause over the chute
   variable_post_form_tip_position    : 95, 324, 0            ; chute after the cut sequence
   variable_pre_load_position         : 95, 324, 0            ; chute before a load
   variable_user_park_move_macro      : "_QPLUS_PARK_MOVE"
   variable_user_pre_unload_extension : "_QPLUS_LEAVE_CHUTE"
   variable_user_mmu_event_extension  : "_QPLUS_MMU_EVENT"
   ```

3. Restart Klipper, then test an `MMU_LOAD` and an `MMU_UNLOAD` on one gate with the nozzle hot, and watch
   each move.

To undo: put the variables back to `-999, -999, ...` and `""`, and remove the include.

