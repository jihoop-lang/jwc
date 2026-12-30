# Working on standalone JWC

Read the [README](README.md), check `git status` and preserve local work.
Run the commands below from the **JWC repository root**.

- Build the same compositor as the desktop with just Canvas and jway.
  Match the desktop pins. Keep shell code, GUI, assets and clients out.
- Use private displays for input tests. Reserve modesetting tests for a
  disposable guest with a dedicated vkms device.

Use `jihoop -C core fetch --locked` if needed, then `jihoop -C core check --offline`.
The desktop repository owns the tests for this entry point.
Leave full suites to CI. Push only when authorized. Monitor CI only on request.

Use the relevant section of [AGENTS-full.md](AGENTS-full.md) for
[standalone entry](AGENTS-full.md#standalone-entry),
[build and compare](AGENTS-full.md#build-and-compare)
or [private displays](AGENTS-full.md#private-displays).
