# Begin Journey button polish

**Area:** menu-ui
**Depends:** 0043

Add hover, press, and idle glow animations to the Begin Journey button using tweens from 0043.

## What to do

Add animation state in `src/systems/ui.nim`:
```nim
var
  btnScale: float = 1.0
  btnGlowAlpha: float = 0.0
```

### Idle glow halo

Each frame, draw a glow rect (button bounds expanded by 8px each side) in the button color:
- Alpha: `uint8(20 + 15 * sin(time * PI))` (2s period)
- Draw before the button itself

### Hover

When cursor/focus enters button:
- `startTween(pool, btnScale, 1.05, 0.15, easeIn, proc(v) = btnScale = v)`

When cursor/focus leaves:
- `startTween(pool, btnScale, 1.0, 0.15, easeOutCubic, proc(v) = btnScale = v)`

Apply `btnScale` when computing button draw rect (scale dimensions, keep center).

### Press

On button press-down:
- `startTween(pool, 1.0, 0.95, 0.05, linear, proc(v) = btnScale = v)`

In `onComplete`, chain the bounce:
- `startTween(pool, 0.95, 1.0, 0.2, easeOutElastic, proc(v) = btnScale = v)`

## Files

`src/systems/ui.nim`

## Testing

Visual: idle button has a pulsing glow halo. Hover — scales up slightly. Click — squashes down then bounces back with elastic feel.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0046-begin-journey-button-polish

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single-file change in ui.nim with well-specified tween calls and simple sine math; the tween API from dependency 0043 is already built, so this is mostly wiring up callbacks and adding a glow rect draw call.
