---
id: "0123"
title: "Widen mouth during celebration"
filename: "0123-celebration-mouth-width.md"
area: emotional-expression
priority: low
status: open
---

**Area:** emotional-expression

## Context

The F-01 spec states "mouth wider when celebrating," and F-04 relies on this for
the happy-bounce visual. The current renderer computes mouth width as a fixed
fraction:

```nim
let mouthW = (dw.float * 0.25).cint

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0123-emotional-expression

## Prediction
- predicted_difficulty: trivial
- predicted_duration_minutes: 5
- reasoning: Single-line change in renderer.nim to widen the mouth width multiplier during celebration — the renderer already has celebration-aware mouth rendering, so this is just adjusting a constant or adding a conditional multiplier.
