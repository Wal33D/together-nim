---
id: "0175"
title: "Combo interaction system"
priority: high
status: open
area: combo-interactions
---

**Area:** combo-interactions

## Summary

Add a combo interaction framework to `src/systems/physics.nim` that detects valid character pairings, overrides normal jump physics with combo moves, enforces a cooldown, and emits a subtle sparkle when two characters are in a valid combo position.

## What to do

- After the normal jump check in `src/systems/physics.nim`, inspect whether the active character is stacked on (`ridingCharacterId != -1`) or adjacent to (<40 px gap) a specific partner character. Use **bumpy** AABB/distance checks and **vmath** for position math.
- Check against a hardcoded compile-time array of combo pairs: `(Pip, Bruno)`, `(Cara, Luca)`, `(Felix, Ivy)`. Define this table as a `const` array in `src/constants.nim` as `(ability1, ability2)` tuples mapping to combo procs.
- If a combo condition is met on jump input, override the normal jump with the combo move's physics response.
- Only one combo can be active at a time. Add `comboActive: bool` and `comboCooldown: float` to game state in `src/game.nim`. Decrement `comboCooldown` by `dt` each frame; a combo can only fire when `comboCooldown <= 0`.
- **Combo availability indicator:** When two characters are in valid combo position, call `emitComboReady(x, y, color1, color2)` (to be created in `src/systems/particles.nim`) to emit 2 particles per second between them:
  - Size: 2 px, alpha: 0.3, life: 0.4 s
  - Colors alternate between the two characters' colors
  - Midpoint of emission: midpoint between the two characters' positions

### New proc — `emitComboReady` in `src/systems/particles.nim`

```nim
proc emitComboReady*(x, y: float; color1, color2: chroma.Color) =
  ## Emit a single small sparkle particle at (x, y) alternating between color1 and color2.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0175-combo-interactions

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Four-file additive change with well-specified combo detection logic in physics.nim, new particle proc following existing patterns, and simple state additions — moderate integration risk touching the central physics system but all changes are additive with clear specs.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0175/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0175/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented across 4 files:

- **`src/constants.nim`**: Added `ComboPairs` const array with 3 character pairs, `ComboCooldownTime` (2s), and `ComboJumpMultiplier` (1.4x).
- **`src/systems/physics.nim`**: Added `findComboPartner` proc that checks riding relationships and AABB adjacency (<40px gap) against the combo pair table.
- **`src/systems/particles.nim`**: Added `emitComboReady` proc that emits a single 2px particle with 0.4s life, alternating between the two characters' colors.
- **`src/game.nim`**: Added `comboActive`, `comboCooldown`, `comboReadyTimer` fields to Game. Modified `pressJump` to check for combo partner before normal jump and apply boosted physics. Added cooldown decrement and combo-ready particle emission (2/sec) in the update loop. Reset combo state on level load.
```

### Agent Stdout Tail
```text
 that emits a single 2px particle with 0.4s life, alternating between the two characters' colors.\n- **`src/game.nim`**: Added `comboActive`, `comboCooldown`, `comboReadyTimer` fields to Game. Modified `pressJump` to check for combo partner before normal jump and apply boosted physics. Added cooldown decrement and combo-ready particle emission (2/sec) in the update loop. Reset combo state on level load.","stop_reason":"end_turn","session_id":"d9e49d74-31b5-4870-937c-167566d99fd2","total_cost_usd":1.7912480000000002,"usage":{"input_tokens":33,"cache_creation_input_tokens":70904,"cache_read_input_tokens":1642716,"output_tokens":21063,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":70904,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":33,"outputTokens":21063,"cacheReadInputTokens":1642716,"cacheCreationInputTokens":70904,"webSearchRequests":0,"costUSD":1.7912480000000002,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"3cd01f20-96cd-4a89-a698-98e1c5c118f7"}
```
