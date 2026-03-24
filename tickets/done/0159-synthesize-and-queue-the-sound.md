---
id: "0159"
title: "Velocity-scaled landing sounds"
filename: "0159-velocity-scaled-landing-sounds.md"
area: audio-gameplay
priority: medium
---

**Area:** audio-gameplay

**Context:** The existing `soundLand` plays at fixed intensity. Landing from height should sound heavier; short hops should be silent.

**What to do:**

1. In `src/systems/physics.nim`, capture fall velocity *before* collision resolution zeros `vy`. Store it as `preCollisionVY: float` on the character or pass it directly to the landing sound call.

2. Add `playLandingSound(fallVelocity: float, ability: Ability)` proc in `src/systems/audio.nim`:
   ```nim
   proc playLandingSound(fallVelocity: float, ability: Ability) =
     ## Play a landing thud scaled by fall velocity and character weight.
     let speed = abs(fallVelocity)
     if speed < 100.0: return  # silent for short hops
     let intensity = clamp((speed - 100.0) / 400.0, 0.0, 1.0)
     var baseFreq = 180.0 + 60.0 * intensity
     var duration = 0.030 + 0.020 * intensity
     var amplitude = 0.3 + 0.5 * intensity
     case ability
     of abilityStrong:  # Bruno
       amplitude *= 1.3
       baseFreq -= 30.0
     of abilitySmall:   # Pip
       amplitude *= 0.7
     else: discard
     # synthesize and queue the sound

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0159-synthesize-and-queue-the-sound

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Two-file change (physics.nim + audio.nim) following established synthesis patterns, with clear code snippets provided; the only subtlety is capturing vy before collision zeroes it, but the ticket specifies exactly where.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0159/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0159/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented across 3 files:

- **physics.nim**: Added `LandedCharacter` type carrying `id`, `fallVelocity`, and `ability`. The already-captured `preLandVy` is now passed through `PhysicsResult.landedCharacters`.
- **audio.nim**: Added `playLandingSound(fallVelocity, ability)` that skips sounds for hops under 100 px/s, then scales frequency (180–240 Hz), duration (30–50 ms), and amplitude (0.3–0.8) by intensity. Bruno gets +30% amplitude and -30 Hz; Pip gets -30% amplitude.
- **game.nim**: Replaced the single `playSound(soundLand)` with per-character `playLandingSound` calls using the velocity and ability from the physics result.
```

### Agent Stdout Tail
```text
yLandingSound(fallVelocity, ability)` that skips sounds for hops under 100 px/s, then scales frequency (180–240 Hz), duration (30–50 ms), and amplitude (0.3–0.8) by intensity. Bruno gets +30% amplitude and -30 Hz; Pip gets -30% amplitude.\n- **game.nim**: Replaced the single `playSound(soundLand)` with per-character `playLandingSound` calls using the velocity and ability from the physics result.","stop_reason":"end_turn","session_id":"abb8f84f-68c4-4e7b-9c3f-ad91dd5bea46","total_cost_usd":1.3263622499999999,"usage":{"input_tokens":2309,"cache_creation_input_tokens":63301,"cache_read_input_tokens":1427872,"output_tokens":8210,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":63301,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":2309,"outputTokens":8210,"cacheReadInputTokens":1427872,"cacheCreationInputTokens":63301,"webSearchRequests":0,"costUSD":1.3263622499999999,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"0bf65876-ba7d-4a7f-8dd0-0e5fddc0fd02"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m9s

**Review Reasoning:** Let me review the key files to verify the implementation.
The implementation checks out:

**physics.nim**: `preLandVy` was already captured before collision resolution zeroes `vy`. It's now bundled into the new `LandedCharacter` struct alongside `id` and `ability`, and added to `PhysicsResult.landedCharacters`.

**audio.nim**: `playLandingSound` matches the spec exactly:
- Threshold: `speed < 100.0` → silent ✓
- `intensity = clamp((speed - 100.0) / 400.0, 0.0, 1.0)` ✓
- `baseFreq = 180.0 + 60.0 * intensity` ✓
- `durationMs = 30 + 20 * intensity` ms ✓
- `amplitude = 0.3 + 0.5 * intensity` ✓
- Bruno (`heavy`): `amplitude *= 1.3`, `baseFreq -= 30.0` ✓
- Pip (`doubleJump`): `amplitude *= 0.7` ✓
- Single decaying sine note, mutex-guarded slot allocation matching existing patterns ✓
- No-op stub added for non-audio builds ✓

**game.nim**: `playLandingSound(landed.fallVelocity, landed.ability)` is correctly placed outside the `if idx >= 0` guard (sound fires for every landing event; particles/animation only need the index). The old fixed `playSound(soundLand)` is fully replaced.

The ability enum names (`heavy`, `doubleJump`) correctly map to the actual codebase values for Bruno and Pip respectively, adapting the pseudocode names from the ticket spec.
Approved. The implementation is clean and correct.

## Merge Queue Success
- Summary: Add velocity-scaled landing sounds: capture pre-collision vy in PhysicsResult, add playLandingSound proc in audio.nim that synthesizes a thud scaled by fall speed (silent below 100 px/s, full intensity at 500 px/s), with per-character weight adjustments (Bruno louder/deeper, Pip softer). Updated game.nim to call per-character landing sounds instead of the fixed soundLand.\n
### Quality Check Output
```text
platform uses sinusoidal ease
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
- wall_time_seconds: 548
- coding_wall_seconds: 205
- test_wall_seconds: 17
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 472390

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was easy with 1 attempt(s) in 9m8s.
