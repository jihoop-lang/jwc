# jwc 0.3.0

[Korean](README.ko.md) · [Jihoox desktop](docs/jihoox.md) · [Watch the tour](docs/jwc.mp4) · [Commands and configuration](docs/guide.md) · [Artwork](docs/artwork.md)

JWC is a desktop compositor written in Jihoop for Linux and Jihoox.

**[Jihoox](docs/jihoox.md)** · On the Jihoox desktop image, enter `jihoox.gui()` to open Jem beside System information. Press **Ctrl+G** to launch an app, arrange windows or switch workspaces. The [native JX64 compositor](src/jihoox/main.jhp) uses the Jihoox graphics API and runs each app in its own process.

**Linux** · Run JWC in a window in your current Wayland session. `jwc` handles input, layout and Vulkan composition. A separate `jwc-shell` process draws the desktop and window decorations with GUI. You can replace it while your applications keep running.

![JWC on a new session with the Ridge wallpaper](docs/desktop.jpg)

## Run on Linux

JWC needs glibc, a Vulkan loader and driver, libxkbcommon and XKB keyboard data. Both a hardware Vulkan driver and Mesa Lavapipe work.

**Linux downloads** · Choose the `x86_64-linux` or `aarch64-linux` archive from [Releases](https://github.com/jihoop-lang/jwc/releases). Extract it into a new directory and run `./bin/jwc --lang en` there. Keep the shell, fonts and wallpapers together. Running the included desktop needs no compiler. Put Jihoop on PATH for trusted `.jhp` or `.jihoop` profiles and `.jhp` plugins or shells.

**Install with Jihoop** · With Git and [Jihoop 0.30.0](https://jihoop-lang.github.io/jihoop/#install) or later, install the desktop from the `main` branch and start it.

```sh
jihoop install jwc
jihoop tool run jwc
```

**Build a local checkout** · Use the same Jihoop version. The [lockfile](jihoop.lock) pins the GUI revision for Jihoop Gori, widgets and icons. Run these commands from the repository root.

```sh
jihoop fetch --locked
jihoop build --offline -O3
./out/jwc --lang en
```

To install from this checkout after fetching, run `jihoop install . --offline`. The [guide](docs/guide.md) describes the installed files.

The default backend opens an empty desktop in the current Wayland session. It leaves the login session and physical display modes alone.

1. Press **Super+Enter** to start [jterm](https://github.com/jihoop-lang/jterm) from PATH. To start another program, click **jwc** and type `>jem`, replacing `jem` with the executable name.
2. Drag a title bar onto **02** in the top bar. Release to send the window to workspace 2, or hold **Shift** as you release to follow it. Click the four squares at the top right to see live previews of all workspaces.
3. Click **Floating** to cycle through master, grid and scroll layouts. Right-click the desktop to choose a wallpaper for this workspace or turn off motion.

![Live overview with Ridge, Beacon, Mesa and Signal](docs/overview.jpg)

## Make it your own

```sh
./out/jwc --lang en --config examples/studio.jhp
./out/jwc --shell examples/ribbon.jhp
./out/jwc --no-shell -- jterm
```

The [Jihoop profile](examples/studio.jhp) selects an [inset ribbon](examples/ribbon.jhp) and a [window placement plugin](examples/rules.jhp). It binds **Super+E** to Jem, **Super+N** to jterm and **Super+F8** to Firefox. Adjust the example to match your installed programs. Edit the bar or title buttons and run `jwc ctl /path/to/control reload-shell` on a session started with `--control`. Your apps stay open. Use trusted sources because JWC executes the selected programs.

The [standalone compositor](core/README.md) builds with just Canvas and jway. It needs no desktop artwork, fonts or GUI package. See [Shell and plugins](docs/shell.md) for the Jihoop API, a minimal layer client and the private `jwc-shell-v1` protocol.

## Controls

**Super** is the Windows key. Substitute **Ctrl+Alt** or use the top bar if the parent compositor intercepts your shortcut. Esc dismisses a panel or cancels a drag.

| Input | Action |
| --- | --- |
| Super+Space / Enter | Open the launcher / a new terminal |
| Super+Tab / 1–4 / wheel | Show the overview / select a workspace / step between spaces |
| PgUp / PgDn, then Enter in the overview | Choose a window in the highlighted workspace and focus or restore it |
| Super+Shift+1–4 | Send the focused window to a workspace and follow it |
| Super+PgUp / PgDn / grave accent (&#96;) | Go to the previous, next or last used workspace. Add Shift to take the focused window along |
| Alt+Tab / Alt+Shift+Tab | Cycle between windows on this workspace |
| Super+T / [ / ] | Cycle layouts / adjust the master or focused column width in five percentage point steps |
| Super+← / → | Focus the previous or next column in Scroll, otherwise snap left or right |
| Super+↑ / ↓ | Maximize / restore |
| Super+M / F / − / D | Toggle maximization / fullscreen / minimize / show desktop |
| Super+G / R | [Move or resize a floating window](docs/guide.md#move-or-resize-with-the-keyboard) with arrows. Enter applies, Esc cancels. |
| Super+P | Float a window above the tiles or unpin it |
| Super+W / Q / Shift+Q | Window menu / close window / end the JWC session |
| Super+, / Super+/ | Settings / shortcut reference |

In the launcher, try `layout grid` or combine a word from a window title with its app ID. Use **Page Up** and **Page Down** to move through long lists. [Launcher search](docs/guide.md#launcher-and-clients)

Drag the title bar to move, double-click it to maximize, or resize from an edge or corner. Hold Super and drag anywhere with the left or right button to move or resize. At screen edges, a preview shows where a floating window will snap. Drag a tile over another to swap them. Right-click a title bar to send a window to a different workspace while staying on this one.

If you shrink the JWC desktop, floating windows fit inside the available space. Enlarge it again to recover their previous positions and sizes. If you move or resize a window while the desktop is small, JWC remembers its new position and size.

In the master layout, drag the divider to preview both widths. Release to apply the split or press Esc to cancel. Pin a window and the other tiles fill the available space behind it. A fullscreen app covers the pinned window until you leave fullscreen.

After clicking a title bar to focus a window, you can immediately drag to move it or swap tiles. JWC waits for a second click in the same spot before toggling maximization.

Maximizing, snapping or hiding a window while dragging it cancels the preview. You can release the button without undoing the command. **Super+D** also cancels any drag before showing the desktop.

The top bar lists windows in layout order. Click a title to focus or restore it, or click the active title to minimize it. Click the clock for a calendar.

Right-click a title in the top bar to manage that window without bringing it to the front. A minimized window offers **Restore window**, **Close window** and a choice of destination workspace.

### Scroll across windows

Run `./out/jwc --layout scroll` or choose **Scroll** in Settings. Open three windows. Each opens to the right of the focused column. Two fit side by side at the default width, and the third slides into view without shrinking the others.

Use **Super+←/→** or the arrows in the top bar to focus a column. Add **Shift** to the shortcut to move the column. **Super+Shift+wheel** steps through columns. To pan freely, hold **Super** and drag with the middle button. Release to settle or press **Esc** to cancel. [More controls and column widths](docs/guide.md#scroll-layout)

## Connect your own apps

![A running JWC session with Jem and jterm launched as independent Wayland clients](docs/session.jpg)

If you've built the neighboring Jem and jterm checkouts, try them in a single session without changing your installed programs.

```sh
PATH="$PWD/../jem/out:$PWD/../jterm/out:$PATH" ./out/jwc --config examples/studio.json
```

Use **Super+E** to open Jem and **Super+Enter** to open jterm alongside it. Or run one of these commands independently.

```sh
./out/jwc --check-config examples/studio.json
./out/jwc --config examples/studio.json --overview
./out/jwc -- jem --safe-mode README.md
./out/jwc --lang en --snapshot out/desktop.bmp --overview
```

The third command expects Jem on PATH. The last command saves a composed frame without a parent display. The [example configuration](examples/studio.json) gives workspaces names, layouts and wallpapers and defines searchable apps with optional autostart. See the [guide](docs/guide.md) for client connections, the control socket, dedicated displays and focused tests.

Run `./out/jwc --check-config examples/reading.jihoop` to check a trusted [profile](examples/reading.jihoop) without opening a display. It proves that a 64% reading pane and the remaining 36% notes column both fit JWC’s width limits. The compositor shares the same [rules](src/widths.jihoop). Run `jihoop test --offline config/checked layout/widths` to check the rules and exercise the full signed range of resize steps.

## Linux scope

- One output and one keyboard and pointer seat. The backends are nested Wayland, offscreen Vulkan and a dedicated DRM/KMS output. Direct output has been exercised on `vkms` in an isolated Linux VM. Physical monitors and VT switching have not been tested.
- Clients can share text selections inside JWC. There is no automatic clipboard sync with the parent.
- XWayland, display hotplug, touch and login session management are out of scope for this version. Use trusted programs and configuration. Child processes run with your user permissions.

Code is licensed under [Apache-2.0](LICENSE). Jihoop Gori and Gori Mono from [gui](https://github.com/jihoop-lang/gui) ship with the SIL Open Font License in `assets/OFL.txt`. See [Artwork](docs/artwork.md) for the Jihoop print sources and earlier wallpapers.
