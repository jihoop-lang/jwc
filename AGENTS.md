# Working on JWC

Read the [README](README.md), check `git status` and preserve local edits.

- Keep nested Wayland the default and start with an empty desktop.
  Keep compositor policy separate from the replaceable `jwc-shell` process.
- Automate input only on a private parent display. Never inject events
  into the user's desktop. Limit modeset tests to a disposable guest
  with a dedicated vkms device.

Fetch missing dependencies with `jihoop fetch --locked`. For layout, run
`jihoop test --offline layout/restore layout/divider`.
Leave full suites to CI. Push only when authorized. Monitor CI only on request.

Use the relevant section of [AGENTS-full.md](AGENTS-full.md) for
[compositor and shell](AGENTS-full.md#compositor-and-shell),
[focused checks](AGENTS-full.md#focused-checks),
[shared tools](AGENTS-full.md#shared-tools)
or [tests and CI](AGENTS-full.md#tests-and-ci).
