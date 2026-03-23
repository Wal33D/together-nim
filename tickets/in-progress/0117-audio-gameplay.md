---
id: "0117"
title: "Add per-character acceleration unit tests"
filename: "0117-per-character-acceleration-tests.md"
status: ready
priority: medium
area: audio-gameplay
---

**Area:** audio-gameplay

## Context

D-03 added ground-acceleration ramping, but no unit tests verify that each character's distinct `moveSpeed()` actually produces different acceleration behaviour. The area description requires confirming "each character's movement still feels distinct." Without tests this is invisible to CI.

## What to do

In `tests/test_physics.nim`, add a new suite `"per-character acceleration"`:

- **Reach different max speeds** — give Pip and Bruno each `inputDir = 1`. Run enough frames for both to reach terminal horizontal speed. Assert that `abs(pip.vx) < abs(bruno.vx)` (or whatever the correct ordering is given their respective `moveSpeed()` values). The point is that two characters with different `moveSpeed()` reach different caps.
- **Air-control factor is applied** — place a character airborne with `inputDir = 1`. After one frame the velocity gain should be `≈ (moveSpeed / GroundAccelTime) * AirControlFactor * dt`, not the full ground rate. Assert the actual delta is less than the ground-only value.
- **Deceleration** — set a character's `vx` to their `moveSpeed()`, set `inputDir = 0`, run one frame. Assert `vx` decreased by approximately `moveSpeed / GroundDecelTime * dt` (within ±5 %).

Use the existing `newCharacter("pip")` / `newCharacter("bruno")` helpers, `FIXED_TIMESTEP`, and `GroundAccelTime`, `GroundDecelTime`, `AirControlFactor` constants from `src/constants.nim`.

## Files

`tests/test_physics.nim`, `src/constants.nim` (read-only reference)

## Testing

`make test` — new tests must pass; existing tests must not regress.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0117-audio-gameplay

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single-file addition of three well-specified test cases to an existing test file using existing helpers and constants, with clear assertion logic spelled out in the ticket.

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single-file addition of three well-specified test cases to an existing test file using existing helpers and constants, with clear assertion logic and expected values spelled out in the ticket.
