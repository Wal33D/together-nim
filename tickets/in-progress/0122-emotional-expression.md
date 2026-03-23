---
id: "0122"
title: "Fix proximity lean: saturate at 20 px per spec"
filename: "0122-proximity-lean-saturation.md"
area: emotional-expression
priority: medium
status: open
---

**Area:** emotional-expression

## Context

The spec for F-03 states:
> Lean: 1–2 px toward nearest character, max 2 px at 20 px, 0 px at 80 px+

The current formula in `src/game.nim` (proximity lean block) is:

```nim
let targetLean = 2.0 * (1.0 - closestDist / ProximityNear)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0122-emotional-expression

## Prediction
- predicted_difficulty: trivial
- predicted_duration_minutes: 5
- reasoning: Single-line clamp fix in src/game.nim to saturate the proximity lean formula at 20px distance — just adding a max(0, ...) or adjusting the denominator from ProximityNear to 20.0, no multi-file changes or integration risk.
