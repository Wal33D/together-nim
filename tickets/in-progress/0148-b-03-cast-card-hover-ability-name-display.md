**Filename:** 0140-cast-card-hover-ability-name.md

# B-03 · Cast card hover ability name display

**Area:** menu-ui
**Priority:** High

## Background

`renderCastCard` in `src/systems/ui.nim` accepts a `gift` parameter (the ability name string, e.g. `"double jump"`, `"float"`, `"button weight"`) but discards it at line 709: `discard gift`. The spec (B-03) requires showing the ability name on hover alongside the personality quote, so the player learns each character's unique power directly from the card.

Currently on hover only `CardHoverQuotes[idx]` is shown at `pos.y - layout.px(14)`. The ability name is visible in the hero panel at the top of the menu when the card is the spotlight character, but not directly on the card itself.

## What to do

### 1. Remove `discard gift` and render ability name on hover

Replace:
```nim
discard gift

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0148-b-03-cast-card-hover-ability-name-display

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change in ui.nim: remove `discard gift` and add one text render call for the ability name alongside the existing hover quote rendering, with all infrastructure already in place.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0148/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0148/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes:

- **Removed** `discard gift` (line 709) so the `gift` parameter is used
- **Added** ability name rendering on hover below the personality quote, using the character's accent color at reduced opacity
- **Shifted** the quote up from `px(14)` to `px(22)` to make room for both lines above the card
```

### Agent Stdout Tail
```text
uccess","is_error":false,"duration_ms":53963,"duration_api_ms":53708,"num_turns":14,"result":"Done. Changes:\n\n- **Removed** `discard gift` (line 709) so the `gift` parameter is used\n- **Added** ability name rendering on hover below the personality quote, using the character's accent color at reduced opacity\n- **Shifted** the quote up from `px(14)` to `px(22)` to make room for both lines above the card","stop_reason":"end_turn","session_id":"5551ec71-9230-4c1a-9673-7885f3477a6f","total_cost_usd":0.30160925000000005,"usage":{"input_tokens":15,"cache_creation_input_tokens":18509,"cache_read_input_tokens":259056,"output_tokens":2253,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":18509,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":15,"outputTokens":2253,"cacheReadInputTokens":259056,"cacheCreationInputTokens":18509,"webSearchRequests":0,"costUSD":0.30160925000000005,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"a3f313fd-ed2a-4f83-9390-3002ac1becd5"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 18s

**Review Reasoning:** The diff is clean and correct:

1. `discard gift` removed — the parameter is now used
2. Personality quote shifted up from `px(14)` to `px(22)` to make vertical room
3. Ability name rendered at `px(10)` above the card in the character's accent color (alpha 180)
4. Uses the same `drawCenteredText` pattern as the existing quote — consistent with surrounding code
5. Minimal, focused change with no unrelated modifications
Approved. The implementation correctly satisfies the ticket: removes `discard gift`, shifts the quote up to make room, and renders the ability name below it in accent color on hover.
