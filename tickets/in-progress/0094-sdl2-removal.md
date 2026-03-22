```markdown
---
id: "0094"
title: "Fix quoted import paths in test_gamepad.nim"
filename: "0094-fix-gamepad-test-imports.md"
status: ready
priority: low
---

**Area:** sdl2-removal

## Context

`tests/test_gamepad.nim` imports project modules using quoted relative paths:

```nim
import "../src/game"
import "../src/constants"
import "../src/systems/gamepad"
import "../src/entities/character"

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0094-sdl2-removal

## Prediction
- predicted_difficulty: trivial
- predicted_duration_minutes: 4
- reasoning: Single-file fix changing quoted relative import paths to standard Nim module paths in test_gamepad.nim — a mechanical find-and-replace with no logic changes.
