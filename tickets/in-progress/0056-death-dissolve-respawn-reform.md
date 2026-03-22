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
