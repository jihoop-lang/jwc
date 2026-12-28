# jwc

[Korean](README.ko.md) · [Watch the tour](docs/jwc.mp4) · [Commands and configuration](docs/guide.md) · [Artwork](docs/artwork.md)

A Wayland compositor for Linux written in Jihoop. Open it as a window on your desktop. Each app inside runs in its own process, with JWC handling its Wayland connection, input, layout and Vulkan composition.

![JWC with Terminal and Focus floating over a mountain sunset](docs/desktop.jpg)

## Run it

Use Jihoop 0.21.0, glibc, a Vulkan loader and driver, libxkbcommon and XKB keyboard data. Both a hardware Vulkan driver and Mesa Lavapipe work. Run these commands from the repository root.

```sh
jihoop fetch --locked
jihoop build --offline -O3
./out/jwc --lang en
```

The default backend uses the current Wayland session. It leaves the login session and physical display modes alone. Workspace 1 opens Terminal and Focus, workspace 2 has Notes, workspace 3 has Sketch and workspace 4 is empty. Click **Start shell** or press Enter in the welcome terminal to open a real shell.

1. Click **jwc** at the top left and search for `sketch`. The open canvas comes first.
2. Draw something, then click the four squares at the top right. Drag the canvas to workspace 4 in the live overview.
3. Return to workspace 1. Click **Floating** to cycle through master and grid layouts. Right-click the desktop to change the wallpaper for this workspace or turn off motion.

![The live overview with four workspaces and their current client windows](docs/overview.jpg)

## Controls

**Super** is the Windows key. Substitute **Ctrl+Alt** or use the top bar and dock if the parent compositor intercepts your shortcut. Esc dismisses a panel or cancels a drag.

| Input | Action |
| --- | --- |
| Super+Space / Enter | Open the launcher / a new terminal |
| Super+Tab / 1–4 / wheel | Show the overview / select a workspace / step between spaces |
| Super+Shift+1–4 | Send the focused window to a workspace and follow it |
| Alt+Tab / Alt+Shift+Tab | Cycle between windows on this workspace |
| Super+T / [ / ] | Cycle layouts / adjust the master width in five percentage point steps |
| Super+← / → / ↑ / ↓ | Snap left or right / maximize / restore |
| Super+M / F / − / D | Toggle maximization / fullscreen / minimize / show desktop |
| Super+P | Float a window above the tiles or unpin it |
| Super+W / Q / Shift+Q | Window menu / close window / end the JWC session |
| Super+, / Super+/ | Settings / shortcut reference |

Drag the title bar to move, double-click it to maximize, or resize from an edge or corner. Hold Super and drag anywhere with the left or right button to move or resize. At screen edges, a preview shows where a floating window will snap. Drag a tile over another to swap them. Right-click a title bar to send a window to a different workspace while staying on this one.

In the master layout, drag the divider to preview both widths. Release to apply the split or press Esc to cancel. Pin a timer and the other tiles fill the available space behind it. A fullscreen app covers the timer until you leave fullscreen.

Click a running app in the dock to focus or minimize it. Middle-click or Shift+click a built-in app for a new instance. Click the clock for a calendar.

## Connect your own apps

```sh
./out/jwc --check-config examples/studio.json
./out/jwc --config examples/studio.json --overview
./out/jwc -- jem --safe-mode README.md
./out/jwc --lang en --snapshot out/desktop.bmp --overview
```

The third command expects Jem on PATH. The last command saves a composed frame without a parent display. The [example configuration](examples/studio.json) gives workspaces names, layouts and wallpapers and defines searchable apps with optional autostart. See the [guide](docs/guide.md) for client connections, the control socket, dedicated displays and focused tests.

## Scope

- One output and one keyboard and pointer seat. The backends are nested Wayland, offscreen Vulkan and a dedicated DRM/KMS output. Direct output has been exercised on `vkms` in an isolated Linux VM. Physical monitors and VT switching have not been tested.
- Notes and Sketch keep data in memory until their windows close. Clients can share text selections inside JWC. There is no automatic clipboard sync with the parent.
- XWayland, display hotplug, touch and login session management are out of scope for this version. Use trusted programs and configuration. Child processes run with your user permissions.

Code is licensed under [Apache-2.0](LICENSE). NanumGothic from [gui](https://github.com/jihoop-lang/gui) is bundled with its SIL Open Font License. See the [wallpaper originals and generation prompts](docs/artwork.md).
