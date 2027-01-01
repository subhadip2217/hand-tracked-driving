# Manual test plan

There is currently no automated test runner. Use this checklist when changing the game or its dependencies.

## Before testing

- Serve the repository from `localhost` or an HTTPS origin.
- Use a browser with camera permission enabled.
- Allow the page to finish loading its CDN scripts.

## Smoke tests

| Area | Steps | Expected result |
| --- | --- | --- |
| Initial screen | Load the page | The start screen and **Enable camera** button appear. |
| Camera permission | Select **Enable camera** and allow access | The preview begins playing and the start screen closes. |
| No hands | Move both hands out of frame | Status asks for both hands. |
| One hand | Show one hand | Status asks for the other hand. |
| Two hands | Show both hands | Status changes to **Driving**. |
| Steering | Tilt the line between the wrists | The car moves left and right. |
| Throttle | Move wrists farther apart and closer together | The speed indicator responds. |
| Collision | Drive into an obstacle | The crash screen appears and the distance is shown. |
| Retry | Select **Try again** | The crash screen closes and a new run starts. |
| Coin | Drive through a glowing ring | The ring disappears and distance increases. |
| Resize | Resize the browser during a run | The 3D canvas continues to fill the viewport. |

## Regression checks

After changing camera or game-loop code, also verify:

- the browser console has no uncaught errors;
- camera permission denial leaves the start screen usable;
- repeated retries do not leave old obstacles visible;
- the game remains responsive after switching tabs and returning;
- the game can be reloaded without stale state.

Record browser, operating system, and camera details when reporting a failure.