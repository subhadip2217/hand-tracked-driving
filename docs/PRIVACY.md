# Privacy notes

This document describes the behavior visible in the current source code. Re-check it whenever camera, analytics, networking, or dependency behavior changes.

## Camera access

- The page requests camera access only after the player selects **Enable camera**.
- The browser supplies a live media stream to the video element.
- MediaPipe receives frames from that video element for hand-landmark detection.
- The game code does not implement video recording, a camera upload API, or persistent storage of camera frames.

Camera permission is controlled by the browser and can be revoked in site settings.

## Third-party resources

The page loads Three.js, MediaPipe Hands, and MediaPipe camera utilities from public CDNs. A browser must contact those providers to download the scripts. Their own privacy and logging policies apply to those requests.

## Scores and storage

The current source keeps the distance score in page memory for the active run. It does not save a player profile or transmit scores to a server.

## Before deploying

A deployment owner should:

- review the privacy policies of the chosen CDN providers;
- pin dependency versions and consider self-hosting dependencies;
- publish a privacy notice appropriate to the hosting environment;
- re-check this document after adding telemetry, accounts, leaderboards, or network features.

This document is informational and is not legal advice.
