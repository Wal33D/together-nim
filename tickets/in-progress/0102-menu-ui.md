---
id: "0102"
filename: "0102-menu-button-polish.md"
title: "Menu button interaction polish: glow halo, warmth flash, sliding indicator"
area: menu-ui
---

**Area:** menu-ui
**Depends:** 0096

## Goal

Polish the 4-button menu interactions with: focused button glow halo, "New Game" first-launch beckoning glow, warmth flash on press, animated sliding selection indicator between keyboard/gamepad navigation.

## What to build

### `src/systems/ui.nim`

#### Focused button glow halo

For the button at `menuCursor`, draw a slightly larger rect behind it filled with white at alpha `0.08 + 0.04 * sin(game.menuTime * 2.0)` (slow additive pulse). Render before the button body each frame.

#### "New Game" beckoning glow (first launch)

State var:
```nim
var firstLaunch: bool = true  # set false after any save exists or New Game pressed

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0102-menu-ui

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file UI polish adding four visual effects (glow halo, beckoning glow, warmth flash, sliding indicator) using established tween/rendering patterns, moderate integration with existing menu state but low cross-module risk.
