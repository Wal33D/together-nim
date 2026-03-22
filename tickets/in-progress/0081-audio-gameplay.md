---
id: "0081"
title: "Add moving platforms to Act 3 levels 13–15"
filename: "0081-moving-platforms-act3.md"
area: audio-gameplay
priority: medium
status: ready
---

**Area:** audio-gameplay

## Context

`MovingPlatform` infrastructure is complete — sinusoidal easing, rider displacement, collision resolution, and renderer waypoint-dot indicators all exist. Tests in `tests/test_physics.nim` cover basic platform motion and riding. However, levels 13–30 contain no moving platforms at all; only levels 5, 7, and 9 use the mechanic. Act 3 (levels 11–15) is where all six characters first appear together and the game complexity should ramp up.

## What to do

Add `movingPlatforms` entries to levels 13, 14, and 15 in `src/systems/levels.nim`. The inline data format is:

```nim
movingPlatforms: @[
  MovingPlatform(
    waypoints: @[(x: <startX>, y: <startY>), (x: <endX>, y: <endY>)],
    width: <w>, height: 20.0, speed: <px/s>,
    pingPong: true, forward: true,
    x: <startX>, y: <startY>, prevX: <startX>, prevY: <startY>
  ),
],

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0081-audio-gameplay

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file data entry in levels.nim adding MovingPlatform structs to 3 levels, following an existing pattern already used in levels 5/7/9 with all infrastructure complete.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0081-audio-gameplay/.scriptorium/logs/0081/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0081-audio-gameplay/.scriptorium/logs/0081/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Added moving platforms to levels 13–15:

- **Level 13** — horizontal shuttle (speed 70, width 100) bridging the two gaps between ground sections
- **Level 14** — platform (speed 55, width 90) over the second spike gap for safe crossing
- **Level 15** — vertical elevator (speed 80, width 80) along the right side to help ascend the tower

All physics tests pass. PR submitted to merge queue.
```

### Agent Stdout Tail
```text
":15,"result":"Done. Added moving platforms to levels 13–15:\n\n- **Level 13** — horizontal shuttle (speed 70, width 100) bridging the two gaps between ground sections\n- **Level 14** — platform (speed 55, width 90) over the second spike gap for safe crossing\n- **Level 15** — vertical elevator (speed 80, width 80) along the right side to help ascend the tower\n\nAll physics tests pass. PR submitted to merge queue.","stop_reason":"end_turn","session_id":"988a2e23-7f0f-4b1f-b42b-0b7558c8e65a","total_cost_usd":0.45691425,"usage":{"input_tokens":17,"cache_creation_input_tokens":25589,"cache_read_input_tokens":327396,"output_tokens":5328,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":25589,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":17,"outputTokens":5328,"cacheReadInputTokens":327396,"cacheCreationInputTokens":25589,"webSearchRequests":0,"costUSD":0.45691425,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"e6119d7e-3ae1-4df0-8fdc-b9bac5133663"}
```

## Review
**Review:** changes requested
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m27s

**Review Feedback:** **Blocker: Compiled binary accidentally committed**

`src/systems/levels` (a Mach-O 64-bit arm64 executable, mode 100755) was added to the repository alongside `src/systems/levels.nim`. This is a compiled Nim artifact that must not be tracked in git. Remove this file and ensure it (and similar build outputs) are covered by `.gitignore` before merging.

---

**Secondary: Level 14 moving platform may intersect the closed door**

- Door: `x=540, width=20, y=380, height=80` → occupies x=540–560, y=380–460
- Moving platform path: x=470→570 at y=430, height=20 → platform surface spans y=430–450

The platform's travel path passes squarely through the door's bounding box when the door is closed. If the physics system resolves moving-platform vs door collisions, the platform may get stuck or behave unexpectedly before the button is pressed to open the door. Please verify the intended interaction: either the platform should start/end outside the door's x-range, or the design intent (platform blocked until door opens) should be confirmed and documented with a comment.

---

The `levels.nim` data additions for all three levels are otherwise correct: all fields match the required format, starting positions match waypoint[0], dimensions are within level bounds, and the pattern from levels 5/7/9 is followed faithfully.

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file data entry in levels.nim adding MovingPlatform structs to 3 levels, following an existing pattern already used in levels 5/7/9 with all infrastructure complete.
