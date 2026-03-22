---
id: "0081"
title: "Add stacking tutorial level (Bruno + Pip)"
filename: "0081-stacking-tutorial-level.md"
area: character-collision
---

**Area:** character-collision

## Goal

Add a new stacking tutorial level as `level31` in `src/systems/levels.nim`. The level must be impossible to complete unless Pip stands on Bruno's head to reach the high exit ledge.

## Context

The stacking mechanic (E-01 / E-02) is fully implemented and tested. No existing level in the 30-level campaign requires stacking as a mandatory mechanic. This ticket adds the first such level.

Physics reference (from `src/constants.nim` and `src/entities/character.nim`):
- Gravity: 800.0 px/s²
- Pip: jumpForce -380, double-jump ability → max height ~90px per jump, ~180px double-jump total
- Bruno: jumpForce -280, heavy gravity (×1.3) → max height ~38px
- Bruno's height: 40px — standing on Bruno, Pip's feet start 40px higher

**Key constraint:** A platform surface at y=260 (200px above ground at y=460) is:
- Unreachable by Pip double-jumping from ground: Pip's feet peak at y=280, which is below y=260 in screen coordinates (cannot land)
- Reachable by Pip double-jumping from Bruno's head: feet start at y=420, peak at y=240, can land on y=260 ✓
- Unreachable by Bruno alone: max rise ~38px

## What to add

### `level31` definition

Add the following `const level31*` before the `allLevels` line at the bottom of `src/systems/levels.nim`:

```nim
const level31* = Level(
  id: 31,
  name: "Shoulders",
  narration: "Bruno held steady. He knew they needed him exactly where he was.",
  characters: @["pip", "bruno"],
  platforms: @[
    Platform(x: 0.0,   y: 460.0, width: 800.0, height: 20.0),  # ground
    Platform(x: 520.0, y: 260.0, width: 200.0, height: 20.0),  # high ledge — stacking target
  ],
  hazards: @[],
  exits: @[
    Exit(x: 600.0, y: 210.0, width: 40.0, height: 50.0, characterId: "pip"),
    Exit(x: 100.0, y: 410.0, width: 40.0, height: 50.0, characterId: "bruno"),
  ],
  buttons: @[
    Button(x: 555.0, y: 250.0, width: 40.0, height: 10.0, doorId: 1, requiresHeavy: false),
  ],
  doors: @[
    Door(id: 1, x: 60.0, y: 380.0, width: 20.0, height: 80.0, isOpen: false),
  ],
  starChallenge: StarChallenge(timeTarget: 60.0, secretX: 660.0, secretY: 235.0),
  levelWidth: 800.0,
  levelHeight: 500.0,
)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0084-character-collision

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file addition of a level constant to levels.nim following an existing pattern, with the exact definition provided in the ticket — minimal logic complexity and no integration risk.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0084-character-collision/.scriptorium/logs/0084/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0084-character-collision/.scriptorium/logs/0084/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Added `level31` ("Shoulders") to `src/systems/levels.nim:1134` and updated the `allLevels` array to 31 elements. The level requires Pip to stack on Bruno's head to reach the high ledge at y=260, with a button/door puzzle and Bruno's own ground-level exit.
```

### Agent Stdout Tail
```text
"3029097f-de3f-4fae-aa09-a9ad3569ee72"}
{"type":"result","subtype":"success","is_error":false,"duration_ms":44677,"duration_api_ms":44336,"num_turns":11,"result":"Done. Added `level31` (\"Shoulders\") to `src/systems/levels.nim:1134` and updated the `allLevels` array to 31 elements. The level requires Pip to stack on Bruno's head to reach the high ledge at y=260, with a button/door puzzle and Bruno's own ground-level exit.","stop_reason":"end_turn","session_id":"715d14d7-e08a-42bf-bbdb-4c10d24de7e2","total_cost_usd":0.25800275,"usage":{"input_tokens":13,"cache_creation_input_tokens":16089,"cache_read_input_tokens":208313,"output_tokens":2129,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":16089,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":13,"outputTokens":2129,"cacheReadInputTokens":208313,"cacheCreationInputTokens":16089,"webSearchRequests":0,"costUSD":0.25800275,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"c2ff6983-4eb4-4879-a328-53f1bc4ab886"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 20s

## Merge Queue Failure
- Summary: Added level 31 "Shoulders" to src/systems/levels.nim — the first level requiring the stacking mechanic (Pip stands on Bruno's head to reach a high exit ledge). Updated allLevels array from 30 to 31 elements.\n- Failed gate: make test\n
### Merge Output
```text
Already up to date.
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
- wall_time_seconds: 105
- coding_wall_seconds: 45
- test_wall_seconds: 0
- attempt_count: 1
- outcome: reopened
- failure_reason: test_failure
- model: claude-opus-4-6
- stdout_bytes: 112773

## Post-Analysis
- actual_difficulty: hard
- prediction_accuracy: underestimated
- brief_summary: Predicted easy, actual was hard with 1 attempt(s) in 1m45s.

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single-file addition of a level constant to levels.nim with the exact definition provided, but the prior attempt failed tests (likely forgot to update allLevels array correctly or had a syntax issue), so a second quick attempt may be needed.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0084-character-collision/.scriptorium/logs/0084/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0084-character-collision/.scriptorium/logs/0084/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Added `level31` ("Shoulders") to `src/systems/levels.nim` and updated `allLevels` to 31 elements. The previous attempt failed because the test in `tests/test_level.nim:22` asserts the array length — updated that from 30 to 31.
```

### Agent Stdout Tail
```text
9c13-b79bb92681b4","uuid":"62925351-7faf-453b-8baf-fdb55122653f"}
{"type":"result","subtype":"success","is_error":false,"duration_ms":110082,"duration_api_ms":83775,"num_turns":18,"result":"Done. Added `level31` (\"Shoulders\") to `src/systems/levels.nim` and updated `allLevels` to 31 elements. The previous attempt failed because the test in `tests/test_level.nim:22` asserts the array length — updated that from 30 to 31.","stop_reason":"end_turn","session_id":"64e8425d-2ac6-4f0a-9c13-b79bb92681b4","total_cost_usd":0.37839725,"usage":{"input_tokens":17,"cache_creation_input_tokens":17523,"cache_read_input_tokens":383487,"output_tokens":3082,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":17523,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":17,"outputTokens":3082,"cacheReadInputTokens":383487,"cacheCreationInputTokens":17523,"webSearchRequests":0,"costUSD":0.37839725,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"fadcc086-c577-48e6-8629-44773ca9130c"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 26s

## Merge Queue Success
- Summary: Added level 31 "Shoulders" to src/systems/levels.nim — the first level requiring the stacking mechanic (Pip stands on Bruno's head to reach the high exit ledge at y=260). Updated allLevels array from 30 to 31 elements and fixed the test assertion in tests/test_level.nim.\n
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
- wall_time_seconds: 234
- coding_wall_seconds: 110
- test_wall_seconds: 2
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 167927

## Post-Analysis
- actual_difficulty: trivial
- prediction_accuracy: overestimated
- brief_summary: Predicted easy, actual was trivial with 1 attempt(s) in 3m54s.
