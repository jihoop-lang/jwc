# Desktop themes and widgets

[Home](../README.md) · [한국어](themes.ko.md) · [Shell programming](shell.md)

The shell reads its own GUI theme. JWC, Jem and jterm can use different themes in one session. The compositor also runs with `--no-shell` and no GUI assets.

The built-in themes `iris` and `light` share one default layout. Set the window decorations and desktop arrangement separately in `apps.jwc`. Run `./out/bin/jwc-shell --check-theme PATH` to validate a profile without a display or GPU.

## Select and reload

The first available source wins, in this order.

1. `JWC_THEME`
2. `$XDG_CONFIG_HOME/jwc/theme.json`
3. `GUI_THEME`
4. `$XDG_CONFIG_HOME/gui/theme.json`
5. Built-in `iris`

The config root defaults to `~/.config`. Choose a built-in, a JSON path or the name of a pack in `$XDG_CONFIG_HOME/gui/themes/NAME/theme.json`. Use `theme` as the only key in the JWC file to select an existing theme or use `base` to extend a built-in.

While JWC is running, open **Settings** with **Super+,** or right-click the background. Press **F5** after saving changes to the selected file. The shell rereads the theme and layout without closing client windows. Invalid replacements leave the current theme active and print the cause to stderr. A cold start with invalid settings falls back to Iris. Environment variables come from the process that started JWC.

## Arrange the desktop

Press **E** in Settings or choose **Edit desktop**. The preview hides client windows while you edit. Coordinates and sizes are in logical pixels of the full desktop. Widgets normally sit below the apps and receive no clicks. Use the editor to interact with them.

- **Widgets** (**W**) — drag a widget, pull its bottom-right handle to resize, or right-click it to hide it. **1–5** toggle the clock, calendar, photo, workspace and note. **Tab** selects the next widget, **Space** toggles it, arrows move by 8 pixels and **Shift+arrows** resize it.
- **Bar** (**B**) and **Dock** (**D**) — click the edge or style to cycle, or use **E** and **F**. The size buttons change thickness. Use **Tab** or the arrow buttons to select a module. Click its name or press **Space** to cycle its type. **Shift+Left/Right** swaps positions. **+** inserts a spacer after the selection and **−** removes the selected module. Set the edge to **off** to hide a whole strip.
- **Slots** (**P**) — choose one of three slots with **1–3** and press **Space** to load its preview. Choosing a slot alone leaves your draft intact. **Use theme on startup** immediately restores the theme layout and keeps the three saved slots.

**R** resets the preview to the theme layout. **Esc** discards it. **Enter** applies it until the next theme or shell reload. **S** saves to the selected slot, replaces that slot's contents and makes it active on startup.

The shell saves only the bar, dock and widget geometry to `$XDG_STATE_HOME/jwc/layouts/PRESET.json` (normally `~/.local/state/jwc/layouts/`). A saved layout takes priority over the theme's suggested arrangement. Choose **Use theme on startup** to see future JSON layout edits. A malformed state file or a symbolic link will not be overwritten.

## Shell components

Shared GUI fields include `colors`, `gradients`, `metrics`, `controls`, `curve`, `font`, `mono_font`, `icons` and `parts`. Use `overrides.jwc` for changes specific to JWC. File paths resolve from the theme directory.

The shell exposes `jwc.module` for bar and dock items, `jwc.tile` for launcher results, `jwc.control` for title buttons and `jwc.clock` for the desktop clock. Each entry in `parts` requires a `layers` array in paint order. An empty array gives a transparent background. The optional `inset` holds left, top, right and bottom content margins, leaving the hit target intact. Set `ink` to a single foreground color or a set of state colors. Modules and results respond to `hover`, `pressed` and `selected`. Window controls respond to `hover` and `pressed`.

### Fields in `apps.jwc`

| Field | Values and behavior |
| --- | --- |
| `bar`, `dock` | Objects with `edge` (`top`, `right`, `bottom`, `left`, `off`), `form` (`strip`, `float`, `capsules`), `size` (32–84) and `modules`. Active edges must differ. |
| `modules` inside either object | 1–16 names in order. Use `launcher`, `workspaces`, `tasks`, `layout`, `arrows`, `overview`, `settings`, `clock`, `power`, `terminal`, `desktop`, `apps`, `spacer`, `shortcuts` or `edit`. Only `spacer` can repeat. |
| `quick` | Settings shortcuts in order. Choose from `launcher`, `clock`, `terminal`, `overview`, `edit`, `desktop`, `shortcuts`, `power`. Use `[]` to hide the row. |
| `launcher`, `settings` | Separate panel placement objects. The launcher also accepts `rows` (1–24, default 10) and `row_height` (28–80, default 34). |
| `center_title`, `shadows`, `slider` | Toggle centered window titles, window and panel shadows, and the width slider in Settings. Defaults are false, true and false respectively. |
| `preview_radius`, `lift` | Overview window corner radius (0–32) and module hover travel (0–10). |
| `buttons`, `title_height`, `radius`, `margin` | Window controls on `left`, `right` or `none`. Title height is 24–56 or 0 for undecorated windows. Window radius is 0–32, screen margin is 0–36. |
| `wallpaper` | One path shared by all workspaces or four paths in workspace order. Each replaces that workspace's default thumbnail. Other thumbnail selections, your own chosen image and `--wallpaper` keep their priority. |
| `transition` | `none`, `iris`, `sweep`, `tiles` or `fade`. Disable animation with `--no-motion`, the Settings switch or `metrics.motion_ms` set to 0. |
| `widgets` | Object keyed by `clock`, `calendar`, `photo`, `workspace` and `note`. A boolean toggles the widget. An object enables it unless `enabled` is false. |
| `photo`, `note` | Picture path and plain text (up to 512 bytes). By default the photo shows the next workspace's wallpaper. Use `\n` for a new line. |
| `preset` | Optional layout storage name of 1–48 ASCII letters, digits, underscores or hyphens. Use distinct names for themes with independent slots. |

Widget objects accept `x` and `y` from 0 to 1000. The value is a fraction of the available travel after subtracting the widget and edge reservations. `0` anchors the left or top, `500` centers and `1000` anchors the right or bottom. Set `width` and `height` up to 1200 each. Minimum sizes are 170×86 for clock, 190×180 for calendar, 110×100 for photo, 162×104 for workspace and 144×74 for note. Deliberate overlaps are allowed.

The `apps` module shows the first six applications from the desktop profile. The `tasks` module follows the focused window's page. `arrows` appears in the scroll layout. You can still use the keyboard when a module is hidden.

### Panel placement

All placement values are integers. The launcher accepts `width` from 320 to 4096 (default 536). Settings accepts 552 to 4096 (default 580). Both use `x` and `y` from 0 to 1000 as fractions of the remaining space. Defaults are (500, 400) for the launcher and (500, 500) for Settings. Filtering keeps the search field stationary.

Use `angle` for clockwise rotation (−180 to 180 degrees), `lean` for shear (−500 to 500) and `perspective` for foreshortening (−300 to 300). Lean and perspective use thousandths. Positive values shift the top to the right and narrow it, respectively. The opening offset `rise` ranges from −600 to 600 pixels. Positive values start below the resting position. All four default to zero. The shell fits projected corners to the screen and uses the displayed transform for clicks, drags, text selection and IME placement.

See [component hooks](shell.md#draw-a-component) for the drawing contract. Use only trusted `.jhp` shells.
