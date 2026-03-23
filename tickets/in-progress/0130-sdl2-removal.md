---
id: "0130"
title: "Rename AXIS_DEADZONE to AxisDeadzone for PascalCase convention"
filename: "0130-rename-axis-deadzone-to-pascal-case.md"
area: sdl2-removal
status: ready
priority: low
---

**Area:** sdl2-removal

## Context

`src/systems/gamepad.nim` line 22 declares:

```nim
AXIS_DEADZONE* = 8000'i16

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0130-sdl2-removal
