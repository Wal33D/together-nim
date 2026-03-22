---
id: "0128"
title: "Update SoundKind test to cover all 10 enum values"
filename: "0128-update-soundkind-test-coverage.md"
area: sdl2-removal
status: ready
priority: low
---

**Area:** sdl2-removal

## Context

`tests/test_audio.nim` contains:

```nim
test "SoundKind enum has all required values":
  let kinds = [soundJump, soundLand, soundDeath, soundLevelComplete,
               soundCharSwitch, soundExitReached]
  check kinds.len == 6
