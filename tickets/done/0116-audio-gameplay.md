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

## Merge Queue Success
- Summary: Removed dead FRICTION and AIR_RESISTANCE constants from src/constants.nim. These were leftover from the old friction-based movement model and are unused after the D-03 acceleration rewrite.\n
### Quality Check Output
```text
Suite] character stacking and riding
  [OK] rider follows base character horizontally
  [OK] three-character stack moves together
  [OK] jumping clears riding relationship
  [OK] side-by-side characters do not ride
--- tests/test_placeholder.nim ---

[Suite] together placeholder
  [OK] project compiles
--- tests/test_save.nim ---

[Suite] save system
  [OK] defaultSave returns expected defaults
  [OK] loadSave returns defaults when no file exists
  [OK] writeSave and loadSave round-trip all fields
  [OK] writeSave and loadSave round-trip fullscreen false
  [OK] saveFullscreen persists fullscreen preference
  [OK] saveVsync persists vsync preference
  [OK] saveWindowPreset persists window preset
  [OK] migration from old save without windowPreset
  [OK] migration preserves preset 0 when fullscreen is true
  [OK] loadSave handles corrupted file gracefully
--- tests/test_screen_effects.nim ---

[Suite] screenEffects
  [OK] initScreenEffects starts with no flash and vignette on
  [OK] triggerFlash activates the flash overlay
  [OK] flash alpha decays over time
  [OK] flash deactivates after duration expires
  [OK] flash uses the specified color
  [OK] flash alpha at midpoint
  [OK] triggerShake delegates to camera
  [OK] triggerShake produces offsets after camera update
  [OK] vignette is active by default
  [OK] vignette can be toggled off
--- tests/test_scripted_moments.nim ---

[Suite] scripted moments
  [OK] level 7: button press triggers celebration bounce
  [OK] level 7: moment does not re-trigger
  [OK] level 7: airborne characters do not bounce
  [OK] level 13: all at exit triggers special narration
  [OK] level 13: does not trigger if not all at exit
  [OK] level 19: Pip near others triggers reunion narration
  [OK] level 19: Pip far from others does not trigger
  [OK] level 30: all at exit triggers finale
  [OK] startGame clears triggered moments
  [OK] loadLevel resets finale state

$ make integration-test
No integration tests found in tests/integration_*.nim
```

## Metrics
- wall_time_seconds: 466
- coding_wall_seconds: 28
- test_wall_seconds: 21
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 46756

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: underestimated
- brief_summary: Predicted trivial, actual was easy with 1 attempt(s) in 7m46s.
