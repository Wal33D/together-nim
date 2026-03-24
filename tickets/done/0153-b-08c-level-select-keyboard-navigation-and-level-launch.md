**Filename:** 0145-level-select-navigation.md

# B-08c · Level select keyboard navigation and level launch

**Area:** menu-ui
**Priority:** Medium
**Depends:** 0144

## Background

Tickets 0143 and 0144 create the `levelSelect` state and cell rendering. This ticket adds keyboard/mouse navigation across the 5×6 grid and the ability to launch a selected level.

`levelSelectRow` and `levelSelectCol` vars from ticket 0143 track the cursor position. The fade transition infrastructure is in `src/game.nim` (`startTransition`, `transitionAlpha`). `game.loadLevel(idx)` (or equivalent) starts a level.

## What to do

### 1. Handle arrow key navigation in `renderLevelSelect` or the input section

In `src/systems/ui.nim` `renderLevelSelect`, check `window.buttonDown` / `window.buttonPressed` for arrow keys:

```nim
# Navigation — only respond to fresh key presses.
if window.buttonPressed[KeyUp]:
  levelSelectRow = (levelSelectRow - 1 + 5) mod 5
if window.buttonPressed[KeyDown]:
  levelSelectRow = (levelSelectRow + 1) mod 5
if window.buttonPressed[KeyLeft]:
  levelSelectCol = (levelSelectCol - 1 + 6) mod 6
if window.buttonPressed[KeyRight]:
  levelSelectCol = (levelSelectCol + 1) mod 6

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0153-b-08c-level-select-keyboard-navigation-and-level-launch

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Arrow key navigation is simple modular arithmetic on existing cursor vars, level launch uses existing transition infrastructure, and locked-level rejection is a minor visual flash — all confined to two files with clear patterns to follow.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0153/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0153/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented:

- **`src/game.nim`**: Added `levelSelectRow` and `levelSelectCol` fields to `Game` object, plus a `launchSelectedLevel` proc that converts grid position to level index and starts the level (with act title if it's the first level of an act).
- **`src/together.nim`**: Extended the `levelSelect` case in `handleKeyboardInput` with arrow key + WASD navigation (mod 5 rows, mod 6 cols), Enter/Space to launch, and appropriate menu sounds.
- **`src/systems/ui.nim`**: Added a white 2px border highlight around the cell matching the current cursor position in `renderLevelSelect`.
```

### Agent Stdout Tail
```text
 to level index and starts the level (with act title if it's the first level of an act).\n- **`src/together.nim`**: Extended the `levelSelect` case in `handleKeyboardInput` with arrow key + WASD navigation (mod 5 rows, mod 6 cols), Enter/Space to launch, and appropriate menu sounds.\n- **`src/systems/ui.nim`**: Added a white 2px border highlight around the cell matching the current cursor position in `renderLevelSelect`.","stop_reason":"end_turn","session_id":"8c60b677-e7f7-4505-9fd2-3a22e4c7ddf6","total_cost_usd":0.91879575,"usage":{"input_tokens":34,"cache_creation_input_tokens":34225,"cache_read_input_tokens":1020089,"output_tokens":7787,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":34225,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":34,"outputTokens":7787,"cacheReadInputTokens":1020089,"cacheCreationInputTokens":34225,"webSearchRequests":0,"costUSD":0.91879575,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"f92064a5-4e2e-4a74-b9cc-30aba64224ff"}
```

## Review
**Review:** changes requested
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 57s

**Review Feedback:** The locked-level rejection requirement is not implemented.

The ticket explicitly requires: "Cannot select locked levels — show brief flash rejection on attempt." The testing section also calls this out as a required test case: "Locked level — rejection flash."

`launchSelectedLevel` only does a bounds check — it never reads save data to determine whether the selected level is locked. Pressing Enter on a locked cell either silently does nothing or launches the level as if it were available. Neither behaviour satisfies the spec.

What needs to change:
1. In `launchSelectedLevel` (or in the `KeyEnter`/`KeySpace` handler in `together.nim`), read the save data to determine if the selected level is locked. A level is locked if it is neither completed nor the next available level (i.e. it's beyond the player's current progress).
2. If the level is locked, do NOT launch it. Instead, trigger a brief visual rejection signal — for example, flash the selected cell red/white for ~0.2–0.3 s, or play `soundMenuBack` (or a distinct rejection sound). The flash state can be a simple timer field on `Game` (e.g. `levelSelectRejectTimer: float`) that `renderLevelSelect` reads to tint the cursor cell.
3. Only call `launchSelectedLevel` (and play `soundMenuSelect`) when the level is confirmed to be available or completed.

**Review Reasoning:** Reviewing the diff against ticket B-08c requirements:

**What's correctly implemented:**
- Arrow key + WASD navigation with mod-5 rows / mod-6 cols wrap-around ✅
- `soundMenuHover` on each navigation step ✅
- Enter/Space launches via new `launchSelectedLevel` proc ✅
- Escape returns to menu ✅
- White 2px border cursor highlight on the selected cell ✅
- `levelSelectRow`/`levelSelectCol` fields on `Game` ✅

**Missing requirement — locked level rejection:**

The ticket explicitly requires:
> "Cannot select locked levels — show brief flash rejection on attempt"

And the testing section calls it out:
> "Locked level — rejection flash"

The `launchSelectedLevel` proc only does a bounds check (`levelIdx < 0 or levelIdx >= allLevels.len`) but never consults the save data to determine if the level is locked. Pressing Enter on a locked cell silently falls through (or worse, launches the level as if it were available). There is no flash/visual feedback on rejection.

The fix needs to: (1) check whether the target level is locked based on save data before launching, and (2) trigger a brief visual flash (e.g., a short-lived red/white overlay on the cell, or a screen flash) and play a rejection sound when the player tries to launch a locked level.
Submitted a **request_changes** review. The single blocking issue is the missing locked-level rejection: the implementation never checks save data before launching, and there is no rejection flash or sound when the player attempts to select a locked cell — both explicitly required by the ticket spec and testing checklist.

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 13
- reasoning: Arrow key navigation is simple modular arithmetic on existing cursor vars, level launch uses existing transition infrastructure, and locked-level rejection (the part missed in attempt 1) requires a straightforward save-data check plus a timer-driven flash — all confined to three files with clear patterns, likely one clean attempt.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0153/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0153/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented across 4 files:

- **`src/systems/save.nim`**: Added `levelAvailable` proc — returns true if a level is completed or is the next playable level.
- **`src/game.nim`**: Added `levelSelectRow`, `levelSelectCol`, `levelSelectRejectTimer` fields to `Game`. Added `launchSelectedLevel` proc that checks `levelAvailable` before launching; locked levels trigger a 0.25s reject timer + `soundMenuBack`. Added `levelSelect` case in `update` to tick down the reject timer.
- **`src/together.nim`**: Extended the `levelSelect` case in `handleKeyboardInput` with arrow key + WASD navigation (mod 5 rows, mod 6 cols) with hover sound, Enter/Space to launch.
- **`src/systems/ui.nim`**: Added white 2px border cursor highlight and red flash overlay (driven by `levelSelectRejectTimer`) on the selected cell in `renderLevelSelect`.
```

### Agent Stdout Tail
```text
ect` case in `update` to tick down the reject timer.\n- **`src/together.nim`**: Extended the `levelSelect` case in `handleKeyboardInput` with arrow key + WASD navigation (mod 5 rows, mod 6 cols) with hover sound, Enter/Space to launch.\n- **`src/systems/ui.nim`**: Added white 2px border cursor highlight and red flash overlay (driven by `levelSelectRejectTimer`) on the selected cell in `renderLevelSelect`.","stop_reason":"end_turn","session_id":"8c52d848-4b36-47ae-97af-718c37aa85c1","total_cost_usd":0.9751832500000003,"usage":{"input_tokens":33,"cache_creation_input_tokens":32435,"cache_read_input_tokens":1135199,"output_tokens":8188,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":32435,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":33,"outputTokens":8188,"cacheReadInputTokens":1135199,"cacheCreationInputTokens":32435,"webSearchRequests":0,"costUSD":0.9751832500000003,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"b7ee1e4c-5624-41e9-b244-cf62016edb3c"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 44s

**Review Reasoning:** Reviewing the diff against ticket B-08c requirements, including the previously blocking locked-level rejection:

**Navigation** — Arrow keys + WASD with `mod 5` rows / `mod 6` cols, `soundMenuHover` on each step. ✅

**Level launch** — Enter/Space calls `launchSelectedLevel`, which computes `levelIdx = row * 6 + col` and launches via `showActTitle`/`loadLevel` with `soundMenuSelect`. ✅

**Locked-level rejection (previously missing):**
- `levelAvailable` in `save.nim` returns true only if `levelCompleted(idx)` or `idx == savedContinueLevel()` — correctly gates on save data. ✅
- `launchSelectedLevel` calls `levelAvailable` before launching; on failure sets `levelSelectRejectTimer = 0.25` and plays `soundMenuBack`. ✅
- `renderLevelSelect` reads the timer and draws a red overlay (`rgbx(255,60,60,flashAlpha)`) fading from alpha 180→0 over 0.25s. ✅
- `update` ticks the timer down via `scaledDt`. ✅

**Escape** — returns to `menu` with `soundMenuBack`. ✅

**Cursor highlight** — 2px white border drawn on the selected cell. ✅

All requirements are satisfied. The `levelAvailable` logic is correct and the flash is visible but brief. Code follows project conventions (doc comments inside procs, PascalCase constants, grouped var declarations).
Approved. The second attempt correctly addresses the one blocking issue from the first review — locked-level rejection now reads save data via `levelAvailable`, triggers a 0.25s red flash overlay on the selected cell, and plays `soundMenuBack`. All B-08c requirements are satisfied.

## Merge Queue Success
- Summary: Added level select keyboard navigation (arrow keys + WASD with mod-5/mod-6 wrap), Enter/Space to launch levels, locked-level rejection with red flash overlay and rejection sound, and white 2px cursor border highlight. The implementation checks save data via new `levelAvailable` proc before launching and uses a `levelSelectRejectTimer` field to drive the 0.25s flash animation.\n
### Quality Check Output
```text
platform uses sinusoidal ease
--- tests/test_placeholder.nim ---

[Suite] together placeholder
  [OK] project compiles
--- tests/test_save.nim ---

[Suite] save system
  [OK] defaultSave returns expected defaults
  [OK] loadSave returns defaults when no file exists
  [OK] writeSave and loadSave round-trip all fields
  [OK] writeSave and loadSave round-trip fullscreen false
  [OK] saveFullscreen persists fullscreen preference
  [OK] saveVsync persists vsync preference
  [OK] saveWindowPreset persists window preset
  [OK] saveMasterVolume persists volume preference
  [OK] saveMasterVolume clamps above 1.0
  [OK] saveMasterVolume clamps below 0.0
  [OK] migration from old save without windowPreset
  [OK] migration from old save without masterVolume
  [OK] migration preserves preset 0 when fullscreen is true
  [OK] loadSave handles corrupted file gracefully
--- tests/test_screen_effects.nim ---

[Suite] screenEffects
  [OK] initScreenEffects starts with no flash and vignette on
  [OK] triggerFlash activates the flash overlay
  [OK] flash alpha decays over time
  [OK] flash deactivates after duration expires
  [OK] flash uses the specified color
  [OK] flash alpha at midpoint
  [OK] triggerShake delegates to camera
  [OK] triggerShake produces offsets after camera update
  [OK] vignette is active by default
  [OK] vignette can be toggled off
--- tests/test_scripted_moments.nim ---

[Suite] scripted moments
  [OK] level 7: button press triggers celebration bounce
  [OK] level 7: moment does not re-trigger
  [OK] level 7: airborne characters do not bounce
  [OK] level 13: all at exit triggers special narration
  [OK] level 13: does not trigger if not all at exit
  [OK] level 19: Pip near others triggers reunion narration
  [OK] level 19: Pip far from others does not trigger
  [OK] level 30: all at exit triggers finale
  [OK] startGame clears triggered moments
  [OK] loadLevel resets finale state

$ make integration-test
No integration tests found in tests/integration_*.nim
```

## Metrics
- wall_time_seconds: 250
- coding_wall_seconds: 166
- test_wall_seconds: 21
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 382044

## Post-Analysis
- actual_difficulty: trivial
- prediction_accuracy: overestimated
- brief_summary: Predicted easy, actual was trivial with 1 attempt(s) in 4m10s.
