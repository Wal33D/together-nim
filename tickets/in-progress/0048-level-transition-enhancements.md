# Level transition enhancements

**Area:** menu-ui
**Depends:** 0043

Upgrade the existing basic level transition fades (ticket 0022) to use character-colored transitions and a death flash.

## What to do

### Character-colored level complete transition

Currently `transitionColor` is always white. On level complete:
- Set `transitionColor` to the active character's color (from constants)
- Tween alpha 0 to 1 over 0.4s with `easeOutCubic`
- In `onComplete`: swap to next level, then tween alpha 1 to 0 over 0.4s

### Death flash

On character death (before respawn):
- Quick white flash: chain two tweens — 0→1 over 0.05s (`linear`), then 1→0 over 0.05s
- `transitionColor` = white

### Remove hard-cut state changes

Verify no remaining instant state switches in `src/game.nim` for level-complete or death — all go through the transition system.

## Files

`src/game.nim`, `src/systems/renderer.nim`

## Testing

- Complete a level: transition fades to active character's color, then fades in to new level
- Die: brief white flash before respawn
- `make test` passes

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0048-level-transition-enhancements

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 15
- reasoning: Builds on existing transition system from ticket 0043, requiring targeted changes in 2 files to swap transition color and add a chained death-flash tween — moderate logic but low integration risk with one attempt expected.
