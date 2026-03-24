**Filename:** 0138-title-glow-shimmer-rendering.md

# B-02 · Title glow halo and shimmer sweep rendering

**Area:** menu-ui
**Priority:** Critical

## Background

`src/systems/ui.nim` already tracks the state needed for title visual effects: `titleGlowHue` (updated every frame via `game.elapsedTime / 8.0`) and `titleShimmerX` / `titleShimmerTimer` (shimmer sweeps every 4.5s, tracking a 0–1 progress value across the title width). However, the comment at line 785 explicitly says "Title text — clean white on dark panel, no glow/shimmer" — neither effect is actually rendered. The title fade-in tween is also 0.4s but the spec calls for 0.6s.

## What to do

### 1. Extend title fade-in to 0.6s

In `triggerMenuEntrance()`, change the title tween duration from `0.4` to `0.6`:

```nim
discard startTween(menuTweenPool, 0.0, 1.0, 0.6, easeOutCubic,
  proc(v: float) = menuTitleAlpha = v)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0146-b-02-title-glow-halo-and-shimmer-sweep-rendering

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: State tracking for glow hue and shimmer position already exists; work is adding rendering code (glow halo with color cycling, shimmer sweep highlight) in ui.nim plus the trivial tween duration tweak — moderate Pixie/Boxy rendering complexity in a single file, likely one attempt.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0146/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0146/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes in `src/systems/ui.nim`:

1. **Title fade-in extended to 0.6s** (line 129) — tween duration changed from 0.4 to 0.6.
2. **Glow halo** (lines 792–804) — draws a color-cycling rectangle behind the title using `titleGlowHue` (8s HSL cycle), with 12% opacity scaled by title alpha.
3. **Shimmer sweep** (lines 808–819) — draws a 32px-wide bright highlight band that sweeps across the title width using the existing `titleShimmerX` progress (every 4.5s), clipped to title bounds, at 18% opacity.
```

### Agent Stdout Tail
```text
�� tween duration changed from 0.4 to 0.6.\n2. **Glow halo** (lines 792–804) — draws a color-cycling rectangle behind the title using `titleGlowHue` (8s HSL cycle), with 12% opacity scaled by title alpha.\n3. **Shimmer sweep** (lines 808–819) — draws a 32px-wide bright highlight band that sweeps across the title width using the existing `titleShimmerX` progress (every 4.5s), clipped to title bounds, at 18% opacity.","stop_reason":"end_turn","session_id":"7040f2b8-8c5b-43f6-9bf8-930a5c7bd090","total_cost_usd":0.52503475,"usage":{"input_tokens":19,"cache_creation_input_tokens":28391,"cache_read_input_tokens":447842,"output_tokens":4943,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":28391,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":19,"outputTokens":4943,"cacheReadInputTokens":447842,"cacheCreationInputTokens":28391,"webSearchRequests":0,"costUSD":0.52503475,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"173a83a4-5c11-4fd0-923f-64687846a47a"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 54s

**Review Reasoning:** Reviewing the diff against the three ticket requirements:

**1. Tween duration (0.4 → 0.6s)** ✅  
Simple change at line 129, correct.

**2. Glow halo** ✅  
- Drawn *before* `drawCenteredText` so it sits behind the title text — correct.
- `hsl(titleGlowHue * 360.0, 60.0, 70.0)` — `titleGlowHue` is 0→1 over 8s, so `* 360.0` gives a full hue cycle as specified.
- Opacity `float(titleAlpha) * 0.12` (≈12%) scales with the fade-in tween — correct.
- Padding of `layout.px(6)` on all sides creates a visible halo region.

**3. Shimmer sweep** ✅  
- Guard `titleShimmerX >= 0.0` correctly skips the -1.0 resting state between sweeps.
- Clips `shimmerClipLeft/Right` to `[titleX, titleX + titleSize.x]` — no bleed outside title bounds.
- Drawn *after* the title text at 18% opacity white — correct layering for a highlight sweep.
- `shimmerW = layout.px(32)` matches the spec's 32px band width.
- Tagline and accent draws below are untouched — no regressions.

All three requirements are correctly implemented with minimal, focused changes.
Approved. All three ticket requirements are correctly implemented: the tween duration is extended to 0.6s, the glow halo color-cycles via `titleGlowHue` with opacity tied to title alpha, and the shimmer sweep clips to title bounds and skips the inactive resting state. No regressions to surrounding render calls.
