---
id: "0165"
title: "Death dissolve tone — gentle descending sweep"
filename: "0165-death-dissolve-tone.md"
area: audio-gameplay
priority: medium
---

**Area:** audio-gameplay

**Context:** Death should sound like dispersing, not failing. The tone pairs with the existing dissolve particle effect (C-07) and death flash (B-06d) to create a contemplative, non-punishing feel.

**What to do:**

1. Replace or refine the `soundDeath` synthesis case in `src/systems/audio.nim`:

   - **Two detuned oscillators:** both sine, one at `freq`, one at `freq + 3.0`. Sum and halve for gentle beating effect.
   - **Starting frequency:** use the character's `JumpFreqXxx` constant (defined in 0158) or 350 Hz as fallback.
   - **Pitch sweep:** descend from start frequency to `startFreq × 0.60` over 200 ms.
   - **Envelope:** 10 ms attack, 200 ms sustain (with the pitch sweep), 100 ms decay tail.
   - **Amplitude:** 0.08 — soft, not startling.
   - **Noise layer:** add a very low amplitude (0.02) white noise component during the sweep to simulate dissolving texture. Mix with the sine pair.

2. Define constants in `src/constants.nim`:
   ```nim
   const
     DeathSweepRatio  = 0.60   # target frequency as ratio of start
     DeathDetune      = 3.0    # Hz between the two oscillators
     DeathNoiseAmp    = 0.02
     DeathAttackMs    = 10
     DeathSustainMs   = 200
     DeathDecayMs     = 100

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0165-audio-gameplay

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Two-file change adding procedural synthesis logic (detuned oscillators, pitch sweep, noise layer) to an existing soundDeath case, following established audio patterns — moderate DSP complexity but well-scoped, one attempt expected.

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 15
- reasoning: Two-file change adding procedural synthesis logic (detuned oscillators, pitch sweep, noise layer) to an existing soundDeath case in audio.nim plus constants — moderate DSP complexity but well-scoped with clear spec and established patterns, one attempt expected.
