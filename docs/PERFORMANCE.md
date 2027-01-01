# Performance notes

The game performs two demanding tasks at the same time: rendering a 3D scene with Three.js and running hand-landmark inference with MediaPipe.

## What affects performance

- Device GPU and WebGL driver.
- Browser device-pixel ratio and rendering resolution.
- Camera frame rate and negotiated video dimensions.
- MediaPipe model complexity and tracking confidence settings.
- Other tabs or applications competing for CPU/GPU time.
- Network availability while CDN scripts are loading.

## Quick diagnostics

1. Close other tabs that use the camera or GPU.
2. Connect the laptop to power when testing sustained performance.
3. Use even lighting so hand detection does not need to recover frequently.
4. Check the browser console for WebGL or MediaPipe errors.
5. Compare behavior in another supported browser on the same device.
6. Test with browser extensions disabled if scripts appear blocked.

## Measuring a change

When modifying rendering or inference settings, compare the same browser, device, camera, and lighting conditions. Record:

- whether the game starts reliably;
- whether the camera preview remains smooth;
- whether tracking status flickers;
- whether steering input feels delayed;
- whether the device becomes unusually hot.

Do not optimize only for a higher frame rate if the change makes hand tracking unstable or reduces usability.