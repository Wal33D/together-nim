---
id: "0189"
title: "Movement lean direction reversal overshoot"
filename: "0189-movement-lean-reversal-overshoot.md"
area: menu-ui
---

**Area:** menu-ui

## Context

`src/entities/character.nim` lerps `rotation` toward a lean direction when moving (lines 211–214), but there is no overshoot on direction reversal. The spec requires: when the character flips direction, the lean briefly overshoots to `−1°` (opposite to new direction) before settling to upright `0°` over 0.1 s.

## Task

In `src/entities/character.nim`:

1. Add a `prevFacingDir*: int` field (or track `prevMoving: bool` + `prevDir: int`) to detect the frame when direction flips.

2. In `updateAnimation()`, detect direction reversal: `facingDir != prevFacingDir` while both are non-zero (actively running).

3. On reversal, set `leanOvershooting = true` and target `rotation = -1.0 * float(newFacingDir)` (a small lean opposite to the new direction) at high lerp speed (`20.0 * dt`). After rotation crosses `−0.5°`, switch target to `0°` and settle at normal rate (`10.0 * dt`). Use a simple flag + timer rather than a full tween.

   Approximate implementation:
   ```nim
   if dirReversed:
     reversalTimer = 0.10  # seconds to overshoot + settle
   if reversalTimer > 0:
     reversalTimer -= dt
     rotation = lerp(rotation, -0.5 * float(facingDir), 20.0 * dt)
   else:
     rotation = lerp(rotation, targetLean, 10.0 * dt)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0189-menu-ui

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change in character.nim adding a prev-direction field and a simple flag+timer overshoot lerp, with the approximate implementation already provided in the ticket.
