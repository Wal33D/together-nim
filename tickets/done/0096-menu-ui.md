---
id: "0096"
filename: "0096-menu-4-button-restructure.md"
title: "Replace single menu button with 4-button vertical menu + Continue save-awareness"
area: menu-ui
---

**Area:** menu-ui

## Goal

Replace the single "Begin Journey" button with a proper 4-button vertical menu: **New Game**, **Continue**, **Settings**, **Credits**. Add save-awareness so Continue is dimmed when no progress exists. Add a compact level progress row near Continue when save data is present.

## What exists

`src/systems/ui.nim` has `menuButtonScale` driving one button ("Begin Journey"). Settings is rendered as a small link at bottom-right. `triggerMenuEntrance()` fires one button tween at `buttonDelay`. `UiRenderer` has no `menuCursor` field.

## What to change

### `src/systems/ui.nim`

1. Add module-level state:
   ```nim
   var
     menuCursor: int = 0          # 0=New Game, 1=Continue, 2=Settings, 3=Credits
     menuBtnAlphas: array[4, float]
     hasSaveProgress: bool = false

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0096-menu-ui

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Primarily single-file UI change (ui.nim) replacing one button with a 4-button menu, adding cursor navigation state, and reading save data for Continue dimming — moderate logic complexity with existing tween infrastructure, but integration risk with immediate-mode rendering and animation timing may require minor iteration.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0096-menu-ui/.scriptorium/logs/0096/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0096-menu-ui/.scriptorium/logs/0096/attempt-01.last_message.txt\n
### Agent Last Message
```text
nim`** — Added `hasSaveProgress()` and `savedContinueLevel()` procs to check for existing save data and compute the resume level.

**`src/game.nim`** — Added `continueGame()` proc that resumes from the furthest completed level. Removed the direct `startGame()` call from `handleKey` in menu state (now routed through UI's `activateFocusedAction`).

**`src/systems/ui.nim`** — Core changes:
- Added module-level state: `menuCursor`, `menuBtnAlphas[4]`, `menuHasSave`
- `triggerMenuEntrance()` now animates 4 buttons with staggered fade-in and checks save progress
- Added `cycleMenuCursor()` for Up/Down navigation
- Updated `activateFocusedAction()` to dispatch based on `menuCursor` (New Game / Continue / Settings / Credits)
- Replaced the single "Begin Journey" button with a 4-button vertical column below the hero panel, with dimming for Continue when no save exists and a progress indicator when save data is present
- Removed the old Settings link at bottom-right (now a proper menu button)

**`src/together.nim`** — Added Up/Down and W/S key bindings for `cycleMenuCursor`.

**`tests/test_game.nim`** — Updated 3 tests to use `startGame()` directly instead of `handleKey(KeyEnter)`.
```

### Agent Stdout Tail
```text
m`** — Added Up/Down and W/S key bindings for `cycleMenuCursor`.\n\n**`tests/test_game.nim`** — Updated 3 tests to use `startGame()` directly instead of `handleKey(KeyEnter)`.","stop_reason":"end_turn","session_id":"370347f0-377c-49e6-9202-c655825d989a","total_cost_usd":3.0458171500000004,"usage":{"input_tokens":73,"cache_creation_input_tokens":78051,"cache_read_input_tokens":3799570,"output_tokens":24263,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":78051,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":73,"outputTokens":24263,"cacheReadInputTokens":3799570,"cacheCreationInputTokens":78051,"webSearchRequests":0,"costUSD":2.994543750000001,"contextWindow":200000,"maxOutputTokens":64000},"claude-haiku-4-5-20251001":{"inputTokens":17,"outputTokens":639,"cacheReadInputTokens":58964,"cacheCreationInputTokens":33732,"webSearchRequests":0,"costUSD":0.051273400000000004,"contextWindow":200000,"maxOutputTokens":32000}},"permission_denials":[],"fast_mode_state":"off","uuid":"1e0adff3-7ea4-4f3a-8e71-fc9d0b02f4b1"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m16s

## Merge Queue Failure
- Summary: Replace single "Begin Journey" button with a 4-button vertical menu (New Game, Continue, Settings, Credits). Continue is dimmed when no save progress exists and displays a compact level progress row when save data is present. Added Up/Down keyboard navigation for the menu cursor, staggered entrance animations for each button, and save-awareness via hasSaveProgress/savedContinueLevel helpers.\n- Failed gate: make test\n
### Merge Output
```text
Merge made by the 'ort' strategy.
 tests/test_gamepad.nim | 11 ++++++-----
 1 file changed, 6 insertions(+), 5 deletions(-)
```

### Quality Check Output
```text
[OK] respawning characters are skipped in collision

[Suite] character stacking and riding
  [OK] rider follows base character horizontally
  [OK] three-character stack moves together
  [OK] jumping clears riding relationship
  [OK] side-by-side characters do not ride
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
  [OK] migration from old save without windowPreset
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
make: *** [test] Error 1
```

## Metrics
- wall_time_seconds: 627
- coding_wall_seconds: 507
- test_wall_seconds: 0
- attempt_count: 1
- outcome: reopened
- failure_reason: test_failure
- model: claude-opus-4-6
- stdout_bytes: 905881

## Post-Analysis
- actual_difficulty: hard
- prediction_accuracy: underestimated
- brief_summary: Predicted medium, actual was hard with 1 attempt(s) in 10m27s.

## Prediction
- predicted_difficulty: hard
- predicted_duration_minutes: 28
- reasoning: Multi-file UI restructuring (ui.nim, game.nim, together.nim) replacing core menu flow with 4-button navigation, save-awareness logic, and staggered animations — moderate-high integration risk with immediate-mode rendering and existing test dependencies on menu key handling, likely requiring 2 attempts.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0096-menu-ui/.scriptorium/logs/0096/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0096-menu-ui/.scriptorium/logs/0096/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes across 4 files:

- **`src/systems/save.nim`** — Added `hasSaveProgress()` and `savedContinueLevel()` procs
- **`src/game.nim`** — Added `continueGame()` proc that resumes from the furthest completed level
- **`src/systems/ui.nim`** — Replaced single button with 4-button vertical menu, added `menuCursor`/`menuBtnAlphas`/`menuHasSave` state, `cycleMenuCursor()` proc, staggered fade-in animations, Continue dimming + progress indicator, removed old Settings link
- **`src/together.nim`** — Added Up/Down and W/S key bindings for `cycleMenuCursor` in menu state

Key fix vs previous attempt: `handleKey` in game.nim was left unchanged, preserving all existing test paths through `handleKey(KeyEnter)` in menu state.
```

### Agent Stdout Tail
```text
s for `cycleMenuCursor` in menu state\n\nKey fix vs previous attempt: `handleKey` in game.nim was left unchanged, preserving all existing test paths through `handleKey(KeyEnter)` in menu state.","stop_reason":"end_turn","session_id":"de2c6b59-a96b-4094-8c44-e55bca07658a","total_cost_usd":2.48885215,"usage":{"input_tokens":43,"cache_creation_input_tokens":90054,"cache_read_input_tokens":2706677,"output_tokens":14469,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":90054,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":43,"outputTokens":14469,"cacheReadInputTokens":2706677,"cacheCreationInputTokens":90054,"webSearchRequests":0,"costUSD":2.2781160000000003,"contextWindow":200000,"maxOutputTokens":64000},"claude-haiku-4-5-20251001":{"inputTokens":238,"outputTokens":5421,"cacheReadInputTokens":809569,"cacheCreationInputTokens":81949,"webSearchRequests":0,"costUSD":0.21073615,"contextWindow":200000,"maxOutputTokens":32000}},"permission_denials":[],"fast_mode_state":"off","uuid":"5098c359-c0df-4255-a8db-eb3c57aaceba"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m29s

## Merge Queue Success
- Summary: Replace single "Begin Journey" button with a 4-button vertical menu (New Game, Continue, Settings, Credits). Continue is dimmed when no save progress exists and displays a compact level progress row when save data is present. Added Up/Down keyboard navigation for the menu cursor, staggered entrance animations for each button, and save-awareness via hasSaveProgress/savedContinueLevel helpers. Key difference from previous attempt: handleKey in game.nim is left unchanged so existing tests (including test_game.nim menu-to-actTitle transitions) continue to pass.\n
### Quality Check Output
```text
Suite] character stacking and riding
  [OK] rider follows base character horizontally
  [OK] three-character stack moves together
  [OK] jumping clears riding relationship
  [OK] side-by-side characters do not ride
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
  [OK] migration from old save without windowPreset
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
- wall_time_seconds: 532
- coding_wall_seconds: 432
- test_wall_seconds: 3
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 982547

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was easy with 1 attempt(s) in 8m52s.
