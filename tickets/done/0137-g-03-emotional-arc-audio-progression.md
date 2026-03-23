**Filename:** 0137-emotional-arc-audio-progression.md

# G-03 · Emotional arc audio progression

**Area:** limbic-resonance
**Priority:** Medium
**Depends:** 0136

## Background

G-02 adds six character oscillators whose amplitude responds to proximity. This ticket layers act-specific behaviour on top: amplitude multipliers, on/off rhythms, and one deliberate dissonance shift in Act 4 so the music mirrors the friendship arc (loneliness → belonging → challenge → separation → homecoming).

## What to do

### 1. Define per-act oscillator parameters in `src/constants.nim`

Add a constant table indexed by act (1–5):

```nim
type
  ActOscParams = object
    ampMultiplier: float   # scales all character oscillator targetAmps
    onDuration:    float   # seconds oscillator stays on (lonely state)
    offDuration:   float   # seconds oscillator stays off (lonely state)
    dissonanceIdx: int     # character index to detune (-1 = none)
    dissonanceSemitones: float  # semitones to shift (0.0 = none)

const ActOscillatorParams: array[1..5, ActOscParams] = [
  # Act 1 — Awakening: sparse, lonely
  ActOscParams(ampMultiplier: 0.50, onDuration: 1.5, offDuration: 6.0,
               dissonanceIdx: -1, dissonanceSemitones: 0.0),
  # Act 2 — Belonging: notes find each other
  ActOscParams(ampMultiplier: 0.70, onDuration: 2.0, offDuration: 3.0,
               dissonanceIdx: -1, dissonanceSemitones: 0.0),
  # Act 3 — Challenge: rhythmic confidence
  ActOscParams(ampMultiplier: 0.90, onDuration: 3.0, offDuration: 2.0,
               dissonanceIdx: -1, dissonanceSemitones: 0.0),
  # Act 4 — Separation: tension, one voice detuned by a tritone (6 semitones)
  ActOscParams(ampMultiplier: 1.00, onDuration: 2.0, offDuration: 3.0,
               dissonanceIdx: 2,   dissonanceSemitones: 6.0),
  # Act 5 — Transcendence: consonant resolution, full warmth
  ActOscParams(ampMultiplier: 1.00, onDuration: 3.0, offDuration: 1.0,
               dissonanceIdx: -1, dissonanceSemitones: 0.0),
]

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0137-g-03-emotional-arc-audio-progression

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 17
- reasoning: Two-file change (constants.nim + audio.nim) with a verbatim constant table and moderate integration into existing oscillator infrastructure from G-02; prescriptive spec reduces ambiguity, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0137/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0137/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what changed across 4 files:

**`src/constants.nim`**: Replaced `CharOscillatorActConfig` with `ActOscParams` (adding `dissonanceIdx: int` and `dissonanceSemitones: float` fields, removing `intervalShift`). Replaced `CharOscActConfigs: array[5, ...]` with `ActOscillatorParams: array[1..5, ...]` matching the ticket spec exactly — including Act 4's tritone detuning of character index 2 (Bruno) by 6 semitones.

**`src/systems/audio.nim`**: Updated the dissonance logic to use the configurable `dissonanceIdx`/`dissonanceSemitones` instead of hardcoding Luca (idx == 1). Renamed `setCharOscActConfig` to `setActOscConfig`.

**`src/game.nim`**: Updated the call site to use `ActOscillatorParams[ai + 1]` with 1-based indexing.

**`tests/test_audio_limbic.nim`**: Updated all tests to use the new type/field names and verify Act 4 dissonance targeting.
```

### Agent Stdout Tail
```text
ll site to use `ActOscillatorParams[ai + 1]` with 1-based indexing.\n\n**`tests/test_audio_limbic.nim`**: Updated all tests to use the new type/field names and verify Act 4 dissonance targeting.","stop_reason":"end_turn","session_id":"e5af5847-e372-4be1-a2d1-d22110f3d225","total_cost_usd":1.2669357500000005,"usage":{"input_tokens":1016,"cache_creation_input_tokens":41833,"cache_read_input_tokens":931688,"output_tokens":9615,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":41833,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":1016,"outputTokens":9615,"cacheReadInputTokens":931688,"cacheCreationInputTokens":41833,"webSearchRequests":0,"costUSD":0.97275525,"contextWindow":200000,"maxOutputTokens":64000},"claude-haiku-4-5-20251001":{"inputTokens":81,"outputTokens":7228,"cacheReadInputTokens":1738745,"cacheCreationInputTokens":67268,"webSearchRequests":0,"costUSD":0.2941805,"contextWindow":200000,"maxOutputTokens":32000}},"permission_denials":[],"fast_mode_state":"off","uuid":"a29903c9-1fd9-43f9-874d-8ff785d93397"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 44s

**Review Reasoning:** The diff matches the ticket spec precisely on all counts:

- **`constants.nim`**: `ActOscParams` type and `ActOscillatorParams: array[1..5, ...]` match the verbatim spec, including Act 4's tritone (6 semitones) on character index 2.
- **`audio.nim`**: Dissonance logic correctly changed from hardcoded `idx == 1` to configurable `dissonanceIdx == idx`; default initialized to `ActOscillatorParams[1]`; function renamed consistently in both live and stub paths.
- **`game.nim`**: Call site correctly converts 0-based `ai` to 1-based with `ai + 1`.
- **Tests**: Updated to use new names and verify Act 4 dissonance target/semitones.
Approved. The implementation is a clean, correct execution of the spec with no issues.

## Merge Queue Success
- Summary: Implement emotional arc audio progression (G-03): Replace CharOscillatorActConfig with ActOscParams type featuring dissonanceIdx/dissonanceSemitones fields, 1..5 indexed ActOscillatorParams constant table, configurable per-character dissonance in audio mixer (Act 4 detunes character 2 by tritone), and updated tests.\n
### Quality Check Output
```text
y-side characters do not ride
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
- wall_time_seconds: 580
- coding_wall_seconds: 276
- test_wall_seconds: 19
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 507589

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was easy with 1 attempt(s) in 9m40s.
