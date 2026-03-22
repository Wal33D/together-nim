---
id: "0089"
title: "Extend connection line fade to glow proximity range"
filename: "0089-connection-line-fade-range.md"
area: limbic-resonance
---

**Area:** limbic-resonance

## Goal

Extend the connection line visual from its current hard cutoff at `ProximityNear` (80px) to a soft fade beginning at `ProximityGlowRange` (120px), so the visual proximity system feels continuous rather than abrupt.

## Context

In `src/systems/renderer.nim` (lines 256–282), connection lines between nearby characters are drawn only when `dist < ProximityNear` (80px):

```nim
if dist < ProximityNear:
  let fade = uint8(15.0 + 5.0 * (1.0 - dist / ProximityNear))
  renderConnectionLine(...)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0092-limbic-resonance

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change in renderer.nim extending a distance threshold and adjusting a fade formula — straightforward math modification with no cross-module integration.
