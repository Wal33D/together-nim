# Character faces

**Area:** emotional-expression

Add tiny dot eyes and a subtle mouth to each character's rendered rectangle.

## What exists

`src/systems/renderer.nim` renders characters as solid filled colored rectangles with squash/stretch, glow, and contentment overlays. No facial features exist. Characters have `facingRight: bool` and `drawX()`, `drawY()`, `drawWidth()`, `drawHeight()` procs for squash/stretch-correct positions.

Chroma is available as a project dependency for color manipulation (darken, lighten, mix).

## What to do

In the character render loop in `src/systems/renderer.nim`, after drawing the character body rect and before drawing the active border, add eye and mouth rendering. Use `drawFilledRect()` from `render_backend.nim`.

**Eyes:**
- Radius: `max(2, ch.width div 12)` (integer; 2px for small characters, 3px for Bruno).
- A 2px-radius eye is approximated as a 4×4 filled rect; 3px as a 6×6 rect.
- Horizontal separation: `ch.width / 3` between eye centers, centered on `drawX() + drawWidth() / 2`.
- Vertical position: `drawY() + drawHeight() * 0.25`.
- White fill, then a 1px smaller dark pupil rect offset 1px in the facing direction.
- Pupil color: `(r: 30, g: 30, b: 30)`.

**Mouth:**
- Position: `drawY() + drawHeight() * 0.72`.
- Width: `drawWidth() * 0.25`, height: 2px.
- Center horizontally on the character.
- Color: darken the character's color by 30% using Chroma's `darken()` on the ColorHSL representation, then convert back.
- Default expression: flat horizontal line (neutral).

**Depth order:** eyes and mouth render on top of the character body but under the active white border and glow. Insert them after the character body fill block, before `drawOutlineRect()`.

**During death/respawn:** skip face rendering (the `continue` before decorations already handles this).

**Files:** `src/systems/renderer.nim`

## Testing

Visual: all 6 characters show visible eyes and a mouth. Eyes shift direction when facing changes. Features scale with character size (Bruno has larger eyes than Cara). Squash/stretch deformation moves features with the character body.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0066-character-faces

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single-file additive rendering code in an existing loop with explicit positioning formulas provided, no new state or cross-module changes, one attempt expected.
