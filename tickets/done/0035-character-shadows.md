# Add character shadows and visual polish

**Area:** rendering

Visual polish pass:
1. Each character casts a small shadow below them:
   - Ellipse (or small dark rectangle) at the character's x position
   - Shadow y = nearest platform below character (or ground level)
   - Shadow alpha decreases with distance from ground (close=40 alpha, far=10 alpha)
   - Shadow width matches character width, height = character width * 0.3
2. Platform rendering improvements:
   - Slight gradient on platforms (lighter at top edge, darker at bottom)
   - 1px dark outline around platforms for definition
3. Exit zones render with a pulsing glow (sine wave on alpha, period 2s)

## Acceptance criteria
- Shadows appear below characters
- Shadow opacity varies with height
- Platforms have more visual definition
- Exit zones pulse gently
- `make test` passes

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0035-character-shadows

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Three distinct rendering features (shadows, platform gradients, exit pulse) all localized to the rendering module with moderate graphics logic (alpha interpolation, gradient fills, sine-wave animation), likely one attempt.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0035/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0035/attempt-01.last_message.txt\n
### Agent Last Message
```text
All done. Here's what was implemented in `src/systems/renderer.nim`:

1. **Character shadows** (lines 371-400): Each character casts an ellipse shadow on the nearest platform below them. Shadow alpha interpolates from 40 (close to ground) to 10 (200px+ away). The ellipse is approximated with horizontal strip rects.

2. **Platform gradients** (lines 230-245): Platforms now render with a per-scanline gradient from light (110,110,135) at top to dark (70,70,90) at bottom, plus a 1px dark outline (40,40,55).

3. **Exit pulse glow** (lines 303-306): Exit zone glow uses `sin(elapsedTime * PI)` for a 2-second period pulse, varying alpha from 20 to 50.

All tests pass (`make test` - 0 failures).
```

### Agent Stdout Tail
```text
 is approximated with horizontal strip rects.\n\n2. **Platform gradients** (lines 230-245): Platforms now render with a per-scanline gradient from light (110,110,135) at top to dark (70,70,90) at bottom, plus a 1px dark outline (40,40,55).\n\n3. **Exit pulse glow** (lines 303-306): Exit zone glow uses `sin(elapsedTime * PI)` for a 2-second period pulse, varying alpha from 20 to 50.\n\nAll tests pass (`make test` - 0 failures).","stop_reason":"end_turn","session_id":"aa81f92f-d541-4c17-ae96-872be2a52c12","total_cost_usd":0.787289,"usage":{"input_tokens":20,"cache_creation_input_tokens":47218,"cache_read_input_tokens":632353,"output_tokens":7036,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":47218,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":20,"outputTokens":7036,"cacheReadInputTokens":632353,"cacheCreationInputTokens":47218,"webSearchRequests":0,"costUSD":0.787289,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"2ba37a04-18b8-4c3e-957d-b35f5d430202"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m16s

**Review Reasoning:** Let me review the diff against the ticket requirements.
The implementation looks correct. Let me verify the shadow and exit pulse sections:
All three features check out against the ticket requirements:

**Shadows:** Correct ellipse-via-strips, `shadowY = level.levelHeight` fallback, alpha 40→10 over 200px distance, `shadowW * 0.3` height, drawn before characters so they render under them. ✓

**Platform gradient:** Per-scanline lerp (110,110,135)→(70,70,90) top-to-bottom, `drawOutlineRect` with (40,40,55) for 1px outline. ✓

**Exit pulse:** `0.5 + 0.5 * sin(elapsedTime * PI)` — sin completes a cycle every 2π, multiplied by π gives period of 2 seconds. Alpha 20–50. ✓

**Tests:** Agent confirms 0 failures.
Approved. All three acceptance criteria are correctly implemented and tests pass.

## Merge Queue Success
- Summary: Added three visual polish features to the renderer:\n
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
- wall_time_seconds: 1392
- coding_wall_seconds: 157
- test_wall_seconds: 13
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 322167

## Post-Analysis
- actual_difficulty: medium
- prediction_accuracy: accurate
- brief_summary: Predicted medium, actual was medium with 1 attempt(s) in 23m12s.
