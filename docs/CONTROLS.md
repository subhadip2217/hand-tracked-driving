# Controls and scoring

## Gesture steering

The game looks for two hands in the webcam preview.

- **Steer:** keep both hands visible and tilt the line between your wrists. The game maps the angle of that line to left/right steering.
- **Accelerate:** move your hands farther apart.
- **Slow down:** bring your hands closer together.
- **Re-centre:** return both wrists to a comfortable, roughly level position to reduce unintended steering.

The steering and throttle values are smoothed so small landmark changes do not immediately become large control jumps.

## What the status means

- **Show me both hands:** no hands are currently available to the game.
- **Show me your other hand too:** one hand is visible, but two are required for gesture driving.
- **Driving:** both hands are detected and the game is receiving steering input.

## Game rules

- The distance counter increases while the car is moving.
- Avoid cones and other cars. A collision ends the run.
- Drive through a glowing ring to collect it and earn a distance bonus.
- Choose **Try again** on the crash screen to start a new run.

## Camera preview

The small preview mirrors the webcam image. The green dots show detected landmarks, and the line between the wrists illustrates the steering reference used by the game.

## Current limitations

The current build uses two-hand gesture input. It does not yet provide a separate keyboard or touch steering mode, remappable controls, or an in-game calibration screen.
