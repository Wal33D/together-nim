---
id: "0083"
title: "Add moving platform riding edge-case tests"
filename: "0083-moving-platform-edge-case-tests.md"
area: audio-gameplay
priority: medium
status: ready
---

**Area:** audio-gameplay

## Context

`tests/test_physics.nim` has basic moving platform tests (position update, ping-pong reversal, landing, horizontal riding, multi-waypoint traversal). The D-04 area specifies two edge cases that are not yet covered:

1. **Jump off a moving platform** — after the character jumps, the platform should no longer displace them horizontally.
2. **Platform reversal while character rides** — when a ping-pong platform reverses direction, the rider must follow the new direction correctly without jitter or teleportation.

## What to do

Append two new tests to the `"moving platforms"` suite in `tests/test_physics.nim`.

### Test 1: jumping off a moving platform stops rider displacement

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0083-audio-gameplay

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Appending two focused test cases to an existing test suite in a single file, with clear specifications and existing test patterns to follow — straightforward single-file change, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0083-audio-gameplay/.scriptorium/logs/0083/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0083-audio-gameplay/.scriptorium/logs/0083/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Two tests appended to the "moving platforms" suite in `tests/test_physics.nim`:

1. **"jumping off moving platform stops rider displacement"** — verifies that after `applyJump`, the platform's horizontal delta no longer displaces the character.
2. **"platform reversal while riding follows new direction"** — steps the physics until the ping-pong platform reverses, then confirms the rider moves with the new direction without teleportation.

All 42 tests pass. PR submitted.
```

### Agent Stdout Tail
```text
est_physics.nim`:\n\n1. **\"jumping off moving platform stops rider displacement\"** — verifies that after `applyJump`, the platform's horizontal delta no longer displaces the character.\n2. **\"platform reversal while riding follows new direction\"** — steps the physics until the ping-pong platform reverses, then confirms the rider moves with the new direction without teleportation.\n\nAll 42 tests pass. PR submitted.","stop_reason":"end_turn","session_id":"360e59e5-840d-4387-a841-9b42fd08c491","total_cost_usd":0.48746825,"usage":{"input_tokens":12,"cache_creation_input_tokens":35515,"cache_read_input_tokens":305779,"output_tokens":4502,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":35515,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":12,"outputTokens":4502,"cacheReadInputTokens":305779,"cacheCreationInputTokens":35515,"webSearchRequests":0,"costUSD":0.48746825,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"019cf9ea-20b4-4240-88b2-c5f63934a2ab"}
```

## Review
**Review:** changes requested
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 59s

**Review Feedback:** **Test 1 — assertion is a false positive**

The final check in "jumping off moving platform stops rider displacement" does not actually verify that platform displacement was stopped:

```nim
let platformDx = level.movingPlatforms[0].x - level.movingPlatforms[0].prevX
check platformDx > 0.0
check abs(chars[0].x - jumpX) < abs(platformDx) + 1.0
```

This assertion passes whether or not riding is correctly disabled:
- Riding disabled (correct): character moves ~0 → `0 < platformDx + 1` ✅
- Riding still applied (bug present): character moves ~platformDx → `platformDx < platformDx + 1` ✅

The test cannot detect the bug it is supposed to catch.

**Fix:** Replace the final check with:
```nim
check abs(chars[0].x - jumpX) < 1.0
```
Since `vx == 0` and there is no horizontal input, an airborne character should not move horizontally at all. This assertion fails when platform displacement is incorrectly applied and passes when it is not.

Test 2 is correct and needs no changes.

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change appending two test cases to an existing suite with clear patterns to follow; the review feedback requires only tightening one assertion, which is a trivial fix — one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0083-audio-gameplay/.scriptorium/logs/0083/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0083-audio-gameplay/.scriptorium/logs/0083/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Two tests appended to the "moving platforms" suite in `tests/test_physics.nim`:

1. **"jumping off moving platform stops rider displacement"** — verifies that after `applyJump`, the platform's horizontal delta no longer displaces the character. Uses the corrected assertion `check abs(chars[0].x - jumpX) < 1.0` (per review feedback) which properly fails if platform displacement is incorrectly applied.
2. **"platform reversal while riding follows new direction"** — steps physics until the ping-pong platform reverses, then confirms the rider follows the new direction.

All 42 tests pass. PR submitted.
```

### Agent Stdout Tail
```text
form's horizontal delta no longer displaces the character. Uses the corrected assertion `check abs(chars[0].x - jumpX) < 1.0` (per review feedback) which properly fails if platform displacement is incorrectly applied.\n2. **\"platform reversal while riding follows new direction\"** — steps physics until the ping-pong platform reverses, then confirms the rider follows the new direction.\n\nAll 42 tests pass. PR submitted.","stop_reason":"end_turn","session_id":"6829b5cd-ca06-4556-95b8-baa17e68cf6e","total_cost_usd":0.42880975,"usage":{"input_tokens":13,"cache_creation_input_tokens":28521,"cache_read_input_tokens":296777,"output_tokens":4084,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":28521,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":13,"outputTokens":4084,"cacheReadInputTokens":296777,"cacheCreationInputTokens":28521,"webSearchRequests":0,"costUSD":0.42880975,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"42074aac-17d0-4cf5-a9ac-831f5ad71ae7"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 48s

## Merge Queue Success
- Summary: Added two moving platform edge-case tests to the "moving platforms" suite: (1) jumping off a moving platform stops rider displacement, with the corrected tight assertion (abs < 1.0) that properly catches the bug; (2) platform reversal while riding follows the new direction without jitter. All 42 tests pass.\n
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
- wall_time_seconds: 158
- coding_wall_seconds: 85
- test_wall_seconds: 18
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 144617

## Post-Analysis
- actual_difficulty: trivial
- prediction_accuracy: overestimated
- brief_summary: Predicted easy, actual was trivial with 1 attempt(s) in 2m38s.
