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
