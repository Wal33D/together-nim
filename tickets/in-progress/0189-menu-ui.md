---
id: "0189"
title: "Movement lean direction reversal overshoot"
filename: "0189-movement-lean-reversal-overshoot.md"
area: menu-ui
---

**Area:** menu-ui

## Context

`src/entities/character.nim` lerps `rotation` toward a lean direction when moving (lines 211–214), but there is no overshoot on direction reversal. The spec requires: when the character flips direction, the lean briefly overshoots to `−1°` (opposite to new direction) before settling to upright `0°` over 0.1 s.

## Task

In `src/entities/character.nim`:

1. Add a `prevFacingDir*: int` field (or track `prevMoving: bool` + `prevDir: int`) to detect the frame when direction flips.

2. In `updateAnimation()`, detect direction reversal: `facingDir != prevFacingDir` while both are non-zero (actively running).

3. On reversal, set `leanOvershooting = true` and target `rotation = -1.0 * float(newFacingDir)` (a small lean opposite to the new direction) at high lerp speed (`20.0 * dt`). After rotation crosses `−0.5°`, switch target to `0°` and settle at normal rate (`10.0 * dt`). Use a simple flag + timer rather than a full tween.

   Approximate implementation:
   ```nim
   if dirReversed:
     reversalTimer = 0.10  # seconds to overshoot + settle
   if reversalTimer > 0:
     reversalTimer -= dt
     rotation = lerp(rotation, -0.5 * float(facingDir), 20.0 * dt)
   else:
     rotation = lerp(rotation, targetLean, 10.0 * dt)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0189-menu-ui

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change in character.nim adding a prev-direction field and a simple flag+timer overshoot lerp, with the approximate implementation already provided in the ticket.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0189/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0189/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The fix is a single-line change in `src/entities/character.nim:244` — during the `leanOvershootTimer` window, the lerp speed is now 20.0 (up from 10.0), giving a snappier recoil when the character reverses direction. The existing overshoot detection, timer, and opposite-lean target were already correct.
```

### Agent Stdout Tail
```text
uccess","is_error":false,"duration_ms":143701,"duration_api_ms":143350,"num_turns":10,"result":"Done. The fix is a single-line change in `src/entities/character.nim:244` — during the `leanOvershootTimer` window, the lerp speed is now 20.0 (up from 10.0), giving a snappier recoil when the character reverses direction. The existing overshoot detection, timer, and opposite-lean target were already correct.","stop_reason":"end_turn","session_id":"20f20539-4fc6-4b25-a972-7c2e9e6e396f","total_cost_usd":0.40432925000000003,"usage":{"input_tokens":11,"cache_creation_input_tokens":22021,"cache_read_input_tokens":210436,"output_tokens":6457,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":22021,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":11,"outputTokens":6457,"cacheReadInputTokens":210436,"cacheCreationInputTokens":22021,"webSearchRequests":0,"costUSD":0.40432925000000003,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"7d36463d-59eb-469f-a318-7566f47a8e87"}
```
