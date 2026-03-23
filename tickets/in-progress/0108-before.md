**ID:** 0105
**Slug:** 0105-rename-axis-deadzone-constant
**Title:** Rename AXIS_DEADZONE to AxisDeadzone (PascalCase convention)
**Area:** settings-resolution
**Priority:** low
**Status:** ready

## Goal

`AXIS_DEADZONE` in `src/systems/gamepad.nim` uses SCREAMING_SNAKE_CASE.
AGENTS.md mandates PascalCase for all constants (`AxisDeadzone`).
The test in `tests/test_gamepad.nim` also references the old name.

## Work

In `src/systems/gamepad.nim`, rename the constant:
```nim
# before
AXIS_DEADZONE* = 8000'i16

# after
AxisDeadzone* = 8000'i16

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0108-before
