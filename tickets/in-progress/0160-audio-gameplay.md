---
id: "0160"
title: "Musical menu hover notes"
filename: "0160-musical-menu-hover-notes.md"
area: audio-gameplay
priority: low
---

**Area:** audio-gameplay

**Context:** Menu hover plays a generic click. Each button should play a distinct musical note so navigation up/down the menu forms a pleasant scale.

**What to do:**

1. Add `playMenuHoverNote(buttonIndex: int)` proc in `src/systems/audio.nim`. Note mapping:
   ```nim
   const MenuHoverFreqs = [261.6, 329.6, 392.0, 440.0, 523.3]  # C4 E4 G4 A4 C5

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0160-audio-gameplay

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Two-file change extending existing audio synthesis patterns — adds a frequency array lookup and envelope in audio.nim, passes button index in ui.nim, with all patterns already established.

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Two-file change extending existing audio synthesis patterns — adds a frequency array lookup and envelope in audio.nim, passes button index in ui.nim, with all patterns already established.
