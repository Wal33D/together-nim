**Filename:** 0124-limbic-constants-audio-tests.md
**Area:** limbic-resonance
**Priority:** medium

## Limbic resonance — constants and audio stub unit tests

### What exists

`tests/test_audio.nim` covers `musicBedPattern()`, the `SoundKind` enum,
and `playSound` no-ops. It does not exercise the limbic-resonance
constants (`CharFreqRatios`, `ActPalettes`, `CharOscActConfigs`) or the
`setCharacterDistance` stub that runs without `-d:withAudio`.

### What to do

Add a new test file `tests/test_audio_limbic.nim` that runs without
audio hardware (the stubs in `audio.nim` are safe no-ops when
`-d:withAudio` is absent):

- `CharFreqRatios` has exactly 6 entries and all values are > 0.
- `ActPalettes` has exactly 5 entries; each `baseFreqs[0]` is > 0.
- `CharOscActConfigs` has exactly 5 entries.
- Act 1 (`CharOscActConfigs[0]`) has `ampMultiplier == 0.5` and
  `onDuration == 1.5`.
- Act 5 (`CharOscActConfigs[4]`) has `ampMultiplier == 1.0` and
  `intervalShift == 0.0` (resolved).
- Act 4 (`CharOscActConfigs[3]`) has `intervalShift == 1.0` (dissonance
  semitone shift).
- `setCharacterDistance(0, 300.0)` does not raise (stub path).
- `setCharacterDistance(5, 0.0)` does not raise (stub path).
- `setCharOscActConfig(CharOscActConfigs[2])` does not raise (stub path).

`tests/config.nims` already exists; no changes needed there.

### Files

`tests/test_audio_limbic.nim`

### Testing

`nim c -r tests/test_audio_limbic.nim` — all assertions pass without
audio hardware.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0124-limbic-resonance

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single new test file with straightforward constant-length checks and stub no-raise assertions, no existing files modified, one attempt expected.
