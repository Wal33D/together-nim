---
id: "0121"
title: "Stagger idle fidget start times by character"
filename: "0121-idle-fidget-stagger.md"
area: emotional-expression
priority: medium
status: open
---

**Area:** emotional-expression

## Context

`idleFidgetTimer` exists on `Character` and is used as a phase offset in
`updateAnimation()` (`fidgetTime = idleTimer - 2.0 + idleFidgetTimer`), but
`newCharacter` always initialises it to `0.0`, so every character enters their
fidget phase at exactly the same moment.

## Task

In `newCharacter` (`src/entities/character.nim`), set `idleFidgetTimer` from
`colorIndex` **after** the `case id` block (where `colorIndex` is assigned):

```nim
result.idleFidgetTimer = float(result.colorIndex) * 0.5

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0121-emotional-expression

## Prediction
- predicted_difficulty: trivial
- predicted_duration_minutes: 4
- reasoning: Single-line initialization change in newCharacter() in one file, setting idleFidgetTimer from colorIndex — no logic complexity, no integration risk.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0121/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0121/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The single-line change at `src/entities/character.nim:122` sets `idleFidgetTimer = colorIndex * 0.5` after the `case id` block, giving each character a unique phase offset for their idle fidgets.
```

### Agent Stdout Tail
```text
null,"session_id":"45a528c4-1e33-4694-9b69-2d8727548b56","uuid":"16ebea2b-a408-4e31-8560-6d13467e54a2"}
{"type":"result","subtype":"success","is_error":false,"duration_ms":39273,"duration_api_ms":39056,"num_turns":10,"result":"Done. The single-line change at `src/entities/character.nim:122` sets `idleFidgetTimer = colorIndex * 0.5` after the `case id` block, giving each character a unique phase offset for their idle fidgets.","stop_reason":"end_turn","session_id":"45a528c4-1e33-4694-9b69-2d8727548b56","total_cost_usd":0.2297675,"usage":{"input_tokens":11,"cache_creation_input_tokens":16898,"cache_read_input_tokens":173850,"output_tokens":1487,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":16898,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":11,"outputTokens":1487,"cacheReadInputTokens":173850,"cacheCreationInputTokens":16898,"webSearchRequests":0,"costUSD":0.2297675,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"5a2717ac-382a-4eee-b911-6d5db3aa5cb4"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 20s

**Review Reasoning:** The diff is clean and exactly matches the ticket spec:

- Line added **after** the `case id` block (correct placement, at procedure body indentation)
- Expression `float(result.colorIndex) * 0.5` matches the spec verbatim
- Single-line change, no unrelated modifications
Approved. The implementation is a precise, minimal one-liner placed correctly after the `case id` block, matching the ticket spec exactly.

## Merge Queue Success
- Summary: Set idleFidgetTimer from colorIndex * 0.5 after the case block in newCharacter, so each character's idle fidget phase is staggered instead of starting simultaneously.\n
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
- wall_time_seconds: 457
- coding_wall_seconds: 39
- test_wall_seconds: 20
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 68449

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: underestimated
- brief_summary: Predicted trivial, actual was easy with 1 attempt(s) in 7m37s.
