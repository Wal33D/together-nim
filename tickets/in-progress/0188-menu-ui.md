---
id: "0188"
title: "Fall stretch proportional to falling speed"
filename: "0188-fall-stretch-proportional.md"
area: menu-ui
---

**Area:** menu-ui

## Context

`src/entities/character.nim` applies squash/stretch in idle and landing contexts, but does not dynamically stretch the character during free-fall. The spec requires: while `vy > 200 px/s` (falling), gradually stretch to `squashX = 0.9`, `squashY = 1.15` (at terminal velocity), proportional to speed.

## Task

In `src/entities/character.nim`, in `updateAnimation()`:

1. Add a `isFallingFast` branch: if the character is **not grounded** and `vy > 200.0`:
   ```nim
   let fallRatio = clamp((vy - 200.0) / (TerminalVelocity - 200.0), 0.0, 1.0)
   let targetX = lerp(1.0, 0.9, fallRatio)
   let targetY = lerp(1.0, 1.15, fallRatio)
   squashX = lerp(squashX, targetX, min(1.0, 6.0 * dt))
   squashY = lerp(squashY, targetY, min(1.0, 6.0 * dt))

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0188-menu-ui

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change in character.nim with explicitly provided logic (~6 lines), existing squashX/squashY fields and lerp/clamp utilities, minimal integration risk.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0188/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0188/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The fall stretch in `updateAnimation()` now smoothly interpolates `squashX` toward 0.9 and `squashY` toward 1.15 proportional to fall speed (above 200 px/s), using a lerp factor of `min(1.0, 6.0 * dt)` for gradual visual transition instead of direct offsets.
```

### Agent Stdout Tail
```text
d":"ca576474-68c1-4472-b16e-9055814a3268"}
{"type":"result","subtype":"success","is_error":false,"duration_ms":53972,"duration_api_ms":53579,"num_turns":13,"result":"Done. The fall stretch in `updateAnimation()` now smoothly interpolates `squashX` toward 0.9 and `squashY` toward 1.15 proportional to fall speed (above 200 px/s), using a lerp factor of `min(1.0, 6.0 * dt)` for gradual visual transition instead of direct offsets.","stop_reason":"end_turn","session_id":"82e9bf8a-60bb-4e2c-b91d-0ea1cc034265","total_cost_usd":0.316471,"usage":{"input_tokens":13,"cache_creation_input_tokens":19002,"cache_read_input_tokens":257587,"output_tokens":2754,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":19002,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":13,"outputTokens":2754,"cacheReadInputTokens":257587,"cacheCreationInputTokens":19002,"webSearchRequests":0,"costUSD":0.316471,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"56cddaca-1b0d-483a-a538-f7d815b871e4"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 34s

**Review Reasoning:** The diff is straightforward. Let me verify the math against the spec:

- `fallRatio = clamp((c.vy - 200.0) / (MAX_FALL_SPEED - 200.0), 0.0, 1.0)` — matches spec (`MAX_FALL_SPEED` is the codebase name for `TerminalVelocity`, already used in the pre-existing code)
- `targetX = 1.0 + (0.9 - 1.0) * fallRatio` = `lerp(1.0, 0.9, fallRatio)` ✓
- `targetY = 1.0 + (1.15 - 1.0) * fallRatio` = `lerp(1.0, 1.15, fallRatio)` ✓
- `c.squashX = c.squashX + (targetX - c.squashX) * t` = `lerp(squashX, targetX, t)` ✓
- `t = min(1.0, 6.0 * dt)` ✓

The old code applied direct offsets (`squashX -= 0.10 * fallT`) every frame which would accumulate incorrectly. The new code smoothly lerps toward target values each frame — exactly what the spec requires. Change is minimal and correct.
Approved. The implementation correctly replaces the accumulating direct-offset approach with the spec's smooth lerp-to-target pattern, all math checks out.
