**Filename:** 0144-level-select-cell-rendering.md

# B-08b · Level select cell rendering with save state

**Area:** menu-ui
**Priority:** Medium
**Depends:** 0143

## Background

Ticket 0143 establishes the `levelSelect` state and the 5-row layout. This ticket implements the individual level cells within each act row. Each cell shows the level number and has three visual states driven by save data: completed (filled act color), available (outlined), locked/future (dim gray).

`src/systems/save.nim` has `levelStars: Table[int, array[3, bool]]` keyed by 0-based level index. Ticket 0139 adds `levelCompleted(levelIdx: int): bool` — use that helper here. `savedContinueLevel()` returns the furthest unlocked level index.

## What to do

### 1. Define cell constants

In `renderLevelSelect` (or a dedicated `renderLevelCell` proc):

```nim
const
  CellSize = 40.0'f32    # square cell side
  CellGap  = 8.0'f32
  CellLabelFont = "Small"

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0152-b-08b-level-select-cell-rendering-with-save-state

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Moderate UI rendering logic across 2 files with three visual states driven by save data lookups, following established Silky/Boxy patterns in the codebase, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0152/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0152/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes in `src/systems/ui.nim`:

- **Cell constants**: `CellSize = 40.0` (square), `CellLabelFont = "Small"` replacing the old `CellW`/`CellH`
- **Three visual states**:
  - **Completed**: filled act theme color (alpha 200), bright white text, green completion bar
  - **Available**: low-alpha act color fill (40), outlined with act color (160), act-colored text
  - **Locked**: dim gray fill (60,64,72), muted gray edges, faded text (100,106,116)
- Uses `levelCompleted()` and `levelAvailable()` from `save.nim` to determine state
```

### Agent Stdout Tail
```text
lor (160), act-colored text\n  - **Locked**: dim gray fill (60,64,72), muted gray edges, faded text (100,106,116)\n- Uses `levelCompleted()` and `levelAvailable()` from `save.nim` to determine state","stop_reason":"end_turn","session_id":"cb31e916-10dc-49c7-b20b-911f08b8bdef","total_cost_usd":0.7739543,"usage":{"input_tokens":23,"cache_creation_input_tokens":26075,"cache_read_input_tokens":530030,"output_tokens":6738,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":26075,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":23,"outputTokens":6738,"cacheReadInputTokens":530030,"cacheCreationInputTokens":26075,"webSearchRequests":0,"costUSD":0.59654875,"contextWindow":200000,"maxOutputTokens":64000},"claude-haiku-4-5-20251001":{"inputTokens":74,"outputTokens":6787,"cacheReadInputTokens":643653,"cacheCreationInputTokens":63225,"webSearchRequests":0,"costUSD":0.17740555000000002,"contextWindow":200000,"maxOutputTokens":32000}},"permission_denials":[],"fast_mode_state":"off","uuid":"c004aad0-2557-4b41-ae65-d5a07b2c9971"}
```

## Review
**Review:** changes requested
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 49s

**Review Feedback:** Locked cells must not show a level number. The ticket spec says: "Locked: dim gray silhouette, no number."

The current code calls `drawCenteredText` unconditionally for all three states, rendering the level number with faded gray (`rgbx(100, 106, 116, 140)`) on locked cells. The number should not be rendered at all for locked levels.

Fix: wrap the `drawCenteredText` call so it only executes when the cell is not locked:

```nim
if completed or available:
  let textColor = if completed: rgbx(240, 244, 250, 255)
                  else: rgbx(tc.r, tc.g, tc.b, 220)
  drawCenteredText(sk, layout, CellLabelFont, levelNum,
                   cellPos.x + cellSz.x * 0.5,
                   cellPos.y + layout.px(8), textColor)
```

Everything else looks correct — cell size, visual states, font constant, save system integration, completion bar, and selected-cell border are all properly implemented.

**Review Reasoning:** Reviewing the diff against the ticket requirements:

**Cell size and constants** — `CellSize = 40.0'f32` and `CellLabelFont = "Small"` match the code stub in the ticket. ✓

**Three visual states** — Fill/edge colors for completed, available, and locked states are all implemented correctly. ✓

**Save system** — Uses `levelCompleted()` and `levelAvailable()` as specified. ✓

**Selected cell border** — Preserved and works correctly. ✓

**Completion indicator** — Green bar at bottom of cell is a reasonable interpretation of "small checkmark in corner." ✓

**Locked cells: show number vs. no number** — This is the key issue. The spec states:

> Locked: dim gray silhouette, no number

But the code unconditionally calls `drawCenteredText` for all three states, including locked. The level number is rendered for locked cells with `rgbx(100, 106, 116, 140)` — faded but visible. The ticket is explicit: locked cells show no number.
**Verdict: Request Changes**

One issue needs fixing: locked cells still render the level number (with faded gray text), but the spec explicitly says locked cells show "no number." The `drawCenteredText` call must be conditional on the cell being completed or available, not called for all three states. Everything else in the implementation is correct.

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Moderate UI rendering logic in ui.nim with three visual states driven by save data lookups, follows established Silky/Boxy patterns, one attempt expected with minor review fix likely.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0152/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0152/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The fix hides the level number on locked cells and properly differentiates all three visual states:

- **Completed**: filled act color (alpha 200), bright white text, green completion bar
- **Available**: low-alpha act color fill (40), outlined with act color (160), act-colored text
- **Locked**: dim gray fill (60,64,72), muted edges, no level number
```

### Agent Stdout Tail
```text
ration_ms":71213,"duration_api_ms":68986,"num_turns":13,"result":"Done. The fix hides the level number on locked cells and properly differentiates all three visual states:\n\n- **Completed**: filled act color (alpha 200), bright white text, green completion bar\n- **Available**: low-alpha act color fill (40), outlined with act color (160), act-colored text\n- **Locked**: dim gray fill (60,64,72), muted edges, no level number","stop_reason":"end_turn","session_id":"e17b81a2-8d53-481a-b8f0-1d4ff6f77d83","total_cost_usd":0.2757035,"usage":{"input_tokens":15,"cache_creation_input_tokens":11210,"cache_read_input_tokens":273082,"output_tokens":2761,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":11210,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":15,"outputTokens":2761,"cacheReadInputTokens":273082,"cacheCreationInputTokens":11210,"webSearchRequests":0,"costUSD":0.2757035,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"91d17a96-82a2-4d7c-9f16-5abd3a39cc19"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 43s

**Review Reasoning:** The fix directly addresses the requested change: `drawCenteredText` is now wrapped in `if not locked:`, so locked cells render as a dim gray silhouette with no number. All three visual states are correctly distinct, and the save system integration was already correct. This is ready to merge.
Approved. The fix is correct — locked cells no longer render the level number, satisfying the ticket spec's "dim gray silhouette, no number" requirement.

## Merge Queue Success
- Summary: Fixed review feedback: locked cells no longer render level numbers. Three visual states are now fully distinct — completed (filled act color, white text, green bar), available (outlined act color, act-colored text), locked (dim gray, no number).\n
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
- wall_time_seconds: 151
- coding_wall_seconds: 71
- test_wall_seconds: 21
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 121148

## Post-Analysis
- actual_difficulty: trivial
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was trivial with 1 attempt(s) in 2m31s.
