# Character card breathing and glow

**Area:** menu-ui

Add idle breathing animation and hover glow to the 6 character spotlight cards. Uses sine oscillation — no tween dependency.

## What to do

In `src/systems/ui.nim`, during the menu draw loop over each character card:

### Scale breathing

Compute per-card scale factor each frame:
```nim
let breathe = 1.0 + 0.02 * sin(time * PI / 2.0 + float(cardIndex) * 0.33)
```
Apply this scale to card rect dimensions before drawing (multiply width and height, keep center fixed).

### Color brightness pulse

Use chroma's color utilities to pulse lightness:
- Convert character's base color to HSL
- Add `sin(time + float(cardIndex) * 0.33) * 0.10` to lightness (clamped 0-1)
- Convert back and use the adjusted color for the card background

### Hover glow ring

- Track hovered card via keyboard navigation index or mouse cursor position
- On hover: draw a slightly larger rect (card bounds + 4px each side) in character color at alpha 30
- Active character card: persistent glow ring at alpha 40, no scale oscillation (steady)
- Hover ramp: `hoverAlpha = min(hoverAlpha + dt / 0.15, 1.0)` per frame — no tween needed

## Files

`src/systems/ui.nim`

## Testing

Visual: all cards gently breathe (scale + color pulse) with per-card timing offset. Hover/navigate to a card — glow ring appears. Active character card has a steady glow.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0045-character-card-breathing

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Single-file change in ui.nim but involves multiple interacting visual effects (scale breathing, HSL color pulse, hover glow with alpha ramp), per-card state management, and Chroma API integration — well-specified math reduces risk to one attempt.
