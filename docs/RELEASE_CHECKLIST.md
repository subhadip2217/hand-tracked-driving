# Release checklist

Use this checklist before publishing a new version or deploying a significant update.

## Build and source

- [ ] Confirm the intended changes are on the default branch.
- [ ] Check that the static page loads without a build step or missing files.
- [ ] Verify that all CDN dependency URLs resolve.
- [ ] Review dependency versions and update the privacy notes if providers change.

## Gameplay

- [ ] Start a run and allow camera access.
- [ ] Verify zero-, one-, and two-hand status messages.
- [ ] Test steering and throttle gestures.
- [ ] Test obstacle collisions and coin collection.
- [ ] Test retry after a crash.

## Browser and layout

- [ ] Test at least one desktop browser.
- [ ] Test a narrow/mobile viewport if the release affects layout.
- [ ] Confirm the 3D canvas resizes correctly.
- [ ] Check the browser console for errors.

## Documentation

- [ ] Update [CHANGELOG.md](../CHANGELOG.md).
- [ ] Update controls or setup docs if behavior changed.
- [ ] Re-check [PRIVACY.md](PRIVACY.md) if camera, storage, or network behavior changed.
- [ ] Note known issues and limitations in the release description.

## Publish

- [ ] Confirm the release notes match the shipped code.
- [ ] Verify the deployed page over HTTPS.
- [ ] Test camera permission on the deployed origin.