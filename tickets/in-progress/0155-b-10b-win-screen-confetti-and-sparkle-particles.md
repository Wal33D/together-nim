**Filename:** 0147-win-confetti-particles.md

# B-10b · Win screen confetti and sparkle particles

**Area:** menu-ui
**Priority:** Medium
**Depends:** 0146

## Background

Ticket 0146 creates the `won` game state and the static win screen. This ticket adds the particle effects: an initial confetti burst on state entry followed by a continuous gentle sparkle layer. The particle system is `src/systems/particles.nim` which has `ParticleSystem` with `emitXxx` procs. Study the existing emitters (e.g. `emitCompletion`, `emitSparkle`) for the pattern to follow.

## What to do

### 1. Add `emitConfetti` to `src/systems/particles.nim`

Emit 40–60 particles in a burst upward from the bottom of the screen, spread horizontally. Each particle:
- Random `x` across the screen width, `y` just below the bottom edge
- `vx`: random in `[-120..120]` px/s
- `vy`: random in `[-400..-150]` px/s (upward)
- Color: randomly chosen from all 6 `CHAR_COLORS`
- `size`: random in `[4..9]`
- `life`: `3.0 + rand(1.0)` seconds
- `fadeTime`: `0.5` (fade in quickly, then the particle fades as life runs out using the existing life-ratio alpha)
- Gravity applied each frame in `update()` — check if particles already have gravity; if not, add a `gravity: float` field and apply `p.vy += p.gravity * dt` in the update loop. Set confetti particle gravity to `~180.0` so they arc and fall naturally.

```nim
proc emitConfetti*(sys: var ParticleSystem) =
  ## Burst 50 confetti particles upward from bottom of screen for the win celebration.
  for _ in 0 ..< 50:
    let color = CHAR_COLORS[rand(CHAR_COLORS.len - 1)]
    sys.particles.add(Particle(
      x: rand(float(DEFAULT_WIDTH)),
      y: float(DEFAULT_HEIGHT) + 5.0,
      vx: (rand(240.0) - 120.0),
      vy: -(150.0 + rand(250.0)),
      color: color,
      size: 4.0 + rand(5.0),
      life: 3.0 + rand(1.0),
      maxLife: 4.0,
      fadeTime: 0.5,
      gravity: 180.0,
    ))

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0155-b-10b-win-screen-confetti-and-sparkle-particles

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single-file particle emitter addition following established patterns with near-complete code provided in the ticket; minor risk if gravity field needs adding to Particle type and update loop.
