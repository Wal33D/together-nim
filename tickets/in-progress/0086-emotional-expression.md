---
id: "0086"
title: "F-03 — Smooth pupil revert on proximity loss"
area: emotional-expression
priority: medium
status: ready
---

**Area:** emotional-expression

## Problem

When a character's `proximityTarget` transitions from a valid index to `-1` (the other character moves out of 80px range), the pupil offset snaps immediately from tracking the nearby character to the character's facing direction. The F-03 spec requires "smooth revert over 0.3s".

The lean (`proximityLean`) already lerps smoothly. Color brightening already fades naturally as the distance-based factor reaches 0 near the 80px boundary. Only the pupil offset snaps.

## What to do

Add a `pupilOffset: float` field to `Character` in `src/entities/character.nim` (range −1.0 to +1.0). Initialize it to `0.0` in `newCharacter`.

In `src/systems/renderer.nim`, replace the existing binary `pupilOffset: cint` local (computed from `proximityTarget` or `lookDir` or `facingRight`) with a lerp toward the character's `ch.pupilOffset` field:

```nim
let pupilOffset: cint = if ch.pupilOffset >= 0.33: 1 elif ch.pupilOffset <= -0.33: -1 else: 0

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0086-emotional-expression

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 11
- reasoning: Well-scoped 2-file change adding a float field and replacing a binary pupil offset with a lerp, following the same pattern already used by proximityLean — one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0086-emotional-expression/.scriptorium/logs/0086/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0086-emotional-expression/.scriptorium/logs/0086/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Three files changed:

- **`src/entities/character.nim`**: Added `pupilOffset: float` field (range -1..+1), initialized to `0.0`
- **`src/game.nim`**: Lerps `pupilOffset` toward `+1.0`/`-1.0` based on proximity target direction (fast snap at 10x/s), and smoothly reverts to facing direction at ~3.3x/s (~0.3s) when `proximityTarget` becomes `-1`
- **`src/systems/renderer.nim`**: Replaced the binary pupil offset computation with a threshold on `ch.pupilOffset` (>=0.33 → 1, <=-0.33 → -1, else 0)
```

### Agent Stdout Tail
```text
(range -1..+1), initialized to `0.0`\n- **`src/game.nim`**: Lerps `pupilOffset` toward `+1.0`/`-1.0` based on proximity target direction (fast snap at 10x/s), and smoothly reverts to facing direction at ~3.3x/s (~0.3s) when `proximityTarget` becomes `-1`\n- **`src/systems/renderer.nim`**: Replaced the binary pupil offset computation with a threshold on `ch.pupilOffset` (>=0.33 → 1, <=-0.33 → -1, else 0)","stop_reason":"end_turn","session_id":"b92ec315-a52c-4616-9a72-c1a588431c6e","total_cost_usd":0.5650187499999999,"usage":{"input_tokens":18,"cache_creation_input_tokens":32485,"cache_read_input_tokens":509195,"output_tokens":4292,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":32485,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":18,"outputTokens":4292,"cacheReadInputTokens":509195,"cacheCreationInputTokens":32485,"webSearchRequests":0,"costUSD":0.5650187499999999,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"9ab6fed9-595a-4889-beb9-777dfd7ff1b2"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 37s
