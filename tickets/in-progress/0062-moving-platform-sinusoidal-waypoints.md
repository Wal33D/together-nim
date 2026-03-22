# Moving platform sinusoidal interpolation and waypoints

**Area:** audio-gameplay

Upgrade the existing moving platform system (added in ticket 0027) from linear two-point ping-pong to sinusoidal interpolation with multi-waypoint support.

## Background

Ticket 0027 implemented moving platforms using `startX/Y, endX/Y, speed, currentT` with linear lerp and ping-pong. The area spec calls for:
- `waypoints: seq[Vec2]` (multiple waypoints, not just two endpoints)
- Sinusoidal interpolation: `sin` ease for smooth acceleration/deceleration at endpoints
- Loop or ping-pong on reaching the last waypoint

## What to do

### Update `MovingPlatform` type in `src/entities/level.nim`

Change from startX/Y + endX/Y fields to:
```nim
MovingPlatform* = object
  rect*: Rect              # current AABB (bumpy Rect) — updated each frame
  waypoints*: seq[Vec2]    # positions to move between (vmath Vec2)
  speed*: float            # px/s
  currentWaypoint*: int    # index of current origin waypoint
  progress*: float         # 0.0–1.0 between current and next waypoint
  pingPong*: bool          # true = reverse, false = loop
  forward*: bool           # direction for ping-pong
```

Provide a migration: update the existing `newMovingPlatform` constructor to build a 2-element `waypoints` seq from the old startX/Y, endX/Y params so existing level data still compiles.

### Sinusoidal interpolation

In `src/systems/physics.nim` moving platform update:
```nim
let dist = length(waypoints[next] - waypoints[current])
progress += dt * speed / dist
if progress >= 1.0:
  progress -= 1.0
  advance waypoint index (loop or ping-pong)

# Sinusoidal ease: smooth accel/decel at endpoints
let t = (1.0 - cos(progress * PI)) / 2.0   # maps 0→1 with sin ease
rect.xy = lerp(waypoints[current], waypoints[next], t)
```

Use vmath's `Vec2` for waypoint positions and `lerp`. Use bumpy's `Rect` for the platform AABB.

### Update level data

Update the 3 levels that currently use moving platforms to use the new `waypoints` seq constructor. Verify they still compile and work.

### Visual indicator

In `src/systems/renderer.nim`, render small dots or tick marks along the travel path between waypoints (the spec mentions a "directional indicator"). Draw 2–3 small rects at evenly spaced positions along the `waypoints[i] → waypoints[i+1]` segment, in a lighter shade of the platform color.

## Files

`src/entities/level.nim`, `src/systems/physics.nim`, `src/systems/levels.nim`, `src/systems/renderer.nim`

## Testing

- `make test` passes (existing moving platform physics tests should still pass; update expected values if interpolation changes positions)
- Manual: platforms move smoothly with gentle ease-in/ease-out at each endpoint instead of constant-speed linear motion
- Multi-waypoint (add a test platform with 3+ waypoints to one level) works correctly

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0062-moving-platform-sinusoidal-waypoints

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Four-file change upgrading an existing moving platform system with well-specified formulas and migration path; moderate integration risk from modifying live physics but exact code snippets reduce ambiguity, one attempt expected.
