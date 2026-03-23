---
id: "0134"
title: "Moving platform dust trail particles"
filename: "0134-moving-platform-dust.md"
status: ready
priority: low
area: visual-effects
---

# Moving platform dust trail particles

**Area:** visual-effects

## Context

Moving platforms travel continuously but leave no visual trace of their motion. A subtle dust puff at the trailing edge makes their movement feel physical and gives players an immediate read on direction and speed. The particle system supports everything needed — this is purely a wiring task.

## What to do

Add `emitPlatformDust*` to `src/systems/particles.nim`:

```nim
proc emitPlatformDust*(system: var ParticleSystem, x, y, vx: float) =
  ## One or two dust motes trailing behind a moving platform.
  const
    DustColor: Color = (r: 200'u8, g: 195'u8, b: 185'u8)
    DustLife = 0.25
  for i in 0..<2:
    if system.particles.len >= MAX_PARTICLES:
      break
    pushParticle(system, Particle(
      x: x + randRange(-6.0, 6.0),
      y: y + randRange(-3.0, 3.0),
      vx: -vx * 0.3 + randRange(-12.0, 12.0),
      vy: randRange(-8.0, 8.0),
      life: DustLife,
      maxLife: DustLife,
      color: DustColor,
      size: randRange(2.0, 3.5),
      gravityScale: 0.1
    ))

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0134-moving-platform-dust-trail-particles

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single proc addition to particles.nim with exact code provided, following 14 existing emission patterns; only wiring needed to call it from the moving platform update loop.
