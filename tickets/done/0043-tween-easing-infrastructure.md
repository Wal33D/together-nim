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

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0043-tween-easing-infrastructure/.scriptorium/logs/0043/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0043-tween-easing-infrastructure/.scriptorium/logs/0043/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Created `src/systems/animation.nim` with:

- **6 easing functions**: `linear`, `easeInOutCubic`, `easeOutElastic`, `easeOutBounce`, `easeOutCubic`, `easeIn`
- **Tween** value type with start/end values, duration, easing proc, and callbacks
- **TweenPool** with 64 fixed slots — `initTweenPool`, `startTween`, `updateTweens`, `cancelTween`

Tests in `tests/test_animation.nim` cover easing boundaries, tween lifecycle (half-step + completion), cancel mid-flight, pool overflow, and chaining via `onComplete`. All pass with `make test`.
```

### Agent Stdout Tail
```text
`easeOutCubic`, `easeIn`\n- **Tween** value type with start/end values, duration, easing proc, and callbacks\n- **TweenPool** with 64 fixed slots — `initTweenPool`, `startTween`, `updateTweens`, `cancelTween`\n\nTests in `tests/test_animation.nim` cover easing boundaries, tween lifecycle (half-step + completion), cancel mid-flight, pool overflow, and chaining via `onComplete`. All pass with `make test`.","stop_reason":"end_turn","session_id":"2e32aad4-3b27-41e9-9fb1-bca6c546c63b","total_cost_usd":0.42356449999999995,"usage":{"input_tokens":15,"cache_creation_input_tokens":24226,"cache_read_input_tokens":288054,"output_tokens":5122,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":24226,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":15,"outputTokens":5122,"cacheReadInputTokens":288054,"cacheCreationInputTokens":24226,"webSearchRequests":0,"costUSD":0.42356449999999995,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"4a9eb520-5d4f-4c22-89a4-bcba2ab4da69"}
```

## Review
**Review:** changes requested
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m7s

**Review Feedback:** ## Critical: `startTween` does not reuse completed/cancelled slots

The ticket specifies "64 **concurrent** tweens" — the pool is meant to support 64 tweens running at the same time, cycling through slots as animations complete. The current implementation treats `count` as an ever-incrementing cursor:

```nim
if pool.count >= PoolCapacity:
  return -1
let idx = pool.count
pool.tweens[idx] = Tween(...)
pool.count += 1
```

Once 64 tweens have been started in total (not 64 concurrently), `pool.count == 64` and every subsequent `startTween` call returns `-1` — even if all 64 slots are inactive/complete. For a UI system that runs across an entire game session (menu enter/exit, button hovers, transitions, HUD strips), the pool will be permanently exhausted long before the game ends.

**Fix:** Scan for an inactive slot before expanding:

```nim
proc startTween*(...): int =
  # Reuse a completed/cancelled slot first
  for i in 0..<pool.count:
    if not pool.tweens[i].active:
      pool.tweens[i] = Tween(startVal: startVal, ...)
      return i
  # No inactive slots — expand if room remains
  if pool.count >= PoolCapacity:
    return -1
  let idx = pool.count
  pool.tweens[idx] = Tween(startVal: startVal, ...)
  pool.count += 1
  idx
```

The existing "pool full returns -1" test still passes with this fix (it fills all 64 slots without completing any), but an additional test should be added to verify that a completed slot is reused:

```nim
test "completed slots are reused":
  var pool = initTweenPool()
  let idx1 = startTween(pool, 0.0, 1.0, 0.1, linear, proc(v: float) = discard, nil)
  updateTweens(pool, 0.1)  # complete it
  check not pool.tweens[idx1].active
  let idx2 = startTween(pool, 0.0, 1.0, 0.1, linear, proc(v: float) = discard, nil)
  check idx2 == idx1  # slot was reused
```

Everything else is correct: all 6 easing functions are present with proper implementations and boundary behaviour, the `Tween` type matches the spec (including the `onComplete` callback), and the remaining tests cover the required scenarios.

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single new file with well-specified types and pure functions (easing math, tween pool), plus a test file — straightforward Nim but requires correct math implementations and callback wiring, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0043-tween-easing-infrastructure/.scriptorium/logs/0043/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0043-tween-easing-infrastructure/.scriptorium/logs/0043/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Created `src/systems/animation.nim` with:

- **6 easing functions**: `linear`, `easeInOutCubic`, `easeOutElastic`, `easeOutBounce`, `easeOutCubic`, `easeIn`
- **Tween** value type with start/end values, duration, easing proc, and callbacks
- **TweenPool** with 64 fixed slots that reuses completed/cancelled slots (addressing the review feedback about pool exhaustion)
- **`isActive` accessor** for checking tween state without exposing the internal array

Tests cover easing boundaries, tween lifecycle (half-step + completion), cancel mid-flight, pool overflow, slot reuse, and chaining via `onComplete`. All 11 tests pass.
```

### Agent Stdout Tail
```text
 proc, and callbacks\n- **TweenPool** with 64 fixed slots that reuses completed/cancelled slots (addressing the review feedback about pool exhaustion)\n- **`isActive` accessor** for checking tween state without exposing the internal array\n\nTests cover easing boundaries, tween lifecycle (half-step + completion), cancel mid-flight, pool overflow, slot reuse, and chaining via `onComplete`. All 11 tests pass.","stop_reason":"end_turn","session_id":"685c6350-688e-4faf-9782-674277f1b7d0","total_cost_usd":0.4478317499999999,"usage":{"input_tokens":16,"cache_creation_input_tokens":18049,"cache_read_input_tokens":342241,"output_tokens":6553,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":18049,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":16,"outputTokens":6553,"cacheReadInputTokens":342241,"cacheCreationInputTokens":18049,"webSearchRequests":0,"costUSD":0.4478317499999999,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"4e280d0a-f0f2-44a8-80a8-b10bba2edcb6"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m4s

## Merge Queue Success
- Summary: Added src/systems/animation.nim with 6 easing functions, Tween value type, and 64-slot TweenPool with slot reuse for completed/cancelled tweens. Tests cover easing boundaries, tween lifecycle, cancel, pool overflow, slot reuse, and chaining.\n
### Quality Check Output
```text
[OK] vertical separation means no intersection

[Suite] gravity
  [OK] vy increases with gravity each frame
  [OK] gravity accumulates over multiple frames
  [OK] vy is clamped to MAX_FALL_SPEED

[Suite] platform collision
  [OK] character lands on platform from above
  [OK] grounded is false when airborne
  [OK] character does not pass through platform floor
  [OK] horizontal movement is blocked by wall platform

[Suite] applyJump
  [OK] jump sets vy to JUMP_VELOCITY when grounded
  [OK] jump does nothing when not grounded

[Suite] hazard collision
  [OK] character touching hazard is marked dead
  [OK] character not touching hazard is not dead

[Suite] exit detection
  [OK] character in their exit zone is marked exited
  [OK] character in another character's exit is not marked
  [OK] character not in exit zone is not marked

[Suite] button/door mechanics
  [OK] grounded character on button opens matching door
  [OK] heavy button only responds to Bruno
  [OK] Bruno can press heavy button
  [OK] door closes when character leaves button
  [OK] closed door blocks character

[Suite] wall jump (Cara)
  [OK] Cara detects wall touch when hitting wall while airborne
  [OK] Cara wall-slide caps vy at 120

[Suite] moving platforms
  [OK] moving platform position updates with time
  [OK] moving platform ping-pongs at end
  [OK] moving platform ping-pongs at start
  [OK] character lands on moving platform
  [OK] character rides moving platform horizontally
--- tests/test_placeholder.nim ---

[Suite] together placeholder
  [OK] project compiles
--- tests/test_save.nim ---

[Suite] save system
  [OK] defaultSave returns fullscreen false
  [OK] loadSave returns defaults when no file exists
  [OK] writeSave and loadSave round-trip fullscreen true
  [OK] writeSave and loadSave round-trip fullscreen false
  [OK] saveFullscreen persists fullscreen preference
  [OK] loadSave handles corrupted file gracefully

$ make integration-test
No integration tests found in tests/integration_*.nim
```

## Metrics
- wall_time_seconds: 179
- coding_wall_seconds: 107
- test_wall_seconds: 1
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 106069

## Post-Analysis
- actual_difficulty: trivial
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was trivial with 1 attempt(s) in 2m59s.
