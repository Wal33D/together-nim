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
