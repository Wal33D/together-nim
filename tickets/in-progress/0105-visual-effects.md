---
id: "0105"
title: "Map backdrop scenes to act structure"
filename: "0105-backdrop-scene-act-mapping.md"
---

**Area:** visual-effects
**Depends:** 0104

## Goal

`levelBackdropScene` currently maps only levels 1–10 to distinct scenes; levels 11–30 all return `nightSky`. Fix this so each act gets its intended backdrop, consistent with the 5-act story structure.

## What to do

In `src/systems/backdrop.nim`, replace the body of `levelBackdropScene` with act-based dispatch using `actForLevel`:

```nim
proc levelBackdropScene*(levelId: int): BackdropScene =
  case actForLevel(levelId)
  of 1: dawnMeadow
  of 2: riverValley
  of 3: stoneRuins
  of 4: nightSky
  else: aetherPlane   # Act 5 — Transcendence

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0105-visual-effects

## Prediction
- predicted_difficulty: trivial
- predicted_duration_minutes: 4
- reasoning: Single-function body replacement in one file with the exact code provided in the ticket; no integration risk, no tests needed beyond a quick compile check.
