# libghostty-vt builds

Prebuilt [libghostty-vt](https://github.com/ghostty-org/ghostty) (Ghostty's terminal library) for **Android** (arm64-v8a, x86_64) and **Linux x86_64**, built by GitHub Actions from Ghostty's **signed source tarballs**, unmodified.

- **Daily check:** the workflow looks for a new libghostty-vt release (tag `vt-X.Y.Z`). If there is no release for it here yet, it builds one with [`build-libghostty.sh`](build-libghostty.sh), runs the checks, and publishes it as release `vX.Y.Z`.
- **What the build does:** it verifies the tarballs with Ghostty's release key (minisign). It builds with the exact Zig version the release names, taken from ziglang.org and checked by sha256, and the runner's Android NDK. Android libraries use 16 KB pages.
- **Checks:** the PC proof in [`test/vt_proof.c`](test/vt_proof.c) writes a red "hi" and does a snapshot encode and restore round trip. The Android builds are linked as a check.
- **Each release has:**
  - `libghostty-vt-VERSION-android.tar.gz`: `lib/<abi>/`, `include/`
  - `libghostty-vt-VERSION-linux-x86_64.tar.gz`: `pc/`, `include/`
  - `SHA256SUMS`, and the build info (versions and checksums)

Local build: `./build-libghostty.sh [VERSION]`. It needs zig, minisign and the Android NDK, and writes to `./out/`.

libghostty-vt is MIT-licensed by Mitchell Hashimoto and the Ghostty contributors; every release includes `LICENSE-ghostty`. This repository (scripts and workflow) is MIT too. It isn't affiliated with the Ghostty project.
