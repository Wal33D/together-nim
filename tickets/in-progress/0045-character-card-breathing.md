# Character card breathing and glow

**Area:** menu-ui

Add idle breathing animation and hover glow to the 6 character spotlight cards. Uses sine oscillation — no tween dependency.

## What to do

In `src/systems/ui.nim`, during the menu draw loop over each character card:

### Scale breathing

Compute per-card scale factor each frame:
```nim
let breathe = 1.0 + 0.02 * sin(time * PI / 2.0 + float(cardIndex) * 0.33)
```
Apply this scale to card rect dimensions before drawing (multiply width and height, keep center fixed).

### Color brightness pulse

Use chroma's color utilities to pulse lightness:
- Convert character's base color to HSL
- Add `sin(time + float(cardIndex) * 0.33) * 0.10` to lightness (clamped 0-1)
- Convert back and use the adjusted color for the card background

### Hover glow ring

- Track hovered card via keyboard navigation index or mouse cursor position
- On hover: draw a slightly larger rect (card bounds + 4px each side) in character color at alpha 30
- Active character card: persistent glow ring at alpha 40, no scale oscillation (steady)
- Hover ramp: `hoverAlpha = min(hoverAlpha + dt / 0.15, 1.0)` per frame — no tween needed

## Files

`src/systems/ui.nim`

## Testing

Visual: all cards gently breathe (scale + color pulse) with per-card timing offset. Hover/navigate to a card — glow ring appears. Active character card has a steady glow.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0045-character-card-breathing

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Single-file change in ui.nim but involves multiple interacting visual effects (scale breathing, HSL color pulse, hover glow with alpha ramp), per-card state management, and Chroma API integration — well-specified math reduces risk to one attempt.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0045-character-card-breathing/.scriptorium/logs/0045/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0045-character-card-breathing/.scriptorium/logs/0045/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The changes are in a single file (`src/systems/ui.nim`):

- **Import**: Added `chroma` for HSL color conversion
- **State**: Added `menuCardHoverAlphas` array for per-card hover ramp tracking
- **Scale breathing**: `1.0 + 0.02 * sin(time * PI/2 + idx * 0.33)` applied to card width/height, center-fixed. Disabled for the selected card.
- **Color pulse**: Base color converted to HSL via chroma, lightness modulated by `sin(time + idx * 0.33) * 10` (clamped), converted back to RGBX for the card accent.
- **Hover glow ring**: 4px-expanded rect drawn behind the card in character color at alpha 30 (hover) or 40 (selected), with `hoverAlpha` ramping at `dt / 0.15` per frame.
```

### Agent Stdout Tail
```text
 card width/height, center-fixed. Disabled for the selected card.\n- **Color pulse**: Base color converted to HSL via chroma, lightness modulated by `sin(time + idx * 0.33) * 10` (clamped), converted back to RGBX for the card accent.\n- **Hover glow ring**: 4px-expanded rect drawn behind the card in character color at alpha 30 (hover) or 40 (selected), with `hoverAlpha` ramping at `dt / 0.15` per frame.","stop_reason":"end_turn","session_id":"5be87d47-83fe-4ea3-a1de-ebd580ab4418","total_cost_usd":1.2125782500000004,"usage":{"input_tokens":28,"cache_creation_input_tokens":58677,"cache_read_input_tokens":1025764,"output_tokens":13313,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":58677,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":28,"outputTokens":13313,"cacheReadInputTokens":1025764,"cacheCreationInputTokens":58677,"webSearchRequests":0,"costUSD":1.2125782500000004,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"a3412b33-94c0-450f-a0e4-4e7482a7f54b"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m4s
