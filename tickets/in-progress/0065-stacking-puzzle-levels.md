# Stacking puzzle levels

**Area:** character-collision
**Depends:** 0064

Add 2-3 levels in Act 3 (levels 16-18) that require character stacking to complete.

## What exists

`src/systems/levels.nim` defines 15 levels (Acts 1-3 start). Levels 16-18 (Act 3 middle/end) do not exist. Stacking mechanics are implemented by 0063/0064.

## What to do

Add levels 16-18 to `src/systems/levels.nim` and include them in `allLevels`. Each level requires stacking to complete — a character cannot reach their exit without another character as a stepping stone.

**Level 16 — Stacking tutorial:**
- Characters: pip, bruno
- Layout: a ledge reachable only by Pip standing on Bruno (height of ledge > Pip jump height alone, but reachable with Bruno's 40px boost + Pip jump).
- Bruno exit on the ground floor; Pip exit on the high ledge.
- Narration: "Bruno held steady. He knew they needed him exactly where he was."

**Level 17 — Three-character stack:**
- Characters: pip, luca, bruno
- A high platform reachable only with a 3-character stack: Bruno (base, 40px) + Luca (middle, 28px) + Pip (top, double-jumps from Luca's head).
- Exits at different heights so the stack must be assembled and then Pip separates to reach the top exit.
- Narration: "Pip had never been this high. She could see everything from up here."

**Level 18 — Moving platform + stack (optional; include if time permits):**
- Characters: pip, luca, bruno
- Characters must stack on a moving platform to reach a high exit while the platform moves under a low ceiling.
- Narration: "Timing. It was always about timing."

Follow existing level patterns in `src/systems/levels.nim` (Platform, Hazard, Exit arrays; `levelWidth`, `levelHeight`; character spawn offset logic in `loadLevel()`).

**Files:** `src/systems/levels.nim`

## Testing

Visual play-through of each level. Verify:
1. Each level cannot be completed without stacking (if a character tries to reach their exit alone, they cannot).
2. All characters can reach their exits when stacked correctly.
3. `make test` passes (levels compile and `allLevels` is updated to include the new levels).

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0065-stacking-puzzle-levels

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file additive change following existing level patterns, but requires spatial reasoning to design platform layouts that enforce stacking constraints (correct heights, exit placements), likely one attempt with possible minor adjustments.
