# Pause menu with animated background dim

**Area:** menu-ui
**Depends:** 0043

Replace the current instant-appear pause menu with a smooth dim overlay and slide-in modal using tweens from 0043.

## What to do

Add pause animation state in `src/systems/ui.nim`:
```nim
var
  pauseOverlayAlpha: float = 0.0
  pauseModalY: float = -300.0
  pauseBtn1Alpha, pauseBtn2Alpha, pauseBtn3Alpha: float = 0.0
```

### On entering pause state

1. `startTween(pool, 0.0, 0.6, 0.2, easeOutCubic, proc(v) = pauseOverlayAlpha = v)`
2. `startTween(pool, -300.0, centerY, 0.25, easeOutCubic, proc(v) = pauseModalY = v)`
3. Three button alpha tweens staggered by 50ms each

### On leaving pause state

Reverse:
1. `startTween(pool, pauseOverlayAlpha, 0.0, 0.15, linear, proc(v) = pauseOverlayAlpha = v)`
2. `startTween(pool, pauseModalY, -300.0, 0.15, easeIn, proc(v) = pauseModalY = v)`

### Rendering

When game state is paused:
- Draw full-screen rect `rgba(0, 0, 0, uint8(pauseOverlayAlpha * 255))` after world, before UI
- Draw pause modal at `pauseModalY` (translate container rect vertically)
- Draw each button at its alpha value

## Files

`src/systems/ui.nim`, `src/systems/renderer.nim`

## Testing

Visual: press Escape during gameplay — background dims smoothly, pause modal slides in from top, buttons fade in staggered. Press Escape again — modal slides back up, dim fades out.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0047-pause-menu-dim-overlay

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Two-file change (ui.nim, renderer.nim) with straightforward tween calls depending on existing B-01 infrastructure, but requires correct render ordering and staggered animation sequencing that may need visual iteration.
