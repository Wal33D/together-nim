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

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file task exporting an existing pure function and adding unit tests for it — straightforward math helper with no cross-module integration risk, one attempt expected.
