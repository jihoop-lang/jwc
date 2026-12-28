# Using JWC

[Home](../README.md) · [Korean](guide.ko.md) · [Dependency notes](upstream.md)

Run `./out/jwc --help` after building. For an installed or staged tree use `bin/jwc` and keep the sibling `assets` and `wallpapers` directories together with `bin`.

## Start a session

- `--demo` opens the four sample apps. `--empty` gives you a bare desktop. `-- COMMAND [ARG...]` starts one program. Choose at most one of these. The demo is the default unless you provide `--socket`, `--config` or a command.
- Every argument after `--` is passed literally. JWC returns the primary program's exit status when it exits. With `--socket` or `--control`, the desktop stays up between applications.
- The initial size is 1280×800. Try `--size 960 600`. The minimum is 640×400 and each dimension is capped at 8192. Choose `--workspace 1` through `4` and `--layout float`, `master` or `grid`.
- Open `--overview` or `--launcher` on startup. Use `--no-motion` for instant transitions. `--wallpaper FILE` sets a custom image on the initial workspace and makes it available as wallpaper 5 in Settings.
- `--lang ko` or `--lang en` overrides the first nonempty value in `JWC_LANG`, `LC_ALL`, `LC_MESSAGES` and `LANG`. Korean locales select Korean. Use `JWC_LANG=ko` for standalone apps.
- `--headless` uses an offscreen Vulkan output without a parent display. `--snapshot FILE` composes a still frame offscreen, saves it as BMP and exits. It disables animations and cannot be combined with external display sockets, control sockets or KMS.

```sh
./out/jwc --empty --launcher --size 960 600
./out/jwc --layout grid --workspace 3 --wallpaper assets/tide.png
./out/jwc --snapshot out/focus.bmp -- ./out/jwc --app focus
```

## Launcher and clients

Start typing in the overview or press Super+Space. Search window titles, app IDs, configured programs and desktop actions. Use arrows or Tab to select and Enter to activate. Typing `>jem` treats everything after `>` as one executable name. Use a configured `argv`, the `--` delimiter or a terminal for arguments.

| Standalone command | Controls |
| --- | --- |
| `./out/jwc --app terminal` | Start a shell in a jterm PTY. Append a program and arguments, or use `--welcome` for the start screen. |
| `./out/jwc --app focus` | Space starts or pauses. R resets. Keys 1–3 choose 25 minutes of focus or a 5 or 15 minute break. |
| `./out/jwc --app notes` | Press Ctrl+N, type and press Enter to add a task. Ctrl+Enter toggles the current task and Ctrl+Delete removes it. |
| `./out/jwc --app sketch` | Use 1–5 for ink, [ and ] for width, Ctrl+Z and Ctrl+Shift+Z for undo and redo, Ctrl+Delete to clear. |

These commands connect to the current `WAYLAND_DISPLAY`. To open them inside JWC, use the dock, launcher or a terminal in JWC, or point at its display socket.

## Configuration

The [example](../examples/studio.json) assumes you run from the repository root. It opens Sketch in workspace 1 and Notes in 2. Search for `Quiet timer` to open Focus in 4.

```sh
./out/jwc --check-config examples/studio.json
./out/jwc --config examples/studio.json --overview
```

`--check-config` validates the JSON and values without opening a display or launching anything. Executable availability is checked at launch. JWC reads a single explicitly selected regular file of up to 128 KiB. Unknown and duplicate fields are errors. Interactive changes stay in the current session.

- `workspaces` takes up to four objects in order. All fields are optional. Use `name` (1–96 bytes), `layout` (`float`, `master`, `grid`), `master` (an integer percentage from 30 to 75) and `wallpaper` (1 Afterglow, 2 High tide, 3 Meadow, 4 Polar night).
- `apps` takes up to 16 entries. Each has a `name` (1–96 bytes) and `argv`, an array of 1–64 strings of up to 4096 bytes each. The first word is a nonempty program name. There is no shell expansion or word splitting. Relative paths are resolved from the working directory where you launched JWC.
- Optional fields are `keywords` (1–256 bytes), `workspace` (1–4) and `autostart` (a boolean). Launch the GUI program directly for placement by PID.
- `--demo`, `--empty` or `-- COMMAND` overrides autostart. Configured entries remain searchable. `--layout` overrides the layout of every space. `--wallpaper` takes precedence on the initial space.

## External clients and control

Use the same shell for both snippets. Pick distinct, unused absolute paths of at most 107 bytes. The control socket needs a directory owned by your user with no group or other permissions.

```sh
dir="$(mktemp -d)"
./out/jwc --headless --demo --socket "$dir/display" --control "$dir/control" &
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
./out/jwc ctl "$dir/control" quit
wait "$pid"
rmdir "$dir"
```

`status` returns JSON with output size and device, active space and window, panel, pointer, animation state, pending configures and frame statistics. `list` emits one JSON object per window, back to front. `frame` is [x, y, width, height] including decorations. `size` is the committed client [width, height]. `spaces` emits one object per workspace.

Check `buffer` for each toplevel's current transport (`shm` or `dmabuf`). `direct` means the compositor samples a retained plane. `copied_bytes` counts bytes copied by the server for the last surface commit. It excludes other GPU and output transfers. Run `jihoop ci display --offline -O3 -- interop/dma` to check a compatible driver's direct import path through fullscreen, drawing and undo.

Use IDs from `list` with `focus ID`, `hide ID`, `close ID` and `send ID N`. `pin ID` keeps a window above other windows on its workspace. `unpin ID` returns it to the normal layout. Repeating either command preserves the requested state. Inspect `pinned` in `list`.

Toggle the overview with `overview`. `wallpaper 5` requires a loaded custom image. The first `quit` requests that clients close so they can offer a save dialog. Press Esc to cancel the pending exit or send `quit` again to disconnect any remaining apps.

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
jihoop ci display --offline -O3 -- desktop/menu clients/snapshot
```

`ci display` builds a private parent from the locked jway revision. Set `JWAY` to use an existing executable. `interop/registry` uses wayland-info, `interop/gtk` uses Zenity and `interop/edit` uses Jem (override with `JEM`). Select `virtual/monitor` only in a disposable guest with `vkms` as the sole DRM device. The test needs debugfs mounted and an explicit `JWC_VKMS=/dev/dri/card0`.

The tour uses FFmpeg's libopenh264 encoder. Choose a new output path. All input goes to a private test display.

```sh
jihoop build display --offline -O3
JWAY="$PWD/out/jway" JWC_LANG=en jihoop run --offline -O3 examples/tour.jhp -- out/demo.mp4
```
