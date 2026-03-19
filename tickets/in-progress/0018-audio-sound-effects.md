# Implement sound effects using SDL2 audio

**Area:** narration

Create `src/systems/audio.nim` using SDL2's built-in audio (no SDL2_mixer dependency — use raw SDL2 audio callbacks to generate sounds procedurally):

1. Initialize SDL2 audio subsystem (INIT_AUDIO already called in together.nim)
2. Create a simple tone generator that produces short sine wave beeps at different frequencies
3. Sound effects to implement:
   - Jump: short rising tone (300hz -> 500hz, 80ms)
   - Land: short low thud (100hz, 50ms, with quick decay)
   - Death: descending tone (400hz -> 100hz, 200ms)
   - Level complete: ascending arpeggio (300, 400, 500, 600hz, 400ms total)
   - Character switch: quick click (800hz, 30ms)
   - Exit reached: gentle chime (600hz, 150ms)
4. Use SDL2 AudioCallback with a simple mixer that blends active sounds
5. `playSound*(sound: SoundKind)` proc called from game.nim at appropriate moments
6. Wire into game.nim: play jump sound when jumping, land sound when triggerLanding, death on respawn, complete on level win, switch on character change

Keep it simple — procedural sine waves, no WAV files needed.

## Acceptance criteria
- Sound effects play at correct game moments
- No audio glitches or pops
- Audio can be generated without external files
- `make test` passes

**Worktree:** /var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0018-audio-sound-effects
