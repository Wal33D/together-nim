# Tween and easing infrastructure

**Area:** menu-ui

Create `src/systems/animation.nim` — the tween engine that drives all UI animations.

## What to build

### Easing functions

Pure `proc(t: float): float` signatures (t is 0.0-1.0):
- `linear(t)`
- `easeInOutCubic(t)`
- `easeOutElastic(t)` — overshoot/spring feel
- `easeOutBounce(t)` — bounces at end
- `easeOutCubic(t)`
- `easeIn(t)` — alias for easeInCubic

### Tween type

```nim
type
  Tween* = object
    startVal*, endVal*: float
    duration*, elapsed*: float
    easing*: proc(t: float): float
    onUpdate*: proc(val: float)
    onComplete*: proc()
    active*: bool
```

Use `object` (value type) — lives in a fixed array, no heap allocation.

### TweenPool

```nim
type
  TweenPool* = object
    tweens: array[64, Tween]
    count: int
```

Procs:
- `initTweenPool(): TweenPool`
- `startTween(pool: var TweenPool, startVal, endVal, duration: float, easing: proc(t: float): float, onUpdate: proc(val: float), onComplete: proc() = nil): int` — returns tween index; -1 if pool is full
- `updateTweens(pool: var TweenPool, dt: float)` — advance all active tweens, fire callbacks, deactivate completed ones
- `cancelTween(pool: var TweenPool, id: int)` — deactivate by index

### Design notes

- 64 slots avoids allocation in the hot update loop
- `onComplete` enables chaining
- Pool should be stored in game state or as module-level var in `ui.nim` and updated each frame

## Files

New `src/systems/animation.nim`

## Testing

Write `tests/test_animation.nim`:
- Start a tween from 0.0 to 1.0 over 1.0s with `easeOutCubic`
- Call `updateTweens` with dt=0.5 — verify `onUpdate` called with value between 0 and 1 matching curve
- Call `updateTweens` with dt=0.5 again — verify `onComplete` fired and tween is inactive
- Test `cancelTween` deactivates mid-flight
- `make test` passes

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0043-tween-easing-infrastructure

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single new file with well-specified types and pure functions (easing math, tween pool), plus a test file — straightforward Nim but requires correct math implementations and callback wiring, one attempt expected.
