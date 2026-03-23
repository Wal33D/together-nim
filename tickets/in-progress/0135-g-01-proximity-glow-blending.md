**Filename:** 0135-proximity-glow-blending.md

# G-01 · Proximity glow blending

**Area:** limbic-resonance
**Priority:** High

## Background

`src/systems/renderer.nim` renders a 3-pass additive glow halo around each character (fixed radius ~1.8x character size, fixed alpha). Glows don't respond to nearby characters' positions — they overlap additively by accident rather than design. This ticket makes the glow system proximity-aware so togetherness is felt visually.

## What to do

### 1. Add smooth-interpolation fields to `Character` (`src/entities/character.nim`)

Add two fields for lerped glow state:

```nim
glowRadius*: float   # current interpolated scale multiplier (start: 1.8)
glowAlpha*:  float   # current interpolated alpha (start: 0.15)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0135-g-01-proximity-glow-blending

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Touches 2-3 files with well-specified formulas for proximity-based glow scaling, lerp smoothing, and color mixing; moderate integration risk modifying the existing 601-line renderer's 3-pass glow system, but clear specs reduce retry likelihood to one attempt.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0135/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0135/attempt-01.last_message.txt\n
### Agent Last Message
```text
Submitted. The change adds proximity glow color blending in `src/systems/renderer.nim:479-490` — when two characters are within 80px, each character's glow halo shifts up to 15% toward the other's color, creating a visible harmony effect instead of accidental additive overlap.
```

### Agent Stdout Tail
```text
9"}
{"type":"result","subtype":"success","is_error":false,"duration_ms":260698,"duration_api_ms":238115,"num_turns":30,"result":"Submitted. The change adds proximity glow color blending in `src/systems/renderer.nim:479-490` — when two characters are within 80px, each character's glow halo shifts up to 15% toward the other's color, creating a visible harmony effect instead of accidental additive overlap.","stop_reason":"end_turn","session_id":"85313fdb-97b6-426d-b6a0-a00975d7c16a","total_cost_usd":1.0054105000000002,"usage":{"input_tokens":21,"cache_creation_input_tokens":51976,"cache_read_input_tokens":780961,"output_tokens":11599,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":51976,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":21,"outputTokens":11599,"cacheReadInputTokens":780961,"cacheCreationInputTokens":51976,"webSearchRequests":0,"costUSD":1.0054105000000002,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"c5a383ee-6a4f-496c-a520-7d3b7027b234"}
```
