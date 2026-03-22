# Happy bounce on level complete

**Area:** emotional-expression

When all characters reach their exits, each character plays a staggered happy bounce animation before the level transition fires.

## What exists

`src/game.nim` detects the win condition (`allAtExit`) and transitions to `levelWin` state with a `levelWinTimer` counting up. The level transition (fade-out) fires after the tween completes. Characters at exits have `contentment: float` and `atExit: bool`. Squash/stretch is already supported via `squashX`/`squashY` on `Character`.

## What to do

**Add fields to `Character` in `src/entities/character.nim`:**
- `celebrateTimer: float` — counts down from a stagger delay, then triggers the bounce.
- `celebrating: bool` — true while the bounce sequence is active.

**On win condition detection in `src/game.nim`** (the `allAtExit` block):
- For each character at index i, set `celebrateTimer = float(i) * 0.1` (100ms stagger per character).

**In `updateAnimation()` in `src/entities/character.nim`,** handle celebration:
- Count down `celebrateTimer`. When it reaches 0 and `celebrating` is not yet active:
  - Set `celebrating = true`.
  - Apply squash/stretch: `squashY = 0.8` (compress down).
- After the compress phase (0.08s): spring to `squashY = 1.15` (overshoot).
- Let the existing squash/stretch lerp recover to 1.0 naturally over ~0.4s.
- Clear `celebrating` when `squashY` is within 0.02 of 1.0.

**Mouth expression (if F-01 faces are implemented):** when `celebrating = true`, render the mouth as an upward arc (a taller filled rect, `height: 3`, shifted 1px upward) instead of the flat neutral line.

**Files:** `src/entities/character.nim` (new fields + celebration logic), `src/game.nim` (trigger celebration on win), `src/systems/renderer.nim` (happy mouth if faces exist)

## Testing

Complete a level with multiple characters. Verify: bounces fire in staggered sequence (100ms apart), each character compresses then overshoots before settling. Verify mouth changes to a taller rect during the bounce if F-01 is implemented. `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0069-happy-bounce-level-complete

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Three-file change adding celebration state fields, staggered trigger logic, and a phase-based bounce animation, but all values are precisely specified and it builds directly on existing squash/stretch and win-detection systems, so one attempt should suffice.
