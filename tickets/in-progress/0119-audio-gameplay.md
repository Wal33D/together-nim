---
id: "0116"
title: "Add unit tests for control-curve acceleration"
filename: "0116-control-curve-tests.md"
area: audio-gameplay
status: ready
---

**Area:** audio-gameplay

## Context

`GroundAccelTime`, `GroundDecelTime`, and `AirControlFactor` constants are defined in
`src/constants.nim` and the acceleration/deceleration logic is implemented in
`src/systems/physics.nim` (`updatePhysics`). However, `tests/test_physics.nim` contains
no tests that exercise these control-curve values. A coding agent on another ticket could
inadvertently break the feel by changing physics constants with no test failures.

## What to do

Add a `"control curve acceleration"` suite to `tests/test_physics.nim` covering:

1. **Velocity ramps up gradually** — place a grounded character with `inputDir = 1` and
   zero initial `vx`. After a single `FIXED_TIMESTEP` frame, `vx` must be greater than 0
   but strictly less than `c.moveSpeed()` (acceleration is not instant).

2. **Deceleration reaches zero in fewer frames than acceleration reaches max** — run a
   character up to near-max speed, then clear `inputDir = 0`. Count frames to reach
   `vx ≈ 0`. Separately, start from `vx = 0` with `inputDir = 1` and count frames to
   reach `vx ≥ moveSpeed() * 0.95`. Assert `decelFrames < accelFrames`.

3. **Air control reduces horizontal acceleration** — compare `vx` after one frame with
   `inputDir = 1` while grounded vs. while airborne (same initial state). Assert
   `airborneVx < groundedVx` (air factor < 1.0 means less acceleration per frame).

Use `newCharacter("pip")` for all tests. Each test needs a minimal `Level` with at least
a ground platform to be able to set `grounded = true` reliably (or set `grounded`
directly where the test is solely about the acceleration formula, not landing).

## Files

- `tests/test_physics.nim` — add the new suite here

## Testing

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0119-audio-gameplay

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file test addition requiring understanding of physics system internals and careful setup of test fixtures (character, level, grounded state), but no production code changes — moderate logic complexity with frame-counting assertions, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0119/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0119/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Added 3 tests to the "control curve acceleration" suite in `tests/test_physics.nim`:

1. **Velocity ramps up gradually** — after one `FIXED_TIMESTEP` frame with `inputDir = 1`, `vx` is > 0 but strictly < `moveSpeed()`
2. **Deceleration reaches zero in fewer frames than acceleration reaches max** — counts frames for each and asserts `decelFrames < accelFrames` (3 vs 5 frames for pip)
3. **Air control reduces horizontal acceleration** — compares per-frame `vx` gain grounded vs airborne, asserts `airborneVx < groundedVx`

All 45 tests pass (42 existing + 3 new).
```

### Agent Stdout Tail
```text
TEP` frame with `inputDir = 1`, `vx` is > 0 but strictly < `moveSpeed()`\n2. **Deceleration reaches zero in fewer frames than acceleration reaches max** — counts frames for each and asserts `decelFrames < accelFrames` (3 vs 5 frames for pip)\n3. **Air control reduces horizontal acceleration** — compares per-frame `vx` gain grounded vs airborne, asserts `airborneVx < groundedVx`\n\nAll 45 tests pass (42 existing + 3 new).","stop_reason":"end_turn","session_id":"0a676dd2-7703-4c13-835a-721274a605f2","total_cost_usd":0.5414425,"usage":{"input_tokens":12,"cache_creation_input_tokens":42016,"cache_read_input_tokens":331115,"output_tokens":4529,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":42016,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":12,"outputTokens":4529,"cacheReadInputTokens":331115,"cacheCreationInputTokens":42016,"webSearchRequests":0,"costUSD":0.5414425,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"d3e76923-8f36-4a96-85c6-f0a40f82f1e2"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 41s

**Review Reasoning:** The diff looks correct. Let me verify the implementation against the ticket requirements:

1. **"velocity ramps up gradually"** — grounded character, `inputDir = 1`, `vx = 0`, one `updatePhysics` call, asserts `vx > 0` and `vx < moveSpeed()`. ✅

2. **"deceleration reaches zero in fewer frames than acceleration reaches max"** — separate character instances for each direction, counts frames for `vx >= ms * 0.95` (accel) and `abs(vx) < 0.01` (decel), asserts `decelFrames < accelFrames`. ✅

3. **"air control reduces horizontal acceleration"** — grounded vs airborne one-frame comparison, asserts `airborneVx < groundedVx`. ✅

All tests use `newCharacter("pip")`, all use a minimal `Level` with a platform (or set `grounded` directly for the airborne case), and the agent reports 45/45 tests passing. The implementation exactly matches the ticket spec.
Approved. The three tests precisely match the ticket requirements, are well-structured, and all pass.
