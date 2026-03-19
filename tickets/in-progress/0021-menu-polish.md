# Polish the menu screen with animation and atmosphere

**Area:** rendering
**Depends:** 0020

Enhance the menu screen in renderer.nim:

1. Animated character squares: each of the 6 character squares on the menu gently bobs up and down with a sine wave, offset by index so they wave like a crowd (amplitude 3px, period 2s)
2. Floating color particles behind the cast display — same as gameplay atmosphere but using all 6 character colors
3. Title "TOGETHER" has a subtle glow effect — render it twice, once slightly larger and transparent behind the solid text
4. "Press ENTER to begin" text pulses opacity (fade between alpha 100-255 over 2 seconds)
5. Add a tagline that changes based on something fun:
   - "A game about shapes who learned to feel."
   - or "They were rectangles. They were family."
6. Pass a frame counter or time value to renderMenu so animations work

## Acceptance criteria
- Menu feels alive with gentle animations
- Character squares bob independently
- Title has glow
- Prompt pulses
- `make test` passes

**Worktree:** /private/var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0021-menu-polish

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: All changes are confined to renderer.nim (single file) with straightforward sine-wave animations, alpha pulsing, and glow rendering, but involves 5-6 distinct visual features plus threading a time/frame parameter through renderMenu, making it moderately complex with one attempt expected.
