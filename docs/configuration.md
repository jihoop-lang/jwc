# Window rules, shortcuts and live configuration

[Korean](configuration.ko.md) · [Try the JSON profile](../examples/live.json) · [Typed Jihoop profile](../examples/placement.jhp) · [All startup options](guide.md)

## Change a running desktop

From the repository root, make an editable copy of the example. The control socket needs an absolute path in a private directory.

```sh
dir=$(mktemp -d)
cp examples/live.json "$dir/profile.json"
./out/jwc --check-config "$dir/profile.json"
./out/jwc --config "$dir/profile.json" --control "$dir/control" &
```

Press **Super+F1** to open Shortcuts. Press **Esc**, change the binding for `Super+F1` from `shortcuts` to `overview` in `$dir/profile.json`, save, then press **Super+F5**. Now **Super+F1** opens the overview. For a diagnostic or to reload from the original terminal, use the control socket.

```sh
./out/jwc ctl "$dir/control" reload-config
./out/jwc ctl "$dir/control" status
./out/jwc ctl "$dir/control" list
```

The compositor reads and validates the original JSON file in a worker while clients continue to run. The command returns `ok` after the new settings take effect. Errors leave the previous settings in place. `status` reports `config_pending` and `config_revision`. The revision starts at 0 without a profile or 1 with a profile and increases on each successful reload.

- A successful reload closes open panels and cancels placement previews. A click from an old launcher cannot start an app at a reassigned index.
- Rules affect future windows. Reloading keeps existing clients, skips autostart and preserves each existing scroll column’s width.
- Edited workspace preferences take effect immediately. Removing one restores its default. Unchanged values preserve live adjustments. Command-line `--layout` and `--wallpaper` overrides keep priority.
- Use a complete regular file up to 128 KiB. Only one reload runs at a time. Validation has a 1.5 second deadline. Wait for a shell replacement to finish before reloading.
- Changing `shell` or `plugin` requires a new session. A trusted [Jihoop profile](../examples/placement.jhp) can publish the same settings with `publish_with`. JWC executes `.jhp` profiles at startup or during `--check-config`. Live reload accepts static JSON only.
- **F5** in Settings reloads the [visual theme](themes.md). The separate `reload-shell` command [restarts the UI](shell.md).

## Place new windows

Look up `app_id` and `title` with `ctl … list`. JWC evaluates up to 64 rules in order when a normal window first appears. A dialog follows its parent. The first match wins and handles the entire placement. The [placement plugin](shell.md) still receives unmatched windows.

```json
{
  "rules": [
    { "title": "Picture-in-Picture", "pinned": true, "size": [416, 234], "position": [100, 100] },
    { "app_id": "org.example.editor", "workspace": 1, "column_width": 60 }
  ]
}
```

Provide at least one matcher and one placement setting. All supplied matchers must agree. Matching is case-sensitive and literal. Later title changes and manual moves leave the initial decision alone.

| Field | Meaning |
| --- | --- |
| `app_id` | Exact application ID, 1–256 UTF-8 bytes. |
| `title` | Substring of the initial window title, 1–256 UTF-8 bytes. |
| `workspace` | Destination 1–4. Overrides the launching app's placement. Viewing the destination is a separate action. |
| `pinned` | `true` floats the window above tiles on its workspace. Fullscreen apps cover it. |
| `size` | Client width and height, from `[164, 96]` to `[8192, 8192]` logical pixels. The title bar is added separately. Size hints and the work area constrain the result. A size alone centers the frame. |
| `position` | Whole percentages of the remaining horizontal and vertical room. `[0, 0]` aligns top left, `[50, 50]` centers, `[100, 100]` aligns bottom right. |
| `column_width` | Initial width in Scroll, 25–100 percent. |

Size and position describe the saved floating frame. On a tiled workspace, set `pinned` to `true` to use that frame immediately.

## Bind actions

```json
{
  "apps": [{ "name": "Jem", "argv": ["jem"], "key": "Shift+e" }],
  "bindings": {
    "Super+Space": "none",
    "Super+Enter": "launcher",
    "Super+Shift+Enter": "terminal",
    "Super+F4": "workspace-3",
    "Super+Shift+F4": "send-3"
  }
}
```

Keys in `bindings` use `Super+KEY` or `Super+Shift+KEY`. App keys omit `Super+`. **Ctrl+Alt** also triggers the same bindings. Use an unshifted US key or a named key such as `Space`, `Tab`, `Return`, `Enter`, `BackSpace`, `PageUp`, `Left` or `F1`–`F12`. Letter case is cosmetic. Only `Shift+` selects the shifted key. JWC rejects Escape, modifier keys, unknown actions and collisions including aliases and app keys.

Each chord overrides exactly one default. Other shortcuts remain available. Use `none` to disable a chord. Named actions run directly, so reassigning one shortcut cannot redirect another through it. The shell’s shortcut hints show defaults.

| Purpose | Actions |
| --- | --- |
| Desktop | `launcher`, `overview`, `settings`, `shortcuts`, `terminal`, `show-desktop`, `toggle-motion`, `reload-config`, `end-session` |
| Windows | `window-menu`, `next-window`, `prev-window`, `move`, `resize`, `maximize`, `restore`, `pin`, `fullscreen`, `minimize`, `close` |
| Placement | `cycle-layout`, `layout-float`, `layout-master`, `layout-grid`, `layout-scroll`, `narrower`, `wider`, `center-column` |
| Navigate and swap | `focus-left`, `focus-right`, `focus-up`, `focus-down`, `swap-left`, `swap-right`, `swap-up`, `swap-down` |
| [Stack columns](columns.md) | `join-left`, `join-right`, `split-left`, `split-right` |
| Change workspace | `workspace-1`–`workspace-4`, `workspace-next`, `workspace-prev`, `workspace-back` |
| Send and follow | `send-1`–`send-4`, `send-next`, `send-prev`, `send-back` |
