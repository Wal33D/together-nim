**Filename:** 0143-level-select-state-layout.md

# B-08a · Level select state and act-grouped layout

**Area:** menu-ui
**Priority:** Medium

## Background

`GameState` in `src/game.nim` currently has: `menu, playing, paused, levelWin, credits, actTitle, settings`. There is no `levelSelect` state. The main menu has no "Level Select" button. The spec calls for a level select screen showing 5 act rows, each with 6 level cells.

`Acts` in `src/game.nim` defines 5 acts with `startLevel`/`endLevel` (1-based) and `themeColor`. `allLevels` in `src/systems/levels.nim` has 35 levels (0-based indices 0–34, though levels 31–34 are bonus). The main game uses levels 0–29 (30 levels across 5 acts of 6 levels each).

## What to do

### 1. Add `levelSelect` to `GameState`

In `src/game.nim`:

```nim
GameState* = enum
  menu, playing, paused, levelWin, credits, actTitle, settings, levelSelect

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0151-b-08a-level-select-state-and-act-grouped-layout

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Two-file change adding a new game state and rendering a structured 5×6 grid layout in immediate-mode UI; moderate boilerplate but straightforward logic with no save integration or complex navigation (those are in B-08b/c).
