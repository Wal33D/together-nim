---
id: "0164"
title: "Interactive element sounds — buttons and exits"
filename: "0164-interactive-element-sounds.md"
area: audio-gameplay
priority: medium
---

**Area:** audio-gameplay

**Context:** Buttons and exits give no audio feedback. Distinct sounds for press, release, and exit-reached complete the interaction loop alongside existing visual effects (C-05 shimmer, C-14 depress).

**What to do:**

1. Add to `SoundKind`: `soundButtonPress`, `soundButtonRelease`.

2. **Button press** synthesis (played when a character steps onto a pressure plate):
   - 800 Hz spike (2 ms) followed by 200 Hz resonance (20 ms). Amplitude 0.10.
   - Bruno (`abilityStrong`) variant: 400 Hz spike, 100 Hz resonance, 25 ms. Amplitude 0.10.

3. **Button release** synthesis (character leaves the plate):
   - Sweep 200 Hz → 400 Hz over 15 ms. Amplitude 0.06.

4. **Exit reached** — extend the existing `soundExitReached` (or add `soundExitReachedChar`) to be character-aware:
   - Base note from `JumpFreqXxx` constants added in ticket 0158 (e.g. Pip = 600 Hz, Bruno = 150 Hz)
   - Play base note (60 ms) then its fifth (`baseNote × 1.5`, 60 ms). Triangle wave. Amplitude 0.08.
   - If 0158 constants are not yet available, fall back to 440 Hz.

5. Wire in `src/game.nim`:
   - On button state change (pressed → `soundButtonPress`, released → `soundButtonRelease`)
   - On exit-zone contact (`soundExitReachedChar` with character index)

6. Wire Bruno weight-sensitive button check: if `ability == abilityStrong` use the deeper variant.

**Files:** `src/systems/audio.nim`, `src/game.nim`, `src/systems/physics.nim`

**Testing:** Step on a button — click. Step off — softer reverse click. Bruno on a weight button — deeper thud. Character reaches exit — ascending two-note chime unique to that character.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0164-audio-gameplay

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Three files touched with multiple new synthesis cases following established procedural audio patterns, plus event wiring in game.nim for button/exit triggers with character-aware branching — straightforward but moderately scoped, one attempt expected.
