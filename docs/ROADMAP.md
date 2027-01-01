# Roadmap

This is a planning document, not a promise or delivery schedule. Priorities may change as the game is tested on more browsers and devices.

## Reliability

- Improve camera permission error messaging.
- Stop camera tracks cleanly when the session ends.
- Handle tab visibility changes without leaving stale gameplay state.
- Detect unavailable WebGL or inference dependencies and explain the problem.

## Controls and accessibility

- Add a keyboard steering fallback.
- Explore touch controls for devices without a usable webcam.
- Add pause and resume actions.
- Make important game events understandable without relying only on color or sound.
- Provide adjustable steering sensitivity.

## Performance

- Measure the cost of rendering at high device-pixel ratios.
- Reduce unnecessary object allocation in the animation loop.
- Dispose of Three.js resources when obstacles are removed.
- Compare MediaPipe model settings on low-powered devices.

## Maintainability

- Split the single HTML page into smaller files if the project grows.
- Add automated checks for the static source.
- Pin or self-host external dependencies where practical.
- Expand the manual test matrix as real devices are tested.

## Completed documentation work

- Project overview and local setup.
- Gesture controls and camera setup.
- Privacy, architecture, troubleshooting, testing, and browser notes.
- Contributor and security guidance.