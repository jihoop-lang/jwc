# Standalone jwc

[Korean](README.ko.md) · [Desktop build](../README.md) · [Shell protocol](../docs/shell.md)

This is a second manifest for the same compositor entry point. It follows `main` for [Canvas and jway](project.jhp). The output has no dependency on GUI, a font directory, image decoders or terminal emulation. It still needs Linux, glibc, a Vulkan loader and driver and, for nested input, libxkbcommon and XKB data.

With Jihoop main, run these commands from the repository root.

```sh
jihoop -C core fetch
jihoop -C core build --offline -O3
./core/out/jwc --snapshot core/out/empty.bmp
./core/out/jwc --no-shell -- my-wayland-client
```

Replace `my-wayland-client` with your application. With no arguments and no sibling `jwc-shell`, jwc opens an empty nested output and prints its Wayland socket. Super+left drag moves windows and Super+right drag resizes them. Use `--plugin PROGRAM` for a window rule or `--shell PROGRAM` for your own UI. Compiled clients do not require Jihoop at runtime. The [complete build](../README.md) supplies the default shell and its resources.

After running `jihoop fetch` in both projects, run `jihoop ci core --offline -O3` from the repository root. It builds both entry points with the same flags and checks their binaries byte for byte. A new GUI import in the compositor fails the standalone build.
