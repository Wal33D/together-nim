# Menu entrance animations

**Area:** menu-ui
**Depends:** 0043

Add animated entrance to the main menu state using the tween engine from 0043.

## What to do

Add animation state as module-level vars in `src/systems/ui.nim`:
```nim
var
  menuTitleAlpha: float = 0.0
  menuCardOffsets: array[6, float]  # Y offset per card, starts at 200.0
  menuButtonScale: float = 0.0
  menuEntrancePlaying: bool = false
```

### Entrance sequence (triggered on entering menu state)

1. Title fade-in: `startTween(pool, 0.0, 1.0, 0.4, easeOutCubic, proc(v) = menuTitleAlpha = v)`
2. Character cards: for each card i=0..5, start a tween with 80ms stagger:
   - `startTween(pool, 200.0, 0.0, 0.5, easeOutCubic, ...)` delayed by `i * 0.08` seconds
   - Implement delay by setting `elapsed = -delay` on the tween
3. Begin Journey button: scale 0→1 over 0.3s with `easeOutElastic`, starts 0.2s after last card lands

### Rendering changes

In the menu draw calls:
- Apply `menuTitleAlpha` to title alpha
- Apply `menuCardOffsets[i]` as Y offset to each character card rect
- Apply `menuButtonScale` as scale to the Begin Journey button rect

### Replay on re-entry

When game state transitions to `menu`, reset all values to start state and re-trigger the entrance.

## Files

`src/systems/ui.nim`

## Testing

Visual: enter game — title fades in, cards slide up with stagger, button pops with elastic bounce. Navigate to pause, return to menu — entrance replays.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0044-menu-entrance-animations

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file change with well-specified tween calls, but requires understanding the existing 520-line UI module to correctly hook animation state into rendering paths and state transitions, with moderate stagger/delay logic.
