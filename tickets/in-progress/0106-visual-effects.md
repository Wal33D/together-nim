---
id: "0106"
title: "Fix parallax shape wrapping at screen boundaries"
filename: "0106-parallax-wrapping-fix.md"
---

**Area:** visual-effects

## Goal

`renderMidGroundSilhouettes` and `renderNearGroundDetail` in `src/systems/backdrop.nim` wrap each shape's X position with `mod DEFAULT_WIDTH`, but only draw each shape once. When a shape lands near the right edge of the screen its rect is clipped, and the next copy doesn't appear until it wraps — leaving a visible gap. Fix both procs to render each shape at both `x` and `x - DEFAULT_WIDTH` (or `x + DEFAULT_WIDTH`) so there is always a seamless fill.

## What to do

In `renderMidGroundSilhouettes`, change the draw loop so each shape is drawn at two x-positions to cover the wrap seam:

```nim
drawFilledRect(renderer, cint(x), cint(y), cint(w), cint(h))
drawFilledRect(renderer, cint(x - DEFAULT_WIDTH), cint(y), cint(w), cint(h))

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0106-visual-effects
