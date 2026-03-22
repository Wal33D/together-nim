# Emotional arc audio progression

**Area:** limbic-resonance
**Depends:** 0077

Evolve the character oscillator amplitudes and interval character per act to mirror the friendship narrative arc.

## What exists

After ticket 0077, 6 per-character oscillators play at proximity-scaled amplitudes. The audio system uses `ActPalettes` per act with a 2.5s crossfade. `src/constants.nim` defines `TonalPalette`.

## What to do

**Add per-act oscillator configuration to `src/constants.nim`:**
```nim
CharOscillatorActConfig* = object
  ampMultiplier*: float    # scale applied to proximity-derived amplitude
  onDuration*: float       # seconds oscillator plays when alone
  offDuration*: float      # seconds of silence when alone
  intervalShift*: float    # semitone shift applied to this act (0 = none)

CharOscActConfigs*: array[5, CharOscillatorActConfig] = [
  (ampMultiplier: 0.5, onDuration: 1.5, offDuration: 6.0, intervalShift: 0.0), # Act 1
  (ampMultiplier: 0.7, onDuration: 2.0, offDuration: 3.0, intervalShift: 0.0), # Act 2
  (ampMultiplier: 0.9, onDuration: 3.0, offDuration: 2.0, intervalShift: 0.0), # Act 3
  (ampMultiplier: 1.0, onDuration: 2.0, offDuration: 2.0, intervalShift: 1.0), # Act 4: +1 semitone on Luca (dissonance)
  (ampMultiplier: 1.0, onDuration: 3.0, offDuration: 1.0, intervalShift: 0.0), # Act 5: resolved
]
```

**In `src/systems/audio.nim`:**
- Add `setCharOscActConfig*(config: CharOscillatorActConfig)` proc — stores config, applied in next buffer fill.
- Apply `ampMultiplier` when computing `targetAmp` in `setCharacterDistance()`.
- Apply `onDuration`/`offDuration` to the alone-state intermittent toggle.
- Apply `intervalShift` as a semitone multiplier to Luca's oscillator frequency in Act 4: `freq * pow(2.0, intervalShift / 12.0)`.

**Call site:** in `loadLevel()` in `src/game.nim`, after `setActPalette()`, also call `setCharOscActConfig(CharOscActConfigs[actIdx])`.

**Files:** `src/constants.nim`, `src/systems/audio.nim`, `src/game.nim`

## Testing

Play through levels in different acts. Act 1 should feel sparse and lonely. Act 4 should have a slight dissonant quality when characters are separated. Act 5 should feel warm and resolved when all 6 are together. `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0078-emotional-arc-audio

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Three-file change with well-specified formulas and data structures; the dependent oscillator infrastructure already exists, so this is mostly wiring per-act config values into existing audio callbacks with low integration risk.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0078-emotional-arc-audio/.scriptorium/logs/0078/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0078-emotional-arc-audio/.scriptorium/logs/0078/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes across three files:

- **`src/constants.nim`**: Added `CharOscillatorActConfig` type and `CharOscActConfigs` array with 5 per-act configs controlling amplitude multiplier, on/off duration, and interval shift.
- **`src/systems/audio.nim`**: Added `gCharOscActConfig` state and `setCharOscActConfig` proc. `setCharacterDistance` now applies `ampMultiplier` and config-driven on/off durations. `mixCharOscillators` uses config-driven intermittent cycle and applies `intervalShift` as a semitone frequency multiplier via `pow(2.0, shift / 12.0)`.
- **`src/game.nim`**: `loadLevel` calls `setCharOscActConfig(CharOscActConfigs[ai])` after `setActPalette`.
```

### Agent Stdout Tail
```text
dded `gCharOscActConfig` state and `setCharOscActConfig` proc. `setCharacterDistance` now applies `ampMultiplier` and config-driven on/off durations. `mixCharOscillators` uses config-driven intermittent cycle and applies `intervalShift` as a semitone frequency multiplier via `pow(2.0, shift / 12.0)`.\n- **`src/game.nim`**: `loadLevel` calls `setCharOscActConfig(CharOscActConfigs[ai])` after `setActPalette`.","stop_reason":"end_turn","session_id":"4a69ab78-215e-418d-b905-cca34a19aabd","total_cost_usd":0.8229230000000001,"usage":{"input_tokens":27,"cache_creation_input_tokens":35406,"cache_read_input_tokens":818701,"output_tokens":7686,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":35406,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":27,"outputTokens":7686,"cacheReadInputTokens":818701,"cacheCreationInputTokens":35406,"webSearchRequests":0,"costUSD":0.8229230000000001,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"6b256814-bf8f-4ff6-bba4-e70aa47611dd"}
```

## Review
**Review:** changes requested
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m2s

**Review Feedback:** **Bug: `intervalShift` applied to all oscillators instead of Luca's only**

In `src/systems/audio.nim` (`mixCharOscillators`), the interval shift is applied to every oscillator unconditionally:

```nim
# Apply interval shift (semitone offset for Luca in Act 4).
if gCharOscActConfig.intervalShift != 0.0:
  baseFreq *= pow(2.0, gCharOscActConfig.intervalShift / 12.0)
```

The comment correctly identifies the intent ("semitone offset for Luca in Act 4"), but there is no `idx == 1` guard, so all 6 oscillators shift together. When all voices shift by the same semitone, they remain in tune with each other — no dissonance is produced. The intended emotional effect for Act 4 (Luca's note clashing against the other 5 characters) is completely lost.

**Fix:** restrict the shift to Luca's oscillator index (1):

```nim
# Apply interval shift to Luca only (Act 4 dissonance).
if gCharOscActConfig.intervalShift != 0.0 and idx == 1:
  baseFreq *= pow(2.0, gCharOscActConfig.intervalShift / 12.0)
```

Everything else (constants values, `setCharOscActConfig` proc, mutex protection, stub, `ampMultiplier` scaling, on/off duration logic, `game.nim` call site) is correct.

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Three-file change with well-specified formulas and data structures; the dependent oscillator infrastructure already exists, so this is mostly wiring per-act config values into existing audio callbacks with low integration risk.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0078-emotional-arc-audio/.scriptorium/logs/0078/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0078-emotional-arc-audio/.scriptorium/logs/0078/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Three files changed:

- **`src/constants.nim`**: Added `CharOscillatorActConfig` type and `CharOscActConfigs` array with 5 per-act configs (amp multiplier, on/off duration, interval shift).
- **`src/systems/audio.nim`**: Added `gCharOscActConfig` state and `setCharOscActConfig` proc. Applied `ampMultiplier` in `setCharacterDistance`, config-driven on/off cycle in `mixCharOscillators`, and `intervalShift` restricted to Luca only (`idx == 1`) — fixing the review bug where all oscillators shifted together.
- **`src/game.nim`**: `loadLevel` calls `setCharOscActConfig(CharOscActConfigs[ai])` after `setActPalette`.
```

### Agent Stdout Tail
```text
dio.nim`**: Added `gCharOscActConfig` state and `setCharOscActConfig` proc. Applied `ampMultiplier` in `setCharacterDistance`, config-driven on/off cycle in `mixCharOscillators`, and `intervalShift` restricted to Luca only (`idx == 1`) — fixing the review bug where all oscillators shifted together.\n- **`src/game.nim`**: `loadLevel` calls `setCharOscActConfig(CharOscActConfigs[ai])` after `setActPalette`.","stop_reason":"end_turn","session_id":"9a41d896-273e-477b-9832-6df13ec819f1","total_cost_usd":0.6887177500000001,"usage":{"input_tokens":20,"cache_creation_input_tokens":34821,"cache_read_input_tokens":581623,"output_tokens":7207,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":34821,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":20,"outputTokens":7207,"cacheReadInputTokens":581623,"cacheCreationInputTokens":34821,"webSearchRequests":0,"costUSD":0.6887177500000001,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"28c34849-3e10-4189-b979-5b8828ac3e12"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m6s

## Merge Queue Success
- Summary: Added per-act oscillator configuration for emotional arc audio. CharOscillatorActConfig in constants.nim controls ampMultiplier, on/off durations, and intervalShift per act. Audio system applies config: amplitude scaling in setCharacterDistance, config-driven intermittent cycle in mixCharOscillators, and intervalShift applied to Luca's oscillator only (idx==1) for Act 4 dissonance. loadLevel calls setCharOscActConfig after setActPalette. Fixed the review bug where intervalShift was applied to all oscillators instead of Luca only.\n
### Quality Check Output
```text
 characters are pushed apart horizontally
  [OK] character lands on top of another character
  [OK] dying characters are skipped in collision
  [OK] respawning characters are skipped in collision

[Suite] character stacking and riding
  [OK] rider follows base character horizontally
  [OK] three-character stack moves together
  [OK] jumping clears riding relationship
  [OK] side-by-side characters do not ride
--- tests/test_placeholder.nim ---

[Suite] together placeholder
  [OK] project compiles
--- tests/test_save.nim ---

[Suite] save system
  [OK] defaultSave returns fullscreen false
  [OK] loadSave returns defaults when no file exists
  [OK] writeSave and loadSave round-trip fullscreen true
  [OK] writeSave and loadSave round-trip fullscreen false
  [OK] saveFullscreen persists fullscreen preference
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
- coding_wall_seconds: 151
- test_wall_seconds: 1
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 307229

## Post-Analysis
- actual_difficulty: trivial
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was trivial with 1 attempt(s) in 3m45s.
