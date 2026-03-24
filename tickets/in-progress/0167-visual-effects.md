---
id: "0157"
title: "Landing and death shake presets + multi-shake support"
filename: "0157-shake-presets-and-multi-shake.md"
area: visual-effects
priority: high
status: ready
---

**Area:** visual-effects

Expand the camera shake system with additional presets and additive multi-shake support.

**Context:** `src/systems/camera.nim` has a working single-shake system (C-08a, complete). This ticket adds: (1) multi-shake blending, (2) landing shake, (3) hazard contact shake + red flash, (4) button activation rumble, and (5) tunes the existing death shake.

**What to do:**

### 1. Multi-shake upgrade (`src/systems/camera.nim`)

Replace the single `shakeTimer` / `shakeIntensity` fields with a fixed-size array of up to 4 active shakes:

```nim
type
  Shake = object
    timer: float
    duration: float
    intensity: float

const MaxShakes = 4

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0167-visual-effects

## Prediction
- predicted_difficulty: hard
- predicted_duration_minutes: 28
- reasoning: Architectural refactor of single-shake to multi-shake array across 4 files, plus wiring 3 new trigger points (landing, hazard, button) through game/physics integration boundaries — likely needs 2 attempts due to cross-module coordination and red flash overlay addition.

## Prediction
- predicted_difficulty: hard
- predicted_duration_minutes: 28
- reasoning: Architectural refactor of single-shake to multi-shake array across 4 files, plus wiring 3 new trigger points (landing, hazard, button) through game/physics integration boundaries — likely needs 2 attempts due to cross-module coordination and red flash overlay addition.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0167/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0167/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented:

**camera.nim** - Replaced single `shakeTimer`/`shakeIntensity` with a `Shake` object and `array[4, Shake]`. `triggerShake` finds a free slot (or replaces the weakest). `updateShake` sums all active shakes additively with per-slot frequency offsets to avoid correlated motion.

**game.nim** - Three new shake presets:
- **Landing shake**: intensity scales with fall velocity (up to 3px, 150ms), only triggers above a 0.4 threshold
- **Death shake**: tuned from 4px/300ms to 6px/400ms, now includes a red flash overlay (180,30,30 for 180ms)
- **Button rumble**: 1.5px/120ms on button activation edge

**Tests** - Updated `test_camera.nim` and `test_screen_effects.nim` to use the new `shakes[0]` array access. Added tests for multi-slot occupancy and additive magnitude. All 30 tests pass.
```

### Agent Stdout Tail
```text
city (up to 3px, 150ms), only triggers above a 0.4 threshold\n- **Death shake**: tuned from 4px/300ms to 6px/400ms, now includes a red flash overlay (180,30,30 for 180ms)\n- **Button rumble**: 1.5px/120ms on button activation edge\n\n**Tests** - Updated `test_camera.nim` and `test_screen_effects.nim` to use the new `shakes[0]` array access. Added tests for multi-slot occupancy and additive magnitude. All 30 tests pass.","stop_reason":"end_turn","session_id":"3576cf5c-af10-4983-b401-04f77d58a0f0","total_cost_usd":1.50947975,"usage":{"input_tokens":40,"cache_creation_input_tokens":58389,"cache_read_input_tokens":1697197,"output_tokens":11830,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":58389,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":40,"outputTokens":11830,"cacheReadInputTokens":1697197,"cacheCreationInputTokens":58389,"webSearchRequests":0,"costUSD":1.50947975,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"3b18a133-2b62-420d-b53c-e00c32167dbc"}
```
