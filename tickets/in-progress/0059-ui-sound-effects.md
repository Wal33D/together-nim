# UI sound effects

**Area:** audio-gameplay
**Depends:** 0039

Add procedural UI sound effects wired to menu interactions. Requires the CoreAudio backend (0039) since it extends the audio synthesis system.

## What to do

### New SoundKind values

Add to the `SoundKind` enum in `src/systems/audio.nim`:
```nim
soundMenuHover, soundMenuSelect, soundMenuBack, soundTransitionSwoosh
```

### Synthesis cases

Add synthesis logic for each new sound in the audio callback (the section that switches on `SoundKind`):

- **`soundMenuHover`:** 200Hz sine, 15ms duration, fast exponential decay envelope. Subtle tick.
- **`soundMenuSelect`:** Frequency sweep 400→600Hz over 40ms, linear ramp up. Ascending confirmation tone.
- **`soundMenuBack`:** Frequency sweep 300→200Hz over 40ms, linear ramp down. Descending cancel tone.
- **`soundTransitionSwoosh`:** White noise (random samples in [-1.0, 1.0]) with a lowpass filter sweep: start high (simulate bandpass centered at 800Hz), sweep center down to 200Hz over 200ms. Approximate bandpass with a single-pole IIR lowpass: `output = output * (1 - coeff) + input * coeff` where `coeff` decreases over time. Apply decay envelope (fade out over 200ms).

### Wire to UI events

In `src/systems/ui.nim`:
- `playSound(soundMenuHover)` when menu navigation moves to a new item (selection index changes)
- `playSound(soundMenuSelect)` when a menu item is activated (Enter pressed)
- `playSound(soundMenuBack)` when Escape/back is pressed in any menu
- `playSound(soundTransitionSwoosh)` when a level transition fade-out begins (tie to `TransitionState.fadeOut` in `src/game.nim`)

## Files

`src/systems/audio.nim`, `src/systems/ui.nim`

## Testing

Navigate menus: each directional move produces a quiet hover tick. Press Enter: ascending confirm tone. Press Escape: descending tone. Complete a level: swoosh sound plays as screen fades. Sounds are clean — no clicks or pops at start/end. `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0059-ui-sound-effects

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Multi-file changes across audio.nim and ui.nim with moderate synthesis logic (enum additions, four synthesis cases, UI event wiring), but the patterns are well-defined in the ticket and follow existing SoundKind conventions, so one attempt is likely sufficient.
