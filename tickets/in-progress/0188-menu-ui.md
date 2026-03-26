---
id: "0188"
title: "Fall stretch proportional to falling speed"
filename: "0188-fall-stretch-proportional.md"
area: menu-ui
---

**Area:** menu-ui

## Context

`src/entities/character.nim` applies squash/stretch in idle and landing contexts, but does not dynamically stretch the character during free-fall. The spec requires: while `vy > 200 px/s` (falling), gradually stretch to `squashX = 0.9`, `squashY = 1.15` (at terminal velocity), proportional to speed.

## Task

In `src/entities/character.nim`, in `updateAnimation()`:

1. Add a `isFallingFast` branch: if the character is **not grounded** and `vy > 200.0`:
   ```nim
   let fallRatio = clamp((vy - 200.0) / (TerminalVelocity - 200.0), 0.0, 1.0)
   let targetX = lerp(1.0, 0.9, fallRatio)
   let targetY = lerp(1.0, 1.15, fallRatio)
   squashX = lerp(squashX, targetX, min(1.0, 6.0 * dt))
   squashY = lerp(squashY, targetY, min(1.0, 6.0 * dt))

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0188-menu-ui

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change in character.nim with explicitly provided logic (~6 lines), existing squashX/squashY fields and lerp/clamp utilities, minimal integration risk.
