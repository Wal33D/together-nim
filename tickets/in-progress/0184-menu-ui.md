---
id: "0184"
title: "Per-character idle micro-animations on menu cards"
filename: "0184-menu-card-idle-micro-animations.md"
area: menu-ui
---

**Area:** menu-ui

## Context

Each character card in the menu ribbon should have a subtle idle personality animation that plays continuously. These are card-level visual effects (offset, scale, rotation of the card rectangle), not full character renders.

## Task

In `src/systems/ui.nim`, add a `cardIdleOffset(charIndex: int, t: float): Vec2` proc and a `cardIdleScale(charIndex: int, t: float): float` proc driven by `menuTime` (already in `Game`). Use staggered phase per card (`phase = charIndex * 0.8`).

Per-character animations (applied each frame during ribbon render):

| Character | Index | Animation |
|-----------|-------|-----------|
| Pip | 0 | Rapid small vertical bounces: `y = sin(t * 4.0 + phase) * 3.0` |
| Luca | 1 | Slow left–right sway: `x = sin(t * 1.2 + phase) * 4.0` |
| Bruno | 2 | Slow settle pulse: `scale = 1.0 + sin(t * 0.8 + phase) * 0.015` (slight weight-shift) |
| Cara | 3 | Quick upward dart: `y = -abs(sin(t * 2.5 + phase)) * 3.0` (asymmetric, always jumps up) |
| Felix | 4 | Very slow drift: `x = sin(t * 0.5 + phase) * 2.0` (relaxed) |
| Ivy | 5 | Graceful sine sway: `x = sin(t * 1.0 + phase) * 3.5`, slight counter-scale |

Apply `cardIdleOffset` as a positional offset to the card center. Apply `cardIdleScale` on top of the breathing scale (`±2%` sine already in `cardPhases`).

These are additive on top of existing card breathing — do not replace `cardPhases`.

## Acceptance

- Ribbon cards each move distinctly without appearing chaotic.
- Pip visibly bounces; Luca sways; Bruno pulses weight; Cara darts upward; Felix drifts lazily; Ivy sways gracefully.
- Animations are continuous and staggered — no two cards move identically in phase.

**Files:** `src/systems/ui.nim`

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0184-menu-ui

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change adding two small procs with explicit sine-wave formulas provided in the spec, plus wiring them into the existing ribbon render loop — straightforward math, no integration risk, one attempt expected.

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change adding two small procs with explicit sine-wave formulas provided in the spec, plus wiring them into the existing ribbon render loop — straightforward math, no integration risk, one attempt expected.
