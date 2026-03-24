**Filename:** 0145-level-select-navigation.md

# B-08c · Level select keyboard navigation and level launch

**Area:** menu-ui
**Priority:** Medium
**Depends:** 0144

## Background

Tickets 0143 and 0144 create the `levelSelect` state and cell rendering. This ticket adds keyboard/mouse navigation across the 5×6 grid and the ability to launch a selected level.

`levelSelectRow` and `levelSelectCol` vars from ticket 0143 track the cursor position. The fade transition infrastructure is in `src/game.nim` (`startTransition`, `transitionAlpha`). `game.loadLevel(idx)` (or equivalent) starts a level.

## What to do

### 1. Handle arrow key navigation in `renderLevelSelect` or the input section

In `src/systems/ui.nim` `renderLevelSelect`, check `window.buttonDown` / `window.buttonPressed` for arrow keys:

```nim
# Navigation — only respond to fresh key presses.
if window.buttonPressed[KeyUp]:
  levelSelectRow = (levelSelectRow - 1 + 5) mod 5
if window.buttonPressed[KeyDown]:
  levelSelectRow = (levelSelectRow + 1) mod 5
if window.buttonPressed[KeyLeft]:
  levelSelectCol = (levelSelectCol - 1 + 6) mod 6
if window.buttonPressed[KeyRight]:
  levelSelectCol = (levelSelectCol + 1) mod 6

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0153-b-08c-level-select-keyboard-navigation-and-level-launch

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Arrow key navigation is simple modular arithmetic on existing cursor vars, level launch uses existing transition infrastructure, and locked-level rejection is a minor visual flash — all confined to two files with clear patterns to follow.
