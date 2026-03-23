---
id: "0112"
title: "Add stacking tutorial level (level 33, Bruno + Pip)"
filename: "0112-stacking-tutorial-level.md"
status: ready
area: character-collision
---

**Area:** character-collision

## Goal

Add `level33` to `src/systems/levels.nim` — a simple two-character level that teaches the stacking mechanic. Bruno serves as a platform for Pip to reach a ledge that is unreachable solo.

## Background

E-01 (character–character AABB collision) and E-02 (stacking/riding) are fully implemented and tested. Level 32 ("Towers") already demonstrates a triple-stack (Bruno + Luca + Pip). Level 33 should serve as the introductory stacking lesson using only two characters: Bruno and Pip.

## Requirements

- `characters: @["bruno", "pip"]`
- Ground platform spans the full width at y=460.
- One high ledge at **y=255** (surface), width ≥ 150px, placed in the right half of the level.
  - Pip's double-jump from ground reaches a maximum of ~280px above ground (feet), which is ~180px of vertical clearance. The ledge at 205px clearance (460−255) is just beyond solo reach.
  - From atop Bruno (40px tall), Pip's feet start 40px higher (y=420), giving ~220px clearance — enough to reach the ledge. ✓
- Bruno's exit at ground level (right side, under the ledge).
- Pip's exit on the high ledge.
- Narration: `"Bruno held steady. He knew they needed him exactly where he was."`
- `starChallenge`: `timeTarget: 60.0`. Place `secretX`/`secretY` at a reachable but non-obvious spot on or near the high ledge.
- `levelWidth: 800.0`, `levelHeight: 500.0`
- Add `level33` to the `allLevels` constant and update the array size from `32` to `33`.

## Suggested layout

```nim
const level33* = Level(
  id: 33,
  name: "Shoulders",
  narration: "Bruno held steady. He knew they needed him exactly where he was.",
  characters: @["bruno", "pip"],
  platforms: @[
    Platform(x: 0.0,   y: 460.0, width: 800.0, height: 20.0),   # ground
    Platform(x: 480.0, y: 255.0, width: 200.0, height: 20.0),   # high ledge
  ],
  hazards: @[],
  exits: @[
    Exit(x: 590.0, y: 205.0, width: 40.0, height: 50.0, characterId: "pip"),
    Exit(x: 650.0, y: 410.0, width: 40.0, height: 50.0, characterId: "bruno"),
  ],
  buttons: @[],
  doors: @[],
  movingPlatforms: @[],
  starChallenge: StarChallenge(timeTarget: 60.0, secretX: 510.0, secretY: 230.0),
  levelWidth: 800.0,
  levelHeight: 500.0,
)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0112-character-collision

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file addition of a level constant to levels.nim following an existing well-established pattern, with a suggested layout provided verbatim — only requires appending the definition and updating the allLevels array size and contents.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0112-character-collision/.scriptorium/logs/0112/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0112-character-collision/.scriptorium/logs/0112/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Added level 33 ("Shoulders") to `src/systems/levels.nim` with:
- Bruno + Pip as characters
- Full-width ground platform and a high ledge at y=255
- Pip's exit on the ledge, Bruno's exit at ground level
- Star challenge (60s target, secret at 510,230)
- `allLevels` array updated from size 32 to 33
```

### Agent Stdout Tail
```text
e":"result","subtype":"success","is_error":false,"duration_ms":57921,"duration_api_ms":57326,"num_turns":15,"result":"Done. Added level 33 (\"Shoulders\") to `src/systems/levels.nim` with:\n- Bruno + Pip as characters\n- Full-width ground platform and a high ledge at y=255\n- Pip's exit on the ledge, Bruno's exit at ground level\n- Star challenge (60s target, secret at 510,230)\n- `allLevels` array updated from size 32 to 33","stop_reason":"end_turn","session_id":"39dc93dd-346f-4085-b84b-eb316eba966b","total_cost_usd":0.2993035,"usage":{"input_tokens":15,"cache_creation_input_tokens":16554,"cache_read_input_tokens":254482,"output_tokens":2741,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":16554,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":15,"outputTokens":2741,"cacheReadInputTokens":254482,"cacheCreationInputTokens":16554,"webSearchRequests":0,"costUSD":0.2993035,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"9b5a42b9-7a5c-4a74-ae4d-436b359fbf89"}
```

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 8
- reasoning: Single-file addition of a level constant to levels.nim with a near-verbatim suggested layout provided, plus a trivial array size bump — minimal logic, no integration risk, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0112/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0112/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Added level 33 ("Shoulders") to `src/systems/levels.nim` with Bruno + Pip, a ground platform, high ledge at y=255, character exits, and a 60s star challenge. The `allLevels` array is updated from size 32 to 33.
```

### Agent Stdout Tail
```text
-a7bd-897667252ade","uuid":"256e39b9-1021-43ce-b005-cc6f5d22ef04"}
{"type":"result","subtype":"success","is_error":false,"duration_ms":41726,"duration_api_ms":41322,"num_turns":12,"result":"Done. Added level 33 (\"Shoulders\") to `src/systems/levels.nim` with Bruno + Pip, a ground platform, high ledge at y=255, character exits, and a 60s star challenge. The `allLevels` array is updated from size 32 to 33.","stop_reason":"end_turn","session_id":"5ba37f90-ae6b-4855-a7bd-897667252ade","total_cost_usd":0.25594300000000003,"usage":{"input_tokens":13,"cache_creation_input_tokens":15916,"cache_read_input_tokens":208556,"output_tokens":2085,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":15916,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":13,"outputTokens":2085,"cacheReadInputTokens":208556,"cacheCreationInputTokens":15916,"webSearchRequests":0,"costUSD":0.25594300000000003,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"72875704-9e17-400e-8c16-db89bdf96cd9"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 57s

**Review Reasoning:** Reviewing the diff against the ticket requirements:

- **characters**: `@["bruno", "pip"]` ✓
- **Ground platform**: `x: 0.0, y: 460.0, width: 800.0` — full width at y=460 ✓
- **High ledge**: `x: 480.0, y: 255.0, width: 200.0` — right half, ≥150px wide, at y=255 ✓
- **Pip's exit**: `y: 205.0, height: 50.0` — sits on the ledge surface at y=255 ✓
- **Bruno's exit**: `y: 410.0, height: 50.0` — ground level, right side, under the ledge ✓
- **Narration**: matches exactly ✓
- **Star challenge**: `timeTarget: 60.0, secretX: 510.0, secretY: 230.0` — on the ledge ✓
- **Dimensions**: `levelWidth: 800.0, levelHeight: 500.0` ✓
- **allLevels**: updated from `array[32]` to `array[33]` with `level33` appended ✓

The `movingPlatforms` field is omitted vs the suggested layout, but in Nim seq fields default to `@[]`, so this is functionally identical. The implementation is a clean, minimal match to the ticket spec.
Approved. The diff exactly implements the ticket requirements.

## Merge Queue Failure
- Summary: Add level 33 ("Shoulders") — a two-character stacking tutorial with Bruno and Pip. Full-width ground platform, high ledge at y=255, exits for both characters, star challenge with 60s target.\n- Failed gate: make test\n
### Merge Output
```text
Merge made by the 'ort' strategy.
 src/systems/ui.nim | 60 ++++++++++++++++++++++++++++++++++++++++++++++++++++++
 1 file changed, 60 insertions(+)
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
- wall_time_seconds: 1494
- coding_wall_seconds: 42
- test_wall_seconds: 0
- attempt_count: 1
- outcome: reopened
- failure_reason: test_failure
- model: claude-opus-4-6
- stdout_bytes: 112204

## Post-Analysis
- actual_difficulty: hard
- prediction_accuracy: underestimated
- brief_summary: Predicted easy, actual was hard with 1 attempt(s) in 24m54s.

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single-file level constant addition with verbatim layout provided; prior attempts succeeded at coding but failed at merge-queue test gate, so the agent needs to also diagnose and fix a likely minor test/compilation interaction — still a single-file change with one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0112/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0112/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Added level 33 ("Shoulders") to `src/systems/levels.nim` and updated the `allLevels.len` test assertion in `tests/test_level.nim` from 32 to 33 — that missing test update was the cause of the prior merge-queue failure. All tests pass.
```

### Agent Stdout Tail
```text
"1cdcb376-a7d1-407e-a838-ffa5b00e9262"}
{"type":"result","subtype":"success","is_error":false,"duration_ms":114288,"duration_api_ms":80920,"num_turns":22,"result":"Done. Added level 33 (\"Shoulders\") to `src/systems/levels.nim` and updated the `allLevels.len` test assertion in `tests/test_level.nim` from 32 to 33 — that missing test update was the cause of the prior merge-queue failure. All tests pass.","stop_reason":"end_turn","session_id":"fe875750-ef72-4cdf-89ff-4053fbef2f84","total_cost_usd":0.45716775000000004,"usage":{"input_tokens":16,"cache_creation_input_tokens":29431,"cache_read_input_tokens":372238,"output_tokens":3481,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":29431,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":16,"outputTokens":3481,"cacheReadInputTokens":372238,"cacheCreationInputTokens":29431,"webSearchRequests":0,"costUSD":0.45716775000000004,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"42f3f495-4166-421a-9848-4af83f76ac15"}
```

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single-file level constant addition with verbatim layout provided, plus a test assertion update (allLevels.len 32→33) that caused prior merge-queue failure — now a known fix, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0112/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0112/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Added level 33 ("Shoulders") to `src/systems/levels.nim` with Bruno + Pip, updated `allLevels` from 32 to 33, and fixed the test assertion in `tests/test_level.nim`. All tests pass.
```

### Agent Stdout Tail
```text
_tool_use_id":null,"session_id":"b8dce8d1-7838-4965-ae5c-e64c45084b01","uuid":"eb380450-2924-456a-8fdd-3f9f90dcc5bf"}
{"type":"result","subtype":"success","is_error":false,"duration_ms":73749,"duration_api_ms":70669,"num_turns":16,"result":"Done. Added level 33 (\"Shoulders\") to `src/systems/levels.nim` with Bruno + Pip, updated `allLevels` from 32 to 33, and fixed the test assertion in `tests/test_level.nim`. All tests pass.","stop_reason":"end_turn","session_id":"b8dce8d1-7838-4965-ae5c-e64c45084b01","total_cost_usd":0.359302,"usage":{"input_tokens":14,"cache_creation_input_tokens":24240,"cache_read_input_tokens":280114,"output_tokens":2707,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":24240,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":14,"outputTokens":2707,"cacheReadInputTokens":280114,"cacheCreationInputTokens":24240,"webSearchRequests":0,"costUSD":0.359302,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"fa7772a7-7343-48b9-b472-313ed4a842d8"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 25s

**Review Reasoning:** Reviewing the diff against ticket requirements:

- `characters: @["bruno", "pip"]` ✓
- Ground platform: `x: 0.0, y: 460.0, width: 800.0` — full width ✓
- High ledge: `x: 480.0, y: 255.0, width: 200.0` — right half, ≥150px, at y=255 ✓
- Pip's exit: `y: 205.0, height: 50.0` — on the ledge surface ✓
- Bruno's exit: `y: 410.0, height: 50.0` — ground level, right side, under ledge ✓
- Narration: matches exactly ✓
- Star challenge: `timeTarget: 60.0, secretX: 510.0, secretY: 230.0` ✓
- `levelWidth: 800.0, levelHeight: 500.0` ✓
- `allLevels` updated to `array[33]` with `level33` appended ✓
- Test assertion in `test_level.nim` updated 32→33 (fixes prior merge-queue failure) ✓
Approved. The implementation is a clean, minimal match to all ticket requirements.

## Merge Queue Success
- Summary: Add level 33 ("Shoulders") — a two-character stacking tutorial with Bruno + Pip. Full-width ground platform, high ledge at y=255, character exits, star challenge (60s target), and updated allLevels array from 32 to 33. Also fixed the test assertion in test_level.nim that checks allLevels.len (32→33), which was the cause of the prior merge-queue failure.\n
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
- wall_time_seconds: 0
- coding_wall_seconds: 0
- test_wall_seconds: 11
- attempt_count: 0
- outcome: done
- failure_reason: 
- model: unknown
- stdout_bytes: 0

## Post-Analysis
- actual_difficulty: complex
- prediction_accuracy: underestimated
- brief_summary: Predicted easy, actual was complex with 0 attempt(s) in 0s.
