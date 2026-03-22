```markdown
---
id: "0095"
title: "Export and unit-test normalizeAxis in gamepad system"
filename: "0095-test-normalize-axis.md"
status: ready
priority: low
---

**Area:** sdl2-removal

## Context

`src/systems/gamepad.nim` contains the pure math helper:

```nim
proc normalizeAxis(value: int, logMin: int, logMax: int): int16 =
  ## Normalize a HID axis value from [logMin, logMax] to -32768..32767.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0095-sdl2-removal
