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
