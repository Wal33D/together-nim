---
id: "0118"
title: "Assert moving platforms present in Act 3–5 levels"
filename: "0118-moving-platforms-in-acts-3-5.md"
status: ready
priority: low
area: audio-gameplay
---

**Area:** audio-gameplay

## Context

The D-04 area note says moving platforms are "introduced in Act 3, levels 13+." There is no automated assertion that levels 13, 14, and 15 each contain at least one moving platform — making it easy for an edit to accidentally strip them. The existing physics tests cover platform *behaviour*; this ticket covers level *data* correctness.

## What to do

In `tests/test_level.nim` (create the file if it does not exist, adding `--path:"../src"` to `tests/config.nims` if not already present), add a suite `"level moving platform presence"`:

```nim
import unittest
import "../src/systems/levels"

suite "level moving platform presence":
  test "level 13 has at least one moving platform":
    check level13.movingPlatforms.len >= 1

  test "level 14 has at least one moving platform":
    check level14.movingPlatforms.len >= 1

  test "level 15 has at least one moving platform":
    check level15.movingPlatforms.len >= 1

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0118-audio-gameplay

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single test file creation with straightforward assertions checking level data fields, minimal integration risk since it only reads existing level definitions.
