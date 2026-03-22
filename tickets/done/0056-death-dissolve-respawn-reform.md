# Death dissolve and respawn reform animation

**Area:** visual-effects

Replace the instant character death/respawn with a two-phase particle animation: dissolve on death, reform on respawn.

## What to do

### Character state additions

Add to the character type (wherever it lives, likely `src/entities/character.nim` or `src/game.nim`):
```nim
respawning*: bool
respawnTimer*: float
dissolving*: bool
dissolveTimer*: float
```

### Phase 1 — Death dissolve (0.4s)

When a character is marked dead:
1. Set `dissolving = true`, `dissolveTimer = 0.4`
2. Hide character sprite (skip drawing when `dissolving`)
3. Emit 15–20 particles at character center via new `emitDeathDissolve` proc:
   - Size: 4–8px per particle
   - Color: character color
   - Velocity: random outward direction, 100–250 px/s
   - Subject to gravity: use existing gravity `280 px/s²` in particle update
   - Lifetime: 0.4s
4. After 0.4s (`dissolveTimer <= 0`): set `dissolving = false`, trigger respawn (move character to spawn point), start respawn reform

### Phase 2 — Respawn reform (0.3s)

On respawn start:
1. Set `respawning = true`, `respawnTimer = 0.3`
2. Emit 15–20 particles scattered within 150px radius around spawn point via `emitRespawnReform` proc:
   - Particles converge toward spawn center using lerp: `vx = (spawnX - p.x) * 3.0 * t²` per frame (t = elapsed/total), or approximate with strong homing velocity
   - Color: character color
   - Lifetime: 0.3s
3. Character sprite hidden while `respawning = true`
4. Character is invulnerable while `respawning` (skip hazard collision checks)
5. After 0.3s: set `respawning = false`, character appears

### New particle procs

Add to `src/systems/particles.nim`:
- `emitDeathDissolve(system, x, y, color)` — 15–20 outward particles with gravity
- `emitRespawnReform(system, spawnX, spawnY, color)` — 15–20 converging particles

The converging behavior can be implemented by setting `vx/vy` toward the target in the update loop (check for a `homing: bool` flag on `Particle`, or use a separate converging particle pool).

## Files

`src/systems/particles.nim`, `src/systems/renderer.nim`, `src/game.nim`

## Testing

Die on spikes: character vanishes, 15–20 particles burst outward and fall. Character reappears at spawn with particles converging. During the 0.3s reform, walk into spikes — character is invulnerable. `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0056-death-dissolve-respawn-reform

## Prediction
- predicted_difficulty: hard
- predicted_duration_minutes: 28
- reasoning: Three-file change with a two-phase state machine (dissolve→reform), converging particle behavior requiring new update logic, and invulnerability integration into the collision system — likely needs 2 attempts due to cross-module sequencing risk.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0056-death-dissolve-respawn-reform/.scriptorium/logs/0056/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0056-death-dissolve-respawn-reform/.scriptorium/logs/0056/attempt-01.last_message.txt\n
### Agent Last Message
```text
All done. Here's a summary of the changes across 5 files:

**`src/entities/character.nim`** — Added `dissolving`, `dissolveTimer`, `respawning`, `respawnTimer` fields to Character.

**`src/systems/particles.nim`** — Added `homing`, `targetX`, `targetY` fields to Particle. Added `emitDeathDissolve` (15-20 outward particles, 4-8px, 100-250 px/s, with gravity, 0.4s life) and `emitRespawnReform` (15-20 converging particles from 150px radius, homing toward spawn, 0.3s life). Updated `update` loop to steer homing particles toward their target with `t²` strength ramp.

**`src/systems/physics.nim`** — Skip physics for dissolving/respawning characters. Hazard detection skipped during both phases (invulnerability).

**`src/game.nim`** — Death handling now starts a dissolve phase instead of instant respawn. Timer ticking transitions dissolve→reform→visible. Added `emitRespawnParticles` helper.

**`src/systems/renderer.nim`** — Skip character sprite rendering when `dissolving` or `respawning`.

**`tests/test_game.nim`** — Updated death test to account for the two-phase timing.
```

### Agent Stdout Tail
```text
ases (invulnerability).\n\n**`src/game.nim`** — Death handling now starts a dissolve phase instead of instant respawn. Timer ticking transitions dissolve→reform→visible. Added `emitRespawnParticles` helper.\n\n**`src/systems/renderer.nim`** — Skip character sprite rendering when `dissolving` or `respawning`.\n\n**`tests/test_game.nim`** — Updated death test to account for the two-phase timing.","stop_reason":"end_turn","session_id":"8cd91aa8-213c-4567-a611-3a78cc796dc8","total_cost_usd":1.6647030000000005,"usage":{"input_tokens":31,"cache_creation_input_tokens":79366,"cache_read_input_tokens":1812121,"output_tokens":10498,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":79366,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":31,"outputTokens":10498,"cacheReadInputTokens":1812121,"cacheCreationInputTokens":79366,"webSearchRequests":0,"costUSD":1.6647030000000005,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"59ab8248-9f23-41ce-91e3-9957851f96e2"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m18s

## Merge Queue Success
- Summary: Two-phase death/respawn animation: 0.4s dissolve (15-20 outward particles with gravity) followed by 0.3s reform (15-20 converging particles toward spawn). Character hidden and invulnerable during both phases. Added homing particle support, skip physics for dissolving/respawning characters, updated test.\n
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
- wall_time_seconds: 338
- coding_wall_seconds: 245
- test_wall_seconds: 1
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 539857

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted hard, actual was easy with 1 attempt(s) in 5m38s.
