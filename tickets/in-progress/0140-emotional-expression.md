**Filename:** 0140-f04c-confetti-particles.md
**Title:** F-04c · Confetti tumble particles on level complete
**Area:** emotional-expression
**Depends:** 0138

## Description

Enhance the level-complete particle burst to emit tumbling confetti rectangles instead of plain particles.

**What to implement:**

1. In `src/systems/particles.nim`, add `angle: float` and `angularVelocity: float` fields to the particle type (or the confetti-specific variant).
2. Add a new emission proc `emitConfetti(pos: Vec2, color: Color)` (or extend `emitCompletion()`) that emits 8–10 particles per call with:
   - Random initial `angularVelocity` in roughly ±4.0 rad/s
   - Character color with a slight white tint
   - Lifetime of `0.8s`, gravity-affected
   - Emission position at the character's bounce apex (top of squash/stretch bounding box), not center
3. During rendering, rotate each confetti particle rect by its `angle` (use **pixie** `Context.rotate` or a manual rotation transform). Update `angle += angularVelocity * dt` each frame.
4. In `src/game.nim`, call `emitConfetti` (not the old `emitCompletion`) per character on level win. Combined burst across 6 characters = 48–60 tumbling confetti pieces.
5. Confetti particles must continue rendering during the fade-out transition for visual continuity.

Use **pixie** (`pixie` library, guzba) for any 2D rendering of rotated rects — already a project dependency.
Use **vmath** (`vmath` library, treeform) for Vec2 as used elsewhere in the particle system.

**Files:** `src/systems/particles.nim`, `src/game.nim`

**Testing:** Complete a level. Verify confetti emits from near the top of each character, individual pieces visibly rotate/tumble as they fall, colors are character-tinted, and confetti persists through the fade-out.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0140-emotional-expression

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Two-file change adding rotation fields and a new emission proc to an existing particle system; the pixie rotation rendering for tumbling rects is the main complexity, but the well-structured 328-line particle system reduces integration risk to one attempt.
