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
