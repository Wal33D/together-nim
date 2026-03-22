---
id: "0088"
title: "F-EX — Proximity-triggered sparkle particles on first contact"
area: emotional-expression
priority: low
status: ready
---

**Area:** emotional-expression

## Goal

When two characters first enter each other's proximity range (the `proximityTarget` field transitions from `-1` to a valid index), emit a small burst of sparkle particles from the midpoint between them. This reinforces the emotional connection moment visually. The existing particle system (`src/systems/particles.nim`, 289 lines, 14 emission types) already supports this.

## What to do

**1. Add a `prevProximityTarget: int` field to `Character`** in `src/entities/character.nim`, initialized to `-1` in `newCharacter`.

**2. In `src/game.nim`**, inside the proximity update loop (after `proximityTarget` is set), detect first contact and emit particles:

```nim
const SparkleCount = 5

# Detect new proximity contact
if game.characters[i].proximityTarget >= 0 and
   game.characters[i].prevProximityTarget < 0:
  # Midpoint between the two characters
  let other = game.characters[game.characters[i].proximityTarget]
  let midX = (characterCenterX(game.characters[i]) + characterCenterX(other)) / 2.0
  let midY = (characterCenterY(game.characters[i]) + characterCenterY(other)) / 2.0
  let sparkColor: Color = (r: 255'u8, g: 240'u8, b: 180'u8)
  for _ in 0 ..< SparkleCount:
    emitSparkle(game.particles, midX, midY, sparkColor)

game.characters[i].prevProximityTarget = game.characters[i].proximityTarget

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0088-detect-new-proximity-contact

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Two-file change with minimal logic — adds one field to Character and a small conditional block in the proximity loop using an already-existing emitSparkle function, with the exact code provided in the ticket.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0088-detect-new-proximity-contact/.scriptorium/logs/0088/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0088-detect-new-proximity-contact/.scriptorium/logs/0088/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes across 3 files:

- **`src/entities/character.nim`** — Added `prevProximityTarget: int` field (initialized to `-1`)
- **`src/systems/particles.nim`** — Added `emitSparkle` proc: single sparkle particle with gentle upward drift and negative gravity
- **`src/game.nim`** — Detection logic after proximity target assignment: when `proximityTarget` transitions from `-1` to a valid index, emits 5 warm sparkle particles at the midpoint between the two characters, then updates `prevProximityTarget`
```

### Agent Stdout Tail
```text
d (initialized to `-1`)\n- **`src/systems/particles.nim`** — Added `emitSparkle` proc: single sparkle particle with gentle upward drift and negative gravity\n- **`src/game.nim`** — Detection logic after proximity target assignment: when `proximityTarget` transitions from `-1` to a valid index, emits 5 warm sparkle particles at the midpoint between the two characters, then updates `prevProximityTarget`","stop_reason":"end_turn","session_id":"c47fab31-cf65-4e5c-b067-4f19e100dc36","total_cost_usd":0.46522775000000005,"usage":{"input_tokens":19,"cache_creation_input_tokens":24179,"cache_read_input_tokens":436728,"output_tokens":3826,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":24179,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":19,"outputTokens":3826,"cacheReadInputTokens":436728,"cacheCreationInputTokens":24179,"webSearchRequests":0,"costUSD":0.46522775000000005,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"946dfb47-a1c0-44e2-876a-eb4c3b48e663"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 42s

## Merge Queue Success
- Summary: Added prevProximityTarget field to Character and sparkle particle emission on first proximity contact. When proximityTarget transitions from -1 to a valid index, 5 warm sparkle particles burst from the midpoint between the two characters. Also added emitSparkle proc to the particle system.\n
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
- wall_time_seconds: 225
- coding_wall_seconds: 82
- test_wall_seconds: 19
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 173131

## Post-Analysis
- actual_difficulty: trivial
- prediction_accuracy: overestimated
- brief_summary: Predicted easy, actual was trivial with 1 attempt(s) in 3m45s.
