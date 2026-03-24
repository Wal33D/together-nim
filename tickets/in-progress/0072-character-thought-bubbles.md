# Character thought bubbles

**Area:** friendship-narrative
**Depends:** 0070

When two characters are idle and within 80px for more than 3 seconds, display a short thought text above one of them.

## What exists

After 0070, the narration system and proximity calculations are available. `src/systems/ui.nim` renders text overlays. Characters have `idleTimer: float` and position data.

## What to do

**Thought bubble data:** define a compile-time table in `src/game.nim` (or a new `src/thoughts.nim`) indexed by a pair key `(minId, maxId)` (sorted character string IDs) mapping to a `seq[string]` of thoughts. Include at minimum:
- pip+bruno: "He's so big... I feel safe." / "I could see everything from up there."
- bruno+pip (bruno thinking): "Must be gentle. She's so small." / "She makes the quiet feel less heavy."
- pip+luca: "How does he float like that?" / "I want to drift too."
- luca+pip: "She bounces so high. I just... float."
- bruno+cara: "She climbs so fast. I can barely look up."
- cara+bruno: "He's like a mountain. Mountains don't need to climb."
- felix+ivy: "She falls so gracefully. I just stand and wait."
- ivy+felix: "He never rushes. I never rush. We understand each other."
- (Add 1-2 entries for each remaining pair using similar tone.)

**Add to `Game`:**
- `thoughtBubble: tuple[text: string, charIdx: int, timer: float, fadeIn: float, fadeOut: float]`
- `thoughtCooldowns: Table[string, float]` — keyed by pair string e.g. `"pip-bruno"`, value = remaining cooldown seconds.

**In `update()` (playing state):**
- If no thought is currently active, check all pairs where both characters are idle (`idleTimer > 3.0`) and within 80px.
- For the first qualifying pair with cooldown expired: pick a random thought for that pair, set `thoughtBubble` with `timer = 3.5s`, `fadeIn = 0.3s`, `fadeOut = 0.5s`, set pair cooldown to 15s.
- Tick cooldowns and `thoughtBubble.timer` each frame; clear when timer hits 0.

**In `src/systems/ui.nim`:** render the thought bubble above the thinking character's head (offset 10px up), small text (smaller than narration), semi-transparent dark rect behind it for readability, alpha driven by fade-in/fade-out state.

**Files:** `src/game.nim` (thought detection + state), `src/systems/ui.nim` (rendering)

## Testing

Place Pip and Bruno idle within 80px for 3+ seconds. Verify thought appears above one of them, holds for ~3s, fades out. Verify 15s cooldown before next thought. Verify no thought fires during active gameplay. `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0072-character-thought-bubbles

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Two-file change (game.nim + ui.nim) with moderate logic for pair proximity detection, cooldown management, and fade-in/fade-out rendering, but well-defined spec and existing patterns for text overlays reduce integration risk to one attempt.
