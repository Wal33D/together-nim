**Filename:** 0142-fall-stretch-movement-lean.md

# B-09c · Fall stretch and movement lean

**Area:** menu-ui
**Priority:** High

## Background

`src/entities/character.nim` has `squashX`, `squashY` fields for squash/stretch but no `rotation` field. The spec requires: (1) vertical stretch while falling fast (proportional to `vy`), (2) a subtle movement lean (2–3° tilt in movement direction), (3) Cara wall-slide compress. These are all additive deformations layered on top of existing squash/stretch.

The renderer draws characters using `drawWidth()`/`drawHeight()` via `drawX()`/`drawY()` in `src/systems/render_backend.nim`. Rotation must be applied at the draw call site anchored to center-bottom (feet stay planted).

## What to do

### 1. Add `rotation` field to `Character` in `src/entities/character.nim`

```nim
rotation*: float    # visual tilt in degrees; positive = lean right. Anchored at center-bottom.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0150-b-09c-fall-stretch-and-movement-lean
