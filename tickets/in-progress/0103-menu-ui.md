---
id: "0103"
filename: "0103-level-select-screen.md"
title: "Level select screen (B-08)"
area: menu-ui
---

**Area:** menu-ui

## Goal

Add a level select screen accessible from the main menu and pause menu. Shows levels 1–30 in a grid, coloured by act, with unlock and completion state from save data.

## What to build

### `src/game.nim`

1. Add `levelSelect` to the `GameState` enum:
   ```nim
   GameState* = enum
     menu, playing, paused, levelWin, credits, actTitle, settings, levelSelect

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0103-menu-ui
