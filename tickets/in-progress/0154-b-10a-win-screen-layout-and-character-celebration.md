**Filename:** 0146-win-screen-layout.md

# B-10a · Win screen layout and character celebration

**Area:** menu-ui
**Priority:** High

## Background

`GameState` in `src/game.nim` has no `won` state. The existing `levelWin` state is the per-level modal ("Everyone made it through."). The spec calls for a separate `won` end-game celebration screen that appears after completing level 30 (the final level). It shows all 6 characters in a cozy group with glows, the "Together" title with all 6 character-color glows active, a stats summary, and a "Thank you for playing" message.

`game.currentLevel` is 0-based; level 30 is index 29. `game.nextLevel()` is called from the level-win modal. Stats would come from fields on `Game` — check what's tracked (deaths, time, levels completed).

## What to do

### 1. Add `won` to `GameState`

```nim
GameState* = enum
  menu, playing, paused, levelWin, credits, actTitle, settings, levelSelect, won

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0154-b-10a-win-screen-layout-and-character-celebration

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Adds a new game state enum, transition trigger from final level, and a multi-element win screen renderer across 3 files, but leverages existing tween/transition/rendering infrastructure heavily — moderate composition work with low integration risk.
