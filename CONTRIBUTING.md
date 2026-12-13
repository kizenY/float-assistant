# Contributing

Thanks for taking a look. This project starts as a design and interface effort; code will arrive milestone by milestone. You do not need to wait for permission to open an RFC or claim a scoped issue.

## Ways to contribute

- **Design review**: challenge the product definition, architecture, or context policy.
- **RFC**: propose a change with a problem statement, alternatives, and risks.
- **Implementation**: claim a `help wanted` issue; start with the smallest useful version.
- **Platform testing**: Windows/macOS/Linux, Electron/Tauri, mobile browsers.
- **Docs**: onboarding, recipes, troubleshooting, translations.
- **Security review**: threat model, secret handling, local bridge, relay auth.

## RFC process

1. Open an issue using the **RFC** template and add the `rfc` label.
2. Keep it short: problem, proposal, alternatives, risks, open questions.
3. Allow at least 7 days for comments for non-trivial changes.
4. A maintainer marks it `accepted`, `rejected`, or `needs-work`.
5. Accepted RFCs become docs or issues; implementation follows.

## Claiming an issue

Comment with:

- what you plan to build;
- the smallest first PR;
- anything you need from the maintainers.

We assign the issue to avoid duplicate work. If you disappear for 14 days without an update, we may unassign it.

## Development setup

The repository is design-only at the moment. When code lands, each package will have its own setup. Expected baseline:

- Node.js 20+ and/or Bun;
- Python 3.11+ for optional local ASR/TTS workers;
- no global installs; use the package manager declared in the package;
- tests must run offline unless a test explicitly mocks or skips network.

## Secrets and privacy

- Never commit API keys, tokens, voice samples, chat logs, or personal paths.
- Use environment variables or the user's existing CLI login.
- Do not add telemetry or analytics without an accepted RFC and explicit opt-in.
- Voice cloning features must require consent and stay local.

## Pull requests

- Keep PRs small and focused; one concern per PR.
- Include tests for behavior changes; include a manual verification note if UI/audio.
- Update docs when the contract changes.
- Link the issue or RFC.
- Do not include generated binaries or model weights.
- By contributing, you agree your contribution is licensed under Apache-2.0.

## Commit style

- Use the imperative mood: `add float-mcp inbox tools`.
- Explain *why* in the body when the change is non-obvious.
- Reference the issue: `Refs #12`.

## Good first issues

Look for the `good first issue` label. Documentation fixes, test fixtures, and small adapters are intentionally kept small.

## Code of conduct

Participation is governed by [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
