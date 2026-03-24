---
id: "0116"
title: "Add unit tests for control-curve acceleration"
filename: "0116-control-curve-tests.md"
area: audio-gameplay
status: ready
---

**Area:** audio-gameplay

## Context

`GroundAccelTime`, `GroundDecelTime`, and `AirControlFactor` constants are defined in
`src/constants.nim` and the acceleration/deceleration logic is implemented in
`src/systems/physics.nim` (`updatePhysics`). However, `tests/test_physics.nim` contains
no tests that exercise these control-curve values. A coding agent on another ticket could
inadvertently break the feel by changing physics constants with no test failures.

## What to do

Add a `"control curve acceleration"` suite to `tests/test_physics.nim` covering:

1. **Velocity ramps up gradually** — place a grounded character with `inputDir = 1` and
   zero initial `vx`. After a single `FIXED_TIMESTEP` frame, `vx` must be greater than 0
   but strictly less than `c.moveSpeed()` (acceleration is not instant).

2. **Deceleration reaches zero in fewer frames than acceleration reaches max** — run a
   character up to near-max speed, then clear `inputDir = 0`. Count frames to reach
   `vx ≈ 0`. Separately, start from `vx = 0` with `inputDir = 1` and count frames to
   reach `vx ≥ moveSpeed() * 0.95`. Assert `decelFrames < accelFrames`.

3. **Air control reduces horizontal acceleration** — compare `vx` after one frame with
   `inputDir = 1` while grounded vs. while airborne (same initial state). Assert
   `airborneVx < groundedVx` (air factor < 1.0 means less acceleration per frame).

Use `newCharacter("pip")` for all tests. Each test needs a minimal `Level` with at least
a ground platform to be able to set `grounded = true` reliably (or set `grounded`
directly where the test is solely about the acceleration formula, not landing).

## Files

- `tests/test_physics.nim` — add the new suite here

## Testing

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0119-audio-gameplay

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file test addition requiring understanding of physics system internals and careful setup of test fixtures (character, level, grounded state), but no production code changes — moderate logic complexity with frame-counting assertions, one attempt expected.
