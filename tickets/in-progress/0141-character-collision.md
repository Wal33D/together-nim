---
**ID:** 0138
**Filename:** 0138-introduce-stacking-in-level-17.md
**Title:** Introduce stacking mechanic in level 17 "Trust Fall"
**Area:** character-collision
**Priority:** medium
---

## Context

Levels 31-35 are stacking puzzle bonus levels, but the main campaign (levels 1-30) never requires stacking. Per the spec, stacking should be introduced in Acts 3-4 (levels 13-24). Level 17 "Trust Fall" (`src/systems/levels.nim`) is the ideal candidate: it features exactly Bruno + Pip, and its narration ("Trust was not a feeling. Trust was a choice.") maps directly to the cooperative act of one character standing on another.

Currently Pip's exit is on a platform she can reach via normal jumping. The change makes her exit only reachable by stacking on Bruno.

## Task

Modify the `level17` constant in `src/systems/levels.nim`:

1. Raise Pip's exit platform so it is out of reach via Pip's own jump height (Bruno is 40px tall; Pip's base jump clears ~120px. Place Pip's exit platform at a height that requires Bruno as a step-up — approximately `y: 100.0` instead of `y: 180.0`, with the gap between Pip's max solo jump and the platform bottom).
2. Remove or reposition any intermediate stepping stone that would let Pip bypass stacking.
3. Keep Bruno's exit reachable from ground level (no stacking required for Bruno).
4. Adjust `starChallenge.timeTarget` upward by ~15s to account for coordination overhead.
5. Keep the button/door mechanic intact — Bruno still must press his button to open the door for Pip.

## Verification

- Play the level: Pip cannot reach her exit without standing on Bruno.
- Bruno can exit independently from ground level.
- The door/button mechanic still functions.
- Narration "Trust was not a feeling. Trust was a choice." displays at level start.

**Files:** `src/systems/levels.nim`

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0141-character-collision

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 2\n- Attempt Count: 2\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0141/attempt-02.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0141/attempt-02.last_message.txt\n
### Agent Last Message
```text
Done. Here's a summary of the changes to level 17 "Trust Fall":

1. **Removed Pip's stepping stone** (y:300) — eliminated the intermediate platform that would let Pip bypass stacking
2. **Raised Pip's exit platform** from y:180 to y:250 — unreachable via Pip's solo double-jump (max reach ~y:280) but reachable when stacking on Bruno (max reach ~y:240)
3. **Repositioned door** from y:220 to y:300 — properly blocks ground-level passage between the dividing wall and ground until Bruno presses his button
4. **Increased time target** from 80s to 95s (+15s) for coordination overhead
5. **Adjusted Pip's exit** position to y:200 to sit on top of the raised platform
6. **Bruno's exit** remains at ground level (y:410) — no stacking required for Bruno
```

### Agent Stdout Tail
```text
:240)\n3. **Repositioned door** from y:220 to y:300 — properly blocks ground-level passage between the dividing wall and ground until Bruno presses his button\n4. **Increased time target** from 80s to 95s (+15s) for coordination overhead\n5. **Adjusted Pip's exit** position to y:200 to sit on top of the raised platform\n6. **Bruno's exit** remains at ground level (y:410) — no stacking required for Bruno","stop_reason":"end_turn","session_id":"bd46b512-3dd3-44e8-b1ef-4ffff658d413","total_cost_usd":0.5936554999999999,"usage":{"input_tokens":24,"cache_creation_input_tokens":21046,"cache_read_input_tokens":570946,"output_tokens":7061,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":21046,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":24,"outputTokens":7061,"cacheReadInputTokens":570946,"cacheCreationInputTokens":21046,"webSearchRequests":0,"costUSD":0.5936554999999999,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"91d36ba3-bc6f-4c54-ba67-d1073fed39fc"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 137
- Wall Time: 2m0s
