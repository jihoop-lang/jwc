# Shell and plugins

[Home](../README.md) · [Korean](shell.ko.md) · [Command reference](guide.md)

The compositor owns the Wayland socket, window IDs, seat, workspace layout and output. A shell is a separate Jihoop program. It receives titles and geometry, draws its own surfaces and asks the compositor to act on stable IDs. Closing the shell leaves applications connected. The [standalone build](../core/README.md) can run without any desktop files.

| What to change | Start here | Lifetime |
| --- | --- | --- |
| Workspaces, launchers and shortcuts | [studio.jhp](../examples/studio.jhp) and [profile.jhp](../src/profile.jhp) | Evaluated at startup |
| Bar, dock, title buttons and spacing | [ribbon.jhp](../examples/ribbon.jhp) and [desktop.jhp](../src/shell/desktop.jhp) | Replaceable shell |
| A fully independent layer client | [panel.jhp](../examples/panel.jhp) and [client.jhp](../src/protocol/client.jhp) | Replaceable shell |
| Where new windows open | [rules.jhp](../examples/rules.jhp) and [plugin.jhp](../src/plugin.jhp) | Independent policy process |

## Change the desktop while it runs

Build the [complete desktop](../README.md) and run from the checkout. Use a private directory for the control socket. The following example uses one terminal.

```sh
dir=$(mktemp -d)
./out/jwc --lang en --control "$dir/control" --config examples/studio.jhp &
pid=$!
# After the desktop appears, edit examples/ribbon.jhp and save it.
./out/jwc ctl "$dir/control" reload-shell
./out/jwc ctl "$dir/control" status
# When finished, close the clients and remove the empty directory.
./out/jwc ctl "$dir/control" quit
wait "$pid"
rmdir "$dir"
```

For changes to the installed default shell, run `jihoop build shell --offline -O3` before reloading. A `.jhp` shell is compiled on each launch. A prebuilt shell can live in a different installation and use its own sibling `assets` and `wallpapers` directories.

`reload-shell` starts a replacement. The old shell handles input until the new one returns a valid first commit. A compile error keeps the previous shell running. Wait for `shell_pending` to become false and check whether `shell_pid` changed. A source program can have a compiler launcher as its tracked PID. If the active shell disappears, its input and edge reservations are released. You can still switch workspaces, use Super+drag and run `reload-shell`. A session started with `--no-shell` keeps the shell disabled.

**Run only trusted code.** Selecting a `.jhp` program invokes Jihoop with `run --offline -O3`. This includes `--check-config` on Jihoop profiles. Programs run with your file and process permissions. The role checks described below apply to protocol messages. JWC does not sandbox user code.

## Configure apps and window rules

A profile builds typed workspace and app records and calls `publish` once. It can use ordinary Jihoop functions, loops and imports. The compositor reads a bounded JSON document from stdout and applies the same [validation](guide.md#configuration) as for a static file. Keep diagnostics on stderr. The profile has 15 seconds to finish. Workspaces in the profile and placement callbacks start at 1.

The example binds Super+E to Jem, Super+N to jterm and Super+F8 to Firefox. All three programs start on demand. Its rule matches the title `Picture-in-Picture` and pins that window on workspace 4. Use a stable `app_id` where possible. You can inspect those values with `ctl ... list`. A plugin receives one initial callback per newly mapped top-level window, excluding dialogs. Edit `Placement.workspace` and `Placement.pinned` in the callback. A later manual move or pin takes precedence. Compose several rules by calling them from the same callback. JWC starts one policy process per session. Reloading the UI leaves the profile and plugin alone.

To use a prebuilt shell or plugin, pass the executable directly. Paths containing a slash are relative to the directory from which you launch JWC unless absolute.

```sh
jihoop build --offline -O3 examples/ribbon.jhp -o out/bin/ribbon
jihoop build --offline -O3 examples/rules.jhp -o out/bin/rules
./out/jwc --lang en --shell ./out/bin/ribbon --plugin ./out/bin/rules
```

## Draw a component

To extend a [JSON theme](themes.md), pass a zeroed `ui.Hooks` to `ui.themed` and assign only the callbacks you want. The current GUI profile is `a.profile`, the theme's suggested layout is `a.design.board`, and the live arrangement is `a.board`. Borrowed theme strings and decoded images can change on reload.

- `module` receives the module ID and its logical rectangle. Use `ui.hovered` for pointer feedback and `ui.wake` for the next animation tick. A sleeping shell still wakes at minute boundaries.
- `widget` receives the widget kind and its logical rectangle. These cards sit below clients. The editor supplies the drag and resize controls. Its preview already runs inside a transform.
- `panel` receives the open panel. Reserve its full painted bounds with `ui.popup`. A replacement launcher can keep the default text input with `ui.search_field` and render the ranked snapshot from `ui.launcher_items`. Register each result with `ui.launcher_item` so a click resolves against the displayed snapshot.
- These three callbacks return `ui.Default` to use the built-in component, `ui.Painted` on success or `ui.Failed` on a drawing error. The `decoration` override uses the original boolean contract below.

![Jem with the inset Ribbon bar and custom title controls](ribbon.jpg)

Start with `ui.defaults()` in [ribbon.jhp](../examples/ribbon.jhp). Override `bar`, `dock`, `decoration` or `insets`. Each drawing callback returns whether drawing succeeded. Use `a.win` for GUI drawing, `a.paint` for labels and `a.state` for the current snapshot. The default bar occupies the top edge. Set `dock` to supply an optional bottom strip. A decoration draws into a packed local rectangle. Its `origin` argument is the actual window frame on the output.

Draw a clickable region and register `ui.button(a, owner, box, request)`. Use owner 0 for output coordinates and a window ID for title controls relative to its frame. A protocol workspace index starts at **0**, so `jwc.Space(2)` selects the third workspace. The compositor retains the hit map for the frame actually presented. A pure drag translates existing layers. A client resize is committed on release.

An output button registered with `ui.button(a, 0, box, jwc.Space(i))` also accepts window drops on the desktop. To highlight it during a drag, check `a.state.drag.started && a.state.drag.dest == i`. The [ribbon](../examples/ribbon.jhp) uses this with named workspaces. The host checks the topmost area again on release and cancels a drop if the destination has changed.

For complete control over surfaces, run `./out/jwc --empty --shell examples/panel.jhp`. This client needs no desktop theme or fonts. It draws four workspace tabs with Canvas, reserves 48 logical pixels at the top and leaves windows undecorated. Right-click a tab to request keyboard focus with `jwc.Show(jwc.Custom)`. The bar changes color. Press 1–4 to select a workspace or Escape to return focus to the application.

## jwc-shell-v1

When `JWC_CUSTOM_WALLPAPER=1`, a shell can load an image and send `jwc.CustomWallpaper(path)` (request 26). The host selects wallpaper 5 for the current workspace and retains the absolute path of up to 4095 bytes for this session. A replacement shell receives the paths in `JWC_WALLPAPER_1` through `JWC_WALLPAPER_4`. An empty value falls back to `JWC_WALLPAPER`.

Hosts supporting `jwc.OpenMenu(id, x, y)` set `JWC_OPEN_MENU=1` for the shell. Check this before sending request 25 to an older host. The three arguments are a positive window ID and the menu's top-left position in logical output coordinates, or `-1, -1` for a centered menu. JWC checks the window still belongs to this workspace and supplies `state.menu` for the `WindowMenu` panel. The policy peer cannot open menus.

For the [scroll layout](guide.md#scroll-layout), build custom shells and plugins with a codec that recognizes `Scroll` (mode tag 3). Existing modes keep their wire format. In a scrolling workspace, the wallpaper index is followed by the default column percentage and the horizontal offset in logical pixels. Each window on that workspace carries its own column percentage after its floating rectangle. A frame can extend outside the output. Use the item's clip for picking and keep title controls relative to the full frame.

JWC opens a private Unix stream socket pair per selected peer. The child inherits its end on standard input. The protocol has no Wayland registry global and does not implement `zwlr_layer_shell_v1`. Normal apps continue using their own Wayland connections. There is one shell and an optional policy peer.

1. The host sends a numbered configure with output dimensions and scale, a workspace snapshot, window IDs, titles, target geometry and shell input. It sends no application pixels. Only one configure can be outstanding. Other Wayland clients keep running while the peer prepares a reply.
2. `client.next` borrows that state until `client.commit`. Each commit echoes the serial and replaces the peer's layers, input areas and reservations together. The host rechecks sizes and IDs. Window geometry is measured in logical pixels. Buffer dimensions are physical pixels.
3. Layers have a stable positive key, an anchor and a role. The drawing order is background, below windows, window decorations with their surface trees, the drop target just below the dragged window, above windows, then overlay. Fullscreen hides the above-windows layer and suppresses desktop hit areas. Use `client.attach` for new pixels and `client.keep` to reuse the previous key and dimensions. A decoration can stretch a middle row to avoid sending a large transparent interior.
4. The last matching input area wins. A press contains the presented serial and an opaque token. Modal panels take keyboard focus until dismissed. A policy peer receives newly mapped windows without seat events or application launch arguments. It can only propose placements for the IDs in its own configure.

The shell process receives `JWC_PARENT_CLIPBOARD=1` in nested mode and `0` on KMS or headless outputs. When the value is `0`, leave selected text in place on cut and skip paste requests. Older hosts omit the variable. This hint does not change the packet format.

The [value types](../src/protocol.jhp) and [codec](../src/protocol/wire.jhp) define the wire order. Four little-endian 64-bit words hold the `JWC1` magic, message type (1 configure or 2 commit), total byte length and positive serial. Strings are byte-counted and padded to eight bytes. New layer pixels travel in one descriptor containing tightly packed premultiplied BGRA8 buffers in layer order. The default shell uses a memfd. The compositor copies these buffers into textures. This transfer is separate from direct DMA-BUF sampling of application content.

Independent clients can use `jwc.workspace_area(frame, box, token, i)` when the host sets `JWC_WORKSPACE_DROP=1`. The final word of an area keeps tags 0 and 1 for ordinary and capturing areas. Tag `2 + i` marks workspace `i` on an output area. The click token is independent of the destination. With an older host, use `jwc.area(frame, box, 0, token, false)` for clicks alone.

Each packet is limited to 1 MiB, 48 layers, 192 hit areas, 128 queued inputs and 32 requests. The layer budget is 768 MiB in total. The response deadline is six seconds for the first configure and 2.5 seconds thereafter. A malformed or stalled peer loses its connection. See [protocol tests](../tests/protocol.jhp) and [private display tests](../tests/shell.jhp).
