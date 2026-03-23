---
id: "0127"
title: "Fix stale SDL2 comment in test_audio.nim"
filename: "0127-fix-stale-sdl-comment-in-test-audio.md"
area: sdl2-removal
status: ready
priority: low
---

**Area:** sdl2-removal

## Context

`tests/test_audio.nim` line 22 still contains a stale SDL2 reference:

```nim
# Audio is not open (SDL not initialised in unit tests).

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0127-audio-is-not-open-sdl-not-initialised-in-unit-tests

## Prediction
- predicted_difficulty: trivial
- predicted_duration_minutes: 3
- reasoning: Single comment edit on one line in a test file, replacing an outdated SDL2 reference with the correct CoreAudio/macOS wording.
