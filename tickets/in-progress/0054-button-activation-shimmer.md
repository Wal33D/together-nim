# Button activation shimmer particles

**Area:** visual-effects

Emit a ring burst of particles when a pressure plate transitions from inactive to active.

## What to do

### Detect activation edge

In `src/game.nim`, the button/door mechanic already tracks which buttons are active. Add edge detection: each frame, compare button active state against a `prevButtonActive` snapshot. When a button transitions `false → true`, fire the shimmer.

Track per-button previous state — add `prevActive: bool` to the button type or maintain a parallel `seq[bool]` in game state.

### Add `emitButtonShimmer` to particles.nim

```nim
proc emitButtonShimmer*(system: var ParticleSystem, x, y: float, color: Color) =
  ## Ring burst of 12 particles radiating from (x, y).
```

- Count: 12 particles
- Spawn at plate center (`x`, `y`)
- Velocity: evenly distributed around 360° in 30° increments — `angle = i * 30 * PI / 180`; `vx = cos(angle) * speed`; `vy = sin(angle) * speed + (-20.0)` (upward bias -20 px/s)
- Speed: random 60–100 px/s outward
- Color: matches the button/door link color (passed by caller)
- Lifetime: 0.5s, fade-out over final 0.2s (alpha ramps down when `life < 0.2`)
- Size: 4–6px
- Do not emit while button stays active; only on the activation edge

### Caller

In `src/game.nim`, on activation edge: call `game.particles.emitButtonShimmer(buttonCenterX, buttonCenterY, buttonColor)`.

## Files

`src/systems/particles.nim`, `src/game.nim`

## Testing

Step onto a pressure plate — 12 particles burst radially from plate center. Step off and back on — burst fires again. Burst does NOT continuously repeat while standing on the plate. `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0054-button-activation-shimmer

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Two-file change (particles.nim + game.nim) with straightforward ring-burst emitter and edge detection logic, well-specified with clear patterns from existing particle system, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0054-button-activation-shimmer/.scriptorium/logs/0054/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0054-button-activation-shimmer/.scriptorium/logs/0054/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented across 4 files:

- **`src/entities/level.nim`**: Added `active` and `prevActive` fields to `Button`
- **`src/systems/physics.nim`**: Snapshots `prevActive` and resets `active` each frame; marks buttons `active = true` when pressed
- **`src/systems/particles.nim`**: Added `emitButtonShimmer` — 12 particles at 30° increments, random speed 60–100 px/s, upward bias of -20 px/s, 0.5s lifetime, 4–6px size
- **`src/game.nim`**: Detects `false → true` edge on each button after physics and emits the shimmer at the plate center with the button's bright yellow color
```

### Agent Stdout Tail
```text
prevActive` and resets `active` each frame; marks buttons `active = true` when pressed\n- **`src/systems/particles.nim`**: Added `emitButtonShimmer` — 12 particles at 30° increments, random speed 60–100 px/s, upward bias of -20 px/s, 0.5s lifetime, 4–6px size\n- **`src/game.nim`**: Detects `false → true` edge on each button after physics and emits the shimmer at the plate center with the button's bright yellow color","stop_reason":"end_turn","session_id":"c938c0c5-7daf-4672-b58b-9fd6d7f926d8","total_cost_usd":0.8105655,"usage":{"input_tokens":19,"cache_creation_input_tokens":50740,"cache_read_input_tokens":684541,"output_tokens":6043,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":50740,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":19,"outputTokens":6043,"cacheReadInputTokens":684541,"cacheCreationInputTokens":50740,"webSearchRequests":0,"costUSD":0.8105655,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"c217e96d-555d-45eb-92d4-c6f34bc7bc4f"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m24s
