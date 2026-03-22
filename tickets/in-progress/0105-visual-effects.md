---
id: "0105"
title: "Map backdrop scenes to act structure"
filename: "0105-backdrop-scene-act-mapping.md"
---

**Area:** visual-effects
**Depends:** 0104

## Goal

`levelBackdropScene` currently maps only levels 1–10 to distinct scenes; levels 11–30 all return `nightSky`. Fix this so each act gets its intended backdrop, consistent with the 5-act story structure.

## What to do

In `src/systems/backdrop.nim`, replace the body of `levelBackdropScene` with act-based dispatch using `actForLevel`:

```nim
proc levelBackdropScene*(levelId: int): BackdropScene =
  case actForLevel(levelId)
  of 1: dawnMeadow
  of 2: riverValley
  of 3: stoneRuins
  of 4: nightSky
  else: aetherPlane   # Act 5 — Transcendence

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0105-visual-effects

## Prediction
- predicted_difficulty: trivial
- predicted_duration_minutes: 4
- reasoning: Single-function body replacement in one file with the exact code provided in the ticket; no integration risk, no tests needed beyond a quick compile check.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0105-visual-effects/.scriptorium/logs/0105/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0105-visual-effects/.scriptorium/logs/0105/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The single change in `src/systems/backdrop.nim:134` switches `levelBackdropScene` from a hardcoded level-range case to act-based dispatch via `actForLevel`, mapping acts 1–5 to dawnMeadow, riverValley, stoneRuins, nightSky, and aetherPlane respectively. This fixes levels 11–30 which previously all fell through to `nightSky`.
```

### Agent Stdout Tail
```text
lse,"duration_ms":42009,"duration_api_ms":41626,"num_turns":9,"result":"Done. The single change in `src/systems/backdrop.nim:134` switches `levelBackdropScene` from a hardcoded level-range case to act-based dispatch via `actForLevel`, mapping acts 1–5 to dawnMeadow, riverValley, stoneRuins, nightSky, and aetherPlane respectively. This fixes levels 11–30 which previously all fell through to `nightSky`.","stop_reason":"end_turn","session_id":"fe09d325-9674-44c8-b2bb-06d3e530ebb9","total_cost_usd":0.24201399999999998,"usage":{"input_tokens":10,"cache_creation_input_tokens":19708,"cache_read_input_tokens":163528,"output_tokens":1481,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":19708,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":10,"outputTokens":1481,"cacheReadInputTokens":163528,"cacheCreationInputTokens":19708,"webSearchRequests":0,"costUSD":0.24201399999999998,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"5cf15931-1ce7-4b4e-8b7f-ad655cc3b45d"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 19s
