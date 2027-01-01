# Security policy

## Reporting a concern

Please do not publish exploitable security details in a public issue before maintainers have had a chance to review them.

Use GitHub's private vulnerability reporting feature for this repository when it is enabled. Otherwise, contact the repository owner through the contact method listed on their GitHub profile.

Include:

- the affected file or component;
- the browser and operating system involved;
- clear reproduction steps;
- the practical impact;
- a suggested mitigation, if known.

Do not include passwords, access tokens, private camera footage, or other sensitive personal information in a report.

## Scope notes

The current project is a static browser game. It requests camera permission, processes frames for hand tracking in the page, and downloads JavaScript dependencies from public CDNs. Reports about unexpected camera handling, unsafe dependency changes, script injection, or sensitive data exposure are relevant.

## Response expectations

This is a small project maintained on a best-effort basis. A report is appreciated, but a response or fix timeline cannot be guaranteed.