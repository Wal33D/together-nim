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
