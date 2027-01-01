# Contributing

Thanks for considering a contribution to Hand-tracked Driving.

## Development setup

The project is a static HTML page. No build step or package installation is currently required.

1. Fork or clone the repository.
2. Start a local server from the repository root:

   ```bash
   python -m http.server 8000
   ```

3. Open `http://localhost:8000` in a browser.
4. Allow camera permission and test the behavior you are changing.

Use HTTPS when testing a hosted deployment because camera access requires a secure context.

## Making changes

- Keep changes focused and explain the user-visible benefit.
- Preserve the no-build static deployment unless a build system is intentionally introduced.
- Avoid adding dependencies for functionality that can be handled by browser APIs already in use.
- Do not commit camera recordings, personal data, credentials, or generated build output.
- Update the documentation when controls, privacy behavior, or setup requirements change.

## Before opening a pull request

- Run through the relevant steps in [docs/TESTING.md](docs/TESTING.md).
- Check the browser console for errors.
- Test camera permission denial if your change touches startup or camera handling.
- Test a narrow viewport if your change affects layout.
- Describe what changed, how it was tested, and any known limitations.

Small, reviewable pull requests are easier to understand and maintain.