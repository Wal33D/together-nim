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
