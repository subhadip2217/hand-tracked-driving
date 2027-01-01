# Hand-tracked Driving

A small browser-based 3D driving game controlled by hand gestures. The player steers an on-screen car by tilting both hands as though holding an invisible steering wheel, and controls speed by changing the distance between the hands.

## Run locally

The game is a static page and does not need a build step or package installation.

1. Clone this repository.
2. Start a local web server from the repository directory, for example:

   ```bash
   python -m http.server 8000
   ```

3. Open [http://localhost:8000](http://localhost:8000) in a modern browser.
4. Select **Enable camera** and grant camera permission.

Camera access normally requires a secure context: use `localhost` for local development or HTTPS when hosting the page.

## How to play

- Hold both hands in front of the camera as if gripping a steering wheel.
- Tilt the line between your wrists to steer left or right.
- Spread your hands farther apart to accelerate; bring them closer to slow down.
- Avoid cones and other cars. Collect the glowing rings to add distance.
- Select **Try again** after a crash to restart.

See [Controls](docs/CONTROLS.md) for more detail and [Camera setup](docs/CAMERA_SETUP.md) if permission or tracking does not work.

## Technology

- [Three.js](https://threejs.org/) renders the road, car, obstacles, and game camera.
- [MediaPipe Hands](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) detects hand landmarks in the camera stream.
- The dependencies are currently loaded from public CDNs; there is no package manager or build pipeline.

## Privacy

The page requests camera access only after the player selects **Enable camera**. The game code processes frames in the browser and does not implement video recording or an upload endpoint. The page does load its JavaScript dependencies from third-party CDNs. Read [Privacy notes](docs/PRIVACY.md) before deploying or modifying the project.

## Project status

This is a small experimental game. Browser/device behavior, camera permission handling, and performance can vary. The manual checks in [Testing](docs/TESTING.md) describe the current validation approach.
