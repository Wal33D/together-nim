---
id: "0101"
filename: "0101-menu-card-personality-animations.md"
title: "Character card personality micro-animations and hover quotes"
area: menu-ui
---

**Area:** menu-ui
**Depends:** 0099

## Goal

Give each character card a unique idle micro-animation and show a personality quote on hover. Adds the B-03 spec detail on top of the breathing cards from 0099.

## What to build

### `src/systems/ui.nim`

#### Per-character idle micro-animations (frame-based, driven by `game.menuTime`)

Apply these as additional transforms on top of the breathing scale from 0099:

| Char | Index | Idle micro-animation |
|------|-------|----------------------|
| Pip | 0 | Rapid subtle X jitter: `sin(menuTime * 3.7) * 2px` |
| Luca | 1 | Slow tilt: `sin(menuTime * 0.9) * 3°` rotation on card rect |
| Bruno | 2 | Slow settle: Y oscillation `sin(menuTime * 0.5) * 1.5px`, feels heavy |
| Cara | 3 | Slight upward gaze: Y offset `sin(menuTime * 1.1 + 0.5) * 2px` |
| Felix | 4 | Slow blink rectangle flash every ~3s: draw a thin white bar at top 20% of card, alpha pulsing 0→0.3→0 over 0.4s |
| Ivy | 5 | Gentle sway: X offset `sin(menuTime * 0.7) * 3px` |

Rotation: if Silky supports `pushTransform`/rotation, apply it. Otherwise, approximate tilt with a slight vertical offset differential (top edge shifts more than bottom).

#### Hover personality quotes

State var:
```nim
var
  cardHoverQuotes = ["What's up there?", "I was just... floating.",
    "I'll hold this.", "Watch me.", "...no rush.", "Gently, now."]

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0101-menu-ui

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 13
- reasoning: Single-file change in ui.nim adding 6 simple sine-based transform offsets (well-specified math) and a static string array for hover quotes, all layered on existing card rendering from 0099.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0101/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0101/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes in `src/systems/ui.nim`:

- **Idle micro-animations** — Each of the 6 characters gets a unique sine-based offset on top of the existing breathing scale, driven by `game.menuTime`. Pip jitters on X, Luca tilts (approximated as Y shift since Silky lacks rotation), Bruno settles on Y, Cara gazes upward, Felix shows a thin white blink bar every ~3s, and Ivy sways on X. Animations are disabled when the card is selected.
- **Hover quotes** — A `cardHoverQuotes` array holds one personality line per character, displayed above the card on hover.
```

### Agent Stdout Tail
```text
op of the existing breathing scale, driven by `game.menuTime`. Pip jitters on X, Luca tilts (approximated as Y shift since Silky lacks rotation), Bruno settles on Y, Cara gazes upward, Felix shows a thin white blink bar every ~3s, and Ivy sways on X. Animations are disabled when the card is selected.\n- **Hover quotes** — A `cardHoverQuotes` array holds one personality line per character, displayed above the card on hover.","stop_reason":"end_turn","session_id":"d354f22c-3e74-4873-9dc9-f8b9e341196b","total_cost_usd":0.8330795,"usage":{"input_tokens":33,"cache_creation_input_tokens":32996,"cache_read_input_tokens":898579,"output_tokens":7096,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":32996,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":33,"outputTokens":7096,"cacheReadInputTokens":898579,"cacheCreationInputTokens":32996,"webSearchRequests":0,"costUSD":0.8330795,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"be55ff7b-5ae5-4a99-badb-16f88af124c8"}
```

## Review
**Review:** changes requested
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m28s

**Review Feedback:** `cardHoverQuotes` is declared in the `var` block but it's a compile-time constant — all values are string literals that never change. Per project conventions ("Prefer `const` over `let`, and `let` over `var`"), this must be moved to the `const` block:

```nim
const
  cardHoverQuotes: array[6, string] = ["What's up there?", "I was just... floating.",
    "I'll hold this.", "Watch me.", "...no rush.", "Gently, now."]
```

Everything else is correct: all 6 micro-animations match the spec parameters exactly, Felix blink is safe (locked cards return early before reaching it), hover quotes display correctly above the card, and `menuTime` is properly threaded through.

**Review Reasoning:** Let me review the diff carefully against the ticket spec.
I've verified the MCP tool is available and reviewed the diff thoroughly. Key observations:

**Functional requirements — all met:**
- All 6 micro-animations implemented with correct parameters (Pip X jitter `3.7*2px`, Luca tilt approximation, Bruno Y settle `0.5*1.5px`, Cara gaze `1.1+0.5*2px`, Felix blink bar `3s/0.4s/α0.3`, Ivy sway `0.7*3px`) ✓
- Felix blink bar can't appear on locked cards — the `locked` branch returns early at line 654 before the blink code at line 692 ✓
- Hover quotes array has all 6 correct strings ✓
- `menuTime` correctly threaded through to the call site ✓
- Animations correctly disabled when `selected` ✓

**One style violation:**  
`cardHoverQuotes` is declared in the `var` block (line 84) but it's a compile-time constant array of string literals. The project conventions explicitly state "Prefer `const` over `let`, and `let` over `var`" — this should live in the `const` block.
Review submitted. The implementation is functionally complete and correct — one change needed: move `cardHoverQuotes` from `var` to `const` per project conventions.

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change in ui.nim adding 6 sine-based transform offsets with well-specified math and a static string array for hover quotes, all layered on existing card rendering from 0099 — one attempt expected.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0101/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0101/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes in `src/systems/ui.nim`:

- **Idle micro-animations** — 6 unique sine-based offsets on top of breathing, driven by `game.menuTime`: Pip (X jitter 3.7/2px), Luca (Y tilt approx 0.9/1.5px), Bruno (Y settle 0.5/1.5px), Cara (Y gaze 1.1+0.5/2px), Felix (white blink bar ~3s cycle), Ivy (X sway 0.7/3px). Disabled when selected.
- **Hover quotes** — `CardHoverQuotes` as `const` (addressing review feedback), displayed centered above the card on hover.
- **menuTime threading** — Added `menuTime` parameter to `renderCastCard`, passed from `game.menuTime` at call site.
```

### Agent Stdout Tail
```text
 (Y tilt approx 0.9/1.5px), Bruno (Y settle 0.5/1.5px), Cara (Y gaze 1.1+0.5/2px), Felix (white blink bar ~3s cycle), Ivy (X sway 0.7/3px). Disabled when selected.\n- **Hover quotes** — `CardHoverQuotes` as `const` (addressing review feedback), displayed centered above the card on hover.\n- **menuTime threading** — Added `menuTime` parameter to `renderCastCard`, passed from `game.menuTime` at call site.","stop_reason":"end_turn","session_id":"a168ec2e-7582-4abc-8bdc-f51a2943130f","total_cost_usd":0.7579307499999999,"usage":{"input_tokens":30,"cache_creation_input_tokens":33243,"cache_read_input_tokens":784724,"output_tokens":6306,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":33243,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":30,"outputTokens":6306,"cacheReadInputTokens":784724,"cacheCreationInputTokens":33243,"webSearchRequests":0,"costUSD":0.7579307499999999,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"51e26639-5c12-4c87-923e-b471027c723d"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m18s

**Review Reasoning:** Let me review the diff carefully against the ticket spec.
All requirements check out:

- **Pip (0)**: `sin(mt * 3.7) * 2.0` X jitter ✓
- **Luca (1)**: `sin(mt * 0.9) * 1.5` Y shift (rotation approximation per spec allowance) ✓
- **Bruno (2)**: `sin(mt * 0.5) * 1.5` Y settle ✓
- **Cara (3)**: `sin(mt * 1.1 + 0.5) * 2.0` Y gaze ✓
- **Felix (4)**: `mt mod 3.0`, fires last 0.4s of cycle, `sin(blinkT/0.4*PI)*0.3` arc gives correct 0→0.3→0 alpha ✓
- **Ivy (5)**: `sin(mt * 0.7) * 3.0` X sway ✓
- **Hover quotes**: all 6 strings match spec verbatim, displayed above card on hover ✓
- **`CardHoverQuotes`**: now in `const` block with PascalCase — previous review feedback addressed ✓
- **`menuTime`**: properly threaded through proc signature and call site ✓
- **Selected disables animations** ✓
- **Locked cards return early** before reaching blink/quote code ✓
Approved. All 6 micro-animations match spec parameters, Felix blink timing is correct, hover quotes match verbatim, and the `const`/PascalCase fix from the previous review is in place.

## Merge Queue Success
- Summary: Add per-character idle micro-animations (Pip X jitter, Luca tilt approximation, Bruno Y settle, Cara upward gaze, Felix blink bar, Ivy sway) driven by game.menuTime, plus hover personality quotes above each card. CardHoverQuotes is const per review feedback.\n
### Quality Check Output
```text
Suite] character stacking and riding
  [OK] rider follows base character horizontally
  [OK] three-character stack moves together
  [OK] jumping clears riding relationship
  [OK] side-by-side characters do not ride
--- tests/test_placeholder.nim ---

[Suite] together placeholder
  [OK] project compiles
--- tests/test_save.nim ---

[Suite] save system
  [OK] defaultSave returns expected defaults
  [OK] loadSave returns defaults when no file exists
  [OK] writeSave and loadSave round-trip all fields
  [OK] writeSave and loadSave round-trip fullscreen false
  [OK] saveFullscreen persists fullscreen preference
  [OK] saveVsync persists vsync preference
  [OK] saveWindowPreset persists window preset
  [OK] migration from old save without windowPreset
  [OK] migration preserves preset 0 when fullscreen is true
  [OK] loadSave handles corrupted file gracefully
--- tests/test_screen_effects.nim ---

[Suite] screenEffects
  [OK] initScreenEffects starts with no flash and vignette on
  [OK] triggerFlash activates the flash overlay
  [OK] flash alpha decays over time
  [OK] flash deactivates after duration expires
  [OK] flash uses the specified color
  [OK] flash alpha at midpoint
  [OK] triggerShake delegates to camera
  [OK] triggerShake produces offsets after camera update
  [OK] vignette is active by default
  [OK] vignette can be toggled off
--- tests/test_scripted_moments.nim ---

[Suite] scripted moments
  [OK] level 7: button press triggers celebration bounce
  [OK] level 7: moment does not re-trigger
  [OK] level 7: airborne characters do not bounce
  [OK] level 13: all at exit triggers special narration
  [OK] level 13: does not trigger if not all at exit
  [OK] level 19: Pip near others triggers reunion narration
  [OK] level 19: Pip far from others does not trigger
  [OK] level 30: all at exit triggers finale
  [OK] startGame clears triggered moments
  [OK] loadLevel resets finale state

$ make integration-test
No integration tests found in tests/integration_*.nim
```

## Metrics
- wall_time_seconds: 1118
- coding_wall_seconds: 139
- test_wall_seconds: 15
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 370839

## Post-Analysis
- actual_difficulty: medium
- prediction_accuracy: underestimated
- brief_summary: Predicted easy, actual was medium with 1 attempt(s) in 18m38s.
