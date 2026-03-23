---
id: "0129"
title: "Fix quoted import path in audio.nim"
filename: "0129-fix-quoted-import-in-audio.md"
area: sdl2-removal
status: ready
priority: low
---

**Area:** sdl2-removal

## Context

`src/systems/audio.nim` uses a quoted relative import:

```nim
import
  "../constants"

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0129-sdl2-removal

## Prediction
- predicted_difficulty: trivial
- predicted_duration_minutes: 3
- reasoning: Single-file fix changing a quoted relative import path to a standard unquoted import in audio.nim, no logic changes needed.
