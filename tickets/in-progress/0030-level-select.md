# Implement level select screen

**Area:** rendering

Add a level select screen accessible from the menu:
1. New GameState: `levelSelect`
2. Menu gets two options: "New Game" and "Level Select" (navigate with up/down arrows, select with Enter)
3. Level select shows a grid of level numbers (6 per row, 5 rows for 30 levels)
4. Each level cell shows:
   - Level number
   - Colored based on completion status (dim gray=locked, character color=completed, white=current)
   - Act header above each group of 6
5. Navigate with arrow keys, select with Enter, back with Escape
6. Locked levels (beyond highest completed + 1) can't be selected
7. Track `highestCompletedLevel` in Game object (persisted in a simple save file)

## Acceptance criteria
- Level select is navigable and functional
- Completed levels are visually distinct from locked ones
- Can jump to any unlocked level
- `make test` passes

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0030-level-select

## Prediction
- predicted_difficulty: hard
- predicted_duration_minutes: 30
- reasoning: Cross-module feature touching game state, menu rendering, new grid-based level select screen with navigation/coloring logic, input handling, and save file persistence — likely needs 2 attempts due to integration across state management, rendering, and I/O systems.
