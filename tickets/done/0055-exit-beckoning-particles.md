# Exit beckoning particles — continuous rate emission

**Area:** visual-effects

Replace the current one-shot `emitExit` with a continuous per-frame emission at variable rate based on character proximity.

## What to do

### Continuous emission logic

The existing `emitExit` fires once on level completion. Add a new continuous beckoning emitter that runs every frame per exit zone:

In the main update loop (`src/game.nim`), for each exit zone in the current level:
1. Determine base emission interval: 0.3s (1 particle every 0.3s)
2. Check proximity: if any character is within 100px of the exit center (use bumpy's `Rect` distance or simple `sqrt((dx*dx + dy*dy))` check), halve the interval to 0.15s
3. Accumulate time: add `dt` to `exitEmitTimer[i]`; when `>= interval`, call `emitExitBeckoning` and reset timer

### Add `emitExitBeckoning` to particles.nim

```nim
proc emitExitBeckoning*(system: var ParticleSystem, exitRect: Rect, color: Color) =
  ## One rising particle from a random point within the exit zone.
```

- Count: 1 particle per call
- Spawn at random point within exit rect bounds
- Velocity: upward at 30 px/s + sine drift on X: store `driftPhase` per particle, but since particles don't have per-particle phase state, approximate with random ±5 px/s X and let vx oscillate by adding `sin(life * PI / 0.75) * 5` during update — or simpler: random X velocity ±10 px/s, let friction handle it
- Color: the character color this exit belongs to (look up from level/character data)
- Lifetime: 2.0s
- Fade: alpha starts at 1.0, begins fading at `life < 0.5` → `alpha = life / 0.5`
- Size: 3–4px

Add per-exit emission timers to game state or level state (a `seq[float]` parallel to exits).

Use bumpy's `Rect` for the exit zone AABB.

## Files

`src/systems/particles.nim`, `src/game.nim`

## Testing

Visual: stand near an exit — particles float upward at a steady rate. Walk within 100px — rate doubles noticeably. Walk away — rate halves back. Particles fade as they rise. `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0055-exit-beckoning-particles

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Two-file change adding a new particle emitter proc and per-frame timer-based emission with proximity detection in the update loop, following existing particle system patterns — one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0055-exit-beckoning-particles/.scriptorium/logs/0055/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0055-exit-beckoning-particles/.scriptorium/logs/0055/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented:

- **`src/systems/particles.nim`**: Added `emitExitBeckoning` proc that spawns one rising particle at a random point within the exit rect (velocity: -30 px/s upward, ±10 px/s horizontal drift, 2s lifetime, 3-4px size). Added `gravityScale` field to `Particle` — beckoning particles use `0.0` to float upward without gravity; all existing emitters set `1.0` for unchanged behavior.

- **`src/game.nim`**: Added `exitEmitTimers: seq[float]` to `Game`, initialized in `loadLevel`. In the update loop, each exit accumulates `dt` and emits a beckoning particle every 0.3s (0.15s if any character center is within 100px of the exit center), colored by the exit's owning character.
```

### Agent Stdout Tail
```text
oning particles use `0.0` to float upward without gravity; all existing emitters set `1.0` for unchanged behavior.\n\n- **`src/game.nim`**: Added `exitEmitTimers: seq[float]` to `Game`, initialized in `loadLevel`. In the update loop, each exit accumulates `dt` and emits a beckoning particle every 0.3s (0.15s if any character center is within 100px of the exit center), colored by the exit's owning character.","stop_reason":"end_turn","session_id":"931bd0bc-d2d6-402a-9e61-8158a66c4816","total_cost_usd":0.9477205000000001,"usage":{"input_tokens":25,"cache_creation_input_tokens":49406,"cache_read_input_tokens":952416,"output_tokens":6504,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":49406,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":25,"outputTokens":6504,"cacheReadInputTokens":952416,"cacheCreationInputTokens":49406,"webSearchRequests":0,"costUSD":0.9477205000000001,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"9de08fed-d787-45b7-aa7c-20d91eacfa16"}
```

## Review
**Review:** changes requested
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m9s

**Review Feedback:** The fade behavior for beckoning particles is not implemented as specified.

**Ticket requirement:** alpha = 1.0 for the first 1.5s, then fade from 1.0→0 over the final 0.5s (`life < 0.5 → alpha = life / 0.5`).

**Current behavior:** The renderer at `renderer.nim:64–65` computes `lifeRatio = p.life / p.maxLife` and applies it linearly across the full 2.0s lifetime. A beckoning particle at 0.5s remaining has `lifeRatio = 0.25`, giving alpha ≈ 55/220 — already at ~25% opacity — rather than being fully opaque until that point.

**Required fix:** Add a `fadeTime: float` field (defaulting to `0.0`, meaning "use full lifetime for fade") to `Particle`. For beckoning particles, set `fadeTime = 0.5`. Update `renderParticleSystem` to compute:

```nim
let fadeWindow = if p.fadeTime > 0.0: p.fadeTime else: p.maxLife
let lifeRatio = if p.life < fadeWindow: p.life / fadeWindow else: 1.0
```

This makes existing particles unchanged (their `fadeTime` is 0 so they fall back to `p.maxLife`) while beckoning particles stay fully opaque until 0.5s remaining and then fade. All existing emitters keep `gravityScale: 1.0` treatment and should also set `fadeTime: 0.0` (or omit, relying on zero-initialization).

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Two-file change adding a new particle emitter proc and per-frame timer logic with proximity detection, plus a review-requested fix to add a fadeTime field and update the renderer — straightforward but the extra renderer change from review feedback adds slight complexity, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0055-exit-beckoning-particles/.scriptorium/logs/0055/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0055-exit-beckoning-particles/.scriptorium/logs/0055/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes across 3 files:

- **`src/systems/particles.nim`**: Added `gravityScale` and `fadeTime` fields to `Particle`. Added `emitExitBeckoning` proc (1 particle per call, random spawn within exit rect, -30 px/s upward, ±10 px/s horizontal drift, 2s lifetime, 3-4px, `gravityScale: 0.0`, `fadeTime: 0.5`). Updated `update` to apply gravity scaled by `gravityScale`.

- **`src/systems/renderer.nim`**: Updated fade calculation to use `fadeTime` — particles with `fadeTime > 0` stay fully opaque until `life < fadeTime`, then fade linearly. Existing particles (`fadeTime: 0.0`) fall back to full-lifetime fade unchanged.

- **`src/game.nim`**: Added `exitEmitTimers: seq[float]` to `Game`, initialized in `loadLevel`. Update loop accumulates `dt` per exit and emits a beckoning particle every 0.3s (halved to 0.15s when any character center is within 100px of exit center).
```

### Agent Stdout Tail
```text
articles with `fadeTime > 0` stay fully opaque until `life < fadeTime`, then fade linearly. Existing particles (`fadeTime: 0.0`) fall back to full-lifetime fade unchanged.\n\n- **`src/game.nim`**: Added `exitEmitTimers: seq[float]` to `Game`, initialized in `loadLevel`. Update loop accumulates `dt` per exit and emits a beckoning particle every 0.3s (halved to 0.15s when any character center is within 100px of exit center).","stop_reason":"end_turn","session_id":"fded95fe-3130-4d71-b0a4-ac7ea3be2699","total_cost_usd":0.86563775,"usage":{"input_tokens":24,"cache_creation_input_tokens":43475,"cache_read_input_tokens":853948,"output_tokens":6673,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":43475,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":24,"outputTokens":6673,"cacheReadInputTokens":853948,"cacheCreationInputTokens":43475,"webSearchRequests":0,"costUSD":0.86563775,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"2b2745a2-4653-4a0a-a70b-4f79444c205d"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 57s

## Merge Queue Success
- Summary: Add continuous exit beckoning particles with proximity-based emission rate. Particles spawn at random points within exit zones, float upward at 30 px/s with ±10 px/s horizontal drift, 2s lifetime, 3-4px size. Emission interval is 0.3s normally, 0.15s when any character is within 100px. Added gravityScale (0.0 for beckoning) and fadeTime (0.5s late fade) fields to Particle, with renderer updated to support the fadeTime-based alpha calculation. All existing particles unchanged (gravityScale=1.0, fadeTime=0.0 falls back to full-lifetime fade).\n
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
- wall_time_seconds: 213
- coding_wall_seconds: 144
- test_wall_seconds: 1
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 377430

## Post-Analysis
- actual_difficulty: trivial
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was trivial with 1 attempt(s) in 3m33s.
