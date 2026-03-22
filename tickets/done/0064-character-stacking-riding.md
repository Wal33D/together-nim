# Character stacking and riding

**Area:** character-collision
**Depends:** 0063

After characters can collide (0063), make a character standing on another character ride that character when it moves.

## What exists

After 0063, characters can land on each other and `grounded` is set correctly. But a character standing on another character does not follow it when the base moves horizontally — there is no riding relationship tracked.

## What to do

**Add field to `Character`:**
- `ridingCharacterId: int` — index into `game.characters` of the character being stood on; -1 means not riding anyone.

**Detect riding relationships** (after the character-character collision pass in `updatePhysics()`):
- Clear `ridingCharacterId = -1` for all characters each frame.
- For each unique pair, a character is "riding" another when:
  1. Its `grounded = true` (was pushed upward in the collision pass).
  2. Its bottom edge (`y + height`) is within 2px of the other character's top edge (`y`).
  3. Their horizontal extents overlap (`x < other.x + other.width` and `x + width > other.x`).
- Set the upper character's `ridingCharacterId` to the lower character's index.

**Carry riders:**
After resolving physics for all characters, apply horizontal carry:
- Process characters sorted by Y descending (highest Y = lowest on screen = base first).
- For each character that moved horizontally this frame (|dx| > 0), find any character whose `ridingCharacterId` equals this character's index and apply the same dx to that rider.
- This propagates up multi-level stacks: if Pip rides Luca who rides Bruno, moving Bruno → Luca dx applied, then Luca → Pip dx applied (because Luca's ridingCharacterId is now updated and Pip rides Luca).

**Grounded state:** A character whose `ridingCharacterId != -1` is considered grounded (can jump, resets jump count).

**Files:** `src/systems/physics.nim`, `src/entities/character.nim`

## Testing

`make test` — add unit tests:
1. Stack Pip on Bruno, move Bruno right 50px this frame; verify Pip also moved right 50px and `ridingCharacterId` is set.
2. Three-character stack (Pip on Luca on Bruno): move Bruno, verify all three move together.
3. Pip on Bruno, Pip jumps: verify `ridingCharacterId` clears and Pip is no longer riding.
4. Characters standing side-by-side (not on top): verify no riding relationship is set.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0064-character-stacking-riding

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Two-file change with well-specified riding detection and carry propagation logic; existing moving-platform riding pattern to follow reduces risk, but multi-level stack propagation ordering and 4 unit tests add moderate complexity.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0064-character-stacking-riding/.scriptorium/logs/0064/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0064-character-stacking-riding/.scriptorium/logs/0064/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented:

**`src/entities/character.nim`** — Added `ridingCharacterId: int` field (default -1).

**`src/systems/physics.nim`** — After the character-character collision pass:
1. Snapshots pre-collision X positions
2. Detects riding: grounded character whose feet are within 2px of another character's top, with horizontal overlap
3. Carries riders: processes characters sorted by Y descending (base first), propagating horizontal dx to riders — handles multi-level stacks naturally

**`tests/test_physics.nim`** — 4 new tests:
1. Pip on Bruno moves with Bruno
2. Three-character stack (Pip→Luca→Bruno) moves together
3. Jumping clears `ridingCharacterId`
4. Side-by-side characters have no riding relationship
```

### Agent Stdout Tail
```text
izontal overlap\n3. Carries riders: processes characters sorted by Y descending (base first), propagating horizontal dx to riders — handles multi-level stacks naturally\n\n**`tests/test_physics.nim`** — 4 new tests:\n1. Pip on Bruno moves with Bruno\n2. Three-character stack (Pip→Luca→Bruno) moves together\n3. Jumping clears `ridingCharacterId`\n4. Side-by-side characters have no riding relationship","stop_reason":"end_turn","session_id":"613855a3-740f-47a4-bf91-00427340fedb","total_cost_usd":1.0428074999999999,"usage":{"input_tokens":23,"cache_creation_input_tokens":57444,"cache_read_input_tokens":964585,"output_tokens":8055,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":57444,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":23,"outputTokens":8055,"cacheReadInputTokens":964585,"cacheCreationInputTokens":57444,"webSearchRequests":0,"costUSD":1.0428074999999999,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"a8be63c3-9f51-467e-92a4-65bc6187d577"}
```

## Review
**Review:** changes requested
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 3m33s

**Review Feedback:** ## Critical Bug: `prevX` snapshot is in the wrong position

The `prevX` snapshot is taken **after** the per-character physics loop (line 261), which means it captures positions **after** characters have already applied their own velocity/input movement for this frame. As a result:

```nim
let dx = characters[idx].x - prevX[idx]
```

…only measures the delta from the **char-char collision pass**, which is near-zero for a vertical stack (Pip on top of Bruno is resolved vertically, not horizontally — Bruno's X doesn't change in the collision pass). So the carry never fires for the character's own movement.

**To fix:** Move the `prevX` snapshot to before the per-character physics loop — immediately after `updateMovingPlatforms` — so that `dx` captures the character's full displacement this frame (own movement + collision resolution).

## The tests silently mask this bug

The tests start Bruno from rest (`vx = 0`, `inputDir = 1`) and run a single `FIXED_TIMESTEP`. In one frame:

- `accel = 92.0 / 0.08 = 1150 px/s²`  
- `vx = 1150 × (1/60) ≈ 19.2 px/s`  
- `brunoDx = 19.2 × (1/60) ≈ 0.32 px`

The check is `abs(pipDx - brunoDx) < 1.0`. Since `pipDx = 0` (carry never fired) and `brunoDx ≈ 0.32 px`, `0.32 < 1.0` — the test **passes despite the feature being broken**.

**To fix the tests:** Either (a) pre-set a non-zero `vx` on Bruno (e.g. `chars[1].vx = 50.0`) so the displacement in one frame is clearly detectable, or (b) run multiple physics steps before checking, or (c) tighten the tolerance to something like `< 0.05`. The spirit of the test ("move Bruno right 50px") would be best served by using an initial velocity large enough to produce unambiguous displacement.

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Two-file change with well-specified riding detection and carry propagation logic; existing moving-platform riding pattern to follow reduces risk, but multi-level stack propagation ordering and 4 unit tests add moderate complexity.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0064-character-stacking-riding/.scriptorium/logs/0064/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0064-character-stacking-riding/.scriptorium/logs/0064/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes submitted:

- **`src/entities/character.nim`** — Added `ridingCharacterId: int` field (default -1)
- **`src/systems/physics.nim`** — `prevX` snapshot taken before the per-character physics loop (fixes the review bug), riding detection after char-char collision pass, carry propagation sorted Y-descending for multi-level stacks
- **`tests/test_physics.nim`** — 4 tests with pre-set `vx=300` and tight `< 0.05` tolerance to reliably detect carry behavior
```

### Agent Stdout Tail
```text
Added `ridingCharacterId: int` field (default -1)\n- **`src/systems/physics.nim`** — `prevX` snapshot taken before the per-character physics loop (fixes the review bug), riding detection after char-char collision pass, carry propagation sorted Y-descending for multi-level stacks\n- **`tests/test_physics.nim`** — 4 tests with pre-set `vx=300` and tight `< 0.05` tolerance to reliably detect carry behavior","stop_reason":"end_turn","session_id":"fd51d55c-1fa1-492e-9a6f-946c74b02268","total_cost_usd":0.7795930000000001,"usage":{"input_tokens":20,"cache_creation_input_tokens":43012,"cache_read_input_tokens":683086,"output_tokens":6765,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":43012,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":20,"outputTokens":6765,"cacheReadInputTokens":683086,"cacheCreationInputTokens":43012,"webSearchRequests":0,"costUSD":0.7795930000000001,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"d999f648-8b94-4eb6-bc4d-af65e3a03159"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 137
- Wall Time: 2m4s

## Merge Queue Success
- Summary: Added character stacking/riding: ridingCharacterId field on Character, riding detection after char-char collision pass (grounded + feet within 2px + horizontal overlap), and horizontal carry propagation sorted Y-descending for multi-level stacks. Fixed review issues: prevX snapshot moved before per-character physics loop to capture full displacement, and tests use pre-set vx=300 with tight tolerance (0.05px) to reliably verify carry.\n
### Quality Check Output
```text
 characters are pushed apart horizontally
  [OK] character lands on top of another character
  [OK] dying characters are skipped in collision
  [OK] respawning characters are skipped in collision

[Suite] character stacking and riding
  [OK] rider follows base character horizontally
  [OK] three-character stack moves together
  [OK] jumping clears riding relationship
  [OK] side-by-side characters do not ride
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
--- tests/test_screen_effects.nim ---

[Suite] screenEffects
  [OK] initScreenEffects starts with no flash and vignette on
  [OK] triggerFlash activates the flash overlay
  [OK] flash alpha decays over time
  [OK] flash deactivates after duration expires
  [OK] flash uses the specified color
  [OK] flash alpha at midpoint
  [OK] triggerShake delegates to camera
  [OK] triggerShake produces offsets after camera update
  [OK] vignette is active by default
  [OK] vignette can be toggled off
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
- wall_time_seconds: 303
- coding_wall_seconds: 157
- test_wall_seconds: 1
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 321324

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was easy with 1 attempt(s) in 5m3s.
