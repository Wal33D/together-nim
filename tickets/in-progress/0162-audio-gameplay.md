---
id: "0162"
title: "Act transition musical stinger"
filename: "0162-act-transition-stinger.md"
area: audio-gameplay
priority: medium
---

**Area:** audio-gameplay

**Context:** When the game enters the `actTitle` state (act boundary), a brief dramatic stinger should mark the new act, then ambient music resumes in the new palette.

**What to do:**

1. Add `soundActTransition` to the `SoundKind` enum and add a synthesis case.

2. Stinger parameters for the new act's palette:
   - Two simultaneous notes: root and fifth (root × 1.5)
   - Duration: 0.8 s with 0.3 s decay tail
   - Waveform: 70% sine + 30% triangle (mix in synthesis loop)
   - Amplitude: 0.20
   - Pitch bend: start 10 cents flat (`freq × 0.994`), ramp to true pitch over 0.2 s

3. Sequence in `src/game.nim` when `actTitle` state is entered:
   a. Begin fading out ambient music over 0.3 s (use the existing fade mechanism)
   b. Play `soundActTransition` with the new act index
   c. After 0.8 s the stinger completes and the existing D-02 crossfade resumes the new palette's ambient bed

4. Pass the new act index (0–4) to the stinger call so it can look up the correct `TonalPalette` frequencies.

**Files:** `src/systems/audio.nim`, `src/game.nim`

**Testing:** Trigger an act boundary (complete the last level of an act). Hear: ambient fade → stinger in new act's key (slight flat entrance) → ambient resumes. Stinger should feel like a narrative punctuation mark, not a jarring interrupt.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0162-audio-gameplay

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 17
- reasoning: Two-file change adding a new SoundKind with moderately complex synthesis (dual-waveform mixing, pitch bend, simultaneous notes) plus game.nim wiring, but builds directly on existing TonalPalette infrastructure and fade mechanisms from D-02.
