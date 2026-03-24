**Filename:** 0139-level-progress-block-cells.md

# B-02 · Level progress block cells near Continue button

**Area:** menu-ui
**Priority:** High

## Background

`src/systems/ui.nim` currently shows a plain text label like "Level X — Act Name" below the Continue button when a save exists (`menuHasSave`). The spec calls for compact act-colored block cells: filled for completed levels, outlined for the current level, dim for locked/future levels. The save system in `src/systems/save.nim` has `levelStars: Table[int, array[3, bool]]` keyed by 0-based level index, and `savedContinueLevel()` returns the next level to play.

`Acts` in `src/game.nim` (accessible via import) maps 5 acts to level ranges: Act 1 covers levels 1–6 (1-based), Act 2 covers 7–12, etc. `actForLevel(levelIdx: int)` returns the 0-based act index for a 0-based level index.

## What to do

### 1. Add a `levelCompleted` helper to `src/systems/save.nim`

```nim
proc levelCompleted*(levelIdx: int): bool =
  ## Return true when the player has any star for this 0-based level index.
  let data = loadSave()
  if data.levelStars.hasKey(levelIdx):
    for star in data.levelStars[levelIdx]:
      if star: return true
  false

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0147-b-02-level-progress-block-cells-near-continue-button

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Two-file change (save.nim helper + ui.nim rendering) with moderate UI layout logic iterating acts/levels and drawing three visual states of block cells, but well-specified with clear data sources and existing infrastructure.
