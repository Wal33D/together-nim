---
**ID:** 0107
**Title:** Add gamepad d-pad up/down decoding and per-frame one-shot press flags
**Area:** settings-resolution
**Priority:** medium
**Status:** open
---

## Context

`src/systems/gamepad.nim` handles the IOKit HID hat switch for d-pad input, but
only decodes left (intVal 5–7) and right (intVal 1–3). Up (0) and down (4) are
silently discarded. Without up/down the controller cannot navigate any vertical
menu — including the settings screen and pause menu.

In addition, the current d-pad implementation drives `game.leftHeld` /
`game.rightHeld` (continuous hold state), but the settings and pause menus need
single-frame edge-triggered presses. The keyboard path already has these via
`window.buttonPressed[KeyXxx]`, but there is no equivalent for the controller.

## Task

In `src/systems/gamepad.nim`:

1. **Add d-pad up/down constants**
   ```nim
   const
     ButtonDpadUp*    = 15'u8
     ButtonDpadDown*  = 16'u8

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0109-settings-resolution

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change to gamepad.nim adding two constants, extending a case/if block for up/down hat-switch values, and adding per-frame press flag logic mirroring the existing left/right pattern — straightforward and low integration risk.
