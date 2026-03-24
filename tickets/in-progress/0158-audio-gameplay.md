---
id: "0158"
title: "Per-character jump sounds"
filename: "0158-per-character-jump-sounds.md"
area: audio-gameplay
priority: medium
---

**Area:** audio-gameplay

**Context:** A single `soundJump` plays for every character. Each character should have a unique jump sound matching their personality and size.

**What to do:**

1. Add six new `SoundKind` variants in `src/systems/audio.nim`:
   ```nim
   soundJumpPip, soundJumpLuca, soundJumpBruno,
   soundJumpCara, soundJumpFelix, soundJumpIvy

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0158-audio-gameplay

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Adds 6 new SoundKind enum variants with per-character synthesis parameters in audio.nim and wires character-specific dispatch in game.nim/physics.nim — moderate multi-file change with straightforward pattern-matching logic following existing sound effect conventions.
