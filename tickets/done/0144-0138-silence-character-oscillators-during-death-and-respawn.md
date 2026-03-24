---
id: "0138"
title: "Silence character oscillators during death and respawn"
filename: "0138-oscillator-silence-on-death.md"
area: limbic-resonance
priority: medium
status: ready
---

# 0138 · Silence character oscillators during death and respawn

**Area:** limbic-resonance
**Priority:** medium

## Problem

When a character is dying or respawning, `game.nim` skips that character in the proximity distance loop (lines ~897-898), leaving `minDists[i]` at the sentinel value `1e9`. `setCharacterDistance(i, 1e9)` is still called, which places the oscillator in the "far away / alone" branch: it plays an intermittent faint tone at 0.03 amplitude on the on/off duty cycle. Dead characters should be silent — a voice that goes quiet on death and returns on rebirth.

## What to do

**In `src/systems/audio.nim`:**

Add a new exported proc `setCharacterActive*(charIdx: int, active: bool)`:
```nim
proc setCharacterActive*(charIdx: int, active: bool) =
  ## Immediately mute a character oscillator when inactive (dying/respawning).
  if not gAudioOpen: return
  if charIdx < 0 or charIdx > 5: return
  discard pthread_mutex_lock(addr gAudioMutex)
  if not active:
    gCharOscillators[charIdx].targetAmp = 0.0
  discard pthread_mutex_unlock(addr gAudioMutex)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0144-0138-silence-character-oscillators-during-death-and-respawn

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Adds a small 7-line exported proc to audio.nim and hooks it into existing death/respawn logic in game.nim; oscillator infrastructure already exists, minimal integration risk, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0144/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0144/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes:

- **`src/systems/audio.nim`**: Added `setCharacterActive*` proc (+ stub) that sets `targetAmp = 0.0` under mutex when `active` is false, immediately silencing a character's oscillator.
- **`src/game.nim`**: In the proximity oscillator loop, dying/respawning characters now call `setCharacterActive(i, false)` instead of `setCharacterDistance(i, minDists[i])`, preventing the faint intermittent tone from the `1e9` sentinel path.
```

### Agent Stdout Tail
```text
dio.nim`**: Added `setCharacterActive*` proc (+ stub) that sets `targetAmp = 0.0` under mutex when `active` is false, immediately silencing a character's oscillator.\n- **`src/game.nim`**: In the proximity oscillator loop, dying/respawning characters now call `setCharacterActive(i, false)` instead of `setCharacterDistance(i, minDists[i])`, preventing the faint intermittent tone from the `1e9` sentinel path.","stop_reason":"end_turn","session_id":"30cb41e6-a486-4457-ada6-4dd9496147a7","total_cost_usd":0.5383275000000001,"usage":{"input_tokens":20,"cache_creation_input_tokens":27464,"cache_read_input_tokens":516555,"output_tokens":4332,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":27464,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":20,"outputTokens":4332,"cacheReadInputTokens":516555,"cacheCreationInputTokens":27464,"webSearchRequests":0,"costUSD":0.5383275000000001,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"c28261b7-c26d-4cce-aa3c-1502a249e440"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 35s

**Review Reasoning:** Let me review the diff against the ticket requirements.
The implementation looks correct. Let me verify the key details:

1. **`setCharacterActive` in audio.nim**: Matches the ticket spec exactly — guards for `gAudioOpen` and invalid index, locks mutex, sets `targetAmp = 0.0` when `not active`, unlocks mutex. Doc comment is inside the proc per project conventions.

2. **No-audio stub**: Correctly added to the `else` branch so non-audio builds compile.

3. **game.nim hook**: Dying/respawning characters now call `setCharacterActive(i, false)` instead of `setCharacterDistance(i, 1e9)`, which eliminates the faint intermittent tone. Active characters still go through `setCharacterDistance` normally — so oscillators re-activate naturally once a character is alive again.

4. **Thread safety**: Mutex is acquired before touching `gCharOscillators` and released after. No issues.

The change is minimal, correct, and exactly what was specified.
Approved. The implementation is a clean, minimal, correct solution — exactly matching the ticket spec.

## Merge Queue Success
- Summary: Add setCharacterActive proc to audio.nim that mutes a character oscillator when inactive. Hook it into game.nim so dying/respawning characters get silenced instead of receiving setCharacterDistance with the 1e9 sentinel, which previously caused a faint intermittent tone.\n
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
- wall_time_seconds: 748
- coding_wall_seconds: 95
- test_wall_seconds: 21
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 208476

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: accurate
- brief_summary: Predicted easy, actual was easy with 1 attempt(s) in 12m28s.
