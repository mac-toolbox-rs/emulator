# emulator

[Infinite Mac](https://infinitemac.org/) by Mihai Parparita, built to run the example
programs of the mac-toolbox-rs website: https://mac-toolbox-rs.github.io/emulator/
(GitHub Pages, from `main`). The website's Run buttons embed `embed` with a disk image
from the website, for a Quadra 650 (Basilisk II) or a Power Macintosh 9500 (SheepShaver),
both with System 7.5.3 and the mac-toolbox-rs Run Launcher in Startup Items.

This repository holds only the built files. They are written by
`playground/build-emulator.py` in [mac-toolbox-rs](https://github.com/mac-toolbox-rs/mac-toolbox-rs)
from the branch `mac-toolbox-rs` of [mac-toolbox-rs/infinite-mac](https://github.com/mac-toolbox-rs/infinite-mac),
a fork of [mihaip/infinite-mac](https://github.com/mihaip/infinite-mac) (based on its commit 203cc8c).
That build is for the folder `/emulator/`, serves Infinite Mac's disk chunks as static
files instead of through its server, and reads disks from the website directly.

- **Licenses:** Infinite Mac is under the Apache License 2.0 (`LICENSE`). The emulator
  cores in `assets/` are built from Basilisk II and SheepShaver
  ([macemu](https://github.com/mihaip/macemu), GPL 2) and the other emulators Infinite Mac
  includes, each under its own license; their sources are the submodules of
  infinite-mac at the commit above.
- **Apple software:** the ROMs of the Quadra 650 and the Power Macintosh 9500, and System
  7.5.3 (in `Disk/`), are Apple's, as on infinitemac.org.
