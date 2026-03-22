# Wall slide spark particles

**Area:** visual-effects

Emit trailing sparks while Cara is wall-sliding.

## What to do

### Expose wall-slide state

In `src/systems/physics.nim`, Cara already has wall-slide logic (wall-touch detection, vy cap at 120). Ensure the character state has a `wallSliding: bool` field that is set to `true` while Cara is:
- Airborne (not grounded)
- Touching a wall on either side (AABB adjacent to a platform side)
- Player is holding input toward the wall

If `wallSliding` doesn't exist yet as a field, add it to the `Character` type in `src/entities/character.nim` (or wherever character state lives) and set it in `src/systems/physics.nim`.

### Spark emission

In `src/game.nim` (or the main update loop), while `wallSliding` is true, call a new `emitWallSpark` proc each frame.

Add `emitWallSpark` to `src/systems/particles.nim`:
- Emit 2 particles per call
- Spawn position: contact edge between Cara and the wall — top of the contact zone
  - If wall is to the right: `x = charX + charW`, `y = charY + rand(charH * 0.5)`
  - If wall is to the left: `x = charX`, `y = charY + rand(charH * 0.5)`
- Velocity: slight downward drift (matching Cara's slide speed) + small random horizontal scatter (±15 px/s)
- Color: bright white with slight yellow tint — `(255, 255, 204)`
- Size: 2–3px
- Lifetime: 0.15s (fast fade)

## Files

`src/systems/particles.nim`, `src/systems/physics.nim`, `src/game.nim`

## Testing

Visual: play as Cara, jump and hold toward a wall — sparks trail down from the contact point while sliding. Stop pressing toward the wall — sparks stop. `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0053-wall-slide-sparks

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Touches 3-4 files but wall-slide logic already exists in physics.nim and particle system is extensible; main work is adding a bool field, a new emitter proc, and a conditional call — straightforward with low integration risk, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0053-wall-slide-sparks/.scriptorium/logs/0053/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0053-wall-slide-sparks/.scriptorium/logs/0053/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes across 3 files:

- **`src/entities/character.nim`** — Added `wallSliding: bool` field to `Character`, initialized to `false`.
- **`src/systems/particles.nim`** — Added `emitWallSpark` proc: 2 particles per call, color `(255, 255, 204)`, size 2–3px, lifetime 0.15s, downward drift at 120 px/s with ±15 px/s horizontal scatter.
- **`src/game.nim`** — After physics update, sets `wallSliding` based on `wallTouching` + input direction toward wall, then calls `emitWallSpark` at the contact edge each frame while sliding.
```

### Agent Stdout Tail
```text
r`, initialized to `false`.\n- **`src/systems/particles.nim`** — Added `emitWallSpark` proc: 2 particles per call, color `(255, 255, 204)`, size 2–3px, lifetime 0.15s, downward drift at 120 px/s with ±15 px/s horizontal scatter.\n- **`src/game.nim`** — After physics update, sets `wallSliding` based on `wallTouching` + input direction toward wall, then calls `emitWallSpark` at the contact edge each frame while sliding.","stop_reason":"end_turn","session_id":"a1d6bc0d-1344-469b-ad2b-9525e40d1385","total_cost_usd":0.4434005,"usage":{"input_tokens":13,"cache_creation_input_tokens":31818,"cache_read_input_tokens":308746,"output_tokens":3604,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":31818,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":13,"outputTokens":3604,"cacheReadInputTokens":308746,"cacheCreationInputTokens":31818,"webSearchRequests":0,"costUSD":0.4434005,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"af63e307-934e-4b1b-ac69-1ca395624b02"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m22s

## Merge Queue Success
- Summary: Added wall-slide spark particles for Cara: new `wallSliding` bool on Character, `emitWallSpark` proc in particles.nim (2 particles/frame, bright white-yellow, 0.15s lifetime, spawned at wall contact edge), and conditional emission in game.nim update loop when Cara is airborne + wall-touching + holding input toward the wall.\n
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
- wall_time_seconds: 763
- coding_wall_seconds: 92
- test_wall_seconds: 6
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 179565

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was easy with 1 attempt(s) in 12m43s.
