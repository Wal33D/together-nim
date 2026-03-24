---
**ID:** 0108
**Title:** Wire gamepad one-shot press flags to settings and pause menu navigation
**Area:** settings-resolution
**Priority:** medium
**Status:** open
**Depends:** 0107
---

## Context

With ticket 0107 adding `padUpJustPressed` / `padDownJustPressed` /
`padLeftJustPressed` / `padRightJustPressed` / `padConfirmJustPressed` /
`padBackJustPressed` flags to `src/systems/gamepad.nim`, `src/together.nim`
can now route these to the settings and pause menu handlers.

Currently the gamepad can only toggle pause (ButtonStart → KeyEscape) and jump
in gameplay. It cannot navigate the pause menu or the settings screen at all.

## Task

In `src/together.nim`, in `proc main()`, after the `pollControllerInput(g)`
call, add a block that reads and consumes the one-shot flags when a controller
is connected:

```nim
if controllerConnected:
  case g.state
  of settings:
    if padUpJustPressed:
      g.cycleSettingsCursor(-1)
    if padDownJustPressed:
      g.cycleSettingsCursor(1)
    if padLeftJustPressed:
      case g.settingsCursor
      of 0:
        g.settingsWindowPreset =
          (g.settingsWindowPreset - 1 + WindowPresets.len) mod WindowPresets.len
        applySettingsChange(window, g, windowMode)
      of 1, 2:
        applySettingsChange(window, g, windowMode)
      else: discard
    if padRightJustPressed:
      case g.settingsCursor
      of 0:
        g.settingsWindowPreset =
          (g.settingsWindowPreset + 1) mod WindowPresets.len
        applySettingsChange(window, g, windowMode)
      of 1, 2:
        applySettingsChange(window, g, windowMode)
      else: discard
    if padConfirmJustPressed:
      if g.settingsCursor == 3:   # Back row
        g.state = g.previousState
        playSound(soundMenuBack)
      elif g.settingsCursor >= 0 and g.settingsCursor <= 2:
        applySettingsChange(window, g, windowMode)
    if padBackJustPressed:
      g.state = g.previousState
      playSound(soundMenuBack)
  of paused:
    if padUpJustPressed:
      ui.cyclePauseSelection(-1)
    if padDownJustPressed:
      ui.cyclePauseSelection(1)
    if padConfirmJustPressed:
      ui.activateFocusedAction(g)
  else:
    discard

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0110-settings-resolution

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change in src/together.nim with the exact code block provided in the ticket; just wiring existing one-shot flags to already-implemented menu navigation procs, one attempt expected.

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change in src/together.nim with the exact code block provided in the ticket; just wiring existing one-shot flags to already-implemented menu navigation procs, one attempt expected.
