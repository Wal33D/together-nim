---
id: "0104"
title: "Add aetherPlane backdrop scene for Act 5"
filename: "0104-act5-backdrop-scene.md"
---

**Area:** visual-effects
**Priority:** medium

## Goal

Add a fifth `BackdropScene` variant — `aetherPlane` — with a bright, near-white prismatic theme that matches Act 5 (Transcendence). Currently Acts 3–5 (levels 13–30) all fall through to `nightSky`, which is dark and mismatched with Act 5's white/prismatic `ActColors` entry.

## What to do

In `src/systems/backdrop.nim`:

1. Add `aetherPlane` to the `BackdropScene` enum.
2. Add a case for `aetherPlane` in `themeForScene` with a light, near-white palette:
   - `skyTop`: near-white with a faint blue tint (e.g. `(230, 235, 255)`)
   - `skyBottom`: soft pale lavender (e.g. `(210, 218, 248)`)
   - `haze`: bright white (e.g. `(248, 248, 255)`)
   - `horizon`: muted silver-blue (e.g. `(180, 190, 220)`)
   - `silhouette`: pale indigo (e.g. `(160, 168, 210)`)
   - `glow`: pure white (e.g. `(255, 255, 255)`)
3. Add a case for `aetherPlane` in `renderCelestialBody`: render a large centered diffuse glow using `renderGlow` at the top-center of the screen.
4. Add a case for `aetherPlane` in `renderStars`: render 20 small bright "motes" (white/pale blue, steady alpha ~40) spread across the screen — not twinkling (no `sin` modulation needed).
5. Add a case for `aetherPlane` in `renderAurora`: render 6 soft vertical bands across the full screen width at very low alpha (≤12) using the haze color.
6. Add a case for `aetherPlane` in `renderMist`: use a higher alpha (30+) to give a cloud-like effect, and use the haze color.
7. Add a case for `aetherPlane` in `renderAmbientStrata`: two overlapping horizontal bands in the mid-sky area using the haze color at alpha 16.

## Naming convention

Follow existing `BackdropScene`/`BackdropTheme` naming patterns in the file. All new proc doc comments must be complete sentences ending in a period, placed inside the proc body with `##`.

## Testing

Temporarily change `levelBackdropScene` to return `aetherPlane` for level 25, launch the game, and play level 25 to verify the sky looks bright and prismatic, distinct from `nightSky`.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0104-visual-effects

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 15
- reasoning: Single-file change but requires adding cases in 7 different procs following existing BackdropScene patterns — straightforward pattern-following with moderate volume, one attempt expected.
