# Contextual HUD — character strip, narration typewriter, level indicator

**Area:** menu-ui
**Depends:** 0043

Add transient HUD elements that appear, hold, and fade using tweens.

## What to do

Add HUD state vars in `src/systems/ui.nim`:
```nim
var
  hudCharName: string = ""
  hudCharNameAlpha: float = 0.0
  hudCharNameX: float = -200.0
  hudCharNameTimer: float = 0.0
  narrationText: string = ""
  narrationDisplayLen: int = 0
  narrationAlpha: float = 0.0
  narrationTimer: float = 0.0
  levelLabelAlpha: float = 0.0
  levelLabelTimer: float = 0.0
  levelLabelText: string = ""
```

### Character info strip

On character switch:
1. Set `hudCharName`; tween X -200 to 20 over 0.2s `easeOutCubic`, tween alpha 0 to 1 over 0.15s
2. Hold 2s (`hudCharNameTimer -= dt`)
3. On expiry: tween X back to -200 and alpha to 0 over 0.2s

Draw: left side of screen, ~30px from top. Character name + color swatch rect.

### Narration ribbon

On new narration text:
1. Set full text; `narrationDisplayLen = 0`; `narrationAlpha = 1.0`
2. Each frame: `narrationDisplayLen = min(narrationDisplayLen + int(40 * dt + 0.5), narrationText.len)` (~40 chars/sec)
3. On complete: hold for `max(2.0, narrationText.len.float / 10.0)`
4. On hold expiry: tween `narrationAlpha` to 0 over 0.3s

Draw: bottom-center strip. Show `narrationText[0..<narrationDisplayLen]`.

### Level indicator

On level load:
1. Set `levelLabelText = "Level X — Act Name"`; tween alpha 0 to 1 over 0.3s
2. Hold 3s; tween alpha 1 to 0 over 0.5s

Draw: top-center briefly after level start.

## Files

`src/systems/ui.nim`

## Testing

Visual: switch characters — name strip slides in, holds, slides out. Start level with narration — typewriter reveal then fade. Level label appears and fades after 3s.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0049-contextual-hud

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file change in ui.nim but implements three distinct animated HUD subsystems (character strip, narration typewriter, level indicator), each with tween-driven state machines; well-specified formulas reduce ambiguity but wiring into game events adds moderate integration risk.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0049-contextual-hud/.scriptorium/logs/0049/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0049-contextual-hud/.scriptorium/logs/0049/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The implementation adds three contextual HUD elements to `src/systems/ui.nim`:

1. **Character info strip** — slides in from X=-200 to X=20 over 0.2s on character switch, holds 2s, slides back out
2. **Narration ribbon** — typewriter reveal at ~40 chars/sec, holds for `max(2.0, len/10.0)`, then fades alpha to 0 over 0.3s (replaces old static narration rendering)
3. **Level label** — fades in at top-center over 0.3s on level load, holds 3s, fades out over 0.5s

All animations use a shared `hudTweenPool` with tween ID tracking and cancellation to avoid conflicts when re-triggering.
```

### Agent Stdout Tail
```text
s in at top-center over 0.3s on level load, holds 3s, fades out over 0.5s\n\nAll animations use a shared `hudTweenPool` with tween ID tracking and cancellation to avoid conflicts when re-triggering.","stop_reason":"end_turn","session_id":"429e39be-3b2c-4a8d-9fd1-43efdd1cee72","total_cost_usd":1.4026168,"usage":{"input_tokens":23,"cache_creation_input_tokens":53504,"cache_read_input_tokens":712331,"output_tokens":23061,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":53504,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":23,"outputTokens":23061,"cacheReadInputTokens":712331,"cacheCreationInputTokens":53504,"webSearchRequests":0,"costUSD":1.2672054999999998,"contextWindow":200000,"maxOutputTokens":64000},"claude-haiku-4-5-20251001":{"inputTokens":34,"outputTokens":3758,"cacheReadInputTokens":468798,"cacheCreationInputTokens":55766,"webSearchRequests":0,"costUSD":0.1354113,"contextWindow":200000,"maxOutputTokens":32000}},"permission_denials":[],"fast_mode_state":"off","uuid":"31eb0967-c5bd-4df0-839b-d306aaa5fd33"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 41s
