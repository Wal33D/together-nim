---
id: "0097"
filename: "0097-menu-bouncing-characters-background.md"
title: "Animated bouncing characters in menu background"
area: menu-ui
---

**Area:** menu-ui

## Goal

Add slowly drifting, gently bouncing character shapes to the menu background — rendered on the Boxy layer (not Silky overlay) so they feel like world-space decoration behind the UI.

## What to build

### Background entity state (new module-level vars in `src/systems/renderer.nim` or `src/game.nim`)

```nim
type
  BgChar = object
    pos: Vec2
    vel: Vec2
    charIdx: int    # 0-5, maps to character color
    size: float     # 24..56 px — smaller = further back (slower)
    alpha: float    # 0.5..0.7

var
  bgChars: array[8, BgChar]
  bgCharsInit: bool = false

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0097-menu-ui

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Requires new data structure, initialization, per-frame update loop with bounce physics, and Boxy-layer rendering across 1-2 files — straightforward but multi-component; one attempt expected.
