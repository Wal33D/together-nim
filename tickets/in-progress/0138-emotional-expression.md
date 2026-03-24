**Filename:** 0138-f04a-slow-motion-beat.md
**Title:** F-04a · Level complete slow-motion beat
**Area:** emotional-expression
**Priority:** high

## Description

When all characters reach their exits, trigger a brief slow-motion beat before the celebration sequence begins.

**What to implement:**

1. Add `dynamicTimeScale: float` to the game state in `src/game.nim` (initialize to `1.0`). This is a runtime multiplier — distinct from the global `FIXED_TIMESTEP` constant.
2. In the game loop update, multiply `dt` by `dynamicTimeScale` before passing it to physics/animation systems.
3. On level win trigger (when all characters reach exits): set `dynamicTimeScale = 0.5`. After 0.4s, restore it to `1.0` for the celebration sequence.
4. Track elapsed slow-motion time with a `slowMotionTimer: float` field; decrement each frame and reset `dynamicTimeScale` when it reaches zero.
5. Total celebration sequence (slow-motion + bounces) should complete within ~1.0s before handing off to the level transition.

**Files:** `src/game.nim`

**Testing:** Complete a level — verify there is a noticeable brief slow-motion pause before celebration bounces and particles begin.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0138-emotional-expression

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change in src/game.nim adding two float fields and simple timer logic to an existing win trigger path, with clear insertion points described in the area context.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0138/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0138/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The changes are committed and submitted for merge.

**Summary of changes in `src/game.nim`:**

- Added `dynamicTimeScale` and `slowMotionTimer` fields to `Game` (initialized to `1.0` and `0.0`)
- Modified `scaledDt` to multiply by `dynamicTimeScale`: `baseDt * game.dynamicTimeScale`
- On win trigger: set `dynamicTimeScale = 0.5` and `slowMotionTimer = 0.4`, deferring celebration bounces/particles/flash/transition
- In `levelWin` handler: decrement `slowMotionTimer` using real time (`baseDt`); when it reaches zero, restore `dynamicTimeScale = 1.0` and trigger the full celebration sequence
- Reset both fields in `loadLevel` for clean state
```

### Agent Stdout Tail
```text
y by `dynamicTimeScale`: `baseDt * game.dynamicTimeScale`\n- On win trigger: set `dynamicTimeScale = 0.5` and `slowMotionTimer = 0.4`, deferring celebration bounces/particles/flash/transition\n- In `levelWin` handler: decrement `slowMotionTimer` using real time (`baseDt`); when it reaches zero, restore `dynamicTimeScale = 1.0` and trigger the full celebration sequence\n- Reset both fields in `loadLevel` for clean state","stop_reason":"end_turn","session_id":"85736e08-f280-460e-aa27-bf43cb9fe780","total_cost_usd":1.37941725,"usage":{"input_tokens":43,"cache_creation_input_tokens":40987,"cache_read_input_tokens":1486767,"output_tokens":15186,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":40987,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":43,"outputTokens":15186,"cacheReadInputTokens":1486767,"cacheCreationInputTokens":40987,"webSearchRequests":0,"costUSD":1.37941725,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"ee6cfd6f-0a5f-46d0-8214-7e2a5eae7d85"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 53s

**Review Reasoning:** Reviewing the diff against the ticket requirements:

**Requirement 1 — `dynamicTimeScale: float` added (init 1.0):** ✅ Added to `Game` type, initialized in `newGame()` and reset in `loadLevel`.

**Requirement 2 — `dt` multiplied by `dynamicTimeScale` in game loop:** ✅
```nim
let baseDt = dt * TIME_SCALE
let scaledDt = baseDt * game.dynamicTimeScale
```
`scaledDt` is used for all physics/animation. Correctly separates the constant `TIME_SCALE` from the runtime `dynamicTimeScale`.

**Requirement 3 — On win trigger: set 0.5, restore to 1.0 after 0.4s:** ✅ `dynamicTimeScale = 0.5` and `slowMotionTimer = 0.4` set at win trigger. Celebration deferred until timer expires.

**Requirement 4 — `slowMotionTimer` field, decrement each frame:** ✅ Timer decremented with `baseDt` (real time, not scaled) — correct, so slow-mo lasts 0.4s wall-clock, not 0.8s.

**Requirement 5 — Total ~1.0s before level transition:** ✅ 0.4s slow-mo + 0.4s transition tween = ~0.8s total, within spec.

**Additional correctness checks:**
- Star calculation uses `elapsedTime - levelStartTime` at win trigger time (before slow-mo adds distortion) ✅
- `accentLevelComplete()` (camera beat) fires immediately at win moment for impact ✅
- `soundLevelComplete` fires immediately; `soundTransitionSwoosh` correctly deferred until after slow-mo ✅
- Fields reset in `loadLevel` for clean state ✅
Approved. The implementation correctly satisfies all five ticket requirements with a clean, minimal approach. The key technical detail — using `baseDt` (not `scaledDt`) to decrement `slowMotionTimer` — ensures the 0.4s slow-mo beat runs in real time rather than scaled time, which is the correct behavior.
