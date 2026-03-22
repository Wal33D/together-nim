```markdown
---
id: "0093"
title: "Fix AXIS_DEADZONE constant to PascalCase"
filename: "0093-fix-axis-deadzone-pascalcase.md"
status: ready
priority: low
---

**Area:** sdl2-removal

## Context

`src/systems/gamepad.nim` defines `AXIS_DEADZONE* = 8000'i16`, which uses
SCREAMING_SNAKE_CASE. AGENTS.md requires all constants to use PascalCase.
`tests/test_gamepad.nim` references the constant by name in a test
(`"AXIS_DEADZONE constant is reasonable"`), so it must be updated in both
files.

## Task

1. In `src/systems/gamepad.nim`, rename `AXIS_DEADZONE` to `AxisDeadzone`.
2. In `tests/test_gamepad.nim`, update the reference on the line
   `check AXIS_DEADZONE > 0` / `check AXIS_DEADZONE < 16000`, and rename
   the test description string to `"AxisDeadzone constant is reasonable"`.
3. Confirm no other files reference the old name (`grep -r AXIS_DEADZONE`).

## Acceptance

- `nim c src/together.nim` compiles without error.
- `nim c -r tests/test_gamepad.nim` passes all tests.
- No remaining use of `AXIS_DEADZONE` anywhere in the repo.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0093-sdl2-removal

## Prediction
- predicted_difficulty: trivial
- predicted_duration_minutes: 4
- reasoning: Simple find-and-replace rename of a single constant across two files with no logic changes, guaranteed to succeed in one attempt.
