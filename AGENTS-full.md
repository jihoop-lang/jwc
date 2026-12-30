# JWC development guide

## Compositor and shell

Keep placement and workspace policy in [src/layout.jhp](src/layout.jhp).
The [main loop](src/main.jhp) uses jway's public server, scene and output
modules. Hold stable IDs across dispatch and resolve them again before
use. Pick from the last presented scene, including during drag previews.
Commit geometry once on release. Escape cancels the preview.

- Nested Wayland is the default. Offscreen snapshots and direct DRM/KMS
  require explicit selection. Keep initial sessions empty unless the user
  supplies a command or profile. Use trusted configuration and plugins.
- Launch external Wayland clients with separate arguments through `std.task`
  and jway's launch environment. Keep client titles and user data separate
  from translated shell labels. Preserve running apps on shell replacement.
- Declare `jwc-shell` as a private companion in [project.jhp](project.jhp).
  Match the installed tree in `out/`, including shell resources and font
  licenses. Keep UI, assets and clients outside the
  [standalone compositor](core/README.md). Use the same Canvas and jway
  pins in both manifests.
- See [the shell protocol](docs/shell.md) for UI and plugin boundaries.
  For work under `core/`, use the
  [standalone checks](core/AGENTS-full.md#build-and-compare).

## Focused checks

Use Jihoop 0.26.0 or later from the repository root. After fetching the
lock, run `jihoop build --offline -O3` for the desktop and inspect
`jihoop test --offline --list`. Select only the checks that cover the change.

| Change | Checks |
| --- | --- |
| Placement and startup | `layout/restore`, `layout/divider`, `options/command`, `options/version` |
| Shared entry | After `jihoop -C core fetch --locked`, run `jihoop ci core --offline -O3` to compare both compositor binaries. |
| Shell input and launching | Select `shell/edit`, `shell/terminal` or `desktop/launcher` in the display job. |
| Direct output logic | `direct/lifecycle`, `direct/signals`, `direct/keyboard` |
| Offscreen Vulkan | `./out/jwc --lang ko --overview --snapshot out/overview.bmp` |

For nested interaction, use a private parent and run
`jihoop ci display --offline -O3 -- desktop/drag desktop/divider`.
When `JWAY` is unset, this builds the locked parent. Never send automated
events to a user's desktop. Run modesetting tests only on a dedicated
vkms device in a disposable guest. Check the [guide](docs/guide.md) for
third-party clients and guest prerequisites.

## Shared tools

Look for problems in dependencies even when only this project shows them.
When you copy a helper, rely on a private API, pack typed values into an
integer or rebuild arguments as text, reduce the problem to a small example.
Check the public API, the revision in use and other callers. Prefer an
existing operation and improve its examples if it was hard to find.

Use jway for Wayland transport and shared scene operations, Canvas for
rendering and gui for shell controls. If the compositor needs a shared
change, check the standalone entry as well as the desktop workflow.

Fix shared behavior in the component that owns it. Use the smallest useful
change here and test both the owner and the original workflow, including
boundaries and failures. Remove obsolete workarounds. If an upstream fix
is out of scope or its source is unavailable, report the reproducer, impact,
paths, proposed fix and when any remaining workaround can go.

Treat `.jihoop/deps` as a cache. Edit the source checkout. From the consumer
use `jihoop path NAME` to check resolution and `jihoop fetch --local NAME DIR`
to fetch a locked commit. Use `jihoop update NAME --local DIR` to select a
new local commit when intended. Verify the revision before testing.

## Tests and CI

Keep the entry, dependencies and resources in [project.jhp](project.jhp),
targets in [build.jhp](build.jhp) and repeatable jobs in [ci.jhp](ci.jhp).
Write scripts and helpers in Jihoop. Use `std.task` with separate arguments.
Register one file per topic with `pub import` in `tests/main.jhp` or use
`tests/optional.jhp` for groups that need extra tools. Use `std.testing` and
put shared helpers under `testing/`. Do not add private runners.

Give each `pub fn test_name` a stable ID, a short behavior description and
an observable expectation. Use `jihoop test --groups`, `jihoop test --list`
and `jihoop test --show GROUP/CASE` to choose cases. Run each new case by
ID and its group when relevant. Check affected script modes and arguments.
Write guides, default docs and examples in English. Put Korean translations
in `*.ko.md` or `docs/ko/`. Test behavior independently of each edition's
examples. Check changed links, examples and workflow commands.

In each checkout, read the README and local instructions, check Git status
and preserve local work. Reuse valid caches. Leave full suites,
installation sweeps and unrelated optional checks to CI unless requested
or needed to reproduce a failure. Push commits or tags only when authorized.
Report the commit or tag, local results and an Actions link. Leave CI,
deployments and releases running unless asked to monitor them.
