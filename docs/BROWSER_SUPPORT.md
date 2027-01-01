# Browser and device support

The project uses browser APIs that are not available in every environment. Test the actual target browser before sharing a deployment.

## Required capabilities

- WebGL for Three.js rendering.
- `navigator.mediaDevices.getUserMedia` for camera access.
- HTML video playback with inline playback support.
- `requestAnimationFrame` for the render loop.
- Modern JavaScript syntax and DOM APIs.
- A secure context: HTTPS or a local development origin such as `localhost`.

## Dependencies

Three.js and MediaPipe scripts are loaded from public CDN URLs. A browser must be able to reach those CDN hosts. Content blockers, network filtering, or a CDN outage can prevent the game from starting.

## Device considerations

- A camera with a clear view of both hands is needed for the primary control scheme.
- Integrated cameras with low frame rates may make hand tracking feel delayed.
- Older phones and laptops may struggle with WebGL rendering and hand inference at the same time.
- The current camera request asks for a 480 × 360 stream; the browser may negotiate a different actual size.

## Support policy

No formal browser-version matrix is maintained yet. Before treating a browser/device combination as supported, run the [manual test plan](TESTING.md) on it and record the browser and operating-system versions.

When reporting compatibility problems, include whether WebGL works on the device and whether camera access works in another site.