# Character glow rendering

**Area:** visual-effects

Add a soft colored halo behind each character rect. Active characters glow brighter and larger.

## What to do

In `src/systems/renderer.nim`, in the character render loop, draw a glow layer **before** the character body rect:

```nim
let glowScale = if isActive: 2.7 else: 1.8
let glowAlpha = if isActive: 0.25 else: 0.15
let pulse = glowAlpha + 0.05 * sin(time * TWO_PI / 3.0)  # 3s period
let glowW = charW * glowScale
let glowH = charH * glowScale
let glowX = charX - (glowW - charW) / 2.0
let glowY = charY - (glowH - charH) / 2.0
```

Draw the glow rect using the character's color from `src/constants.nim` at `uint8(pulse * 255)` alpha.

If Boxy supports blend modes, use additive blending for the glow pass. Otherwise, draw multiple low-alpha overlapping rects (2–3 passes) to approximate the soft falloff.

Use vmath's Vec2 for position math if needed. Character colors come from constants — do not hardcode hex values.

## Files

`src/systems/renderer.nim`, `src/systems/render_backend.nim` (if blend mode support needed)

## Testing

Visual: all 6 characters have a soft colored halo. The active character's halo is noticeably larger and brighter. Halo intensity slowly pulses (3s period). Switching active character moves the bright glow.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0050-character-glow-rendering

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single render-loop addition in 1-2 files with exact formulas provided in the spec; only risk is checking Boxy blend mode support and falling back to multi-pass rects.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0050-character-glow-rendering/.scriptorium/logs/0050/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0050-character-glow-rendering/.scriptorium/logs/0050/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The change adds a pulsing colored halo glow behind all characters in `src/systems/renderer.nim`:

- **3-pass additive blending** for soft falloff (outer pass largest/faintest, inner pass smallest/brightest)
- **Active character**: 2.7x scale, 0.25 base alpha
- **Inactive characters**: 1.8x scale, 0.15 base alpha
- **3-second sine pulse** on glow intensity for a breathing effect
- Colors sourced from `CHAR_COLORS` in constants — no hardcoded hex values

The PR has been submitted to the merge queue.
```

### Agent Stdout Tail
```text
3-pass additive blending** for soft falloff (outer pass largest/faintest, inner pass smallest/brightest)\n- **Active character**: 2.7x scale, 0.25 base alpha\n- **Inactive characters**: 1.8x scale, 0.15 base alpha\n- **3-second sine pulse** on glow intensity for a breathing effect\n- Colors sourced from `CHAR_COLORS` in constants — no hardcoded hex values\n\nThe PR has been submitted to the merge queue.","stop_reason":"end_turn","session_id":"f20da582-12d4-481d-8348-ce97f1d7036c","total_cost_usd":0.37892000000000003,"usage":{"input_tokens":15,"cache_creation_input_tokens":25994,"cache_read_input_tokens":261615,"output_tokens":3423,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":25994,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":15,"outputTokens":3423,"cacheReadInputTokens":261615,"cacheCreationInputTokens":25994,"webSearchRequests":0,"costUSD":0.37892000000000003,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"ef00ae57-eb8b-49f2-9e66-22b856a15202"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 51s
