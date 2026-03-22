---
id: "0096"
filename: "0096-menu-4-button-restructure.md"
title: "Replace single menu button with 4-button vertical menu + Continue save-awareness"
area: menu-ui
---

**Area:** menu-ui

## Goal

Replace the single "Begin Journey" button with a proper 4-button vertical menu: **New Game**, **Continue**, **Settings**, **Credits**. Add save-awareness so Continue is dimmed when no progress exists. Add a compact level progress row near Continue when save data is present.

## What exists

`src/systems/ui.nim` has `menuButtonScale` driving one button ("Begin Journey"). Settings is rendered as a small link at bottom-right. `triggerMenuEntrance()` fires one button tween at `buttonDelay`. `UiRenderer` has no `menuCursor` field.

## What to change

### `src/systems/ui.nim`

1. Add module-level state:
   ```nim
   var
     menuCursor: int = 0          # 0=New Game, 1=Continue, 2=Settings, 3=Credits
     menuBtnAlphas: array[4, float]
     hasSaveProgress: bool = false

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0096-menu-ui

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Primarily single-file UI change (ui.nim) replacing one button with a 4-button menu, adding cursor navigation state, and reading save data for Continue dimming — moderate logic complexity with existing tween infrastructure, but integration risk with immediate-mode rendering and animation timing may require minor iteration.
