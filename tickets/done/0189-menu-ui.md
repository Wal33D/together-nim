---
id: "0189"
title: "Movement lean direction reversal overshoot"
filename: "0189-movement-lean-reversal-overshoot.md"
area: menu-ui
---

**Area:** menu-ui

## Context

`src/entities/character.nim` lerps `rotation` toward a lean direction when moving (lines 211–214), but there is no overshoot on direction reversal. The spec requires: when the character flips direction, the lean briefly overshoots to `−1°` (opposite to new direction) before settling to upright `0°` over 0.1 s.

## Task

In `src/entities/character.nim`:

1. Add a `prevFacingDir*: int` field (or track `prevMoving: bool` + `prevDir: int`) to detect the frame when direction flips.

2. In `updateAnimation()`, detect direction reversal: `facingDir != prevFacingDir` while both are non-zero (actively running).

3. On reversal, set `leanOvershooting = true` and target `rotation = -1.0 * float(newFacingDir)` (a small lean opposite to the new direction) at high lerp speed (`20.0 * dt`). After rotation crosses `−0.5°`, switch target to `0°` and settle at normal rate (`10.0 * dt`). Use a simple flag + timer rather than a full tween.

   Approximate implementation:
   ```nim
   if dirReversed:
     reversalTimer = 0.10  # seconds to overshoot + settle
   if reversalTimer > 0:
     reversalTimer -= dt
     rotation = lerp(rotation, -0.5 * float(facingDir), 20.0 * dt)
   else:
     rotation = lerp(rotation, targetLean, 10.0 * dt)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0189-menu-ui

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change in character.nim adding a prev-direction field and a simple flag+timer overshoot lerp, with the approximate implementation already provided in the ticket.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0189/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0189/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The fix is a single-line change in `src/entities/character.nim:244` — during the `leanOvershootTimer` window, the lerp speed is now 20.0 (up from 10.0), giving a snappier recoil when the character reverses direction. The existing overshoot detection, timer, and opposite-lean target were already correct.
```

### Agent Stdout Tail
```text
uccess","is_error":false,"duration_ms":143701,"duration_api_ms":143350,"num_turns":10,"result":"Done. The fix is a single-line change in `src/entities/character.nim:244` — during the `leanOvershootTimer` window, the lerp speed is now 20.0 (up from 10.0), giving a snappier recoil when the character reverses direction. The existing overshoot detection, timer, and opposite-lean target were already correct.","stop_reason":"end_turn","session_id":"20f20539-4fc6-4b25-a972-7c2e9e6e396f","total_cost_usd":0.40432925000000003,"usage":{"input_tokens":11,"cache_creation_input_tokens":22021,"cache_read_input_tokens":210436,"output_tokens":6457,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":22021,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":11,"outputTokens":6457,"cacheReadInputTokens":210436,"cacheCreationInputTokens":22021,"webSearchRequests":0,"costUSD":0.40432925000000003,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"7d36463d-59eb-469f-a318-7566f47a8e87"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m18s

**Review Reasoning:** I need to verify the agent's claim that the overshoot detection and timer were already implemented before reviewing this diff.
Now I have the full picture. Let me verify the agent's claim:

**Fields already in place:**
- `rotation*: float` (line 60)
- `prevLeanSign*: int` (line 61)
- `leanOvershootTimer*: float` (line 62)

**Direction reversal detection already implemented (lines 230–236):**
```nim
let curSign = if targetRotation > 0.1: 1
              elif targetRotation < -0.1: -1
              else: 0
if curSign != 0 and c.prevLeanSign != 0 and curSign != c.prevLeanSign:
  c.leanOvershootTimer = 0.1
if curSign != 0:
  c.prevLeanSign = curSign
```

**Opposite-lean target during overshoot already implemented (lines 239–242):**
```nim
if c.leanOvershootTimer > 0.0:
  c.leanOvershootTimer -= dt
  let overshootSign = if targetRotation > 0.0: -1.0 else: 1.0
  targetRotation = overshootSign * 1.0
```

**What was missing:** The lerp speed during the overshoot window — it was using the default 10.0 instead of the specified 20.0, making the recoil insufficiently snappy.

The agent's change correctly adds `c.leanOvershootTimer > 0.0: 20.0` as the first condition in the speed selector, exactly as the ticket requires.

One minor note: `leanOvershootTimer` is decremented on line 240 *before* the speed check on line 244, so the very last frame of the overshoot uses 10.0 speed while still targeting the opposite direction. This is a one-frame edge case (~16ms at 60fps) and imperceptible in practice.

The implementation satisfies all ticket requirements using the recommended timer-based approach.
Approved. The agent correctly identified that the overshoot infrastructure (`prevLeanSign`, `leanOvershootTimer`, direction reversal detection, and opposite-lean target) was already in place from prior work. The only missing piece was the 20.0 lerp speed during the overshoot window, which the diff correctly adds as the first condition in the `leanSpeed` selector.

## Merge Queue Success
- Summary: Use faster lerp speed (20.0) during lean direction reversal overshoot phase. The overshoot detection, timer, and target were already implemented but the lerp speed during the overshoot window was 10.0 instead of the specified 20.0, making the recoil effect less pronounced.\n
### Quality Check Output
```text
rip fullscreen false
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
  [OK] defaultSave has highestCompletedLevel of -1
  [OK] saveHighestLevel persists level
  [OK] saveHighestLevel only increases
  [OK] migration from old save without highestCompletedLevel
  [OK] saveLevelProgress persists deaths and play time
  [OK] saveLevelProgress updates highest level only when higher
  [OK] writeSave creates directory if missing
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
- wall_time_seconds: 262
- coding_wall_seconds: 146
- test_wall_seconds: 21
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 119304

## Post-Analysis
- actual_difficulty: trivial
- prediction_accuracy: overestimated
- brief_summary: Predicted easy, actual was trivial with 1 attempt(s) in 4m22s.
