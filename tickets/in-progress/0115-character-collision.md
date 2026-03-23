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

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0115/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0115/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Added level 35 "Summit" to `src/systems/levels.nim` with:
- 3-character stack: Bruno (base, 40px) + Luca (middle, 28px) + Pip (top, 24px)
- High platform at y:215 reachable only via full stack + Pip's double-jump
- Mid platform at y:340 for Luca's exit
- Ground-level exit for Bruno on the far side
- Wall and gap preventing shortcuts to the high platform
- Star challenge with 75s time target
- Updated `allLevels` array to 35 and fixed the test assertion
```

### Agent Stdout Tail
```text
ystems/levels.nim` with:\n- 3-character stack: Bruno (base, 40px) + Luca (middle, 28px) + Pip (top, 24px)\n- High platform at y:215 reachable only via full stack + Pip's double-jump\n- Mid platform at y:340 for Luca's exit\n- Ground-level exit for Bruno on the far side\n- Wall and gap preventing shortcuts to the high platform\n- Star challenge with 75s time target\n- Updated `allLevels` array to 35 and fixed the test assertion","stop_reason":"end_turn","session_id":"9f9ea6d9-4823-44eb-8d1a-d20dd5e4ae1f","total_cost_usd":0.511797,"usage":{"input_tokens":21,"cache_creation_input_tokens":25878,"cache_read_input_tokens":496359,"output_tokens":4071,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":25878,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":21,"outputTokens":4071,"cacheReadInputTokens":496359,"cacheCreationInputTokens":25878,"webSearchRequests":0,"costUSD":0.511797,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"136a874d-039d-4481-b043-792d211335bc"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 137
- Wall Time: 2m4s
