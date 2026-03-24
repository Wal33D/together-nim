---
id: "0117"
title: "Add per-character acceleration unit tests"
filename: "0117-per-character-acceleration-tests.md"
status: ready
priority: medium
area: audio-gameplay
---

**Area:** audio-gameplay

## Context

D-03 added ground-acceleration ramping, but no unit tests verify that each character's distinct `moveSpeed()` actually produces different acceleration behaviour. The area description requires confirming "each character's movement still feels distinct." Without tests this is invisible to CI.

## What to do

In `tests/test_physics.nim`, add a new suite `"per-character acceleration"`:

- **Reach different max speeds** — give Pip and Bruno each `inputDir = 1`. Run enough frames for both to reach terminal horizontal speed. Assert that `abs(pip.vx) < abs(bruno.vx)` (or whatever the correct ordering is given their respective `moveSpeed()` values). The point is that two characters with different `moveSpeed()` reach different caps.
- **Air-control factor is applied** — place a character airborne with `inputDir = 1`. After one frame the velocity gain should be `≈ (moveSpeed / GroundAccelTime) * AirControlFactor * dt`, not the full ground rate. Assert the actual delta is less than the ground-only value.
- **Deceleration** — set a character's `vx` to their `moveSpeed()`, set `inputDir = 0`, run one frame. Assert `vx` decreased by approximately `moveSpeed / GroundDecelTime * dt` (within ±5 %).

Use the existing `newCharacter("pip")` / `newCharacter("bruno")` helpers, `FIXED_TIMESTEP`, and `GroundAccelTime`, `GroundDecelTime`, `AirControlFactor` constants from `src/constants.nim`.

## Files

`tests/test_physics.nim`, `src/constants.nim` (read-only reference)

## Testing

`make test` — new tests must pass; existing tests must not regress.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0117-audio-gameplay

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single-file addition of three well-specified test cases to an existing test file using existing helpers and constants, with clear assertion logic spelled out in the ticket.

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single-file addition of three well-specified test cases to an existing test file using existing helpers and constants, with clear assertion logic and expected values spelled out in the ticket.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0117/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0117/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Added three tests to the `"per-character acceleration"` suite in `tests/test_physics.nim`:

1. **Reach different max speeds** — Pip (165) and Bruno (92) both run with `inputDir=1` for 60 frames; asserts Pip's terminal vx exceeds Bruno's.
2. **Air-control factor is applied** — Airborne Pip accelerates for one frame; asserts the velocity gain is positive but less than the ground-only rate.
3. **Deceleration** — Grounded Pip starts at `moveSpeed()` with `inputDir=0`; asserts vx decreases by `moveSpeed/GroundDecelTime * dt` within ±5%.

All tests pass, no regressions.
```

### Agent Stdout Tail
```text
) both run with `inputDir=1` for 60 frames; asserts Pip's terminal vx exceeds Bruno's.\n2. **Air-control factor is applied** — Airborne Pip accelerates for one frame; asserts the velocity gain is positive but less than the ground-only rate.\n3. **Deceleration** — Grounded Pip starts at `moveSpeed()` with `inputDir=0`; asserts vx decreases by `moveSpeed/GroundDecelTime * dt` within ±5%.\n\nAll tests pass, no regressions.","stop_reason":"end_turn","session_id":"4a23ba3b-ded5-473c-8026-a1a494cefb34","total_cost_usd":0.711215,"usage":{"input_tokens":11,"cache_creation_input_tokens":50798,"cache_read_input_tokens":283645,"output_tokens":10074,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":50798,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":11,"outputTokens":10074,"cacheReadInputTokens":283645,"cacheCreationInputTokens":50798,"webSearchRequests":0,"costUSD":0.711215,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"9044c2bf-5682-4ccf-bdda-8200f43dbf8d"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 46s

**Review Reasoning:** The diff looks correct. Let me verify the key aspects:

1. **"reach different max speeds"**: Pip (moveSpeed 165) and Bruno (moveSpeed 92) both run with `inputDir=1` for 60 frames on a wide platform. Asserts `abs(pipChars[0].vx) > abs(brunoChars[0].vx)` — correct ordering given their respective `moveSpeed()` values.

2. **"air-control factor is applied"**: Character airborne (no platforms), `inputDir=1`, one frame. Checks `airDelta > 0` and `airDelta < groundRate` where `groundRate = moveSpeed / GroundAccelTime * dt`. Since `AirControlFactor = 0.6 < 1.0`, this correctly verifies the air damping is applied. Note: `moveSpeed()` is called after physics (stable, character-type constant) — fine.

3. **"deceleration"**: Starts at `vx = moveSpeed()` with `inputDir=0`, one frame. Asserts decrease ≈ `moveSpeed / GroundDecelTime * dt` within ±5%. Correctly structured.

All three cases use `newCharacter("pip")`/`newCharacter("bruno")`, `FIXED_TIMESTEP`, and the named constants from `src/constants.nim` as required. The suite name matches the ticket spec. Implementation is minimal and focused.
Approved. All three test cases correctly implement the ticket requirements, use the specified helpers and constants, and the assertions match the expected physics behavior.

## Merge Queue Success
- Summary: Added three per-character acceleration unit tests in tests/test_physics.nim: (1) Pip and Bruno reach different terminal horizontal speeds matching their moveSpeed() values, (2) airborne acceleration is reduced by AirControlFactor vs ground rate, (3) deceleration at moveSpeed with no input decreases vx by the expected step within ±5%.\n
### Quality Check Output
```text
s applied
  [OK] deceleration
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
- wall_time_seconds: 1192
- coding_wall_seconds: 188
- test_wall_seconds: 2
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 258045

## Post-Analysis
- actual_difficulty: medium
- prediction_accuracy: underestimated
- brief_summary: Predicted easy, actual was medium with 1 attempt(s) in 19m52s.
