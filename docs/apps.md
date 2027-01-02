# Find and launch applications

[Korean](apps.ko.md) · [Launcher controls](guide.md#launcher-and-clients) · [Shell API](shell.md)

Press **Super+Space**. Start typing an app name, a window title, or a desktop action. **Up/Down** and **Tab** select a result. **Enter** opens it. You can also type from the overview.

| Query | Effect |
| --- | --- |
| `mousepad` | Find an open window, a configured app or the installed text editor |
| `@mousepad` | Search installed apps only, even when a matching window is open |
| `@ㅁㅇㅅㅍㄷ` | Find 마우스패드 by its Korean initials if the desktop entry includes that name |
| `@frfx` | Match the short abbreviation in Firefox |
| `@` | Browse installed apps by name |
| `>jem` | Start a single literal executable name or path |

All search terms must match one result, in any order. You can combine a word from the English name with a Korean keyword. Case and equivalent Unicode spellings are ignored. Direct matches favor open windows, including minimized windows on other workspaces, then your [configured apps](../examples/studio.json). Within a group, exact names and prefixes rank above partial matches. Korean initials and compact Latin abbreviations follow direct matches. The list shows up to 64 results. Add a term to narrow a large catalog.

## Add a launcher

With `jterm` on PATH, save this file as `~/.local/share/applications/jwc-notes.desktop`. If you use `XDG_DATA_HOME`, put it in that directory's `applications` folder instead. Type `@notes` or `@ㅁㅁ` to find it.

```ini
[Desktop Entry]
Type=Application
Name=Notes terminal
Name[ko]=메모 터미널
Keywords=notes;writing;
Keywords[ko]=메모;글쓰기;
Exec=jterm --title %c
Categories=System;TerminalEmulator;
```

The shell reads the catalog the first time you open the launcher and keeps that snapshot until the shell exits. For a session started with `--control`, run `jwc ctl /path/to/control reload-shell` after installing, editing or removing entries. Otherwise restart JWC. Set `JWC_NO_DESKTOP_APPS=1` before starting JWC to skip discovery. Configured apps and the literal `>` command remain available.

## How discovery and activation work

1. JWC checks `$XDG_DATA_HOME/applications` (default `~/.local/share/applications`) and then the `applications` directory under each absolute path in `$XDG_DATA_DIRS` (default `/usr/local/share:/usr/share`). The first desktop file with a given ID wins. A user file with `Hidden=true` suppresses that ID. For nested entries, `brand/tool.desktop` and `brand-tool.desktop` share an ID.
2. The shell reads the main `[Desktop Entry]` group of `Type=Application` files. It honors `NoDisplay`, `OnlyShowIn`, `NotShowIn`, `TryExec` and absolute `Path` values. It uses `XDG_CURRENT_DESKTOP` when available and falls back to `JWC`. Names, generic names, keywords, the desktop ID and the program name are searchable. Localized fields support `ko_KR`, `ko`, `en_US` and `en`.
3. `Exec` is parsed into literal arguments with double quotes and desktop escape sequences. `%c` inserts the localized name, `%k` the desktop file path and `%%` a percent sign. A separate `%i` adds `--icon` and the icon value if present. No files or URLs are selected, so a standalone `%f`, `%F`, `%u` or `%U` is removed. Unsupported field codes, invalid quoting, unavailable programs and D-Bus-only entries are skipped. `Terminal=true` requires `jterm` on PATH and passes the program after `--`.
4. Activation sends the chosen argument vector and working directory to the compositor. The compositor launches the program on JWC's private Wayland display. A listed program can still require an unavailable service or X11. Programs run with your permissions, so use trusted desktop files and PATH entries. JWC performs no shell expansion.

The scan visits up to 32 system roots, 256 directories, four subdirectory levels and 4,096 directory entries. It keeps up to 1,024 apps, reads regular files up to 128 KiB each, and caps both source bytes and retained text at 16 MiB each. Launches accept 64 arguments of up to 4,096 bytes each. The v1 shell sends the optional `Launch(argv, cwd)` request only when the host advertises `JWC_LAUNCH_ARGV=1`. Older hosts retain the original launcher behavior.
