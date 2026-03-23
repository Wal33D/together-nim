**Filename:** 0125-isolation-timer-loneliness-glow-pulse.md
**Area:** limbic-resonance
**Priority:** high

## Isolation timer and loneliness glow pulse

### What exists

Characters track `glowScale` and `glowAlpha`, which lerp toward dim
values when alone (`minDistToNearest > ProximityGlowRange`). There is no
temporal dimension: the glow looks the same whether a character has been
alone for 0.1 s or 10 s.

### What to do

**`src/entities/character.nim`**

Add one field to `Character`:

```nim
isolationTimer*: float   # seconds without any neighbour within 200 px; resets on contact

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0125-limbic-resonance

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Adds one field to Character and a simple timer increment/reset in the existing proximity update loop, plus a sine-pulse modulation in the renderer — all building on well-established patterns already in the codebase.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0125/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0125/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented:

- **`src/entities/character.nim`**: Added `isolationTimer*: float` field, initialized to 0.0
- **`src/game.nim`**: In the proximity glow loop, the timer increments by `scaledDt` when `minDists[i] > ProximityFar` (200px) and resets to 0.0 when a neighbour is within range
- **`src/systems/renderer.nim`**: Added a loneliness pulse — a faster sine (1.5s period) whose amplitude grows at 0.008/s up to a cap of 0.08, layered on top of the existing 3s breathing pulse
- **`tests/test_game.nim`**: Two new tests verifying the timer increments when characters are far apart and resets when they come together
```

### Agent Stdout Tail
```text
minDists[i] > ProximityFar` (200px) and resets to 0.0 when a neighbour is within range\n- **`src/systems/renderer.nim`**: Added a loneliness pulse — a faster sine (1.5s period) whose amplitude grows at 0.008/s up to a cap of 0.08, layered on top of the existing 3s breathing pulse\n- **`tests/test_game.nim`**: Two new tests verifying the timer increments when characters are far apart and resets when they come together","stop_reason":"end_turn","session_id":"d781ee18-fdb4-4c65-9551-6acee199b40c","total_cost_usd":1.01533825,"usage":{"input_tokens":2033,"cache_creation_input_tokens":53137,"cache_read_input_tokens":985284,"output_tokens":7217,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":53137,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":2033,"outputTokens":7217,"cacheReadInputTokens":985284,"cacheCreationInputTokens":53137,"webSearchRequests":0,"costUSD":1.01533825,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"04b3e903-93e2-46bb-9666-0cf1b40305b1"}
```

## Review
**Review:** approved with warnings
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 42s

**Warnings:** Implementation is correct and complete. All ticket requirements are met: `isolationTimer` field added to `Character`, timer increments/resets in the proximity loop, loneliness pulse in the renderer grows with isolation duration (0.008/s, capped at 0.08) at a 1.5s period layered over the existing 3s pulse, and both required tests pass.

One issue: `together_save.json` was committed to the repo. This is a generated save file and should be added to `.gitignore` rather than tracked in source control. It may cause noise in git status for other developers and could diverge across machines.

**Review Reasoning:** Let me examine the diff carefully before submitting.

The implementation covers all ticket requirements:

- **`character.nim`**: `isolationTimer*: float` added and initialized to `0.0` ✓
- **`game.nim`**: Timer increments by `scaledDt` when `minDists[i] > ProximityFar` (200px), resets to `0.0` on contact ✓
- **`renderer.nim`**: Loneliness pulse with `lonelinessAmp = min(0.08, ch.isolationTimer * 0.008)` (grows at 0.008/s, capped at 0.08) and 1.5s period sine layered on existing 3s pulse ✓
- **`tests/test_game.nim`**: Two tests — timer increments when far, resets when close ✓

One issue: `together_save.json` was committed — this is a game save artifact from running the game during development and should not be in source control. It should be added to `.gitignore` instead.
Approved with a warning about `together_save.json` being committed — it's a generated save file that should be in `.gitignore`. The core implementation is correct and complete.

## Merge Queue Success
- Summary: Add isolationTimer field to Character that tracks seconds without any neighbour within 200px. The timer increments in the proximity update loop and resets on contact. The renderer modulates the glow with a loneliness sine pulse whose amplitude grows with isolation duration (capped at 0.08), giving isolated characters a subtle visual restlessness. Includes two new tests verifying timer increment and reset behavior.\n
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
- wall_time_seconds: 1213
- coding_wall_seconds: 175
- test_wall_seconds: 20
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 372864

## Post-Analysis
- actual_difficulty: medium
- prediction_accuracy: underestimated
- brief_summary: Predicted easy, actual was medium with 1 attempt(s) in 20m13s.
