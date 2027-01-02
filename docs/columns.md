# Stacking windows in Scroll

[Korean](columns.ko.md) · [Scroll controls](guide.md#scroll-layout) · [Back to JWC](../README.md)

Start `./out/jwc --layout scroll` and open three terminals with **Super+Enter**. Press **Super+I** in the third terminal. The first terminal fills the left side, and the other two share the right side. **Super+K** selects the upper terminal. **Super+O** gives it a new column to the right.

| Shortcut | Effect |
| --- | --- |
| Super+H / L | Move left / right. Each column remembers its last focused row. |
| Super+J / K | Move down / up within the stack. |
| Super+Shift+H / L | Exchange the entire stack with the previous / next column. |
| Super+Shift+J / K | Swap the window with the row below / above. |
| Super+I / Super+Shift+I | Place the window below the windows in the column on the left / right. |
| Super+O / Super+Shift+O | Pull the window out to a new column on the right / left. |
| Super+[ / ] | Narrow / widen the column for every row. |
| Super+right button drag | Drag right to widen or left to narrow the column. Release to apply or press Esc to cancel. |

**Super+←/→** still navigates between columns. **Super+↑/↓** maximizes or restores a window. The shortcuts stop at an edge. You can substitute Ctrl+Alt for Super.

Drag a title bar over another tile to exchange just those two windows. Hold **Shift** to insert the window above or below that tile. The highlighted half shows where it will go. Dropping on a workspace button with **Shift** still sends the window and follows it.

A new window opens beside the stack. Each row keeps its place while minimized or pinned. A window sent to a different workspace leaves its stack. A maximized or fullscreen window gets a separate column until restored. On a short display, extra rows temporarily occupy additional columns to leave room for the titles and content.

## Other layouts

**Super+H/J/K/L** also focuses the nearest window to the left, below, above or to the right in Floating, Grid and Master. Add **Shift** to swap positions. In Floating, the windows exchange frames, including snaps and restore positions. Restore zoomed windows and unpin utilities before swapping.

## Control socket

For a session started with `--control`, pass a command below after `jwc ctl /path/to/control`. With three columns and the last window focused, try these in order.

```sh
jwc ctl /path/to/control join left
jwc ctl /path/to/control width 60
jwc ctl /path/to/control focus up
jwc ctl /path/to/control swap down
jwc ctl /path/to/control split right
jwc ctl /path/to/control center
```

`focus` and `swap` take `left`, `right`, `up` or `down`. Numeric `focus ID` still works. Scroll also supports `join` and `split` with `left` or `right`, `center` and `width 25..100`. Width is a whole percentage. Without a focused tile it sets the default for new columns.

In Scroll, `spaces` reports the number of occupied columns in `columns`. For each tile, `list` reports `column_width`. Tiles that participate in layout, even offscreen, also report their one-based `column` and `row` and the number of `rows` in that column. Use the window `id` for lasting references. The indices change as windows move or hide.
