# Per-act tonal palettes for ambient music

**Area:** audio-gameplay
**Depends:** 0039

Parameterize the ambient music system so each act plays in a distinct musical key, with crossfades between acts.

## What to do

### Define tonal palettes

Add to `src/constants.nim`:
```nim
type
  TonalPalette* = object
    baseFreqs*: array[3, float]   # root, third, fifth (or equivalent intervals)
    name*: string

const ActPalettes*: array[5, TonalPalette] = [
  TonalPalette(baseFreqs: [261.6, 329.6, 392.0], name: "C major"),     # Act 1
  TonalPalette(baseFreqs: [349.2, 440.0, 523.3], name: "F major"),     # Act 2
  TonalPalette(baseFreqs: [293.7, 349.2, 440.0], name: "D minor"),     # Act 3
  TonalPalette(baseFreqs: [220.0, 261.6, 329.6], name: "A minor"),     # Act 4
  TonalPalette(baseFreqs: [261.6, 392.0, 0.0],   name: "C open fifth"),# Act 5
]
```

### Audio system integration

In `src/systems/audio.nim`:
- Add `currentPalette: TonalPalette` and `targetPalette: TonalPalette` and `paletteCrossfadeT: float` to audio state
- Modify the music bed synthesis to use `currentPalette.baseFreqs` for the oscillator frequencies instead of fixed constants
- Add `setActPalette(palette: TonalPalette)` proc: if palette differs from current, set `targetPalette = palette` and start crossfade (`paletteCrossfadeT = 0.0`)
- During crossfade: interpolate frequencies `lerp(currentPalette.baseFreqs[i], targetPalette.baseFreqs[i], paletteCrossfadeT)` and amplitudes (fade old out, new in) over 2–3 seconds (`paletteCrossfadeT += dt / 2.5`)
- When `paletteCrossfadeT >= 1.0`: set `currentPalette = targetPalette`

### Level load integration

In `src/game.nim` or `src/systems/levels.nim`, on level load:
- Compute act from level number (1–6=1, 7–12=2, 13–18=3, 19–24=4, 25–30=5)
- Call `audio.setActPalette(ActPalettes[actIndex])`

## Files

`src/systems/audio.nim`, `src/constants.nim`, `src/game.nim`

## Testing

Play levels 1 and 7 back-to-back: music noticeably shifts tone between acts. Cross an act boundary mid-session: smooth 2–3s crossfade rather than an abrupt switch. `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0060-per-act-tonal-palettes

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Three-file change with well-specified instructions; the crossfade interpolation in the audio callback is the trickiest part but the ticket provides clear implementation details, likely one attempt with small risk of a retry for audio artifacts.
