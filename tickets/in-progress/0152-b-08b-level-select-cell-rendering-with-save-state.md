**Filename:** 0144-level-select-cell-rendering.md

# B-08b · Level select cell rendering with save state

**Area:** menu-ui
**Priority:** Medium
**Depends:** 0143

## Background

Ticket 0143 establishes the `levelSelect` state and the 5-row layout. This ticket implements the individual level cells within each act row. Each cell shows the level number and has three visual states driven by save data: completed (filled act color), available (outlined), locked/future (dim gray).

`src/systems/save.nim` has `levelStars: Table[int, array[3, bool]]` keyed by 0-based level index. Ticket 0139 adds `levelCompleted(levelIdx: int): bool` — use that helper here. `savedContinueLevel()` returns the furthest unlocked level index.

## What to do

### 1. Define cell constants

In `renderLevelSelect` (or a dedicated `renderLevelCell` proc):

```nim
const
  CellSize = 40.0'f32    # square cell side
  CellGap  = 8.0'f32
  CellLabelFont = "Small"

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0152-b-08b-level-select-cell-rendering-with-save-state

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Moderate UI rendering logic across 2 files with three visual states driven by save data lookups, following established Silky/Boxy patterns in the codebase, one attempt expected.
