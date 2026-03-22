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
