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
