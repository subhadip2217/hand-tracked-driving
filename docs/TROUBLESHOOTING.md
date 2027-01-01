# Troubleshooting

## The camera button does nothing or reports an error

- Make sure the page is served over HTTPS or from `localhost`.
- Check the browser's camera permission for this site.
- Close other applications that may be using the camera.
- Reload the page after changing permissions.
- Check whether the camera works in another browser application.

## The status never changes to “Driving”

- Move both hands fully into the camera frame.
- Improve lighting and keep the background from being too cluttered.
- Avoid placing hands directly in front of a bright light source.
- Check that the preview video is actually playing.
- Confirm that the MediaPipe scripts loaded successfully in the browser Network panel.

The current game requires two detected hands; one hand is not enough to steer.

## The 3D scene is blank

- Check whether WebGL is enabled in the browser.
- Update the browser and graphics drivers.
- Inspect the console for Three.js or WebGL errors.
- Try another browser on the same device.

## The page loads but dependencies are missing

The game downloads Three.js and MediaPipe from public CDNs. Check network filtering, content blockers, and the browser Network panel for failed requests.

## The game feels slow

Review [Performance notes](PERFORMANCE.md). Camera inference and 3D rendering compete for device resources.

## Reporting a reproducible bug

Include the browser version, operating system, device type, whether camera access succeeded, and the exact steps that reproduce the issue. Do not attach camera footage unless it is necessary and you have checked it for private content.