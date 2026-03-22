# Proximity glow blending

**Area:** limbic-resonance

Make character glows proximity-aware: glows expand and brighten when characters are near each other, shrink and dim when alone.

## What exists

`src/systems/renderer.nim` renders a 3-pass additive glow halo per character with fixed scales (1.8× inactive, 2.7× active). Glows do not react to other characters' proximity. Additive blending is already enabled via `BlendMode_Add`, so overlapping glows naturally brighten.

`src/entities/character.nim` has no proximity-derived glow state.

## What to do

**Add fields to `Character` in `src/entities/character.nim`:**
- `glowScale: float` — current glow scale multiplier (default 1.8).
- `glowAlpha: float` — current glow base alpha (default 0.15).

**Proximity calculation in `src/game.nim`** (playing state, after physics, before rendering):
- For each character, compute `minDistToAny: float` = minimum distance to any other non-dying character.
- Store result in a local array (precomputed once per frame, reused for both rendering and audio).

**Smooth lerp** of `glowScale` and `glowAlpha` toward targets at 4.0/s:
- **Alone (minDistToAny > 120px):** target scale = 1.2, target alpha = 0.08.
- **Companion (minDistToAny ≤ 120px):** target scale = `1.8 + 1.0 * (1.0 - minDistToAny / 120.0)`, target alpha = `0.15 + 0.10 * (1.0 - minDistToAny / 120.0)`.
- **Full group (all active characters within 120px of at least one other):** additional warm gold tint: blend character color with `#FFD700` at 15% using Chroma `mix()`, and multiply alpha by 1.3 (capped at 0.25 to avoid blow-out).

**Renderer change:** in the glow pass in `src/systems/renderer.nim`, replace the hard-coded `glowScale`/`glowAlpha` lookups with `ch.glowScale` and `ch.glowAlpha`.

**Blow-out prevention:** when more than 3 characters are nearby, divide per-character glow alpha by `sqrt(nearbyCount)` to prevent additive accumulation from washing out to white.

**Files:** `src/entities/character.nim` (new fields), `src/game.nim` (precompute min distances, lerp glow state), `src/systems/renderer.nim` (use dynamic glow values)

## Testing

Two characters far apart: glows are dim and small. Move them together: glows expand and brighten smoothly as they approach. All 6 together: warm gold tint appears, rich overlapping light. Separate them: glows smoothly shrink back. `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0076-proximity-glow-blending

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Three-file change with well-specified formulas and thresholds; moderate logic for proximity calculation, three-state lerp, and blow-out prevention, but the detailed spec and existing additive blending infrastructure reduce ambiguity to likely one attempt.
