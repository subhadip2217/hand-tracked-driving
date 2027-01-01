# Architecture overview

The project is currently a single static `index.html` file. Markup, styles, and JavaScript live together; there is no bundler or application framework.

## Main parts

### User interface

The page contains:

- a full-screen Three.js scene container;
- a short control hint and tracking status;
- a distance and speed display;
- a mirrored webcam preview with a canvas overlay;
- a start screen and a crash/retry screen.

### Rendering

Three.js creates the road, roadside grass, player car, obstacles, and 3D camera. The animation loop updates the game world and renders one frame per browser animation frame.

### Hand tracking

The browser camera utility reads frames from the video element and passes them to MediaPipe Hands. The results callback:

1. reads the detected hand landmarks;
2. uses the two wrist landmarks as the steering reference;
3. derives steering from the relative wrist positions;
4. derives throttle from the distance between the wrists;
5. smooths the input before updating the game state;
6. updates the tracking status and preview overlay.

### Game state

The game loop advances the road texture and obstacles based on speed. It updates distance, checks obstacle collisions, handles coin collection, and switches to the game-over overlay after a collision.

## External dependencies

The page currently loads Three.js and MediaPipe scripts from public CDNs. There is no dependency lockfile or build pipeline.

## Extension guidance

When adding a feature, keep the following concerns separate where practical:

- user permission and camera lifecycle;
- landmark-to-control mapping;
- game state and collision rules;
- rendering and resource cleanup;
- interface state and accessibility.

For manual validation steps, see [Testing](TESTING.md).
