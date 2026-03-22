---
id: "0088"
title: "Warm resonance flash when full group forms"
filename: "0088-full-group-resonance-flash.md"
area: limbic-resonance
---

**Area:** limbic-resonance

## Goal

Trigger a subtle warm amber screen flash the first time all active characters come within proximity range of each other in a level, marking the emotional peak of the group forming.

## Context

The glow blending block in `src/game.nim` (lines 854–864) already detects `fullGroup: bool` each frame. When `fullGroup` transitions from `false` to `true`, there is currently no distinct audiovisual event — the glow simply warms and expands over ~0.25s. A brief, low-opacity warm flash would give the player a felt moment: "we're all here."

`game.screenEffects.triggerFlash(color, duration)` exists in `src/systems/screenEffects.nim` and is already used for the death flash. The flash fades out over its duration.

`Game.screenEffects` is the receiver.

## What to do

### 1. Add `prevFullGroup` to the `Game` struct

In `src/game.nim`, in the `Game* = object` block, add:

```nim
prevFullGroup*: bool  # tracks fullGroup state for rising-edge detection

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0091-limbic-resonance

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change adding one bool field and ~5 lines of rising-edge detection calling an already-existing triggerFlash API, no integration risk.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0091-limbic-resonance/.scriptorium/logs/0091/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0091-limbic-resonance/.scriptorium/logs/0091/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The change adds:

1. `prevFullGroup*: bool` field to the `Game` object (line 58 of `src/game.nim`)
2. Rising-edge detection after the `fullGroup` computation — when `fullGroup` transitions `false → true`, a warm amber flash `(255, 220, 130)` fires for 0.35s via `screenEffects.triggerFlash` (lines 900–904)

Single file changed, 7 lines added, all tests passing.
```

### Agent Stdout Tail
```text
uration_api_ms":74371,"num_turns":24,"result":"Done. The change adds:\n\n1. `prevFullGroup*: bool` field to the `Game` object (line 58 of `src/game.nim`)\n2. Rising-edge detection after the `fullGroup` computation — when `fullGroup` transitions `false → true`, a warm amber flash `(255, 220, 130)` fires for 0.35s via `screenEffects.triggerFlash` (lines 900–904)\n\nSingle file changed, 7 lines added, all tests passing.","stop_reason":"end_turn","session_id":"08fc01cd-577c-4a73-b7a5-c81a86bf0ead","total_cost_usd":0.43348875,"usage":{"input_tokens":21,"cache_creation_input_tokens":21497,"cache_read_input_tokens":419255,"output_tokens":3576,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":21497,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":21,"outputTokens":3576,"cacheReadInputTokens":419255,"cacheCreationInputTokens":21497,"webSearchRequests":0,"costUSD":0.43348875,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"c2355eaa-94a2-4e87-b704-4ae1d5a571d8"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 37s
