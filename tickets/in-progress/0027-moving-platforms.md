# Implement moving platforms

**Area:** physics
**Depends:** 0016

Add moving platform support:
1. New type `MovingPlatform` in level.nim: startX, startY, endX, endY, speed (0.0-1.0), currentT (interpolation)
2. In physics.nim: update moving platforms each frame (lerp between start and end positions, ping-pong)
3. Characters standing on a moving platform inherit its velocity (ride the platform)
4. Add moving platforms to levels 14, 18, 22 (or create new test levels)
5. Render moving platforms with a slightly different color (lighter gray) to distinguish from static

## Acceptance criteria
- Moving platforms move smoothly between start and end points
- Characters ride moving platforms without sliding off
- At least 3 levels use moving platforms
- `make test` passes

**Worktree:** /private/var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0027-moving-platforms

## Prediction
- predicted_difficulty: hard
- predicted_duration_minutes: 28
- reasoning: Cross-module changes across level types, physics update loop, collision/riding logic, rendering, and 3+ level data files; the platform-riding velocity inheritance has integration risk with existing physics, likely requiring 2 attempts.
