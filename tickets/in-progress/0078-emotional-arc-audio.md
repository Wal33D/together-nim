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
