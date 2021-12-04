
### `AppImages`

A portable `AppImage` can be generated using an existing `Docker` image. This
method supports graphical operations, but suffers from the same general `glibc`
incompatibility issues as normal binaries. However, it works well if your system
`glibc` is newer than (or equivalent to) that provided by `Debian` oldstable.

External, runtime support programs (e.g., `Zenity`, `Gnuplot`) may be
incompatible or missing altogether. At the moment no canonical `AppImage`s are
provided, though continuous integration artifacts *are* available (see above).
Refer to `docker/scripts/debian_oldstable/` for instructions showing how to
generate your own `AppImage`.

### Bundled as a complete `Linux` system

A dedicated `Linux` system can be bootstrapped using an up-to-date `Arch Linux`
system that will package the system-installed `DICOMautomaton` in a truly
portable virtual machine that can be emulated using `qemu`, including a
graphical display. External, runtime support programs *can* be bundled this way,
so this method provides the most reliable means of archiving a specific version.
See `linux/`. Note that this method is experimental.

### `Nix`

`DICOMautomaton` can also be built using the `Nix` package manager. See
[nix/](https://github.com/hdclark/DICOMautomaton/tree/master/nix/).

Note that this method is experimental and may not provide all functionality.

### `Android` via `Termux`

`DICOMautomaton` can be installed on `Android` inside a `Termux` environment
(refer to guide in
[documentation/](https://github.com/hdclark/DICOMautomaton/tree/master/documentation/)).

