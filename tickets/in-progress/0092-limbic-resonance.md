---
id: "0089"
title: "Extend connection line fade to glow proximity range"
filename: "0089-connection-line-fade-range.md"
area: limbic-resonance
---

**Area:** limbic-resonance

## Goal

Extend the connection line visual from its current hard cutoff at `ProximityNear` (80px) to a soft fade beginning at `ProximityGlowRange` (120px), so the visual proximity system feels continuous rather than abrupt.

## Context

In `src/systems/renderer.nim` (lines 256–282), connection lines between nearby characters are drawn only when `dist < ProximityNear` (80px):

```nim
if dist < ProximityNear:
  let fade = uint8(15.0 + 5.0 * (1.0 - dist / ProximityNear))
  renderConnectionLine(...)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0092-limbic-resonance

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change in renderer.nim extending a distance threshold and adjusting a fade formula — straightforward math modification with no cross-module integration.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0092-limbic-resonance/.scriptorium/logs/0092/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0092-limbic-resonance/.scriptorium/logs/0092/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Two changes made:

1. **`src/game.nim:72`** — Exported `ProximityGlowRange` so the renderer can reference it.
2. **`src/systems/renderer.nim:273–282`** — Changed the distance threshold from `ProximityNear` (80px) to `ProximityGlowRange` (120px) and split the fade into two ranges:
   - **0–80px**: original formula (`15 + 5 * (1 - dist/80)`) giving alpha 20→15
   - **80–120px**: linear tail (`15 * (1 - (dist-80)/40)`) fading alpha 15→0
```

### Agent Stdout Tail
```text
� Exported `ProximityGlowRange` so the renderer can reference it.\n2. **`src/systems/renderer.nim:273–282`** — Changed the distance threshold from `ProximityNear` (80px) to `ProximityGlowRange` (120px) and split the fade into two ranges:\n   - **0–80px**: original formula (`15 + 5 * (1 - dist/80)`) giving alpha 20→15\n   - **80–120px**: linear tail (`15 * (1 - (dist-80)/40)`) fading alpha 15→0","stop_reason":"end_turn","session_id":"ac1dd3b4-714f-492e-9f19-40952d63159d","total_cost_usd":0.27803874999999995,"usage":{"input_tokens":12,"cache_creation_input_tokens":16369,"cache_read_input_tokens":186945,"output_tokens":3288,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":16369,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":12,"outputTokens":3288,"cacheReadInputTokens":186945,"cacheCreationInputTokens":16369,"webSearchRequests":0,"costUSD":0.27803874999999995,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"31833fc6-e23b-41f5-b475-f49693d5d6cc"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 38s
