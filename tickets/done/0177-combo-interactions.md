---
id: "0177"
title: "Cara-Luca wall-float relay combo"
priority: medium
status: open
area: combo-interactions
depends: ["0175"]
---

**Area:** combo-interactions
**Depends:** 0175

## Summary

When Cara wall-slides and Luca is directly below her within 60 px horizontally, Luca's float ability slows Cara's wall-slide descent to half speed. A faint animated connection line and boosted glow provide visual feedback.

## What to do

### Physics (`src/systems/physics.nim`)

- Detect relay condition each frame (no jump input required — this is a continuous passive effect):
  - Cara is in wall-slide state: touching a wall and falling (`vy > 0`, capped at 120 px/s).
  - Luca's `x` position is within 60 px horizontally of Cara's `x`.
  - Luca is at any `y` below Cara (`luca.y > cara.y`).
- While the relay is active, cap Cara's wall-slide `vy` at `60` px/s instead of `120` px/s. Add `WallFloatRelaySpeedCap = 60.0` to `src/constants.nim`.
- Break the link and restore the normal cap when Cara leaves the wall or Luca moves > 60 px out of horizontal alignment. Use **bumpy**/**vmath** for the distance check.

### Visual feedback (`src/systems/renderer.nim`)

- **Glow boost:** While link is active, multiply Luca's glow alpha by `1.5`. Both characters' glows pulse in sync using a shared sine phase (`sin(game.elapsedTime * TwoPi / 3.0)`).
- **Connection line:** Render a 2 px wide line from Luca's position to Cara's position:
  - Color: blend of Luca's yellow (`#FFD166`) and Cara's teal (`#06D6A0`), alpha 0.40
  - Gentle horizontal wave: add `sin(game.elapsedTime * TwoPi / 3.0) * 2.0` px offset to X at the midpoint (approximate as a quadratic bezier or two-segment polyline)
  - Render after all character sprites, before UI layer

## Constants to add in `src/constants.nim`

```nim
const
  WallFloatRelaySpeedCap   = 60.0   # px/s — slowed wall-slide cap during relay
  WallFloatRelayMaxHorizDist = 60.0 # px — horizontal alignment window

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0177-combo-interactions

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Three-file change (physics, constants, renderer) with straightforward proximity detection and a moderately involved connection-line renderer; all logic is conditional caps and sine-wave visuals with no architectural risk, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0177/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0177/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented across 4 files:

- **`src/constants.nim`**: Added `WallFloatRelaySpeedCap = 60.0` and `WallFloatRelayMaxHorizDist = 60.0`
- **`src/entities/character.nim`**: Added `wallFloatRelayActive` and `wallFloatRelayPartner` fields to track relay state
- **`src/systems/physics.nim`**: Added relay detection pass — when Cara is wall-sliding (`wallTouching`, `vy > 0`) and Luca is below within 60px horizontal distance, Cara's `vy` is capped at 60 px/s instead of 120
- **`src/systems/renderer.nim`**: Glow alpha boosted 1.5x for both characters during relay with shared sine phase; wavy 2px connection line rendered from one character to the other using a quadratic bezier approximation with blended Luca yellow / Cara teal at 40% alpha
```

### Agent Stdout Tail
```text
all-sliding (`wallTouching`, `vy > 0`) and Luca is below within 60px horizontal distance, Cara's `vy` is capped at 60 px/s instead of 120\n- **`src/systems/renderer.nim`**: Glow alpha boosted 1.5x for both characters during relay with shared sine phase; wavy 2px connection line rendered from one character to the other using a quadratic bezier approximation with blended Luca yellow / Cara teal at 40% alpha","stop_reason":"end_turn","session_id":"6c10540a-b620-4be0-b064-aded425beede","total_cost_usd":1.0433985000000001,"usage":{"input_tokens":30,"cache_creation_input_tokens":45624,"cache_read_input_tokens":1155997,"output_tokens":7204,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":45624,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":30,"outputTokens":7204,"cacheReadInputTokens":1155997,"cacheCreationInputTokens":45624,"webSearchRequests":0,"costUSD":1.0433985000000001,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"bd1d036d-2d3c-46fe-9103-7b81a4e7319d"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 137
- Wall Time: 2m0s

## Merge Queue Success
- Summary: Implement Cara-Luca wall-float relay combo: when Cara wall-slides and Luca is below within 60px horizontally, Cara's wall-slide descent is capped at 60 px/s (half normal). Added WallFloatRelaySpeedCap and WallFloatRelayMaxHorizDist constants, physics detection pass, glow boost with synced sine pulse, and wavy connection line rendering.\n
### Quality Check Output
```text
trigger for non-Pip character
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
  [OK] saveMasterVolume persists volume preference
  [OK] saveMasterVolume clamps above 1.0
  [OK] saveMasterVolume clamps below 0.0
  [OK] migration from old save without windowPreset
  [OK] migration from old save without masterVolume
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
- wall_time_seconds: 1270
- coding_wall_seconds: 173
- test_wall_seconds: 21
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 361184

## Post-Analysis
- actual_difficulty: medium
- prediction_accuracy: accurate
- brief_summary: Predicted medium, actual was medium with 1 attempt(s) in 21m10s.
