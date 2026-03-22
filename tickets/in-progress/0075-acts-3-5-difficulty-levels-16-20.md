# Acts 3-4 levels 16-20

**Area:** friendship-narrative
**Depends:** 0064

Add levels 16-20 to complete Act 3 and begin Act 4. These levels require stacking (E-02, ticket 0064) and use moving platforms (already implemented).

Note: Levels 21-30 are addressed by tickets 0025 and 0026 (ensure their act labels and narration align with game.nim's act structure: Act 4 = levels 19-24, Act 5 = levels 25-30).

## What exists

`src/systems/levels.nim` has 15 levels (levels 1-15). Level 16-20 are missing. Moving platforms are fully implemented. Character stacking is implemented by tickets 0063/0064.

## What to do

Add levels 16-20 to `src/systems/levels.nim` and include them in `allLevels`.

**Act 3 continuation (levels 16-18) — Challenge theme:**

- **Level 16 "Trust the Base":** Stacking required — Bruno as a stepping stone for Pip and Luca to reach platforms they can't reach alone. A tight platform arrangement forces using Bruno. Narration: "The hardest thing is standing still so others can move."
- **Level 17 "In Motion":** Moving platforms + precise jumps for multiple characters. Multiple routes reward different abilities (Cara's wall jump, Luca's float). Narration: "Movement is not always forward. Sometimes it is together."
- **Level 18 "The Capstone":** Combined stacking + moving platforms. All 3 characters (pip, luca, bruno) must cooperate: stack on a moving platform to reach a high exit. Harder timing. Narration: "They had learned to trust each other. Now they had to trust the moment."

**Act 4 start (levels 19-20) — Separation theme:**

- **Level 19 "Two Worlds":** Pip and Bruno on opposite sides of the level, separated by a wide gap. Each side has a button only reachable from that side, which opens a door for the other character. They must cooperate to open each other's paths. All 6 characters: split 3+3 across the gap. Narration: "They were apart. The world felt wrong like that."
- **Level 20 "Narrow Paths":** Tight corridors that require specific abilities — Cara must wall-jump through a vertical shaft, Luca must float slowly through a low gap, Bruno can press a heavy button to open the final door. Narration: "Each one was made for something specific. Together, they were made for everything."

Follow existing level patterns in `src/systems/levels.nim`. Each level must be completable — trace every character's path to their exit before finalizing.

**Files:** `src/systems/levels.nim`

## Testing

`make test` passes. Each new level compiles and `allLevels` is updated (now 20 levels). Visual verification: each level is completable, abilities are meaningfully used, no level is trivially easy or accidentally impossible.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0075-acts-3-5-difficulty-levels-16-20

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file change adding 5 level definitions following existing patterns in levels.nim, but requires careful spatial reasoning for platform/exit placement and ensuring each level is completable with the specified mechanics (stacking, moving platforms, split paths).
