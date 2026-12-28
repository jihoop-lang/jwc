# Dependency notes

[Guide](guide.md) · [Korean](upstream.ko.md)

JWC builds against the published [jway v1.0.0](https://github.com/jihoop-lang/jway/tree/v1.0.0) in [the lockfile](../jihoop.lock) and Jihoop 0.21.0. These adjustments keep the project buildable with those versions. Revisit them when updating the pins.

## Listener cleanup

Open a named server, unlink its socket, create a replacement file at the same path and close the server. `jway/server/mod.jhp` unlinks the name again on close. The replacement should survive. [endpoint.jhp](../src/endpoint.jhp) owns both listeners and calls `way.attach` on a server opened with a null path. It checks the file kind, device and inode before cleanup. A jway release that records and rechecks this identity at bind and close could take over the display listener. Keep `clients/ownership` and `control/lifecycle`.

## Direct keyboard input

`jway/input/keys.jhp` maps `keys.physical("?", true)` to scan code 53. The direct launcher needs the reverse direction to type a question mark. [direct/input.jhp](../src/direct/input.jhp) builds two small lookup tables from the public mapping once. A `keys.printable(code, shift)` lookup using the same rows would remove the inversion. Check `direct/keyboard` and `direct/repeat`. Key shortcuts and focus remain desktop policy.

## Control client

A listener that stops accepting connections with its queue full can delay `jwc ctl` before its reply timeout begins. `jihoop/lib/libjihoop/socket.jhp` creates a blocking socket in `connect_local`. [control.jhp](../src/control.jhp) enables nonblocking I/O immediately after connecting. A nonblocking connect variant that creates the socket with `SOCK_NONBLOCK` and returns a retryable queue-full error would let one deadline cover connection and response. The compositor itself polls nonblocking peers. See `control/slow`, `control/expiry` and `control/client`.

## Shutdown and device ownership

[direct.jhp](../src/direct.jhp) uses Linux syscall numbers from `libjihoop.numbers` to save and restore the signal mask, receive termination through a pollable signal fd and manage close-on-exec flags on a borrowed DRM fd. A process starting with stdin closed must keep those descriptors out of the child's standard streams. A future `libjihoop.linux` binding for signal masks, signalfd and descriptor flags could replace the raw calls. Check `direct/signals`, `direct/stdio` and `virtual/monitor` in the appropriate environments.

## Offscreen layers and snapshots

With Canvas v0.1.0, call `clear(w, 0)` on an offscreen window and inspect the alpha channel returned by `read_pixels`. It is opaque. [The shell client](../src/protocol/client.jhp) sets the public `frame.clear` color after clearing to get transparent layer backgrounds. A Canvas clear operation accepting an RGBA value could replace that assignment. Test it over a contrasting surface and exercise `shell/panel`.

GUI v1.1.0 provides the BMP writer in `gui/src/capture.jhp`. A program with only Canvas and jway can read BGRA pixels but cannot call that writer. [The compositor](../src/capture.jhp) currently streams the top-down rows to a private file and renames it. Moving the common writer to Canvas and re-exporting it from GUI would let both consumers use the same API. Keep `clients/snapshot` and the standalone capture check.

## Clipboard access from an offscreen field

With a GUI field and no parent window, `edit(field, null, Stroke(...))` returns `PasteUnavailable` for copy, cut and paste. [The desktop client](../src/shell/input.jhp) uses the field's public selection and pending-paste state to route these operations to the parent seat. A clipboard callback in `gui/widgets/field.jhp` could keep selection changes and delayed replies entirely in the widget. Check `shell/edit` and `shell/terminal`.

## Staging several executables

Jihoop 0.21.0 stages the package entry and its declared resources. Plain `jihoop stage` omits the companion shell. [The desktop target](../build.jhp) builds the shell in the staged tree. A package declaration for additional executable entries would let the standard stage and installation commands include it directly.
