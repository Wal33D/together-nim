---
id: "0118"
title: "Assert moving platforms present in Act 3–5 levels"
filename: "0118-moving-platforms-in-acts-3-5.md"
status: ready
priority: low
area: audio-gameplay
---

**Area:** audio-gameplay

## Context

The D-04 area note says moving platforms are "introduced in Act 3, levels 13+." There is no automated assertion that levels 13, 14, and 15 each contain at least one moving platform — making it easy for an edit to accidentally strip them. The existing physics tests cover platform *behaviour*; this ticket covers level *data* correctness.

## What to do

In `tests/test_level.nim` (create the file if it does not exist, adding `--path:"../src"` to `tests/config.nims` if not already present), add a suite `"level moving platform presence"`:

```nim
import unittest
import "../src/systems/levels"

suite "level moving platform presence":
  test "level 13 has at least one moving platform":
    check level13.movingPlatforms.len >= 1

  test "level 14 has at least one moving platform":
    check level14.movingPlatforms.len >= 1

  test "level 15 has at least one moving platform":
    check level15.movingPlatforms.len >= 1

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0118-audio-gameplay

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single test file creation with straightforward assertions checking level data fields, minimal integration risk since it only reads existing level definitions.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0118/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0118/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Added a new `"level moving platform presence"` suite with 3 tests to `tests/test_level.nim`, each asserting that levels 13–15 have at least one moving platform. All tests compile and pass.
```

### Agent Stdout Tail
```text
:null,"session_id":"3a5f94cb-decd-4e5c-9d97-b1a145247064","uuid":"688882ba-ea4a-425b-9954-e320bb96849f"}
{"type":"result","subtype":"success","is_error":false,"duration_ms":45698,"duration_api_ms":44428,"num_turns":13,"result":"Done. Added a new `\"level moving platform presence\"` suite with 3 tests to `tests/test_level.nim`, each asserting that levels 13–15 have at least one moving platform. All tests compile and pass.","stop_reason":"end_turn","session_id":"3a5f94cb-decd-4e5c-9d97-b1a145247064","total_cost_usd":0.26337825,"usage":{"input_tokens":12,"cache_creation_input_tokens":18661,"cache_read_input_tokens":202974,"output_tokens":1808,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":18661,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":12,"outputTokens":1808,"cacheReadInputTokens":202974,"cacheCreationInputTokens":18661,"webSearchRequests":0,"costUSD":0.26337825,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"b61f26d7-63ca-4c35-86b0-289f5ec3271e"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 20s

**Review Reasoning:** Let me verify the changes before submitting my review.
The implementation matches the ticket requirements exactly. Let me submit the review.
The diff correctly implements the ticket:
- Suite name `"level moving platform presence"` matches exactly
- All three tests use the exact assertions specified: `check levelN.movingPlatforms.len >= 1`
- Added to the existing `tests/test_level.nim` (no new files needed)
- Agent confirmed tests compile and pass
Approved. The implementation is a minimal, correct addition that exactly matches the ticket spec.
