# Character faces

**Area:** emotional-expression

Add tiny dot eyes and a subtle mouth to each character's rendered rectangle.

## What exists

`src/systems/renderer.nim` renders characters as solid filled colored rectangles with squash/stretch, glow, and contentment overlays. No facial features exist. Characters have `facingRight: bool` and `drawX()`, `drawY()`, `drawWidth()`, `drawHeight()` procs for squash/stretch-correct positions.

Chroma is available as a project dependency for color manipulation (darken, lighten, mix).

## What to do

In the character render loop in `src/systems/renderer.nim`, after drawing the character body rect and before drawing the active border, add eye and mouth rendering. Use `drawFilledRect()` from `render_backend.nim`.

**Eyes:**
- Radius: `max(2, ch.width div 12)` (integer; 2px for small characters, 3px for Bruno).
- A 2px-radius eye is approximated as a 4×4 filled rect; 3px as a 6×6 rect.
- Horizontal separation: `ch.width / 3` between eye centers, centered on `drawX() + drawWidth() / 2`.
- Vertical position: `drawY() + drawHeight() * 0.25`.
- White fill, then a 1px smaller dark pupil rect offset 1px in the facing direction.
- Pupil color: `(r: 30, g: 30, b: 30)`.

**Mouth:**
- Position: `drawY() + drawHeight() * 0.72`.
- Width: `drawWidth() * 0.25`, height: 2px.
- Center horizontally on the character.
- Color: darken the character's color by 30% using Chroma's `darken()` on the ColorHSL representation, then convert back.
- Default expression: flat horizontal line (neutral).

**Depth order:** eyes and mouth render on top of the character body but under the active white border and glow. Insert them after the character body fill block, before `drawOutlineRect()`.

**During death/respawn:** skip face rendering (the `continue` before decorations already handles this).

**Files:** `src/systems/renderer.nim`

## Testing

Visual: all 6 characters show visible eyes and a mouth. Eyes shift direction when facing changes. Features scale with character size (Bruno has larger eyes than Cara). Squash/stretch deformation moves features with the character body.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0066-character-faces

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single-file additive rendering code in an existing loop with explicit positioning formulas provided, no new state or cross-module changes, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0066-character-faces/.scriptorium/logs/0066/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0066-character-faces/.scriptorium/logs/0066/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The implementation adds 39 lines to `src/systems/renderer.nim`:

- **Eyes**: White sclera rects sized `max(2, ch.width div 12) * 2`, positioned at 25% height, separated by `drawWidth / 3`. Dark pupils (30, 30, 30) are 1px smaller and offset 1px in the facing direction.
- **Mouth**: Horizontal 2px-tall rect at 72% height, width 25% of `drawWidth`, colored with the character's color darkened 30% via chroma.
- **Depth order**: Renders after body fill, before dim overlay and active border outline.
- **Death/respawn**: Skipped by the existing `continue` guard at line 324.
```

### Agent Stdout Tail
```text
 25% height, separated by `drawWidth / 3`. Dark pupils (30, 30, 30) are 1px smaller and offset 1px in the facing direction.\n- **Mouth**: Horizontal 2px-tall rect at 72% height, width 25% of `drawWidth`, colored with the character's color darkened 30% via chroma.\n- **Depth order**: Renders after body fill, before dim overlay and active border outline.\n- **Death/respawn**: Skipped by the existing `continue` guard at line 324.","stop_reason":"end_turn","session_id":"0d9e780b-4d13-44b0-9fd9-7cc5b070f59a","total_cost_usd":0.739099,"usage":{"input_tokens":27,"cache_creation_input_tokens":31430,"cache_read_input_tokens":829003,"output_tokens":5121,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":31430,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":27,"outputTokens":5121,"cacheReadInputTokens":829003,"cacheCreationInputTokens":31430,"webSearchRequests":0,"costUSD":0.739099,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"e0c48d1d-671b-46b1-bbf6-d3c55ebfb1f9"}
```

## Review
**Review:** changes requested
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m42s

**Review Feedback:** The Nim implementation is correct and fully meets the ticket requirements — eye sizing, separation, pupil offset logic, mouth positioning and chroma darkening, depth order, and death/respawn skip all check out.

One issue to fix before merging: a compiled binary `src/systems/renderer` (188 KB) was committed in commit `fc203aa` (the auto-commit). This should not be in the repository — remove it and ensure `src/systems/renderer` (without extension) is covered by `.gitignore`. The binary bloats git history and has no place in source control.

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single-file additive rendering code in an existing loop with explicit positioning formulas provided, no new state or cross-module changes, one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0066-character-faces/.scriptorium/logs/0066/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0066-character-faces/.scriptorium/logs/0066/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The implementation adds:

- **Eyes**: White sclera rects sized `max(2, ch.width div 12) * 2`, positioned at 25% height with `drawWidth / 3` separation. Dark pupils (30,30,30) are 1px smaller and offset 1px in the facing direction.
- **Mouth**: 2px-tall horizontal rect at 72% height, width 25% of `drawWidth`, colored by darkening the character's color 30% via chroma.
- **Depth order**: Renders after body fill, before dim overlay and active border.
- **Death/respawn**: Skipped by the existing `continue` guard.
- **.gitignore**: Added `src/systems/renderer` to prevent accidental binary commits.
```

### Agent Stdout Tail
```text
0) are 1px smaller and offset 1px in the facing direction.\n- **Mouth**: 2px-tall horizontal rect at 72% height, width 25% of `drawWidth`, colored by darkening the character's color 30% via chroma.\n- **Depth order**: Renders after body fill, before dim overlay and active border.\n- **Death/respawn**: Skipped by the existing `continue` guard.\n- **.gitignore**: Added `src/systems/renderer` to prevent accidental binary commits.","stop_reason":"end_turn","session_id":"e575dfae-6c5d-4ef6-a0db-bd8a5d2ed341","total_cost_usd":0.532761,"usage":{"input_tokens":19,"cache_creation_input_tokens":28212,"cache_read_input_tokens":478932,"output_tokens":4675,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":28212,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":19,"outputTokens":4675,"cacheReadInputTokens":478932,"cacheCreationInputTokens":28212,"webSearchRequests":0,"costUSD":0.532761,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"18bc9e6c-7261-49d9-8b97-7d218927704b"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 35s
