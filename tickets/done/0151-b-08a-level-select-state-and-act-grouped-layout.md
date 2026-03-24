**Filename:** 0143-level-select-state-layout.md

# B-08a · Level select state and act-grouped layout

**Area:** menu-ui
**Priority:** Medium

## Background

`GameState` in `src/game.nim` currently has: `menu, playing, paused, levelWin, credits, actTitle, settings`. There is no `levelSelect` state. The main menu has no "Level Select" button. The spec calls for a level select screen showing 5 act rows, each with 6 level cells.

`Acts` in `src/game.nim` defines 5 acts with `startLevel`/`endLevel` (1-based) and `themeColor`. `allLevels` in `src/systems/levels.nim` has 35 levels (0-based indices 0–34, though levels 31–34 are bonus). The main game uses levels 0–29 (30 levels across 5 acts of 6 levels each).

## What to do

### 1. Add `levelSelect` to `GameState`

In `src/game.nim`:

```nim
GameState* = enum
  menu, playing, paused, levelWin, credits, actTitle, settings, levelSelect

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0151-b-08a-level-select-state-and-act-grouped-layout

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Two-file change adding a new game state and rendering a structured 5×6 grid layout in immediate-mode UI; moderate boilerplate but straightforward logic with no save integration or complex navigation (those are in B-08b/c).

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0151/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0151/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented:

- **`src/game.nim`**: Added `levelSelect` to `GameState` enum; added Escape handling in `handleKey` to return to menu.
- **`src/systems/ui.nim`**: Expanded menu from 4 to 5 buttons (added "Level Select" at index 2, shifted Settings/Credits). Added `renderLevelSelect` proc rendering a 5-act × 6-level grid with act-colored cells, level numbers, and completion indicators.
- **`src/systems/renderer.nim`**: Added `levelSelect` branch to `renderGame` (renders menu background).
- **`src/together.nim`**: Added `levelSelect` case to keyboard input handler (Escape returns to menu).
```

### Agent Stdout Tail
```text
ons (added \"Level Select\" at index 2, shifted Settings/Credits). Added `renderLevelSelect` proc rendering a 5-act × 6-level grid with act-colored cells, level numbers, and completion indicators.\n- **`src/systems/renderer.nim`**: Added `levelSelect` branch to `renderGame` (renders menu background).\n- **`src/together.nim`**: Added `levelSelect` case to keyboard input handler (Escape returns to menu).","stop_reason":"end_turn","session_id":"0b315335-0770-4a32-9fd2-7072da2c3eca","total_cost_usd":2.1985730000000006,"usage":{"input_tokens":66,"cache_creation_input_tokens":58566,"cache_read_input_tokens":2916911,"output_tokens":14950,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":58566,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":66,"outputTokens":14950,"cacheReadInputTokens":2916911,"cacheCreationInputTokens":58566,"webSearchRequests":0,"costUSD":2.1985730000000006,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"55096b38-efdd-4e5b-8e3c-aa5526f64e6c"}
```

## Review
**Review:** approved with warnings
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m59s

**Warnings:** Implementation correctly covers all B-08a requirements: `levelSelect` state registered, 5-act × 6-level grid rendered with act-colored cells and completion indicators, "Level Select" button wired into the main menu (all array sizes/counts/loops updated from 4→5), and Escape returns to menu in both key handlers.

**Warning — `together_save.json` committed:** This file (`{"fullscreen":false,"vsync":true,...,"levelStars":{0:[false,true,false]}}`) is a runtime test artifact that should not be in the repository. It is not covered by `.gitignore`. It should either be deleted from this branch or added to `.gitignore` (as `together_save.json`) before merging.

**Minor — dark overlay alpha:** The `rgbx(0, 0, 0, 24)` overlay in `renderOverlay` is ~9% opacity, which is quite subtle for the "dark background" specified. Acceptable if the menu's Boxy background layer is already dark, but worth a visual check to confirm the level select grid is readable.

No functional or structural concerns otherwise.

**Review Reasoning:** Let me read the relevant source files to verify some details before finalizing my review.
Now I have enough to make my decision. Let me review the key aspects:

**Ticket requirements vs. implementation:**
- ✅ `levelSelect` added to `GameState` enum
- ✅ 5 act rows × 6 level cells rendered via `renderLevelSelect`
- ✅ Act labels in theme colors on left, level cells in horizontal strip
- ✅ "Level Select" button added to main menu at index 2 (with all counts/arrays updated: 4→5)
- ✅ Escape returns to menu (wired in both `handleKey` and `handleKeyboardInput`)
- ✅ Completion indicators present (`levelCompleted()` exists in `save.nim`)
- ✅ Silky layout with dark background overlay

**Issues found:**

1. **`together_save.json` committed** — this is a runtime artifact from testing (`"levelStars":{0:[false,true,false]}`). It's not in `.gitignore` and shouldn't be in the repository. It will cause noise in diffs for every developer who runs the game.

2. **Dark overlay is very thin** (`rgbx(0, 0, 0, 24)` = ~9% opacity). The spec says "dark background". This relies on the menu's existing Boxy background being dark enough. Functional but worth noting for readability of the grid.

3. **`window: Window` parameter unused in `renderLevelSelect`** — consistent with the pattern of other render procs (which need it for hover/click detection that B-08c will add), so this is acceptable.

The implementation is correct and complete for B-08a's scope. The only actionable issue is the committed save file.
Review submitted as **approve with warnings**. The implementation correctly fulfills all B-08a requirements. The one actionable issue flagged is that `together_save.json` (a runtime test artifact) was committed and needs to be removed or gitignored before merging.

## Merge Queue Success
- Summary: Added `levelSelect` to GameState enum. Added "Level Select" as a 5th main menu button. Rendered a 5-act × 6-level grid layout on the level select screen with act labels, theme colors, level numbers, and completion indicators. Wired the new state through all dispatchers (handleKey, renderOverlay, renderGame, handleKeyboardInput). Escape returns to menu.\n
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
- wall_time_seconds: 509
- coding_wall_seconds: 352
- test_wall_seconds: 20
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 949444

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was easy with 1 attempt(s) in 8m29s.
