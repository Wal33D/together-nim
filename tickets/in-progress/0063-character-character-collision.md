# Character-character AABB collision

**Area:** character-collision

Add a character-character collision pass to `updatePhysics()` so characters cannot pass through each other.

## What exists

`updatePhysics()` in `src/systems/physics.nim` resolves character-vs-platform collisions per character but has no character-character pass. Characters currently pass through each other.

The existing `intersects(a, b: Rect)` helper and `resolveCollision()` logic are reusable, but `resolveCollision` is written for one mutable character against a fixed rect — a new symmetric variant is needed.

## What to do

After the existing platform and moving-platform collision pass in `updatePhysics()`, add a character-character collision pass:

- Iterate all unique pairs (i, j) where i < j (N*(N-1)/2 checks, max 15 for 6 characters).
- Skip pairs where either character `isDying()` or `isRespawning()`.
- Characters with `atExit = true` remain solid — do not skip them.
- For each overlapping pair, compute penetration on each axis:
  - `overlapX = min(a.x+a.w - b.x, b.x+b.w - a.x)`
  - `overlapY = min(a.y+a.h - b.y, b.y+b.h - a.y)`
- Prefer vertical resolution when `overlapY <= overlapX + 4.0` (4px tolerance): this makes characters land on top rather than slide sideways.
- Push each character by half the penetration in opposite directions (50/50 split).
- After vertical resolution upward: if a character was pushed up (its new y < old y), set `grounded = true`, `vy = 0`, `jumpCount = 0`, `coyoteTimer = 0`.
- Iterate pairs in consistent order (by character index i < j) to avoid jitter.
- One pass only — no iterative solver.

**Files:** `src/systems/physics.nim`

## Testing

`make test` — add unit tests:
1. Place two characters overlapping horizontally, run one physics step, verify they no longer intersect and are side by side.
2. Place character A directly above character B with downward velocity; run one physics step; verify A lands on B (`grounded = true`), characters are no longer overlapping.
3. Verify dying/respawning characters are skipped (no collision resolution applied to them).

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0063-character-character-collision

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file physics change with well-specified AABB pair iteration and resolution logic, plus three unit tests; moderate algorithmic complexity but clear formulas reduce ambiguity, one attempt expected.
