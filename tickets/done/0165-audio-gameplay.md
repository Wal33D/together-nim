---
id: "0165"
title: "Death dissolve tone — gentle descending sweep"
filename: "0165-death-dissolve-tone.md"
area: audio-gameplay
priority: medium
---

**Area:** audio-gameplay

**Context:** Death should sound like dispersing, not failing. The tone pairs with the existing dissolve particle effect (C-07) and death flash (B-06d) to create a contemplative, non-punishing feel.

**What to do:**

1. Replace or refine the `soundDeath` synthesis case in `src/systems/audio.nim`:

   - **Two detuned oscillators:** both sine, one at `freq`, one at `freq + 3.0`. Sum and halve for gentle beating effect.
   - **Starting frequency:** use the character's `JumpFreqXxx` constant (defined in 0158) or 350 Hz as fallback.
   - **Pitch sweep:** descend from start frequency to `startFreq × 0.60` over 200 ms.
   - **Envelope:** 10 ms attack, 200 ms sustain (with the pitch sweep), 100 ms decay tail.
   - **Amplitude:** 0.08 — soft, not startling.
   - **Noise layer:** add a very low amplitude (0.02) white noise component during the sweep to simulate dissolving texture. Mix with the sine pair.

2. Define constants in `src/constants.nim`:
   ```nim
   const
     DeathSweepRatio  = 0.60   # target frequency as ratio of start
     DeathDetune      = 3.0    # Hz between the two oscillators
     DeathNoiseAmp    = 0.02
     DeathAttackMs    = 10
     DeathSustainMs   = 200
     DeathDecayMs     = 100

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0165-audio-gameplay

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Two-file change adding procedural synthesis logic (detuned oscillators, pitch sweep, noise layer) to an existing soundDeath case, following established audio patterns — moderate DSP complexity but well-scoped, one attempt expected.

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 15
- reasoning: Two-file change adding procedural synthesis logic (detuned oscillators, pitch sweep, noise layer) to an existing soundDeath case in audio.nim plus constants — moderate DSP complexity but well-scoped with clear spec and established patterns, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0165/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0165/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented:

**`src/constants.nim`** — Added 6 death dissolve constants: `DeathSweepRatio` (0.60), `DeathDetune` (3.0 Hz), `DeathNoiseAmp` (0.02), `DeathAttackMs` (10), `DeathSustainMs` (200), `DeathDecayMs` (100).

**`src/systems/audio.nim`** — Created `playDeathSound*()` proc that spawns 3 concurrent `SoundInstance` objects:
1. Primary sine at 350 Hz sweeping to 210 Hz
2. Detuned sine at 353 Hz sweeping to 211.8 Hz
3. White noise layer at 0.02 amplitude

Each instance has a 3-note envelope: rampUp attack (10 ms), flat sustain with pitch sweep (200 ms), exponential decay tail (100 ms). Combined sine amplitude is 0.08 (0.04 × 2).

**`src/game.nim`** — Updated death handler to call `playDeathSound()`.

**`tests/test_audio.nim`** — Added `playDeathSound()` to the safety test.
```

### Agent Stdout Tail
```text
2. Detuned sine at 353 Hz sweeping to 211.8 Hz\n3. White noise layer at 0.02 amplitude\n\nEach instance has a 3-note envelope: rampUp attack (10 ms), flat sustain with pitch sweep (200 ms), exponential decay tail (100 ms). Combined sine amplitude is 0.08 (0.04 × 2).\n\n**`src/game.nim`** — Updated death handler to call `playDeathSound()`.\n\n**`tests/test_audio.nim`** — Added `playDeathSound()` to the safety test.","stop_reason":"end_turn","session_id":"2228d7df-fb4d-48af-a1f3-45fd71ab400e","total_cost_usd":1.13574025,"usage":{"input_tokens":36,"cache_creation_input_tokens":38267,"cache_read_input_tokens":1255433,"output_tokens":10747,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":38267,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":36,"outputTokens":10747,"cacheReadInputTokens":1255433,"cacheCreationInputTokens":38267,"webSearchRequests":0,"costUSD":1.13574025,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"1c6ceead-b6d1-4c4c-befd-5e3d126dd4d6"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m7s

**Review Reasoning:** Reviewing the diff against the ticket requirements:

**Constants (`src/constants.nim`):** All 6 required constants defined correctly — `DeathSweepRatio = 0.60`, `DeathDetune = 3.0`, `DeathNoiseAmp = 0.02`, `DeathAttackMs = 10`, `DeathSustainMs = 200`, `DeathDecayMs = 100`. ✓

**`playDeathSound()` (`src/systems/audio.nim`):**
- 350 Hz fallback start frequency ✓
- `endFreq = 350 * 0.60 = 210 Hz` pitch sweep ✓
- Detuned oscillator at `startFreq + DeathDetune = 353 Hz`, sweeping to `211.8 Hz` ✓
- `sineAmp = 0.04` × 2 instances = 0.08 total amplitude ✓
- Envelope: `envRampUp` 10 ms attack → `envFlat` 200 ms sustain with continuous pitch sweep → `envDecay` 100 ms tail ✓
- Third instance uses `wfNoise` at `DeathNoiseAmp = 0.02` ✓
- Attack frequency interpolation (`atkFreqEnd`) ensures the sweep is continuous across attack and sustain phases ✓

**`src/game.nim`:** `playSound(soundDeath)` replaced with `playDeathSound()` ✓

**`soundDeath` case:** Made a `discard` no-op — acceptable since the new proc is the only entry point now ✓

**Non-audio stub:** `proc playDeathSound*() = discard` added in the `else` branch ✓

**Test:** `playDeathSound()` added to the safety test suite ✓

All ticket requirements satisfied cleanly.
Approved. The implementation correctly satisfies all ticket requirements: two detuned sine oscillators (3 Hz apart), 350→210 Hz pitch sweep over the 200 ms sustain, proper 10/200/100 ms attack/sustain/decay envelope, combined amplitude of 0.08, and a 0.02-amplitude noise layer. All six constants are defined, `game.nim` is wired to the new proc, the non-audio stub is in place, and the test covers the new function.

## Merge Queue Success
- Summary: Death dissolve tone: replaced single-note death sound with a gentle descending sweep using two detuned sine oscillators (3 Hz apart, 350→210 Hz over 200 ms), noise layer (0.02 amp), and proper attack/sustain/decay envelope (10/200/100 ms). Added DeathSweepRatio, DeathDetune, DeathNoiseAmp, DeathAttackMs, DeathSustainMs, DeathDecayMs constants. Created playDeathSound proc that spawns 3 concurrent sound instances.\n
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
- wall_time_seconds: 574
- coding_wall_seconds: 243
- test_wall_seconds: 21
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 404770

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was easy with 1 attempt(s) in 9m34s.
