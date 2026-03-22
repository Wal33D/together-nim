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

## Merge Queue Success
- Summary: Added prevFullGroup bool to Game struct and rising-edge detection in the proximity glow block. When fullGroup transitions from false to true, a warm amber flash (255, 220, 130) fires for 0.35s via the existing screenEffects.triggerFlash API. All existing tests pass.\n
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
- wall_time_seconds: 161
- coding_wall_seconds: 79
- test_wall_seconds: 18
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 163403

## Post-Analysis
- actual_difficulty: trivial
- prediction_accuracy: overestimated
- brief_summary: Predicted easy, actual was trivial with 1 attempt(s) in 2m41s.
