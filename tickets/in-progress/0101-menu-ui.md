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
