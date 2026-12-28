# Standalone compositor build

Follow [the workspace guide](../../.github/AGENTS.md) and [jwc's guide](../AGENTS.md).
This manifest builds the compositor shared with the desktop. Keep its direct
dependency set limited to Canvas and jway and use the same pins as the root.
Keep UI, assets and client implementations out of the compositor import graph.

From the repository root run `jihoop -C core fetch --locked`, then
`jihoop -C core build --offline -O3`. For changes to both manifests,
run `jihoop ci core --offline -O3` to build and compare both binaries.
Use `./core/out/jwc --snapshot core/out/empty.bmp` for a standalone smoke
check. Run `jihoop ci display --offline -O3 -- shell/bare shell/policy`
from the root for nested tests with a private parent.
