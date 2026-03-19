# Implement procedural ambient background music

**Area:** narration
**Depends:** 0018

Create `src/systems/soundtrack.nim` that generates gentle ambient music procedurally:

1. Layer 3-4 slow sine wave oscillators at harmonious frequencies (C major: 130.8, 164.8, 196.0, 261.6 Hz)
2. Each oscillator fades in/out slowly over 4-8 seconds (volume envelope)
3. Very low volume (amplitude 0.05-0.1) — background ambience, not foreground
4. Slight detuning between oscillators creates warm beating effect
5. Mix into the existing SDL2 audio callback from audio.nim
6. `startMusic*()` and `stopMusic*()` procs
7. Start music when game enters playing state, stop on menu/pause
8. Optional: vary the harmonics slightly based on how many characters are at their exits (more characters = warmer sound)

The music should feel contemplative and warm, like Thomas Was Alone's ambient soundtrack — not melodic, just atmospheric.

## Acceptance criteria
- Gentle ambient tones play during gameplay
- Music stops when paused or on menu
- Sound is pleasant and non-intrusive
- Doesn't conflict with sound effects
- `make test` passes

**Worktree:** /var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0019-ambient-music
