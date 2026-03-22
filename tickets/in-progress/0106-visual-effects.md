---
id: "0106"
title: "Fix parallax shape wrapping at screen boundaries"
filename: "0106-parallax-wrapping-fix.md"
---

**Area:** visual-effects

## Goal

`renderMidGroundSilhouettes` and `renderNearGroundDetail` in `src/systems/backdrop.nim` wrap each shape's X position with `mod DEFAULT_WIDTH`, but only draw each shape once. When a shape lands near the right edge of the screen its rect is clipped, and the next copy doesn't appear until it wraps — leaving a visible gap. Fix both procs to render each shape at both `x` and `x - DEFAULT_WIDTH` (or `x + DEFAULT_WIDTH`) so there is always a seamless fill.

## What to do

In `renderMidGroundSilhouettes`, change the draw loop so each shape is drawn at two x-positions to cover the wrap seam:

```nim
drawFilledRect(renderer, cint(x), cint(y), cint(w), cint(h))
drawFilledRect(renderer, cint(x - DEFAULT_WIDTH), cint(y), cint(w), cint(h))

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0106-visual-effects

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change in backdrop.nim adding a duplicate draw call at a wrapped x-offset in two procs — straightforward, minimal logic, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0106-visual-effects/.scriptorium/logs/0106/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0106-visual-effects/.scriptorium/logs/0106/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Added a duplicate `drawFilledRect` call at `x - DEFAULT_WIDTH` in both `renderMidGroundSilhouettes` and `renderNearGroundDetail` to seamlessly tile shapes across the screen edge wrap seam. PR submitted.
```

### Agent Stdout Tail
```text
ssion_id":"688690ec-0b99-4d6c-b078-285145c6af30","uuid":"678adfac-627e-4084-b9a8-c519bee56980"}
{"type":"result","subtype":"success","is_error":false,"duration_ms":31969,"duration_api_ms":31604,"num_turns":8,"result":"Done. Added a duplicate `drawFilledRect` call at `x - DEFAULT_WIDTH` in both `renderMidGroundSilhouettes` and `renderNearGroundDetail` to seamlessly tile shapes across the screen edge wrap seam. PR submitted.","stop_reason":"end_turn","session_id":"688690ec-0b99-4d6c-b078-285145c6af30","total_cost_usd":0.23285075,"usage":{"input_tokens":12,"cache_creation_input_tokens":19475,"cache_read_input_tokens":155244,"output_tokens":1338,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":19475,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":12,"outputTokens":1338,"cacheReadInputTokens":155244,"cacheCreationInputTokens":19475,"webSearchRequests":0,"costUSD":0.23285075,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"f4bc3d29-d5d3-4cdc-8b59-442b88d6ad9e"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 16s
