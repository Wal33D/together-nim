---
id: "0163"
title: "Footstep sounds"
filename: "0163-footstep-sounds.md"
area: audio-gameplay
priority: low
---

**Area:** audio-gameplay

**Context:** Characters moving on the ground produce no sound. Subtle footsteps add rhythm and weight — they should be subliminal rather than prominent.

**What to do:**

1. Add `footstepTimer: float` field to the character type in `src/entities/character.nim`.

2. Add `soundFootstep` to `SoundKind` with character-based synthesis parameters:
   | Character | Freq | Duration | Amplitude |
   |-----------|------|----------|-----------|
   | Bruno | 120 Hz | 15 ms | 0.06 |
   | Pip | 400 Hz | 10 ms | 0.03 |
   | Cara | 350 Hz | 8 ms | 0.04 |
   | Luca / Felix / Ivy | 200–280 Hz | 12 ms | 0.04 |

3. Define footstep constants in `src/constants.nim`:
   ```nim
   const
     FootstepMinInterval = 0.20   # seconds between steps at full speed
     FootstepMaxInterval = 0.30   # seconds between steps at low speed
     FootstepSpeedThreshold = 50.0  # px/s minimum to produce sound

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0163-audio-gameplay

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Well-specified addition to 3-4 files following the established SoundKind synthesis pattern — timer field, constants, enum variant, and game loop wiring are all straightforward with exact parameter values provided.
