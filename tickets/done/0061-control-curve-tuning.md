# Control curve tuning — acceleration ramp for horizontal movement

**Area:** audio-gameplay

Add acceleration and deceleration ramps to horizontal movement in `src/systems/physics.nim` so velocity builds up over time rather than jumping to max instantly.

## What to do

### New constants

Add to `src/constants.nim`:
```nim
const
  GroundAccelTime* = 0.08   # seconds to reach max speed from stop
  GroundDecelTime* = 0.05   # seconds to decelerate to stop
  AirControlFactor* = 0.6   # fraction of ground acceleration available in air
```

### Physics update

In `src/systems/physics.nim`, in the horizontal movement section, replace instant velocity assignment with acceleration-based update:

```nim
let maxSpeed = character.maxSpeed  # existing per-character value
let accel = maxSpeed / GroundAccelTime
let decel = maxSpeed / GroundDecelTime
let airFactor = if character.grounded: 1.0 else: AirControlFactor

if inputDir != 0:
  character.vx += float(inputDir) * accel * airFactor * dt
  character.vx = clamp(character.vx, -maxSpeed, maxSpeed)
else:
  # moveToward: reduce vx toward 0 by decel*dt without overshooting
  let step = decel * airFactor * dt
  if abs(character.vx) <= step:
    character.vx = 0.0
  else:
    character.vx -= sign(character.vx) * step
```

This `moveToward` pattern is cleaner than friction multipliers and is frame-rate independent.

### Per-character feel

Each character already has `maxSpeed` — the acceleration times are the same for all characters but their max speeds differ, so faster characters also ramp up faster (same time, higher peak). This preserves distinct feel without extra per-character constants.

### Test all characters

Verify Pip (fast, floaty), Bruno (slow, heavy), Cara (wall-jump), Luca, Mia, Fen each still feel distinct after this change.

## Files

`src/systems/physics.nim`, `src/constants.nim`

## Testing

- `make test` passes (physics tests)
- Manual: run and stop — movement ramps up over ~0.08s, stops over ~0.05s
- Change direction mid-run — brief resistance before reversing
- Jump and steer mid-air — less responsive than ground (60% accel), but still controllable

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0061-control-curve-tuning

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Two-file change with clearly specified constants and a straightforward velocity ramp replacement in physics update — minimal integration risk, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0061-control-curve-tuning/.scriptorium/logs/0061/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0061-control-curve-tuning/.scriptorium/logs/0061/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what changed across 4 files:

- **`src/constants.nim`** — Added `GroundAccelTime` (0.08s), `GroundDecelTime` (0.05s), `AirControlFactor` (0.6)
- **`src/entities/character.nim`** — Added `inputDir` field to store current input direction (-1, 0, 1)
- **`src/game.nim`** — Replaced direct `vx` assignment with `inputDir` storage, letting physics handle velocity
- **`src/systems/physics.nim`** — Replaced friction multipliers with acceleration-based ramp: accelerates toward max speed when input is held, decelerates to zero when released, with 60% air control factor
```

### Agent Stdout Tail
```text
*`src/entities/character.nim`** — Added `inputDir` field to store current input direction (-1, 0, 1)\n- **`src/game.nim`** — Replaced direct `vx` assignment with `inputDir` storage, letting physics handle velocity\n- **`src/systems/physics.nim`** — Replaced friction multipliers with acceleration-based ramp: accelerates toward max speed when input is held, decelerates to zero when released, with 60% air control factor","stop_reason":"end_turn","session_id":"65d4c27a-a035-419a-8f60-f06bac40e4f8","total_cost_usd":0.64766525,"usage":{"input_tokens":21,"cache_creation_input_tokens":36045,"cache_read_input_tokens":584358,"output_tokens":5204,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":36045,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":21,"outputTokens":5204,"cacheReadInputTokens":584358,"cacheCreationInputTokens":36045,"webSearchRequests":0,"costUSD":0.64766525,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"3928ca6d-5d3f-4bfd-a1a7-0a68e434ca14"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 40s

## Merge Queue Success
- Summary: Add acceleration/deceleration ramps to horizontal movement. New constants (GroundAccelTime, GroundDecelTime, AirControlFactor) in constants.nim. Physics now uses acceleration-based velocity update instead of instant assignment + friction. Input direction stored on character and consumed by physics system. All tests pass.\n
### Quality Check Output
```text
[OK] vertical separation means no intersection

[Suite] gravity
  [OK] vy increases with gravity each frame
  [OK] gravity accumulates over multiple frames
  [OK] vy is clamped to MAX_FALL_SPEED

[Suite] platform collision
  [OK] character lands on platform from above
  [OK] grounded is false when airborne
  [OK] character does not pass through platform floor
  [OK] horizontal movement is blocked by wall platform

[Suite] applyJump
  [OK] jump sets vy to JUMP_VELOCITY when grounded
  [OK] jump does nothing when not grounded

[Suite] hazard collision
  [OK] character touching hazard is marked dead
  [OK] character not touching hazard is not dead

[Suite] exit detection
  [OK] character in their exit zone is marked exited
  [OK] character in another character's exit is not marked
  [OK] character not in exit zone is not marked

[Suite] button/door mechanics
  [OK] grounded character on button opens matching door
  [OK] heavy button only responds to Bruno
  [OK] Bruno can press heavy button
  [OK] door closes when character leaves button
  [OK] closed door blocks character

[Suite] wall jump (Cara)
  [OK] Cara detects wall touch when hitting wall while airborne
  [OK] Cara wall-slide caps vy at 120

[Suite] moving platforms
  [OK] moving platform position updates with time
  [OK] moving platform ping-pongs at end
  [OK] moving platform ping-pongs at start
  [OK] character lands on moving platform
  [OK] character rides moving platform horizontally
--- tests/test_placeholder.nim ---

[Suite] together placeholder
  [OK] project compiles
--- tests/test_save.nim ---

[Suite] save system
  [OK] defaultSave returns fullscreen false
  [OK] loadSave returns defaults when no file exists
  [OK] writeSave and loadSave round-trip fullscreen true
  [OK] writeSave and loadSave round-trip fullscreen false
  [OK] saveFullscreen persists fullscreen preference
  [OK] loadSave handles corrupted file gracefully

$ make integration-test
No integration tests found in tests/integration_*.nim
```

## Metrics
- wall_time_seconds: 273
- coding_wall_seconds: 134
- test_wall_seconds: 1
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 221513

## Post-Analysis
- actual_difficulty: trivial
- prediction_accuracy: overestimated
- brief_summary: Predicted easy, actual was trivial with 1 attempt(s) in 4m33s.
