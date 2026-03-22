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

## Merge Queue Failure
- Summary: Replace level-based case dispatch in levelBackdropScene with act-based dispatch using actForLevel, so all 30 levels map to the correct backdrop scene per the 5-act structure.\n- Failed gate: make test\n
### Merge Output
```text
Merge made by the 'ort' strategy.
 src/game.nim         |  10 ++++
 src/systems/save.nim |  13 +++++
 src/systems/ui.nim   | 150 ++++++++++++++++++++++++++++++---------------------
 src/together.nim     |   4 ++
 together_save.json   |   1 -
 5 files changed, 117 insertions(+), 61 deletions(-)
 delete mode 100644 together_save.json
```

### Quality Check Output
```text
[OK] respawning characters are skipped in collision

[Suite] character stacking and riding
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
make: *** [test] Error 1
```

## Metrics
- wall_time_seconds: 188
- coding_wall_seconds: 42
- test_wall_seconds: 0
- attempt_count: 1
- outcome: reopened
- failure_reason: test_failure
- model: claude-opus-4-6
- stdout_bytes: 83616

## Post-Analysis
- actual_difficulty: hard
- prediction_accuracy: underestimated
- brief_summary: Predicted trivial, actual was hard with 1 attempt(s) in 3m8s.

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-function body replacement in one file with exact code provided, but the merge queue failure on `make test` indicates a subtle integration issue (likely a missing import of `actForLevel` or enum value mismatch after merging upstream changes), requiring a second quick pass to diagnose and fix.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0105-visual-effects/.scriptorium/logs/0105/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0105-visual-effects/.scriptorium/logs/0105/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Two changes:

1. **`src/systems/backdrop.nim:134`** — replaced the hardcoded level-range `case` with act-based dispatch via `actForLevel`, mapping acts 1–5 to dawnMeadow, riverValley, stoneRuins, nightSky, and aetherPlane.

2. **`tests/test_backdrop.nim`** — updated test level numbers to match the act boundaries (1-6, 7-12, 13-18, 19-24, 25-30). This was the cause of the previous merge queue failure — the old tests used level numbers from the hardcoded ranges that no longer applied after switching to act-based dispatch.
```

### Agent Stdout Tail
```text
actForLevel`, mapping acts 1–5 to dawnMeadow, riverValley, stoneRuins, nightSky, and aetherPlane.\n\n2. **`tests/test_backdrop.nim`** — updated test level numbers to match the act boundaries (1-6, 7-12, 13-18, 19-24, 25-30). This was the cause of the previous merge queue failure — the old tests used level numbers from the hardcoded ranges that no longer applied after switching to act-based dispatch.","stop_reason":"end_turn","session_id":"cd87ec38-5495-4388-ba97-55c45011bfb1","total_cost_usd":0.36684549999999994,"usage":{"input_tokens":11,"cache_creation_input_tokens":27676,"cache_read_input_tokens":219431,"output_tokens":3364,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":27676,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":11,"outputTokens":3364,"cacheReadInputTokens":219431,"cacheCreationInputTokens":27676,"webSearchRequests":0,"costUSD":0.36684549999999994,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"b2404cc2-2ba2-46f0-87b6-eef3ae9340e3"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 19s

## Merge Queue Success
- Summary: Replace level-based case dispatch in levelBackdropScene with act-based dispatch using actForLevel, and update tests to match the new 6-levels-per-act boundaries. Previous attempt failed because tests still used old hardcoded level ranges.\n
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
- wall_time_seconds: 96
- coding_wall_seconds: 69
- test_wall_seconds: 1
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 132256

## Post-Analysis
- actual_difficulty: trivial
- prediction_accuracy: accurate
- brief_summary: Predicted trivial, actual was trivial with 1 attempt(s) in 1m36s.
