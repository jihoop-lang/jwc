# Using JWC

[Home](../README.md) · [Korean](guide.ko.md) · [Dependency notes](upstream.md)

Run `./out/jwc --help` after building. The commands below assume a source checkout. For a downloaded desktop, use `./bin/jwc` from the extracted directory.

## Install or move the desktop

After `jihoop fetch --locked`, use Jihoop 0.22.0 or later to prepare the complete desktop.

- `jihoop install . --offline` installs the checkout and exposes the `jwc` command. The compositor finds `jwc-shell` beside its real executable, even when launched through a symlink.
- `jihoop stage --offline --dest out/desktop` builds a portable directory. Choose a fresh destination. Start it with `./out/desktop/bin/jwc`. The shortcut `jihoop build desktop --offline` uses the same destination.
- Move the directory as a unit. It contains `bin/jwc`, `bin/jwc-shell`, fonts in `assets/`, images in `wallpapers/` and license files. For a compositor alone, use the [core build](../core/README.md).

## Start a session

- A new session opens without windows. `--empty` skips any profile autostart entries. `-- COMMAND [ARG...]` starts one program. These options are mutually exclusive.
- `--no-shell` releases all desktop margins and disables decorations and panels. It excludes `--shell`, `--overview`, `--launcher` and `--wallpaper`. Use Super+drag to move or resize undecorated windows. A standalone binary without a sibling `jwc-shell` starts in this mode by default.
- `--shell PROGRAM` selects a shell. `--plugin PROGRAM` selects an independent placement plugin, also available without a shell. Either accepts one executable or a trusted `.jhp` source file. See [Shell and plugins](shell.md).
- Every argument after `--` is passed literally. JWC returns the primary program's exit status when it exits. With `--socket` or `--control`, the desktop stays up between applications.
- The initial size is 1280×800. Try `--size 960 600`. The minimum is 640×400 and each dimension is capped at 8192. Choose `--workspace 1` through `4` and `--layout float`, `master` or `grid`.
- Open `--overview` or `--launcher` on startup. Use `--no-motion` for instant transitions. `--wallpaper FILE` sets a custom image on the initial workspace and makes it available as wallpaper 5 in Settings.
- `--lang ko` or `--lang en` overrides the first nonempty value in `JWC_LANG`, `LC_ALL`, `LC_MESSAGES` and `LANG`. Korean locales select Korean. This setting applies to the desktop shell. Applications choose their own UI language.
- `--headless` uses an offscreen Vulkan output without a parent display. `--snapshot FILE` composes a still frame offscreen, saves it as BMP and exits. It disables animations and cannot be combined with external display sockets, control sockets or KMS.

```sh
./out/jwc --empty --launcher --size 960 600
./out/jwc --layout grid --workspace 3 --wallpaper assets/tide.png
./out/jwc --snapshot out/desktop.bmp --overview
```

## Launcher and clients

Start typing in the overview or press Super+Space. The launcher keeps the first keystroke or input method composition. Search window titles, app IDs, configured programs and desktop actions. Use arrows or Tab to select and Enter to activate. Typing `>jem` treats everything after `>` as one executable name. Use a configured `argv`, the `--` delimiter or a terminal for arguments.

**Super+Enter** starts `jterm` from PATH. The top bar lists the current workspace's windows. Click an active title to minimize it, or another title to focus or restore it. If there are more windows than fit in the bar, click `+N` for the overview.

In Settings, keys 1–4 select a wallpaper. A custom image uses 5 when available. Tab and Shift+Tab cycle the layout in either direction, [ and ] change the master width in five percentage point steps, and Space toggles animations.

## Configuration

The [example profile](../examples/studio.json) adds Jem, jterm and Firefox to the launcher. It starts no applications automatically. Adjust each `argv` to match the programs installed on your PATH.

```sh
./out/jwc --check-config examples/studio.json
./out/jwc --config examples/studio.json --overview
```

`--config` and `--check-config` read a JSON file or **execute a trusted Jihoop profile** when its name ends in `.jhp`. The [Jihoop example](../examples/studio.jhp) also selects a shell and a plugin. Checking validates the resulting settings without opening a display or starting the configured apps, shell or plugin. JWC checks executable availability at launch. The limit is 128 KiB for static JSON or the document emitted by the profile. Unknown and duplicate fields are errors. Interactive changes stay in the current session.

- `workspaces` takes up to four objects in order. All fields are optional. Use `name` (1–96 bytes), `layout` (`float`, `master`, `grid`), `master` (an integer percentage from 30 to 75) and `wallpaper` (1 Ridge, 2 Beacon, 3 Mesa, 4 Signal).
- `apps` takes up to 16 entries. Each has a `name` (1–96 bytes) and `argv`, an array of 1–64 strings of up to 4096 bytes each. The first word is a nonempty program name. There is no shell expansion or word splitting. Relative paths are resolved from the working directory where you launched JWC.
- Optional fields are `keywords` (1–256 bytes), `workspace` (1–4), `autostart` (a boolean) and `key` (one unshifted key such as `n` or `F8`). Super plus that key launches the entry. A configured shortcut takes precedence over the built-in one. JWC rejects duplicate keys, modifiers and Escape. Launch the GUI program directly for placement by PID.
- Top-level `shell` and `plugin` each select a program. Leading and trailing spaces in the path are significant. Command-line values take precedence. `--no-shell` disables a configured shell.
- `--empty` or `-- COMMAND` overrides autostart. Configured entries remain searchable. `--layout` overrides the layout of every space. `--wallpaper` takes precedence on the initial space.

## External clients and control

Use the same shell for both snippets. Pick distinct, unused absolute paths of at most 107 bytes. The control socket needs a directory owned by your user with no group or other permissions.

```sh
dir="$(mktemp -d)"
./out/jwc --headless --socket "$dir/display" --control "$dir/control" &
pid=$!
```

After JWC prints `jwc: WAYLAND_DISPLAY=...`, run the following commands. Skip the first line if you don't have wayland-info.

```sh
env -u WAYLAND_SOCKET WAYLAND_DISPLAY="$dir/display" wayland-info
./out/jwc ctl "$dir/control" status
./out/jwc ctl "$dir/control" list
./out/jwc ctl "$dir/control" spaces
./out/jwc ctl "$dir/control" space 2
./out/jwc ctl "$dir/control" layout master
./out/jwc ctl "$dir/control" wallpaper 4
./out/jwc ctl "$dir/control" reload-shell
./out/jwc ctl "$dir/control" quit
wait "$pid"
rmdir "$dir"
```

`status` returns JSON with output size and device, active space and window, panel, pointer, animation state, pending configures and frame statistics. `list` emits one JSON object per window, back to front. `frame` is [x, y, width, height] including decorations. `size` is the committed client [width, height]. `spaces` emits one object per workspace.

Check `buffer` for each toplevel's current transport (`shm` or `dmabuf`). `direct` means the compositor samples a retained plane. `copied_bytes` counts bytes copied by the server for the last surface commit. It excludes other GPU and output transfers. Run `jihoop ci display --offline -O3 -- interop/dma` to check a compatible driver's direct import path as a client enters fullscreen and replaces its buffers.

Use IDs from `list` with `focus ID`, `hide ID`, `close ID` and `send ID N`. `pin ID` keeps a window above other windows on its workspace. `unpin ID` returns it to the normal layout. Repeating either command preserves the requested state. Inspect `pinned` in `list`.

Toggle the overview with `overview`. `wallpaper 5` requires a loaded custom image. `reload-shell` starts an asynchronous replacement. Inspect `shell_pending`, `shell_pid`, `shell_serial`, `insets` (left, top, right, bottom), `title_height`, `plugin_pid` and `plugin_pending` in `status`. A PID of zero means the peer is absent. The first `quit` requests that clients close so they can offer a save dialog. Press Esc to cancel the pending exit or send `quit` again to disconnect any remaining apps.

## Backends and limits

[jway](https://github.com/jihoop-lang/jway) provides the Wayland server and device interfaces. The desktop supports `wl_compositor` v4, `wl_shm` (ARGB/XRGB8888), `wl_subcompositor`, `xdg_wm_base` v1 toplevels and popups, `wl_output` v3, `wl_seat` v5, text selections and `zwp_text_input_manager_v3`. The nested backend forwards preedit and committed text from the parent. Limits are 16 simultaneous connections, 32 surface slots and 16 tracked programs. File drag and drop is unsupported.

Programs launched by JWC receive its Wayland socket and a session runtime directory. Inherited X11, Wayland socket FD, D-Bus session and input method variables are removed. File and process permissions are unchanged. `--zero-copy` requires linear DMA-BUF import on a compatible driver. KMS also requires DMA-BUF scanout in this mode. Shared memory clients can still connect.

**Use direct output only on a dedicated DRM device or lease.** `--outputs CARD` and `--outputs-fd FD` list cached connectors without forcing detection. A connector can show up as unknown before the first modeset. `--kms CARD CONNECTOR` and `--kms-fd FD CONNECTOR` change the output mode. Connector 0 selects automatically. Pass fd 0 or an fd of at least 3. The mode sets the display size. Supply up to eight standard keyboard or relative mouse devices explicitly with `--input /dev/input/eventN`. Devices are shared without an exclusive grab. The direct launcher uses US keys. Ctrl+Alt+Backspace exits immediately on this backend. Seat permissions, session switching and VT handoff require an external session manager.

## Development

```sh
jihoop check --offline
jihoop test --offline --groups
jihoop test --offline --list
jihoop test --offline --show layout/restore
jihoop ci display --offline -O3 -- desktop/menu desktop/tasks
jihoop ci display --offline -O3 -- shell/profile shell/restart shell/reload
```

`ci display` builds a private parent from the locked jway revision. Set `JWAY` to use an existing executable. `interop/registry` uses wayland-info, `interop/gtk` uses Zenity and `interop/edit` uses Jem (override with `JEM`). Select `virtual/monitor` only in a disposable guest with `vkms` as the sole DRM device. The test needs debugfs mounted and an explicit `JWC_VKMS=/dev/dri/card0`.

To check a local editor save and the terminal shortcut against the neighboring builds, run the following from the JWC checkout. The terminal case runs `/usr/bin/cat` through jterm and sends EOF to close it.

```sh
PATH="$PWD/../jem/out:$PWD/../jterm/out:$PATH" jihoop ci display --offline -O3 -- interop/edit interop/terminal
```

The tour uses FFmpeg's libopenh264 encoder. Choose a new output path. All input goes to a private test display.

```sh
jihoop build display --offline -O3
JWAY="$PWD/out/jway" JWC_LANG=en jihoop run --offline -O3 examples/tour.jhp -- out/tour.mp4
```
