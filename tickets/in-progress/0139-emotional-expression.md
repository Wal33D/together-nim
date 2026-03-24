**Filename:** 0139-f04b-happy-eye-arcs.md
**Title:** F-04b · Happy eye arcs on level complete
**Area:** emotional-expression
**Depends:** 0138

## Description

During level celebration, replace the normal dot pupils with happy upward-arc eyes to make characters look joyful.

**What to implement:**

1. In `src/entities/character.nim`, confirm `celebrating: bool` is set per-character when level complete fires. No new fields needed.
2. In the eye-rendering section of `src/systems/renderer.nim`, check `character.celebrating`. When true, instead of drawing the white sclera circles + dark pupil dots, draw two small upward-curving arcs (happy eyes). Use **pixie** path drawing (`newPath()`, `arc()` or approximated with a thin upward-curving filled rect).
3. Arc dimensions: roughly 60% of the normal eye width, centered where the eye normally sits. The arc should curve upward (bottom of arc is at eye center, top of arc extends ~2–3px upward).
4. Arcs use the same dark color as the pupils. No sclera drawn when celebrating.
5. Revert to normal eyes when `celebrating` becomes false (level transition clears it).

Use **pixie** (`pixie` library, guzba) for path/arc drawing — already a project dependency for 2D graphics.

**Files:** `src/systems/renderer.nim`, `src/entities/character.nim`

**Testing:** Complete a level with multiple characters. Verify all characters switch to happy upward-arc eyes during the celebration bounce, and revert when the level transitions.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0139-emotional-expression

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 11
- reasoning: Single conditional branch in renderer.nim's eye-drawing section to swap dot pupils for pixie arc paths when celebrating is true; the celebrating field already exists, and arc dimensions are well-specified.
