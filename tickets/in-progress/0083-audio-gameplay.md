---
id: "0083"
title: "Add moving platform riding edge-case tests"
filename: "0083-moving-platform-edge-case-tests.md"
area: audio-gameplay
priority: medium
status: ready
---

**Area:** audio-gameplay

## Context

`tests/test_physics.nim` has basic moving platform tests (position update, ping-pong reversal, landing, horizontal riding, multi-waypoint traversal). The D-04 area specifies two edge cases that are not yet covered:

1. **Jump off a moving platform** — after the character jumps, the platform should no longer displace them horizontally.
2. **Platform reversal while character rides** — when a ping-pong platform reverses direction, the rider must follow the new direction correctly without jitter or teleportation.

## What to do

Append two new tests to the `"moving platforms"` suite in `tests/test_physics.nim`.

### Test 1: jumping off a moving platform stops rider displacement

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0083-audio-gameplay

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Appending two focused test cases to an existing test suite in a single file, with clear specifications and existing test patterns to follow — straightforward single-file change, one attempt expected.
