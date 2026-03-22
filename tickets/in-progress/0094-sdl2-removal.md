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
