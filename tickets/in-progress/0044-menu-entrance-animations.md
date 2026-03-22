# Menu entrance animations

**Area:** menu-ui
**Depends:** 0043

Add animated entrance to the main menu state using the tween engine from 0043.

## What to do

Add animation state as module-level vars in `src/systems/ui.nim`:
```nim
var
  menuTitleAlpha: float = 0.0
  menuCardOffsets: array[6, float]  # Y offset per card, starts at 200.0
  menuButtonScale: float = 0.0
  menuEntrancePlaying: bool = false
```

### Entrance sequence (triggered on entering menu state)

1. Title fade-in: `startTween(pool, 0.0, 1.0, 0.4, easeOutCubic, proc(v) = menuTitleAlpha = v)`
2. Character cards: for each card i=0..5, start a tween with 80ms stagger:
   - `startTween(pool, 200.0, 0.0, 0.5, easeOutCubic, ...)` delayed by `i * 0.08` seconds
   - Implement delay by setting `elapsed = -delay` on the tween
3. Begin Journey button: scale 0→1 over 0.3s with `easeOutElastic`, starts 0.2s after last card lands

### Rendering changes

In the menu draw calls:
- Apply `menuTitleAlpha` to title alpha
- Apply `menuCardOffsets[i]` as Y offset to each character card rect
- Apply `menuButtonScale` as scale to the Begin Journey button rect

### Replay on re-entry

When game state transitions to `menu`, reset all values to start state and re-trigger the entrance.

## Files

`src/systems/ui.nim`

## Testing

Visual: enter game — title fades in, cards slide up with stagger, button pops with elastic bounce. Navigate to pause, return to menu — entrance replays.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0044-menu-entrance-animations

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file change with well-specified tween calls, but requires understanding the existing 520-line UI module to correctly hook animation state into rendering paths and state transitions, with moderate stagger/delay logic.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0044-menu-entrance-animations/.scriptorium/logs/0044/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0044-menu-entrance-animations/.scriptorium/logs/0044/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes:

- **`src/systems/animation.nim`**: Added optional `delay` parameter to `startTween` — sets initial `elapsed = -delay` so the tween waits before animating.
- **`src/systems/ui.nim`**: 
  - Module-level vars for `menuTitleAlpha`, `menuCardOffsets`, `menuButtonScale`, and a `TweenPool`
  - `triggerMenuEntrance()` resets state and starts the three-phase sequence: title fade-in (0.4s), 6 cards sliding up with 80ms stagger (0.5s each), button elastic pop (0.3s, starts 0.2s after last card)
  - `renderMenu` applies alpha to title text, Y offset per card, and center-scaled button size
  - `renderOverlay` detects menu state transitions to trigger/reset the entrance
```

### Agent Stdout Tail
```text
le`, and a `TweenPool`\n  - `triggerMenuEntrance()` resets state and starts the three-phase sequence: title fade-in (0.4s), 6 cards sliding up with 80ms stagger (0.5s each), button elastic pop (0.3s, starts 0.2s after last card)\n  - `renderMenu` applies alpha to title text, Y offset per card, and center-scaled button size\n  - `renderOverlay` detects menu state transitions to trigger/reset the entrance","stop_reason":"end_turn","session_id":"274736e8-3241-43d5-bd77-0435e6ff5307","total_cost_usd":1.3046115000000005,"usage":{"input_tokens":21,"cache_creation_input_tokens":69404,"cache_read_input_tokens":1014863,"output_tokens":14532,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":69404,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":21,"outputTokens":14532,"cacheReadInputTokens":1014863,"cacheCreationInputTokens":69404,"webSearchRequests":0,"costUSD":1.3046115000000005,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"8ea86d10-c689-4178-af8a-9f5cb76d834e"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 57s
