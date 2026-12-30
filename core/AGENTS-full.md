# Standalone JWC development guide

## Standalone entry

The [entry point](main.jhp) calls the desktop compositor's `run_compositor`.
Keep the [manifest](project.jhp) and [lockfile](jihoop.lock) limited to
Canvas and jway. Their commits must match those used by the desktop.
Keep `jwc-shell`, widgets, fonts, wallpapers, codecs and client implementations
out of the compositor import graph. Edit dependency sources in their own
checkouts and treat `.jihoop/deps` as a cache.

Keep nested Wayland as the default. Handle layout and workspace policy in
the shared compositor. Use stable window IDs across dispatch and pick
against the last presented scene. Keep the default session empty. Launch
clients with literal argument vectors and jway's environment. Use only
trusted plugins and shell programs.

## Build and compare

Run these commands from the **JWC repository root** with Jihoop 0.26.0
or later. This directory has its own manifest. Tests and CI jobs live in
the enclosing JWC project.

1. Fetch the standalone lock with `jihoop -C core fetch --locked`.
   Run `jihoop -C core check --offline` to check the entry and
   `jihoop -C core build --offline -O3` to build `core/out/jwc`.
2. With the desktop lock available via `jihoop fetch --locked`, use
   `jihoop test --offline options/version` to check the shared version.
   After changing the entry or manifests, run `jihoop ci core --offline -O3`.
   It compares `core/out/jwc` and `out/bin/jwc` byte for byte.
3. With Vulkan, use `./core/out/jwc --snapshot core/out/empty.bmp` for
   an offscreen smoke check. This creates a snapshot without a parent display.

## Private displays

For nested tests use a private parent, libxkbcommon and XKB data.
Run `jihoop ci display --offline -O3 -- shell/bare shell/policy` from the
JWC root. With `JWAY` unset, the job builds a private parent using the
locked jway revision. Never automate input on the user's desktop.
Run modesetting tests only with a dedicated vkms device in a disposable guest.

Register regressions in the root test groups and run new cases by ID.
Keep default guides in English and Korean translations in `*.ko.md`.
Leave full suites to CI unless requested or reproducing a failure. Push
only when authorized. Report the revision, local checks and an Actions
link. Leave CI running unless asked to monitor it.
