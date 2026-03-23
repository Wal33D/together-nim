**Filename:** 0126-proximity-threshold-audio-cues.md
**Area:** limbic-resonance
**Priority:** high

## Proximity threshold audio cues (reunion chime and separation sigh)

### What exists

The harmonic oscillator amplitude fades smoothly when characters enter or
leave proximity. There is no discrete audio event at the moment of
contact or parting — the emotional beat is silent.

### What to do

**`src/systems/audio.nim`** — add two new `SoundKind` variants:

```nim
soundReunion, soundSeparation

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0126-limbic-resonance

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Adds two new SoundKind variants with procedural synthesis and proximity threshold-crossing detection across audio.nim and game logic — follows existing sound effect patterns but requires state tracking for discrete trigger events.
