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
