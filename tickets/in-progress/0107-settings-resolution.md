**ID:** 0104
**Slug:** 0104-gamepad-settings-navigation
**Title:** Add gamepad navigation to the settings screen
**Area:** settings-resolution
**Priority:** medium
**Status:** ready

## Goal

The settings screen has full keyboard navigation but the gamepad cannot navigate it at all.
`handleControllerButton` falls through to `else: discard` in the `settings` state.
A controller-connected player cannot change window size, toggle fullscreen, toggle vsync, or exit the settings screen.

## Work

### 1. Add d-pad up/down tracking to `src/systems/gamepad.nim`

The HID hatswitch already drives left/right. Extend it for up/down.

Add state variables alongside the existing `hidDpadLeft`/`hidDpadRight`:
```nim
hidDpadUp: bool = false
hidDpadDown: bool = false

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0107-settings-resolution

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Pattern-following work: d-pad up/down mirrors existing left/right in gamepad.nim, and settings controller handling mirrors existing keyboard navigation — 1-2 files, low integration risk, one attempt expected.
