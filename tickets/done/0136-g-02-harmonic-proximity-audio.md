**Filename:** 0136-harmonic-proximity-audio.md

# G-02 · Harmonic proximity audio

**Area:** limbic-resonance
**Priority:** High

## Background

`src/systems/audio.nim` has a two-track ambient music bed (base pulse + variation) synthesised via CoreAudio FFI. Each act has a `TonalPalette` with base frequencies. There are no per-character oscillators. This ticket adds six character voices whose amplitude scales with proximity, so togetherness literally sounds richer.

## What to do

### 1. Define character note assignments in `src/constants.nim`

Alongside the existing `TonalPalette` definitions, add a constant table of per-character frequency offsets from the act root (in Hz for Act 1; expressed as multipliers or absolute Hz per palette):

| Character | Role note | Act 1 Hz |
|---|---|---|
| Pip | C5 | 523.3 |
| Luca | E4 | 329.6 |
| Bruno | C3 | 130.8 |
| Cara | B4 | 493.9 |
| Felix | D4 | 293.7 |
| Ivy | A4 | 440.0 |

Store these as ratios relative to the palette root so they auto-transpose when the act palette changes.

### 2. Extend the audio mixer with 6 character oscillator slots (`src/systems/audio.nim`)

The existing mixer has 2 music tracks and 16 sound-effect slots. Add a fixed array of 6 character oscillator state records:

```nim
type
  CharOscillator = object
    baseFreq:    float   # transposed from palette root each act change
    currentAmp:  float   # lerped each frame
    targetAmp:   float
    phase:       float   # per-sample phase accumulator
    vibratoPhase: float
    onTimer:     float   # seconds remaining in current on/off cycle
    isOn:        bool

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0136-g-02-harmonic-proximity-audio

## Prediction
- predicted_difficulty: hard
- predicted_duration_minutes: 30
- reasoning: Adds 6 per-character oscillators to a CoreAudio FFI callback with per-sample phase accumulation, proximity-based amplitude scaling, vibrato, and on/off cycling across 2+ files — real-time audio callback modification carries high integration risk and likely needs 2 attempts.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0136/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0136/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The only change needed was correcting the `CharFreqRatios` in `src/constants.nim` to produce the ticket-specified frequencies:

| Character | Note | Old ratio | New ratio | Act 1 Hz |
|---|---|---|---|---|
| Pip | C5 | 4.0 | 2.0 | 523.2 |
| Luca | E4 | 2.5 | 1.26 | 329.6 |
| Bruno | C3 | 0.5 | 0.5 | 130.8 |
| Cara | B4 | 3.75 | 1.888 | 493.9 |
| Felix | D4 | 2.25 | 1.123 | 293.7 |
| Ivy | A4 | 3.36 | 1.682 | 440.0 |

The rest of the harmonic proximity audio system (CharOscillator type, 6-slot mixer, proximity-based amplitude, vibrato, intermittent on/off cycling, reunion/separation chimes) was already implemented.
```

### Agent Stdout Tail
```text
\n| Pip | C5 | 4.0 | 2.0 | 523.2 |\n| Luca | E4 | 2.5 | 1.26 | 329.6 |\n| Bruno | C3 | 0.5 | 0.5 | 130.8 |\n| Cara | B4 | 3.75 | 1.888 | 493.9 |\n| Felix | D4 | 2.25 | 1.123 | 293.7 |\n| Ivy | A4 | 3.36 | 1.682 | 440.0 |\n\nThe rest of the harmonic proximity audio system (CharOscillator type, 6-slot mixer, proximity-based amplitude, vibrato, intermittent on/off cycling, reunion/separation chimes) was already implemented.","stop_reason":"end_turn","session_id":"95618062-d794-4330-a8f4-c0c02d803007","total_cost_usd":0.62555425,"usage":{"input_tokens":12,"cache_creation_input_tokens":36553,"cache_read_input_tokens":283626,"output_tokens":10209,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":36553,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":12,"outputTokens":10209,"cacheReadInputTokens":283626,"cacheCreationInputTokens":36553,"webSearchRequests":0,"costUSD":0.62555425,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"2ba69f6b-37ca-4c3b-8111-195a284eeb8f"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 56s

**Review Reasoning:** Let me check the available MCP tools and examine the code before submitting my review.
The implementation looks solid. Let me verify the math on the frequency ratios and confirm the key requirements:

**Ratio verification** (root = C4 = 261.6 Hz):
- Pip: 2.0 × 261.6 = 523.2 Hz ✓ (target 523.3)
- Luca: 1.26 × 261.6 = 329.6 Hz ✓
- Bruno: 0.5 × 261.6 = 130.8 Hz ✓
- Cara: 1.888 × 261.6 = 493.9 Hz ✓
- Felix: 1.123 × 261.6 = 293.7 Hz ✓
- Ivy: 1.682 × 261.6 = 440.1 Hz ✓ (≈440.0)

**Full requirements check:**
- `CharOscillator` type with phase, currentAmp, targetAmp, vibratoPhase, intermittentPhase (on/off cycling) — all present ✓
- 6-slot `gCharOscillators` array in the mixer ✓
- Amplitude 0.03 alone (intermittent), 0.03–0.10 scaling with proximity ✓
- Lerp at 2.0/s (`lerpFactor = min(1.0, 2.0 * bufSeconds)`) ✓
- Vibrato ±2Hz at 5Hz rate (`VibratoRate=5.0`, `VibratoDepth=2.0`) ✓
- Auto-transposes on palette change via `paletteScale` ✓
- Layers on top of ambient bed (not replacing it) ✓
- Reunion/separation chimes on proximity threshold crossing ✓
Approved. The diff is a targeted correction to `CharFreqRatios` — the old ratios produced notes roughly an octave too high and the fix is mathematically correct. The full harmonic proximity audio system (CharOscillator type, 6-slot mixer, proximity amplitude scaling, vibrato, intermittent on/off cycling, reunion/separation chimes) was already correctly implemented and verified in `audio.nim`.

## Merge Queue Success
- Summary: Fixed CharFreqRatios in constants.nim to match the ticket's specified per-character note assignments. The existing ratios produced notes roughly an octave too high — updated to: Pip C5 (2.0), Luca E4 (1.26), Bruno C3 (0.5), Cara B4 (1.888), Felix D4 (1.123), Ivy A4 (1.682), all relative to Act 1 C4 root. The CharOscillator type, mixer integration, proximity-based amplitude scaling, and reunion/separation sounds were already correctly implemented.\n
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
- wall_time_seconds: 316
- coding_wall_seconds: 157
- test_wall_seconds: 20
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 169950

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted hard, actual was easy with 1 attempt(s) in 5m16s.
