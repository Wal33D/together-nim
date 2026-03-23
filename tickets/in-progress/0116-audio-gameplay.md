---
id: "0116"
title: "Remove dead FRICTION and AIR_RESISTANCE constants"
filename: "0116-remove-dead-friction-constants.md"
status: ready
priority: low
area: audio-gameplay
---

**Area:** audio-gameplay

## Context

`src/constants.nim` still exports `FRICTION = 0.85` and `AIR_RESISTANCE = 0.95` from the old friction-based horizontal movement model. The D-03 acceleration rewrite replaced these with `GroundAccelTime`, `GroundDecelTime`, and `AirControlFactor`. A grep across `src/` confirms `FRICTION` and `AIR_RESISTANCE` are defined but never referenced.

## What to do

- In `src/constants.nim`, delete the two lines:
  ```nim
  const FRICTION* = 0.85
  const AIR_RESISTANCE* = 0.95

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0116-audio-gameplay

## Prediction
- predicted_difficulty: trivial
- predicted_duration_minutes: 3
- reasoning: Deleting two unused constant lines from a single file with no downstream references — a straightforward removal with zero integration risk.

## Prediction
- predicted_difficulty: trivial
- predicted_duration_minutes: 3
- reasoning: Deleting two unused constant lines from a single file with no downstream references — a straightforward removal with zero integration risk.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0116/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0116/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Removed the two unused constants (`FRICTION` and `AIR_RESISTANCE`) from `src/constants.nim` and submitted the PR for merge.
```

### Agent Stdout Tail
```text
ilable"},"context_management":null},"parent_tool_use_id":null,"session_id":"1f944e51-0241-43e6-a2de-15cd4ab6e653","uuid":"9a934c1c-ad97-45ba-b835-00a120dcac9c"}
{"type":"result","subtype":"success","is_error":false,"duration_ms":28117,"duration_api_ms":27915,"num_turns":8,"result":"Done. Removed the two unused constants (`FRICTION` and `AIR_RESISTANCE`) from `src/constants.nim` and submitted the PR for merge.","stop_reason":"end_turn","session_id":"1f944e51-0241-43e6-a2de-15cd4ab6e653","total_cost_usd":0.17041699999999999,"usage":{"input_tokens":9,"cache_creation_input_tokens":14290,"cache_read_input_tokens":113819,"output_tokens":966,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":14290,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":9,"outputTokens":966,"cacheReadInputTokens":113819,"cacheCreationInputTokens":14290,"webSearchRequests":0,"costUSD":0.17041699999999999,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"629656cc-c34a-4edb-adee-3ad562374747"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 14s

**Review Reasoning:** The diff matches the ticket exactly — two dead constant lines removed, nothing else touched. Clean and correct.
Approved. The change is a precise, minimal removal of exactly the two constants specified in the ticket, with no unrelated modifications.
