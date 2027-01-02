# Using JWC

[Home](../README.md) · [Korean](guide.ko.md) · [Dependency notes](upstream.md)

Run `./out/jwc --help` after building. The commands below assume a source checkout. For a downloaded desktop, use `./bin/jwc` from the extracted directory.

## Install or move the desktop

After `jihoop fetch`, use Jihoop main to prepare the complete desktop.

- `jihoop install . --offline` installs the checkout and exposes the `jwc` command. The compositor finds `jwc-shell` beside its real executable, even when launched through a symlink.
- `jihoop stage --offline --dest out/desktop` builds a portable directory. Choose a fresh destination. Start it with `./out/desktop/bin/jwc`. The shortcut `jihoop build desktop --offline` uses the same destination.
- Move the directory as a unit. It contains `bin/jwc`, `bin/jwc-shell`, fonts in `assets/`, images in `wallpapers/` and license files. For a compositor alone, use the [core build](../core/README.md).

## Start a session

- A new session opens without windows. `--empty` skips any profile autostart entries. `-- COMMAND [ARG...]` starts one program. These options are mutually exclusive.
- `--no-shell` releases all desktop margins and disables decorations and panels. It excludes `--shell`, `--overview`, `--launcher` and `--wallpaper`. Use Super+drag to move or resize undecorated windows. A standalone binary without a sibling `jwc-shell` starts in this mode by default.
- `--shell PROGRAM` selects a shell. `--plugin PROGRAM` selects an independent placement plugin, also available without a shell. Either accepts one executable or a trusted `.jhp` source file. See [Shell and plugins](shell.md).
- Every argument after `--` is passed literally. JWC returns the primary program's exit status when it exits. With `--socket` or `--control`, the desktop stays up between applications.
- The initial size is 1280×800. Try `--size 960 600`. The minimum is 640×400 and each dimension is capped at 8192. Choose `--workspace 1` through `4` and `--layout float`, `master`, `grid` or `scroll`.
- Open `--overview` or `--launcher` on startup. Use `--no-motion` for instant transitions. `--wallpaper FILE` sets a custom image on the initial workspace and makes it available as wallpaper 5 in Settings.
- `--lang ko` or `--lang en` overrides the first nonempty value in `JWC_LANG`, `LC_ALL`, `LC_MESSAGES` and `LANG`. Korean locales select Korean. This setting applies to the desktop shell. Applications choose their own UI language.
- `--headless` uses an offscreen Vulkan output without a parent display. `--snapshot FILE` composes a still frame offscreen, saves it as BMP and exits. It disables animations and cannot be combined with external display sockets, control sockets or KMS. The destination directory must exist. The previous file stays in place until the complete image is written and closed, even with a 255-byte filename.

```sh
./out/jwc --empty --launcher --size 960 600
./out/jwc --layout grid --workspace 3 --wallpaper assets/tide.png
./out/jwc --snapshot out/desktop.bmp --overview
```

## Find a window in the overview

Open the overview with **Super+Tab** or **Ctrl+Alt+Tab**. Use the arrow keys, Tab or Shift+Tab to highlight a workspace. Press **PgDn** to start at its first window or **PgUp** to start at its last. Keep pressing to cycle through the previews, including minimized windows. Home and End jump to the first and last window. The header shows the selected title even if the preview is too small to read.

**Enter** focuses the selected window, restoring it or bringing its column into view if needed. Changing cards clears the window selection. With no window selected, Enter switches to the highlighted workspace. Press **1–4** to switch directly or **Esc** to leave focus and scroll positions unchanged.

## Launcher and clients

Start typing in the overview or press Super+Space. The launcher keeps the first keystroke or input method composition. Type words in any order. All words must match the same result, ignoring case.

- For a window, combine words from its full title and app ID. Search includes minimized windows on other workspaces, even when the title bar cuts off the matching text.
- For a configured app, combine its name and keywords. Matching windows appear before configured apps.
- For a desktop action, try `layout grid` or `배치 grid`. Both English and Korean labels work in either language.

Use Up, Down or Tab to select a result. Page Up and Page Down move one page at a time and stop at the first and last results. Press Enter to activate.

To edit the query, use Ctrl+Left or Ctrl+Right to move by word. Hold Shift to select. Ctrl+Backspace and Ctrl+Delete erase to the previous or next word boundary. Double-click a word to select it, drag to extend by whole words, or triple-click to select the full query.

Typing `>jem` treats everything after `>` as one executable name, preserving spaces within the name. Use a configured `argv`, the `--` delimiter or a terminal for arguments.

When running inside another Wayland desktop, the launcher uses that desktop's clipboard. Select part of the query with Shift+Left or Shift+Right. Copy with Ctrl+C or Ctrl+Insert, cut with Ctrl+X or Shift+Delete, and paste with Ctrl+V or Shift+Insert. Applications inside JWC share a separate clipboard.

While the input method is composing text or the clipboard is loading, the launcher keeps the previous results visible. Wait for the new query to appear, then press Enter or click a result. Early presses and clicks are ignored.

Right-click a title in the top bar to open that window's menu. Use the arrows or Tab and Enter to choose an action. Press **1–4** to send it to a workspace and stay here. **Esc** leaves focus and minimization unchanged. The shortcuts shown in the menu apply to the named window, even when another one has focus. For a minimized window, press **Enter** to restore it at its previous size or **Super+Q** to request a close.

**Super+Enter** starts `jterm` from PATH. The top bar lists the current workspace's windows. Click an active title to minimize it, or another title to focus or restore it. If there are more windows than fit in the bar, click `+N` for the overview.

**Super+PgUp** and **Super+PgDn** cycle through all four workspaces in number order. **Super+&#96;** (the grave accent key below Esc on a US keyboard) switches back to the workspace you just left. Press it again to toggle between the same two spaces. Add **Shift** to any of these shortcuts to take the focused window with you.

Right-click the desktop or press **Super+,** to open Settings. Tab and Shift+Tab cycle the layout in either direction. The bracket keys adjust column width in Scroll and master width in other layouts. Space toggles animations.

## Change the wallpaper

**Super+,** opens Settings. Choose **Edit desktop** or press **E** to arrange widgets, the bar and the dock. **F5** reloads the live theme. See [Desktop themes and widgets](themes.md) for theme paths, quick shortcuts and animated wallpaper effects.

In Settings, click **Choose image…** or press **O**. Browse to a folder and click an image to apply it to this workspace. **Included** opens the bundled collection, including earlier wallpapers. You can also type or paste a path and press **Enter**. Relative paths start in the displayed folder and `~/` starts in your home directory. Press **Esc** to cancel.

In Settings, **1–4** select the default wallpapers. **5** selects the last photo you chose on this workspace, falling back to the image from `--wallpaper` if available. Reloading the shell reads the original files again. Selections last until the JWC session ends.

## Move or resize with the keyboard

Press **Super+G** to move the focused floating window or **Super+R** to resize it. You can release Super after pressing the shortcut. **Ctrl+Alt** also works in place of Super. A configured application shortcut takes priority.

1. Use the arrows to move by 16 logical pixels. Hold **Shift** for one pixel at a time. When resizing, the upper-left corner stays fixed and the arrows adjust the right or bottom edge.
2. Press **Tab** to switch between moving and resizing the same preview. The bottom of the screen shows the window position or client size. The preview stays inside the work area and respects the app's size limits.
3. Press **Enter** to apply both changes together or **Esc** to discard them. Clicking or losing focus also cancels the preview.

For a tiled window, use **Super+P** first to float it above the tiles. For a snapped, maximized or fullscreen window, use **Super+↓** to restore it first.

## Scroll layout

Start with `./out/jwc --layout scroll`. In a running session choose **Scroll** in Settings, search for **Scroll layout** in the launcher, or run `jwc ctl /path/to/control layout scroll` for the current workspace.

Each tile starts in its own full-height column. Open three terminals with **Super+Enter**. The first is centered, two fit side by side, and opening the third moves the first off the left edge. New columns appear to the right of the selected one. Existing columns keep their widths. Pinned windows and dialogs float above them.

Press **Super+I** to stack the third window below the second. Use **Super+J/K** to move between them and **Super+O** to split them again. [Stacking windows, directional focus and control commands](columns.md)

| Input | Action |
| --- | --- |
| Super+←/→ or Super+H/L | Focus a neighboring column. Stop at either end. |
| Super+Shift+←/→ or Super+Shift+H/L | Swap the focused column with its neighbor. |
| Super+C | Center the column as far as the ends of the strip allow. |
| Super+[ or Super+] | Narrow or widen the selected column by five percentage points. |
| Super+Shift+wheel or Super+horizontal wheel | Step through columns. Super+vertical wheel still switches workspaces. |
| Super+middle button drag | Pan the strip. Release to apply or press Esc to cancel. |

With **Super** held, a wheel event can span several workspaces or columns. Smaller movements add up until they reach a full step. Releasing Super clears any partial step.

Each workspace remembers its own position. The top bar arrows step between columns. Choosing a title, a launcher result or a preview in the overview brings the whole column into view. **Alt+Tab** still wraps around and includes minimized windows.

All rows in a column share its width, a percentage of the work area including a share of the gap. With no tile focused, changing the width sets the default for new columns. A window keeps its width when sent to another workspace. Joining a stack uses the width of the destination column. To snap a tiled window to one side in floating mode, use **Tile left** or **Tile right** from its title menu.

## Move a window between workspaces

Drag a title bar onto a workspace number in the top bar. You can also hold **Super** and drag with the left button from anywhere in the window. The destination lights up as you pass over it. Release to send just the window, or hold **Shift** when you release to follow it. This works with tiles and scroll columns as well as floating windows.

Press **Esc** or drop on the current workspace to keep the original placement. Move away from the button to resume snapping or swapping. To see the other windows first, press **Super+Tab** and drag a live preview to another workspace.

## Configuration

The [example profile](../examples/studio.json) adds Jem, jterm and Firefox to the launcher. It starts no applications automatically. Adjust each `argv` to match the programs installed on your PATH.

```sh
./out/jwc --check-config examples/studio.json
./out/jwc --config examples/studio.json --overview
```

`--config` and `--check-config` read a JSON file or **execute a trusted Jihoop profile** when its name ends in `.jhp`. The [Jihoop example](../examples/studio.jhp) also selects a shell and a plugin. Checking validates the resulting settings without opening a display or starting the configured apps, shell or plugin. JWC checks executable availability at launch. The limit is 128 KiB for static JSON or the document emitted by the profile. Unknown and duplicate fields are errors. Interactive changes stay in the current session.

- `workspaces` takes up to four objects in order. All fields are optional. Use `name` (1–96 bytes), `layout` (`float`, `master`, `grid`, `scroll`), `master` (30–75%), `column_width` (25–100%, default 50) and `wallpaper` (1 Ridge, 2 Beacon, 3 Mesa, 4 Signal). Both widths are integers. Workspace 4 in the example uses `scroll` with 60% columns. The Jihoop equivalent is `jwc.workspace("Other", jwc.Scroll)` with `other.column_width = 60`.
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

Use `space N` to switch by number or `space prev` and `space next` to step in either direction. `space back` switches to the last workspace you left, shown in `status` as `previous_space`. This starts at 0 and Back has no effect until the first switch. Focusing another window on the same workspace preserves this history.

For `scroll`, `spaces` includes the default `column_width` and horizontal `offset` in logical pixels. In `list`, each tile has its own `column_width` percentage. The frame's x coordinate can be negative or beyond the output. Only minimized windows have `hidden` set to true.

Check `buffer` for each toplevel's current transport (`shm` or `dmabuf`). `direct` means the compositor samples a retained plane. `copied_bytes` counts bytes copied by the server for the last surface commit. It excludes other GPU and output transfers. Run `jihoop ci display --offline -O3 -- interop/dma` to check a compatible driver's direct import path as a client enters fullscreen and replaces its buffers.

Use IDs from `list` with `focus ID`, `hide ID`, `close ID` and `send ID N`. `pin ID` keeps a window above other windows on its workspace. `unpin ID` returns it to the normal layout. Repeating either command preserves the requested state. Inspect `pinned` in `list`.

When an app identifies a dialog's parent, `list` shows the parent's ID in `transient_for` (zero for an independent window). The dialog floats above its parent, even in fullscreen. Moving the parent to another workspace brings its dialogs on the same workspace along. Minimized dialogs stay minimized. A dialog you moved elsewhere stays there. If the parent closes, the dialog inherits the next parent if there is one. Otherwise it returns to the workspace layout unless pinned.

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
jihoop test --offline layout/scroll layout/viewport layout/columns columns control/columns
jihoop ci display --offline -O3 -- desktop/scroll desktop/pan desktop/scroll_drag desktop/scroll_overview
jihoop ci display --offline -O3 -- desktop/stack desktop/stack_ctl desktop/spatial desktop/column_resize desktop/stack_drop
jihoop ci display --offline -O3 -- desktop/menu desktop/tasks desktop/task_menu desktop/task_hidden
jihoop ci display --offline -O3 -- shell/profile shell/restart shell/reload
```

`ci display` builds a private parent from the cached jway checkout. Set `JWAY` to use an existing executable. `interop/registry` uses wayland-info, `interop/gtk` uses Zenity and `interop/edit` uses Jem (override with `JEM`).

With GTK 3 (`libgtk-3.so.0`) installed, run `jihoop ci display --offline -O3 -- interop/dialog interop/reparent interop/scroll_dialog interop/disconnect`. The first two cases set a parent before and after opening a dialog. The third checks that an offscreen document comes into view with its dialog. The last exits GTK during a resize and checks that the other app keeps receiving input and drawing new frames.

Select `virtual/monitor` only in a disposable guest with `vkms` as the sole DRM device. The test needs debugfs mounted and an explicit `JWC_VKMS=/dev/dri/card0`.

To check a local editor save and the terminal shortcut against the neighboring builds, run the following from the JWC checkout. The terminal case runs `/usr/bin/cat` through jterm and sends EOF to close it.

```sh
PATH="$PWD/../jem/out:$PWD/../jterm/out:$PATH" jihoop ci display --offline -O3 -- interop/edit interop/terminal
```

The tour uses FFmpeg's libopenh264 encoder. Choose a new output path. All input goes to a private test display.

```sh
jihoop build display --offline -O3
JWAY="$PWD/out/jway" JWC_LANG=en jihoop run --offline -O3 examples/tour.jhp -- out/tour.mp4
```
