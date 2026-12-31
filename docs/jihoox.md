# JWC on Jihoox

[한국어](jihoox.ko.md) · [Linux desktop](../README.md) · [Jihoox](https://github.com/jihoop-lang/jihoox)

At the Jihoox prompt, enter **`jihoox.gui()`**. Jem opens
`/examples/welcome.jihoop` on the left and System information opens on the
right. Press **Ctrl+G**, release, then **Enter** to add a Jterm window as
shown below. Each app runs in a separate JX64 process. Start the desktop
with **`jihoox.gui_ko()`** for Korean menus.

![Jem, System information and a Jterm REPL in JWC on Jihoox](jihoox.png)

## Try it

1. At the `jihoop>` prompt in Jterm, enter `let six = 6`, then
   `six * six + six`. The result is `42`. Maximize the terminal with
   **Ctrl+G**, then **M**. Enter `six * 7` to use the same variable in the
   larger window. Type `:quit` to end that REPL and close its window.
2. In Jem press **Ctrl+B** to check the current buffer with the guest
   compiler. **Ctrl+S** saves and **Ctrl+K** switches between English and
   two-set Hangul input. Jterm uses **Ctrl+Shift+K** for Hangul.
   The keyboard starts in English in both locales.
3. Press **Ctrl+G**, release, then **Tab** to focus System information.
   Press **Tab** alone to see its Devices page. **Space** pauses live
   updates. Press **Ctrl+G**, then **T** to change the window layout.
4. Press **Ctrl+G**, then **W** to ask the app to close. Repeat for Jem.
   If Jem has edits, choose whether to save them or cancel. **Ctrl+G**,
   then **Q** exits the empty desktop.

**Save before quitting.** With apps open on any workspace, pressing **Q**
again in the confirmation dialog ends all of them and discards unsaved
edits. **Enter** or **Esc** cancels. **Ctrl+Alt+Esc** on a local keyboard
is the emergency stop for an unresponsive graphics session. The default
Jihoox volume lives in RAM. Saving a file there lasts until shutdown.

## Choose a session

These calls run separately at the Jihoox prompt. If
`jihoox.has_desktop()` returns false, boot the desktop image below.

```jihoop
jihoox.run("/bin/jwc")
jihoox.launch("/bin/jwc", ["--", "/bin/compass"])
jihoox.launch("/bin/jwc", ["--lang", "ko", "--studio", "/tmp/example.jhp"])
```

Running JWC alone opens an empty workspace. Use **Jem**, **System info**
or **Jterm** in the dock. Press **Enter** to open Jterm from an empty
workspace, or **Ctrl+G**, then **Enter** from an app. An image without
`/bin/jterm` displays a notice and leaves the other apps running.

The second example opens a Canvas client. The third opens a
specific path in Jem next to System information. For a diagnostic, enter
`fn answer() -> i64 = "한글"` in that new file and press **Ctrl+B**.
Jem underlines the string and [reports JH1008](jihoox-check.ko.png). Replace the string with
`42` and check again.

```text
jwc [--lang en|ko] [--trace] [--studio [PATH] | -- PROGRAM [ARG...]]
```

Place options before the session choice. After `--`, use a trusted JX64
window client and literal arguments. JWC passes each word separately.
`--trace` records child IDs, focus changes, sizes, frame rectangles,
pointer button and wheel events, and exits in the console transcript.

## Commands

Click **jwc**, right-click a title or the wallpaper, or press **Ctrl+G**.
Use one command per opening. Outside the menu, the focused app receives
its own shortcuts. **Esc** cancels an open menu or preview.

| Key after Ctrl+G | Action |
| --- | --- |
| E / I | Open Jem / System information |
| Enter | Open Jterm |
| Tab / Shift+Tab | Focus the next / previous window, including minimized windows |
| 1–4 / Shift+1–4 | Switch workspace / take the focused window along |
| T | Cycle Floating, Master, Grid and Scroll for this workspace |
| ← / → | Adjust the master split or Scroll column width in five-point steps |
| G / R | Move / resize with arrows. Each step is 20 pixels, or 1 with Shift. Enter applies |
| P | Pin a window above the tiles or return it to the layout |
| M / H | Maximize or restore / minimize |
| W | Request that the current app close |
| L | Switch the desktop language and the default for newly opened apps |
| Q | Exit JWC, with confirmation if windows remain |

Drag a floating window by its title to move it, or to an edge to snap.
Drag its bottom-right corner to resize. Drag one tile onto another to
swap them, or drag the divider in Master. A preview becomes final on
release. Drop a title onto a workspace number to send the window there
and keep the current workspace. Use the wheel over the bar to switch
workspaces. Click a tab to focus or restore, or click the active tab to
minimize.

Narrow tiles keep the maximize button. Use the menu for hidden controls.
Moving or resizing a very small tile with the keyboard previews a larger
floating window. **Esc** leaves the tile in its original position.

## Build and verify

On x86-64 Linux, use Jihoop 0.30.0 or newer, QEMU, OVMF and the
[Jihoox build environment](https://github.com/jihoop-lang/jihoox#boot-from-the-workspace).
From the **Jihoox** repository, fetch the desktop lock once and boot it.

```sh
jihoop -C desktop fetch --locked
jihoop build gui --offline -O3
```

`jihoop build desktop --offline -O3` stages the same volume under
`out/desktop` without launching QEMU. The optional Jihoox test
`jihoop test --offline -O3 desktop/boot` exercises the desktop image.
This project uses the JWC commit in the Jihoox desktop lock.

To build your own checkout, run the following from the **JWC** repository
with Jihoox next to it. Scope the SDK path to the cross-build.

```sh
jihoop -C ../jihoox build sdk --offline -O3
jihoop fetch --locked
jihoop test --offline -O3 native layout/restore layout/divider
(
  export JIHOOP_LIB="$PWD/../jihoox/out/sdk/lib"
  jihoop build jihoox --offline -O3
  jihoop test --offline -O3 native_image/entry
)
```

The result is `out/jihoox/jwc`. Append `-- FILE` to the build command
to choose a destination. The image test checks JX64 argument passing,
service grants and executable text protection. The desktop bundle calls
[`jwc.src.jihoox.main.run(argc, argv)`](../src/jihoox/main.jhp) and supplies
the four Jihoop Gori faces and their license in `/assets/gui`.

## How it runs

- The [runtime](../src/jihoox/runtime.jhp) opens the foreground display
  through [jihoox.graphics](https://github.com/jihoop-lang/jihoox/blob/main/docs/graphics.md).
  The [shell](../src/jihoox/shell.jhp) uses GUI and Canvas on the CPU,
  clips repaints to damaged regions and draws a separate cursor. The
  Linux compositor and Jihoox share [window placement](../src/layout.jhp)
  and [checked width limits](../src/widths.jihoop).
- Jway connects up to eight child windows over Jihoox message channels.
  Each client draws its own content. JWC uses the latest complete frame
  while the next one arrives. A failed child leaves the other clients
  running. If an app stops draining its input queue, JWC warns you and
  lets you switch away with **Ctrl+G**.
- JWC, Jem and Jterm request `--services all` so the editor and terminal
  can launch `/bin/jihoop`.
  A child can only keep or narrow the parent's grant. The bundled Info
  app uses console, clock, tasks and files. Compass needs console, clock
  and tasks.
- Use one framebuffer from 480 × 320 up to 4096 × 2160 pixels in area,
  with neither side over 4096. A 1280 × 800 display leaves room for both
  apps. Input supports PS/2 mice including wheel, PS/2 and USB keyboards,
  and UTF-8 over COM1. USB mice are unsupported. With no framebuffer, JWC
  returns to the prompt. These screenshots and input paths were tested in QEMU.
