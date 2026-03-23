---
id: "0133"
title: "Secret orb ongoing sparkle emission"
filename: "0133-secret-orb-sparkle.md"
status: ready
priority: low
area: visual-effects
---

# Secret orb ongoing sparkle emission

**Area:** visual-effects

## Context

Secret orbs are rendered with a 3-layer glow and pulsing alpha in `src/systems/renderer.nim`, but they emit no particles. The particle system already has `emitSparkle()` in `src/systems/particles.nim` (line 258), which produces a single small upward-drifting sparkle. Feeding it continuously from orb positions gives orbs ambient shimmer that matches their visual importance.

## What to do

In `src/game.nim`, in the per-frame update loop where orbs are processed, emit 1–2 sparkles per visible orb per second:

- Use a simple accumulator or a `rand(60)` gate: emit one sparkle if `rand(60) < 2` per frame (roughly 2 sparkles/sec at 60 fps). Alternatively, compare `fmod(time, 0.5)` to a small threshold.
- Call `particles.emitSparkle(orb.x + orb.w / 2, orb.y + orb.h / 2, orbSparkleColor)` where `orbSparkleColor` is white `(r: 255, g: 255, b: 255)` or the act accent color if easily accessible.
- Only emit for orbs that have not yet been collected.

Do not add a new emission proc — `emitSparkle` in `src/systems/particles.nim` is sufficient.

**Files:** `src/game.nim`

## Acceptance criteria

- Uncollected secret orbs emit occasional upward-drifting sparkle particles.
- Collected orbs emit nothing.
- Sparkle rate is subtle — 1–3 visible particles per orb at any moment.
- No particle budget concerns — the existing `MAX_PARTICLES = 200` cap is respected via the existing guard in `emitSparkle`.
- `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0133-secret-orb-ongoing-sparkle-emission

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change in src/game.nim adding a rand-gated call to an existing emitSparkle proc inside an already-existing orb update loop, with no new modules or complex logic.
