---
id: "0121"
title: "Stagger idle fidget start times by character"
filename: "0121-idle-fidget-stagger.md"
area: emotional-expression
priority: medium
status: open
---

**Area:** emotional-expression

## Context

`idleFidgetTimer` exists on `Character` and is used as a phase offset in
`updateAnimation()` (`fidgetTime = idleTimer - 2.0 + idleFidgetTimer`), but
`newCharacter` always initialises it to `0.0`, so every character enters their
fidget phase at exactly the same moment.

## Task

In `newCharacter` (`src/entities/character.nim`), set `idleFidgetTimer` from
`colorIndex` **after** the `case id` block (where `colorIndex` is assigned):

```nim
result.idleFidgetTimer = float(result.colorIndex) * 0.5

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0121-emotional-expression

## Prediction
- predicted_difficulty: trivial
- predicted_duration_minutes: 4
- reasoning: Single-line initialization change in newCharacter() in one file, setting idleFidgetTimer from colorIndex — no logic complexity, no integration risk.
