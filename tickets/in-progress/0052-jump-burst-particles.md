# Jump burst particles

**Area:** visual-effects

Rework the existing `emitJump` in `src/systems/particles.nim` to produce a downward-fanning burst matching the spec. Add a double-jump variant for Pip.

## What to do

### Replace `emitJump`

The current `emitJump` emits 4 particles with an upward bias. Replace with a downward-fanning burst:
- Count: 6–8 particles
- Spawn at character foot position (center-bottom: `charX + charW/2, charY + charH`)
- Fan direction: 120-degree arc aimed **downward** (centered on 270° / straight down)
- Velocity: random 80–150 px/s per particle
- Lifetime: 0.3s with linear fade-out (alpha = `life / maxLife`)
- Color: blend character color 70% with white 30% — `chroma.mix(charColor, white, 0.3)` or manual `r = charR * 0.7 + 255 * 0.3`
- Particle size: 3–5px rects

### Add `emitDoubleJump`

For Pip's double-jump (caller passes `isDoubleJump = true` or call a separate proc):
- Count: 10 particles
- Spread: 160-degree arc (wider, more dramatic)
- Same velocity range, lifetime, color as regular jump burst

### Caller update

In `src/game.nim` (or wherever jump events are dispatched), call `emitJump` or `emitDoubleJump` at the moment the character leaves the ground. Pass foot position and character color. For Pip's second jump, call `emitDoubleJump` instead.

## Files

`src/systems/particles.nim`, `src/game.nim`

## Testing

- Jump with any character: 6–8 particles fan downward from feet, fade over 0.3s, slightly whitened color
- Double-jump with Pip: 10 particles, wider spread
- `make test` passes

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0052-jump-burst-particles

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Two-file change (particles.nim + game.nim) with well-specified particle math, extending an existing small system with new emitter procs and caller wiring — straightforward but requires coordinating spawn positions and fan angles correctly.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0052-jump-burst-particles/.scriptorium/logs/0052/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0052-jump-burst-particles/.scriptorium/logs/0052/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes:

- **`src/systems/particles.nim`**: Added `blendWithWhite` helper and `emitJumpFan` shared proc. Replaced `emitJump` with a 6-8 particle downward-fanning burst (120° arc centered at 270°, 80-150 px/s, 0.3s lifetime, 3-5px rects, color blended 30% white). Added `emitDoubleJump` (10 particles, 160° arc).
- **`src/game.nim`**: Updated `emitJumpParticles` to call `emitDoubleJump` when the character has `doubleJump` ability and `jumpCount >= 2`.

All tests pass.
```

### Agent Stdout Tail
```text
 `blendWithWhite` helper and `emitJumpFan` shared proc. Replaced `emitJump` with a 6-8 particle downward-fanning burst (120° arc centered at 270°, 80-150 px/s, 0.3s lifetime, 3-5px rects, color blended 30% white). Added `emitDoubleJump` (10 particles, 160° arc).\n- **`src/game.nim`**: Updated `emitJumpParticles` to call `emitDoubleJump` when the character has `doubleJump` ability and `jumpCount >= 2`.\n\nAll tests pass.","stop_reason":"end_turn","session_id":"cc9b2d62-dca4-413f-94e7-930911338447","total_cost_usd":0.48937475,"usage":{"input_tokens":12,"cache_creation_input_tokens":38533,"cache_read_input_tokens":285567,"output_tokens":4228,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":38533,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":12,"outputTokens":4228,"cacheReadInputTokens":285567,"cacheCreationInputTokens":38533,"webSearchRequests":0,"costUSD":0.48937475,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"2b6244c0-daee-40ca-b026-faa2995e75c0"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 56s
