**Filename:** 0139-f04b-happy-eye-arcs.md
**Title:** F-04b · Happy eye arcs on level complete
**Area:** emotional-expression
**Depends:** 0138

## Description

During level celebration, replace the normal dot pupils with happy upward-arc eyes to make characters look joyful.

**What to implement:**

1. In `src/entities/character.nim`, confirm `celebrating: bool` is set per-character when level complete fires. No new fields needed.
2. In the eye-rendering section of `src/systems/renderer.nim`, check `character.celebrating`. When true, instead of drawing the white sclera circles + dark pupil dots, draw two small upward-curving arcs (happy eyes). Use **pixie** path drawing (`newPath()`, `arc()` or approximated with a thin upward-curving filled rect).
3. Arc dimensions: roughly 60% of the normal eye width, centered where the eye normally sits. The arc should curve upward (bottom of arc is at eye center, top of arc extends ~2–3px upward).
4. Arcs use the same dark color as the pupils. No sclera drawn when celebrating.
5. Revert to normal eyes when `celebrating` becomes false (level transition clears it).

Use **pixie** (`pixie` library, guzba) for path/arc drawing — already a project dependency for 2D graphics.

**Files:** `src/systems/renderer.nim`, `src/entities/character.nim`

**Testing:** Complete a level with multiple characters. Verify all characters switch to happy upward-arc eyes during the celebration bounce, and revert when the level transitions.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0139-emotional-expression

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 11
- reasoning: Single conditional branch in renderer.nim's eye-drawing section to swap dot pupils for pixie arc paths when celebrating is true; the celebrating field already exists, and arc dimensions are well-specified.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0139/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0139/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The change adds a single conditional branch in the eye-rendering section of `renderer.nim` (line 531). When `ch.celebrating` is true, it draws two small upward-curving parabolic arcs instead of the normal white sclera + dark pupil squares. The arcs are ~60% of eye width, centered on the eye position, curving 2px upward using the same dark color (30, 30, 30). Normal eyes render when `celebrating` is false — no changes needed to `character.nim` since the `celebrating` field already exists.
```

### Agent Stdout Tail
```text
nim` (line 531). When `ch.celebrating` is true, it draws two small upward-curving parabolic arcs instead of the normal white sclera + dark pupil squares. The arcs are ~60% of eye width, centered on the eye position, curving 2px upward using the same dark color (30, 30, 30). Normal eyes render when `celebrating` is false — no changes needed to `character.nim` since the `celebrating` field already exists.","stop_reason":"end_turn","session_id":"1a8dde91-91db-4887-99bc-8c817c1796ef","total_cost_usd":0.39113224999999996,"usage":{"input_tokens":14,"cache_creation_input_tokens":25115,"cache_read_input_tokens":268387,"output_tokens":3996,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":25115,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":14,"outputTokens":3996,"cacheReadInputTokens":268387,"cacheCreationInputTokens":25115,"webSearchRequests":0,"costUSD":0.39113224999999996,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"1f07fec9-046f-49b1-8442-480a0bb834c6"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 56s

**Review Reasoning:** Let me look at the surrounding code context to verify the implementation fits properly.
The implementation is clean and correct. Let me verify the key aspects:

**Requirements checklist:**
- ✅ `celebrating` field already exists on character — no new fields needed
- ✅ Conditional branch in eye-rendering section checks `ch.celebrating`
- ✅ Arc width: `max(2, (eyeSize.float * 0.6).int)` — ~60% of eye width
- ✅ Arc centered: `leftArcX = leftEyeX + (eyeSize - arcW) div 2`
- ✅ Arc curves upward: parabolic formula `arcH * (1.0 - t*t)`, center pixel drawn 2px above edges (subtracted from `arcBaseY`)
- ✅ Arc height: 2px — within the 2–3px spec
- ✅ Dark color (30, 30, 30) — same as pupils
- ✅ No sclera drawn during celebration
- ✅ Reverts to normal eyes when `celebrating` is false
- ✅ Consistent with existing style — uses same parabolic technique as the celebrating mouth arc already in the code

The arc math is sound: at `t=0` (center), `yOff=2`, drawn 2px above `arcBaseY`; at `t=±1` (edges), `yOff=0`, drawn at `arcBaseY`. This gives an upward `^` arc — correct happy-eye shape. The technique is already proven by the nearly identical mouth smile arc at line 570–574.

Change is minimal, focused, and safe to merge.
Approved. The implementation correctly draws happy upward-arc eyes during celebration using the same parabolic pixel-stepping technique already used for the smile mouth arc, meeting all ticket requirements with a minimal, focused change.

## Merge Queue Success
- Summary: Draw happy upward-arc eyes during level celebration. When character.celebrating is true, replaces normal sclera+pupil squares with parabolic upward-curving arcs (~60% eye width, 2px arc height, dark pupil color). Uses the same pixel-by-pixel parabolic approach already used for the celebrating mouth arc. Reverts to normal eyes when celebrating becomes false.\n
### Quality Check Output
```text
s applied
  [OK] deceleration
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
- wall_time_seconds: 638
- coding_wall_seconds: 82
- test_wall_seconds: 21
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 137582

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: accurate
- brief_summary: Predicted easy, actual was easy with 1 attempt(s) in 10m38s.
