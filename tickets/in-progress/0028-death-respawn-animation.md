# Implement death and respawn visual effects

**Area:** effects

When a character dies (touches hazard or falls off screen):
1. Flash the character red 3 times rapidly (50ms on, 50ms off)
2. Small burst of particles in the character's color (8-10 particles exploding outward)
3. Brief screen shake (4px amplitude, 300ms duration) — offset all rendering slightly
4. After 500ms, respawn the character at their spawn point with a fade-in effect (alpha 0->255 over 300ms)
5. Track death animation state in Character: `deathTimer`, `respawnTimer`, `deathFlashCount`
6. During death animation, character is non-interactive (no input, no physics)

## Acceptance criteria
- Death has visible feedback (flash + particles + shake)
- Respawn has fade-in effect
- Animation doesn't interrupt other characters
- `make test` passes

**Worktree:** /private/var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0028-death-respawn-animation

## Prediction
- predicted_difficulty: hard
- predicted_duration_minutes: 30
- reasoning: Cross-module visual effects implementation touching character state, rendering pipeline, particle system, and screen shake across 4+ files with precise timing logic and animation state management, likely requiring 2+ attempts due to integration complexity.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /private/var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0028-death-respawn-animation/.scriptorium/logs/0028/attempt-01.jsonl\n- Last Message File: /private/var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0028-death-respawn-animation/.scriptorium/logs/0028/attempt-01.last_message.txt\n
### Agent Last Message
```text
 — Added screen shake support: `shakeTimer`, `shakeIntensity`, `shakeOffsetX/Y` fields with `triggerShake` and `updateShake` procs (4px amplitude, 300ms with decay)

3. **`src/game.nim`** — Added `ParticleSystem` to Game. Death handling now starts a 500ms death animation (particles + shake) instead of instant respawn. Timer update loop handles transition from death → respawn fade-in. Movement input blocked for dying characters.

4. **`src/systems/physics.nim`** — Dying characters (`deathTimer > 0`) skip all physics (gravity, collision, hazard/exit checks)

5. **`src/systems/input.nim`** — Jump blocked for dying active character

6. **`src/systems/renderer.nim`** — Screen shake offsets applied to camera. Characters flash red during death (50ms on/off), invisible after 300ms. Respawn renders with alpha fade-in (0→255 over 300ms). Death particles rendered with alpha decay.

7. **`tests/test_character.nim`** — 8 new tests for death/respawn state and visibility
8. **`tests/test_camera.nim`** — 4 new tests for screen shake
9. **`tests/test_physics.nim`** — 2 new tests for dying character physics skip

All **100 tests pass**. Branch pushed to `scriptorium/ticket-0028`.
```

### Agent Stdout Tail
```text
e after 300ms. Respawn renders with alpha fade-in (0→255 over 300ms). Death particles rendered with alpha decay.\n\n7. **`tests/test_character.nim`** — 8 new tests for death/respawn state and visibility\n8. **`tests/test_camera.nim`** — 4 new tests for screen shake\n9. **`tests/test_physics.nim`** — 2 new tests for dying character physics skip\n\nAll **100 tests pass**. Branch pushed to `scriptorium/ticket-0028`.","stop_reason":"end_turn","session_id":"62e4c73e-a1a2-471b-b908-fd2d02b073f0","total_cost_usd":2.8869215,"usage":{"input_tokens":52,"cache_creation_input_tokens":93390,"cache_read_input_tokens":3364148,"output_tokens":24836,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":93390,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":52,"outputTokens":24836,"cacheReadInputTokens":3364148,"cacheCreationInputTokens":93390,"webSearchRequests":0,"costUSD":2.8869215,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"7b58980c-b5c0-4ce2-a449-d0f6d5812ad6"}
```
