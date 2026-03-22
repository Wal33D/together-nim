# Stacking puzzle levels

**Area:** character-collision
**Depends:** 0064

Add 2-3 levels in Act 3 (levels 16-18) that require character stacking to complete.

## What exists

`src/systems/levels.nim` defines 15 levels (Acts 1-3 start). Levels 16-18 (Act 3 middle/end) do not exist. Stacking mechanics are implemented by 0063/0064.

## What to do

Add levels 16-18 to `src/systems/levels.nim` and include them in `allLevels`. Each level requires stacking to complete — a character cannot reach their exit without another character as a stepping stone.

**Level 16 — Stacking tutorial:**
- Characters: pip, bruno
- Layout: a ledge reachable only by Pip standing on Bruno (height of ledge > Pip jump height alone, but reachable with Bruno's 40px boost + Pip jump).
- Bruno exit on the ground floor; Pip exit on the high ledge.
- Narration: "Bruno held steady. He knew they needed him exactly where he was."

**Level 17 — Three-character stack:**
- Characters: pip, luca, bruno
- A high platform reachable only with a 3-character stack: Bruno (base, 40px) + Luca (middle, 28px) + Pip (top, double-jumps from Luca's head).
- Exits at different heights so the stack must be assembled and then Pip separates to reach the top exit.
- Narration: "Pip had never been this high. She could see everything from up here."

**Level 18 — Moving platform + stack (optional; include if time permits):**
- Characters: pip, luca, bruno
- Characters must stack on a moving platform to reach a high exit while the platform moves under a low ceiling.
- Narration: "Timing. It was always about timing."

Follow existing level patterns in `src/systems/levels.nim` (Platform, Hazard, Exit arrays; `levelWidth`, `levelHeight`; character spawn offset logic in `loadLevel()`).

**Files:** `src/systems/levels.nim`

## Testing

Visual play-through of each level. Verify:
1. Each level cannot be completed without stacking (if a character tries to reach their exit alone, they cannot).
2. All characters can reach their exits when stacked correctly.
3. `make test` passes (levels compile and `allLevels` is updated to include the new levels).

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0065-stacking-puzzle-levels

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file additive change following existing level patterns, but requires spatial reasoning to design platform layouts that enforce stacking constraints (correct heights, exit placements), likely one attempt with possible minor adjustments.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0065-stacking-puzzle-levels/.scriptorium/logs/0065/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0065-stacking-puzzle-levels/.scriptorium/logs/0065/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented:

**Level 16 — "Foundation"** (stacking tutorial): Pip + Bruno on a flat ground with a high ledge at y=260. Pip can't reach it alone (double-jump max from ground = 280) but can by standing on Bruno (double-jump from 420 reaches 240). Bruno's exit is on the ground.

**Level 17 — "Higher"** (3-character stack): Pip + Luca + Bruno with a continuous ground. High platform at y=220 requires full 3-stack (Pip at y=392, double-jump reaches 212). Mid ledge at y=280 for Luca's exit requires jumping from Bruno's back (reaches 260). Bruno exits on ground.

**Level 18 — "Timing"** (moving platform + stack): A moving platform bridges a hazard pit between two ground sections. A low ceiling at y=360 blocks 3-stacking mid-crossing (2-stack fits at 392px, but 3-stack top at 368px collides with ceiling bottom at 380px). Past the ceiling, characters can stack and Pip double-jumps to the high exit platform at y=220.
```

### Agent Stdout Tail
```text
g (2-stack fits at 392px, but 3-stack top at 368px collides with ceiling bottom at 380px). Past the ceiling, characters can stack and Pip double-jumps to the high exit platform at y=220.","stop_reason":"end_turn","session_id":"852c815a-7119-4b94-b9b8-0220ba752ff3","total_cost_usd":1.8366550499999998,"usage":{"input_tokens":22,"cache_creation_input_tokens":69347,"cache_read_input_tokens":1078086,"output_tokens":25689,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":69347,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":22,"outputTokens":25689,"cacheReadInputTokens":1078086,"cacheCreationInputTokens":69347,"webSearchRequests":0,"costUSD":1.6147967500000002,"contextWindow":200000,"maxOutputTokens":64000},"claude-haiku-4-5-20251001":{"inputTokens":32,"outputTokens":3940,"cacheReadInputTokens":1054738,"cacheCreationInputTokens":77322,"webSearchRequests":0,"costUSD":0.2218583,"contextWindow":200000,"maxOutputTokens":32000}},"permission_denials":[],"fast_mode_state":"off","uuid":"b885e412-81de-4e40-9516-040a1345f30e"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 2m32s
