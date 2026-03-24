---
id: "0161"
title: "Level complete act-themed fanfare"
filename: "0161-level-complete-fanfare.md"
area: audio-gameplay
priority: medium
---

**Area:** audio-gameplay

**Context:** `soundLevelComplete` plays a fixed 300-400-500-600 Hz arpeggio. It should use the current act's tonal palette so the celebration feels emotionally consistent with the act.

**What to do:**

1. Modify the `soundLevelComplete` synthesis case in `src/systems/audio.nim` to accept or read the current act index and look up the corresponding `TonalPalette`.

2. Derive the 4-note fanfare from the palette:
   - Note 1: palette root
   - Note 2: palette third
   - Note 3: palette fifth
   - Note 4: root × 2.0 (octave)

3. Playback parameters:
   - Waveform: triangle (warmer than sine)
   - Notes 1–3: 80 ms each, 20 ms overlap with next note (legato)
   - Note 4: 120 ms with gentle vibrato (±3 Hz at 6 Hz rate)
   - Amplitudes: 0.12, 0.15, 0.18, 0.22 (slight swell across notes)

4. Pass the current act index (0–4) into the sound trigger. Obtain it from game state at the point where level-complete is signalled.

5. If `soundLevelComplete` is currently a simple `SoundKind` enum value, replace the call site with `playLevelCompletefanfare(actIndex: int)` proc so the act can be passed.

**Files:** `src/systems/audio.nim`, `src/game.nim`

**Testing:** Complete a level in each act. Act 1 (C major) — warm bright arpeggio. Act 3 (D minor) — subtly darker. Act 4 (A minor) — melancholy. Act 5 (C open fifth) — open and triumphant. Duration stays short (~300 ms total).

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0161-audio-gameplay

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Two-file change building on existing TonalPalette infrastructure (D-02 complete); main work is replacing fixed arpeggio frequencies with palette lookups, adding triangle wave synthesis with vibrato on the final note, and threading the act index from game.nim to the audio proc — moderate synthesis logic but low integration risk since the palette system is already in place.
