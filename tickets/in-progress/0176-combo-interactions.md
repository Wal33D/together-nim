---
id: "0176"
title: "Pip-Bruno super bounce combo"
priority: high
status: open
area: combo-interactions
depends: ["0175"]
---

**Area:** combo-interactions
**Depends:** 0175

## Summary

Implement the Pip-Bruno super bounce: when Pip stands on Bruno and jumps, Pip launches at 1.5× normal jump velocity. Bruno plays a squash animation. A burst of particles emits from the contact point and a layered spring+thud sound plays.

## What to do

### Physics (`src/systems/physics.nim`)

- Detect: active character is Pip, `ridingCharacterId` points to Bruno.
- Override Pip's `vy` with `JumpVelocity * 1.5` (i.e. `-675` px/s; define `SuperBounceMultiplier = 1.5` in `src/constants.nim`).
- Pip's existing `doubleJump` ability remains available after the super bounce (no changes needed — just don't consume it on launch).

### Bruno squash animation (`src/entities/character.nim` / physics)

- Set `squashX = 1.3`, `squashY = 0.7` on Bruno with a `0.15 s` ease-out-elastic recovery.
- These fields already exist from B-09b; only the trigger is new.

### Particles (`src/systems/particles.nim`)

Add:

```nim
proc emitSuperBounce*(x, y: float) =
  ## Emit 10 particles in a 90-degree upward fan from (x, y).
  ## Pink (#FF6B9D) and brown (#6B4423) mixed, velocity 100–200 px/s, life 0.4 s.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0176-combo-interactions

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Four-file change (physics, particles, audio, constants) but each modification is well-scoped and builds on existing infrastructure from J-01 combo framework and B-09b squash fields; audio synthesis layering adds moderate complexity but follows established patterns.
