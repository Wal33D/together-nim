---
id: "0102"
filename: "0102-menu-button-polish.md"
title: "Menu button interaction polish: glow halo, warmth flash, sliding indicator"
area: menu-ui
---

**Area:** menu-ui
**Depends:** 0096

## Goal

Polish the 4-button menu interactions with: focused button glow halo, "New Game" first-launch beckoning glow, warmth flash on press, animated sliding selection indicator between keyboard/gamepad navigation.

## What to build

### `src/systems/ui.nim`

#### Focused button glow halo

For the button at `menuCursor`, draw a slightly larger rect behind it filled with white at alpha `0.08 + 0.04 * sin(game.menuTime * 2.0)` (slow additive pulse). Render before the button body each frame.

#### "New Game" beckoning glow (first launch)

State var:
```nim
var firstLaunch: bool = true  # set false after any save exists or New Game pressed

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0102-menu-ui

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file UI polish adding four visual effects (glow halo, beckoning glow, warmth flash, sliding indicator) using established tween/rendering patterns, moderate integration with existing menu state but low cross-module risk.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0102/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0102/attempt-01.last_message.txt\n
### Agent Last Message
```text
All four menu button interaction polish effects are implemented and submitted:

1. **Focused button glow halo** — white rect with pulsing alpha `0.08 + 0.04 * sin(menuTime * 2.0)` drawn slightly larger behind the focused button
2. **"New Game" beckoning glow** — accent-colored pulse on button 0 when `firstLaunch` is true (set false when a save exists or New Game is pressed)
3. **Warmth flash on press** — warm white overlay (`rgb(255, 240, 220)`) triggered on activation, decays at `4.0/s`
4. **Sliding selection indicator** — thin accent bar on the left edge that lerps smoothly (`dt * 12.0`) to the focused button position
```

### Agent Stdout Tail
```text
**\"New Game\" beckoning glow** — accent-colored pulse on button 0 when `firstLaunch` is true (set false when a save exists or New Game is pressed)\n3. **Warmth flash on press** — warm white overlay (`rgb(255, 240, 220)`) triggered on activation, decays at `4.0/s`\n4. **Sliding selection indicator** — thin accent bar on the left edge that lerps smoothly (`dt * 12.0`) to the focused button position","stop_reason":"end_turn","session_id":"217d6406-76d4-4679-8fea-0ebafa470540","total_cost_usd":1.5646487500000004,"usage":{"input_tokens":40,"cache_creation_input_tokens":62639,"cache_read_input_tokens":1602910,"output_tokens":14860,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":62639,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":40,"outputTokens":14860,"cacheReadInputTokens":1602910,"cacheCreationInputTokens":62639,"webSearchRequests":0,"costUSD":1.5646487500000004,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"625fab1f-7b80-47e3-8e0e-7eb8afbd94f5"}
```
