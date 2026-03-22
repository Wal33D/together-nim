---
id: "0087"
title: "F-04 — Curved smile arc for celebration mouth"
area: emotional-expression
priority: low
status: ready
---

**Area:** emotional-expression

## Problem

The celebration mouth expression in `src/systems/renderer.nim` currently renders as a slightly taller rectangle shifted 1px upward:

```nim
if ch.celebrating:
  drawFilledRect(renderer, mouthX, mouthY - 1, mouthW, 3)
else:
  drawFilledRect(renderer, mouthX, mouthY, mouthW, 2)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0087-emotional-expression

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file renderer change replacing a rectangle draw call with a curved arc path in the celebration mouth rendering — contained visual tweak with no game logic or cross-module integration.
