# Accessibility considerations

The game is gesture-first and currently has accessibility limitations. This document records the present behavior and gives contributors a checklist for future changes.

## Current interaction

- The primary steering and throttle input requires two visible hands.
- The status text communicates whether the game sees zero, one, or two hands.
- The start and retry actions are standard HTML buttons and can be activated with a keyboard.
- The 3D road and obstacles communicate gameplay visually.

## Known limitations

- There is no keyboard or switch-access steering mode.
- The game does not currently expose a pause control.
- Important gameplay events are primarily visual and sound-based.
- The camera preview and hand landmark overlay may be difficult to interpret for some players.
- There is no user-adjustable text size, contrast theme, or sensitivity setting.

## Contributor checklist

When updating the interface:

- use semantic buttons for actions;
- keep keyboard focus visible;
- give interactive controls descriptive labels;
- do not rely on color alone to communicate state;
- keep status messages understandable without the camera preview;
- respect reduced-motion preferences for nonessential effects;
- avoid blocking browser zoom;
- test at narrow viewport widths and with keyboard-only navigation.

A future non-gesture input mode would make the game usable by more players and should be designed as a first-class control option.