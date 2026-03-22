# Proximity awareness reactions

**Area:** emotional-expression
**Depends:** 0066

Characters within 80px of each other lean toward each other, track with their eyes, and brighten slightly.

## What exists

After ticket 0066, characters have eyes with pupils that shift based on `facingRight`. No inter-character proximity awareness exists in the renderer or game update loop.

Characters have `contentment: float` which currently only responds to exit proximity.

## What to do

**Add fields to `Character` in `src/entities/character.nim`:**
- `proximityLean: float` — current horizontal lean offset in pixels (0 = none, max 2px).
- `proximityTarget: int` — index of nearest character (-1 if none within 80px).

**In `src/game.nim` update loop (playing state),** after physics and before animation:
- For each character, find the nearest other non-dying/non-respawning character.
- If within 80px: compute target lean = `2.0 * (1.0 - distance / 80.0)` directed toward the nearest character.
- If beyond 80px: target lean = 0.
- Lerp `proximityLean` toward target at 3.0/s.
- Set `proximityTarget` to the nearest character's index (or -1).

**In `src/systems/renderer.nim`,** when rendering a character:
- Offset the draw position by `ch.proximityLean` horizontally (toward `proximityTarget`).
- **Eye direction override:** if `ch.proximityTarget != -1`, compute direction to that character's center; shift pupils that way instead of the default facing-direction shift.
- **Color brighten:** if `ch.proximityTarget != -1`, increase the character's draw color lightness by `5% * (1.0 - distance/80.0)` using Chroma `lighten()`.

**Files:** `src/entities/character.nim` (new fields), `src/game.nim` (proximity calculation), `src/systems/renderer.nim` (lean, eye direction, color brightness)

## Testing

Move two characters within 80px: verify they lean slightly toward each other and eyes track toward each other. Move them apart: verify lean smoothly returns to 0. Test with 3+ characters: verify each faces the closest one.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0068-proximity-awareness-reactions

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Three-file change with well-specified proximity math, lerping, and renderer adjustments; logic is straightforward but touches game loop integration and eye-direction override which adds moderate complexity — one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0068-proximity-awareness-reactions/.scriptorium/logs/0068/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0068-proximity-awareness-reactions/.scriptorium/logs/0068/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The three files were updated:

- **`src/entities/character.nim`** — added `proximityLean: float` and `proximityTarget: int` fields, initialized to `0.0` and `-1`
- **`src/game.nim`** — in the proximity emotional system loop, finds the nearest non-dying character, sets `proximityTarget`, computes target lean `2.0 * (1.0 - dist/80.0)` when within 80px, and lerps `proximityLean` at 3.0/s
- **`src/systems/renderer.nim`** — applies `proximityLean` as a horizontal draw offset toward the target, overrides pupil direction to face the proximity target, and brightens the character color by up to 5% using `chroma.lighten()`
```

### Agent Stdout Tail
```text
ystem loop, finds the nearest non-dying character, sets `proximityTarget`, computes target lean `2.0 * (1.0 - dist/80.0)` when within 80px, and lerps `proximityLean` at 3.0/s\n- **`src/systems/renderer.nim`** — applies `proximityLean` as a horizontal draw offset toward the target, overrides pupil direction to face the proximity target, and brightens the character color by up to 5% using `chroma.lighten()`","stop_reason":"end_turn","session_id":"f125c33d-04b0-459a-85ba-1d8a0d09f4d1","total_cost_usd":0.6172824999999998,"usage":{"input_tokens":17,"cache_creation_input_tokens":41714,"cache_read_input_tokens":478470,"output_tokens":4690,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":41714,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":17,"outputTokens":4690,"cacheReadInputTokens":478470,"cacheCreationInputTokens":41714,"webSearchRequests":0,"costUSD":0.6172824999999998,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"8bf37037-a0d6-4ac6-8461-7ad3d3fab23a"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 56s
