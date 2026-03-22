# Character-character AABB collision

**Area:** character-collision

Add a character-character collision pass to `updatePhysics()` so characters cannot pass through each other.

## What exists

`updatePhysics()` in `src/systems/physics.nim` resolves character-vs-platform collisions per character but has no character-character pass. Characters currently pass through each other.

The existing `intersects(a, b: Rect)` helper and `resolveCollision()` logic are reusable, but `resolveCollision` is written for one mutable character against a fixed rect — a new symmetric variant is needed.

## What to do

After the existing platform and moving-platform collision pass in `updatePhysics()`, add a character-character collision pass:

- Iterate all unique pairs (i, j) where i < j (N*(N-1)/2 checks, max 15 for 6 characters).
- Skip pairs where either character `isDying()` or `isRespawning()`.
- Characters with `atExit = true` remain solid — do not skip them.
- For each overlapping pair, compute penetration on each axis:
  - `overlapX = min(a.x+a.w - b.x, b.x+b.w - a.x)`
  - `overlapY = min(a.y+a.h - b.y, b.y+b.h - a.y)`
- Prefer vertical resolution when `overlapY <= overlapX + 4.0` (4px tolerance): this makes characters land on top rather than slide sideways.
- Push each character by half the penetration in opposite directions (50/50 split).
- After vertical resolution upward: if a character was pushed up (its new y < old y), set `grounded = true`, `vy = 0`, `jumpCount = 0`, `coyoteTimer = 0`.
- Iterate pairs in consistent order (by character index i < j) to avoid jitter.
- One pass only — no iterative solver.

**Files:** `src/systems/physics.nim`

## Testing

`make test` — add unit tests:
1. Place two characters overlapping horizontally, run one physics step, verify they no longer intersect and are side by side.
2. Place character A directly above character B with downward velocity; run one physics step; verify A lands on B (`grounded = true`), characters are no longer overlapping.
3. Verify dying/respawning characters are skipped (no collision resolution applied to them).

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0063-character-character-collision

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file physics change with well-specified AABB pair iteration and resolution logic, plus three unit tests; moderate algorithmic complexity but clear formulas reduce ambiguity, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0063-character-character-collision/.scriptorium/logs/0063/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0063-character-character-collision/.scriptorium/logs/0063/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented:

**`src/systems/physics.nim`** — Added a character-character collision pass at the end of `updatePhysics()`:
- Iterates all unique pairs (i < j), skips dying/respawning characters
- Computes `overlapX` and `overlapY` penetration
- Prefers vertical resolution when `overlapY <= overlapX + 4.0` (characters land on top)
- Pushes each character by half the penetration in opposite directions
- Sets `grounded`, `vy=0`, `jumpCount=0`, `coyoteTimer=0` for the character pushed up

**`tests/test_physics.nim`** — Added 4 tests:
1. Overlapping characters pushed apart horizontally, no longer intersecting
2. Character falling onto another becomes grounded on top
3. Dying characters skipped (no collision resolution)
4. Respawning characters skipped

All 37 tests pass.
```

### Agent Stdout Tail
```text
on in opposite directions\n- Sets `grounded`, `vy=0`, `jumpCount=0`, `coyoteTimer=0` for the character pushed up\n\n**`tests/test_physics.nim`** — Added 4 tests:\n1. Overlapping characters pushed apart horizontally, no longer intersecting\n2. Character falling onto another becomes grounded on top\n3. Dying characters skipped (no collision resolution)\n4. Respawning characters skipped\n\nAll 37 tests pass.","stop_reason":"end_turn","session_id":"bb4208dc-a9eb-4a25-823a-af432a8e8489","total_cost_usd":0.8414665000000001,"usage":{"input_tokens":23,"cache_creation_input_tokens":41518,"cache_read_input_tokens":784778,"output_tokens":7579,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":41518,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":23,"outputTokens":7579,"cacheReadInputTokens":784778,"cacheCreationInputTokens":41518,"webSearchRequests":0,"costUSD":0.8414665000000001,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"cc7af2bc-1112-4d4f-87f9-cc4f9804d7be"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 50s

## Merge Queue Success
- Summary: Add character-character AABB collision pass to updatePhysics(). After existing platform/door collision, iterates all unique character pairs (i < j), skips dying/respawning characters, computes penetration on each axis, and resolves with 50/50 push preferring vertical resolution (4px tolerance). Includes 4 unit tests covering horizontal separation, landing-on-top grounding, and dying/respawning skip.\n
### Quality Check Output
```text
ess heavy button
  [OK] door closes when character leaves button
  [OK] closed door blocks character

[Suite] wall jump (Cara)
  [OK] Cara detects wall touch when hitting wall while airborne
  [OK] Cara wall-slide caps vy at 120

[Suite] moving platforms
  [OK] moving platform position updates with time
  [OK] moving platform ping-pongs at end
  [OK] moving platform ping-pongs at start
  [OK] character lands on moving platform
  [OK] character rides moving platform horizontally
  [OK] multi-waypoint platform traverses segments

[Suite] dying character physics
  [OK] dying character skips gravity
  [OK] dying character is invulnerable to hazards

[Suite] character-character collision
  [OK] overlapping characters are pushed apart horizontally
  [OK] character lands on top of another character
  [OK] dying characters are skipped in collision
  [OK] respawning characters are skipped in collision
--- tests/test_placeholder.nim ---

[Suite] together placeholder
  [OK] project compiles
--- tests/test_save.nim ---

[Suite] save system
  [OK] defaultSave returns fullscreen false
  [OK] loadSave returns defaults when no file exists
  [OK] writeSave and loadSave round-trip fullscreen true
  [OK] writeSave and loadSave round-trip fullscreen false
  [OK] saveFullscreen persists fullscreen preference
  [OK] loadSave handles corrupted file gracefully
--- tests/test_scripted_moments.nim ---

[Suite] scripted moments
  [OK] level 7: button press triggers celebration bounce
  [OK] level 7: moment does not re-trigger
  [OK] level 7: airborne characters do not bounce
  [OK] level 13: all at exit triggers special narration
  [OK] level 13: does not trigger if not all at exit
  [OK] level 19: Pip near others triggers reunion narration
  [OK] level 19: Pip far from others does not trigger
  [OK] level 30: all at exit triggers finale
  [OK] startGame clears triggered moments
  [OK] loadLevel resets finale state

$ make integration-test
No integration tests found in tests/integration_*.nim
```

## Metrics
- wall_time_seconds: 304
- coding_wall_seconds: 131
- test_wall_seconds: 18
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 224338

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was easy with 1 attempt(s) in 5m4s.
