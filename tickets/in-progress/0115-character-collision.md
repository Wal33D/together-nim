---
id: "0113"
title: "Add 3-character stack challenge level (Bruno + Luca + Pip)"
filename: "0113-multi-stack-level.md"
**Area:** character-collision
**Priority:** medium
---

## Goal

Add a new level (level 34) to `src/systems/levels.nim` that requires a 3-character stack to complete. Bruno serves as the base, Luca stands on Bruno, and Pip stands on Luca and double-jumps from Luca's head to reach a very high exit. Exits at different heights force the team to disassemble in a specific order.

## Design

**Characters:** `["pip", "luca", "bruno"]`

**Puzzle mechanic:** The combined height of Bruno (40px) + Luca (28px) + Pip (24px) = 92px. From Luca's head (92px above ground), Pip's double-jump adds ~90-100px more, reaching roughly 190px above the ground. A platform at roughly `y: 265` (195px above ground at `y: 460`) is only reachable this way.

**Exit order / heights:**
- Pip's exit: atop the high platform (~`y: 215`, reachable only by the full stack + double-jump)
- Luca's exit: mid-height platform (~`y: 340`, reachable by Luca alone via float-jump or single jump from Bruno's head)
- Bruno's exit: ground level, far side of the level

**Narration:** `"Pip had never been this high. She could see everything from up here."`

**Constraints:**
- No platform within jumping range of the highest exit except the mid-height one (which requires the stack to reach)
- A gap or wall prevents Pip from reaching the high exit without the stack
- The level should be solvable: after Pip exits, Luca can reach her mid platform; after Luca exits, Bruno walks to his ground exit

**Star challenge:** `timeTarget: 75.0`

## Implementation

1. Add `const level34*` to `src/systems/levels.nim` following the existing `Level(...)` pattern.
2. If ticket 0112 has already been applied, change `array[33, Level]` to `array[34, Level]`; otherwise change `array[32, Level]` to `array[34, Level]` (adding both level33 placeholder and level34, or coordinate with 0112). To avoid coupling, append level34 after whatever the current last level is and expand the array size accordingly.
3. Set `secretX/secretY` to a reachable coin position on the high platform.

Follow the `Level(...)` constant syntax used for existing levels (see level17 "Trust Fall" for a two-character cooperation example).

## Verification

- `make test` must pass.
- The level cannot be completed without forming the 3-character stack: Pip's exit is unreachable from the ground or from Luca alone on the ground.
- All three characters can reach their respective exits in a single playthrough.
- Pip's double-jump ability (not any other character's) is what covers the final gap from Luca's head to the high platform.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0115-character-collision

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single-file data definition adding a new level constant to levels.nim following well-established existing patterns, with all platform positions and design details fully specified in the ticket.
