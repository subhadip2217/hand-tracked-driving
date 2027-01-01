# Camera setup

The game needs a camera to detect both hands. The browser asks for permission only after **Enable camera** is selected.

## Requirements

- Use a current desktop or mobile browser with camera support.
- Serve the page from `localhost` while developing, or from an HTTPS origin when hosted.
- Allow camera access for the page in the browser permission prompt.
- Make sure another application is not exclusively using the camera.

Browsers generally restrict camera access on ordinary insecure HTTP origins. A local `http://localhost` development server is treated as a secure context by modern browsers.

## Start the camera locally

From the repository directory:

```bash
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000) and select **Enable camera**.

## Tracking tips

1. Place the camera at roughly eye level.
2. Keep both hands inside the camera preview.
3. Use even lighting and avoid a very bright background behind your hands.
4. Move slowly until the status changes to **Driving**.
5. If only one hand is detected, move the other hand into the frame.

The current implementation requests a 480 × 360 video stream and configures MediaPipe to detect up to two hands.

## Permission recovery

If permission was denied, open the browser's site-permission controls, allow camera access, and reload the page. If the camera is unavailable, close other camera applications and retry.

The game currently reports the browser's camera error message in the start screen. It does not offer an in-game device picker.
