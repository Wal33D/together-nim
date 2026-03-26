---
id: "0187"
title: "Landing squash ease-out-elastic recovery via tween"
filename: "0187-landing-squash-elastic-recovery.md"
area: menu-ui
---

**Area:** menu-ui

## Context

`triggerLanding()` in `src/entities/character.nim` sets squash values correctly (proportional to fall velocity), but recovery uses simple exponential decay (`8.0 * dt`). The spec requires an `easeOutElastic` tween over 0.15 s for the landing recovery to feel punchy and alive.

## Task

In `src/entities/character.nim`:

1. Add a small `TweenPool` field to `Character` (4 slots is enough):
   ```nim
   squashPool*: TweenPool

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0187-menu-ui

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change in character.nim replacing exponential decay with an existing TweenPool/easeOutElastic infrastructure — all building blocks (TweenPool, easeOutElastic, squash fields) are already implemented, just needs wiring.
