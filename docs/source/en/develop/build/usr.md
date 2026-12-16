# User Space

This document describes how to build AXCL host-side components, sample programs, and deb/rpm packages.
Paths below are relative to the AXCL root directory. The build entry is `build/Makefile`, so run the `make` commands in `build/`.

```{note}
The following host-side build environment uses `Ubuntu 22.04` as an example.
```

## 1. Environment Dependencies

| Tool | Version | Notes |
| --- | --- | --- |
| cmake | >= 3.24 | |
| make | >= 4.3 | |
| ninja | >= 1.13.0 | Default generator |
| LLVM/Clang toolchain + sysroot | 20.1.8 | Used by `x86`, `arm64`, `riscv64`, `loongarch64`; pointed to by `AXCL_TOOLCHAIN_ROOT` (not distributed with the source; see `build/toolchain/README.md`) |
| GNU cross toolchain | arm-gnu-toolchain-13.3.rel1 | Used only by `host=ax8860`; fixed path |
| python3 | | Validates version/changelog and generates error tables during Host configure/build, supports GStreamer build and packaging, and validates the `pac=` file for `package` |
| meson | >= 1.4 | Builds GStreamer 1.28.6 (`gst-axera` itself requires >= 0.62) |
| pkg-config | | Resolves GStreamer dependencies |
| autoconf / automake / libtool | | Generates `configure` for GStreamer dependency libraries |
| nasm | | Enables x86 assembly acceleration for FFmpeg on `x86_64` hosts (falls back to `--disable-x86asm` if missing) |
| dpkg-dev | | Generates deb packages |
| gzip | | Compresses changelogs when building deb packages |
| rpm | | Generates rpm packages |

### 1.1. Installation

**Base tools**

```bash
sudo apt update
sudo apt install -y cmake make python3 dpkg-dev gzip rpm meson pkg-config autoconf automake libtool nasm
```

```{note}
- `dpkg-dev` provides tools for creating deb packages.
- `gzip` compresses `changelog.Debian.gz` and `changelog.gz` under `/usr/share/doc/<pkg>/` when building deb packages.
- `rpm` provides tools for creating rpm packages.
- Upstream GStreamer 1.28.6 requires Meson >= 1.4 (`gst-axera` itself requires >= 0.62); if your distribution archive provides an older version, install a newer Meson and make sure it comes first in `PATH`.
- The `cmake` package in the Ubuntu 22.04 archive is 3.22, which is older than the required 3.24, and CMake configuration fails with it. Install CMake 3.24 or later from another source, for example <https://cmake.org/download/>, and make sure it comes first in `PATH`.
```

**Ninja**
1. Download Ninja from <https://github.com/ninja-build/ninja/releases/>.
2. Put the `ninja` executable in a directory visible from `PATH`, for example `/usr/local/bin`.
3. Verify the installation with `ninja --version`.

**LLVM/Clang toolchain + sysroot (`host=x86`, `arm64`, `riscv64`, `loongarch64`)**
1. Download the prebuilt `axcl-toolchain-<rev>-linux-x64.tar.xz` (and `.sha256` checksum) from <https://huggingface.co/AXERA-TECH/AXCL/tree/main/AXHELIX/toolchain/3> (or build it yourself per `build/toolchain/README.md`), verify the checksum, and extract it to the default location `/usr/local/axcl-toolchain/<rev>` (`<rev>` is the `rev` in `build/toolchain/manifest.lock`, currently `3`), or use an existing toolchain directory (containing `llvm-20.1.8/`, `sysroots/`, `VERSION`):
   ```bash
   sha256sum -c axcl-toolchain-3-linux-x64.tar.xz.sha256
   sudo install -d -m 0755 /usr/local/axcl-toolchain/3
   sudo tar -xJf axcl-toolchain-3-linux-x64.tar.xz -C /usr/local/axcl-toolchain/3
   ```
2. With the toolchain at the default location no environment variable is needed; for any other directory, point `AXCL_TOOLCHAIN_ROOT` at it:
   ```bash
   export AXCL_TOOLCHAIN_ROOT=/path/to/axcl-toolchain
   ```
3. Verify with `cat "${AXCL_TOOLCHAIN_ROOT:-/usr/local/axcl-toolchain/3}/VERSION"` that it matches the `rev` in `build/toolchain/manifest.lock`.

```{note}
- `host=ax8860` does not use this toolchain; it always uses the GNU cross toolchain (see [2.5. ax8860 target](#build-ax8860)). All other hosts (`x86`, `arm64`, `riscv64`, `loongarch64`, including `host=all`) use `AXCL_TOOLCHAIN_ROOT` (`/usr/local/axcl-toolchain/<rev>` when unset or empty); if the directory does not exist, or `VERSION` does not match the `rev` in `manifest.lock`, `make` stops at configure time and points to `build/toolchain/README.md`. `host=all` does not include `ax8860`.
- The prebuilt toolchain `axcl-toolchain-<rev>-linux-x64.tar.xz` runs on an `x86_64` build host and requires `glibc >= 2.30` and `libstdc++.so.6 >= GCC 9` on the build host (for example Ubuntu 22.04, Debian 11+, or openEuler 22.03 LTS SP3+).
- Each arch's glibc/libstdc++ floor is fixed by the LLVM toolchain (see [7.1. glibc / libstdc++ matrix](#build-glibc-matrix)) and cannot be overridden by an environment variable or `make` parameter.
```

**GNU cross toolchain (only for `host=ax8860`)**
1. Install arm-gnu-toolchain-13.3.rel1 to the fixed path `/usr/local/arm-gnu-toolchain-13.3.rel1-x86_64-aarch64-none-linux-gnu/`.
2. Verify that `/usr/local/arm-gnu-toolchain-13.3.rel1-x86_64-aarch64-none-linux-gnu/bin/aarch64-none-linux-gnu-gcc` is executable.
3. The build always uses this path, so it does not need to be added to `PATH`.

## 2. Build

### 2.1. Usage

```text
Usage: make [target] [host=<host>] [libc=<libc>[,<libc>...]] [debug=yes]

Targets:
  all       (default) configure + build
  install   install to axcl/out/axcl_<os>_<host>[_<libc>]/
  package   generate runtime & GStreamer .deb/.rpm, keep build/out/.../axcl as staging, and copy deliverables to out/.../package/
  package-only           generate runtime & GStreamer packages from existing install tree (requires pac= on Linux)
  package-gstreamer      build/install host/gstreamer and generate standalone GStreamer .deb/.rpm (no pac= required)
  package-gstreamer-only generate standalone GStreamer .deb/.rpm from existing out/.../gstreamer-1.0/ (no pac= required)
  clean     remove the current build & install dir
  scan      static analysis (tscancode)
  help      show this message

Options:
  host=     arm64 | x86 | loongarch64 | riscv64 | ax8860 | all (default: all)
  libc=     gnu                                               (default: see AXCL_HOST_LIBC)
  debug=    yes | no                                          (default: no -> Release)

Examples:
  make clean all install                       # build all linux hosts (matrix: x86 + arm64)
  make host=x86 clean all install package pac=/absolute/path/to/firmware.pac
  make host=arm64 clean all install            # aarch64
  make host=riscv64 clean all install          # riscv64
  make host=loongarch64 clean all install      # loongarch64 (new-world ABI only)
```

### 2.2. Build Options

| Parameter | Values | Default | Description |
| --- | --- | --- | --- |
| `host=` | `arm64`, `x86`, `riscv64`, `loongarch64`, `ax8860`, `all` | `all` | Target host. `x86`, `arm64`, `riscv64`, `loongarch64` use the LLVM/Clang toolchain (`AXCL_TOOLCHAIN_ROOT`). `ax8860` is an aarch64 glibc target built with the fixed GNU cross toolchain and can only be built on its own; see [2.5. ax8860 target](#build-ax8860). `all` enables the multi-host matrix (default `x86 arm64`, which does not include `ax8860`; see `AXCL_ALL_HOSTS`). |
| `libc=` | `gnu` | `gnu` | C library selection. Under `host=all`, this parameter is ignored with a warning, and the libc matrix comes from `AXCL_HOST_LIBC_<arch>` in `build/config.mk`. |
| `debug=` | `yes`, `no` | `no` | `yes` sets `CMAKE_BUILD_TYPE=Debug`; `no` sets `CMAKE_BUILD_TYPE=Release`. |
| `pac=` | PAC file path | None | Required by `package` and `package-only` on Linux; without it, `make` stops immediately. The file must be a non-empty, readable regular file whose name ends with `.pac` (case-sensitive). Relative paths, spaces, and non-ASCII characters are supported; `"`, `\`, `` ` ``, `$`, tabs, and line breaks are not. A symbolic link is resolved to its target, and the target name must also end with `.pac`. |

### 2.3. Advanced Parameters

| Parameter | Purpose | Default | Description |
| --- | --- | --- | --- |
| `AXCL_BUILD_CPU_LIMIT_PERCENT` | Sets the build parallelism as a percentage of online CPU cores. | `80` | Under `host=all`, the budget is split among the build tasks. Keep the default for daily builds; on shared build machines or to reduce load, set it to `50` or lower. |
| `AXCL_ALL_HOSTS` | Host list built by `host=all`. | `x86 arm64` | Pass it on the `make` command line, for example `AXCL_ALL_HOSTS=x86`, or change the default in `build/config.mk`. `ax8860` is not accepted. |
| `AXCL_HOST_LIBC_<arch>` | libc build matrix for one arch under `host=all`, for example `AXCL_HOST_LIBC_x64` or `AXCL_HOST_LIBC_aarch64`. | `gnu` | To change the matrix, modify `build/config.mk`; do not override it through an environment variable or a `make` parameter. |
| `AXCL_TOOLCHAIN_ROOT` | LLVM toolchain + sysroot root directory (used by `x86`, `arm64`, `riscv64`, `loongarch64`; not needed for `host=ax8860`). | `/usr/local/axcl-toolchain/<rev>` (`<rev>` from `build/toolchain/manifest.lock`) | The default applies when unset or empty. If the directory does not exist, or `VERSION` does not match the `rev` in `build/toolchain/manifest.lock`, `make` stops at configure time and points to `build/toolchain/README.md`. |
| `AXCL_GLIBC_VERSION` | Target sysroot glibc version, fixed per architecture by the LLVM toolchain (`2.31` for `x86_64`/`aarch64`/`riscv64`, `2.36` for `loongarch64`). | Fixed per arch by `build/projects/axcl_linux_<arch>.mk` | Determined by `build/toolchain/manifest.lock` and the matching `build/cmake/toolchains/<triple>-llvm.cmake`; cannot be overridden by an environment variable or a `make` parameter. It applies only to `libc=gnu` and does not apply to `host=ax8860`. Packaging (`build/cmake/cpack/CMakeLists.txt`) reads this value to generate the deb/rpm glibc floor; see [glibc / libstdc++ matrix](#build-glibc-matrix). |
| `AXCL_PACKAGE_OUTPUT_DIR` | Overrides the final copy directory for `.deb` and `.rpm` files. | `out/axcl_linux_<host>_<libc>/package/` | Use an absolute path; a relative path is resolved against `build/`. Useful as a unified output directory for CI or release archiving. |

Generic format:

```bash
make host=<host> <param>=<value> clean all install
```

Typical examples:

```bash
# Limit this build to about 50% of online CPUs
make host=x86 AXCL_BUILD_CPU_LIMIT_PERCENT=50 clean all install

# Specify the package output directory
make host=x86 AXCL_PACKAGE_OUTPUT_DIR=/tmp/axcl-package clean all install package pac=/absolute/path/to/firmware.pac
```

```{note}
Under `host=all`, the `libc=` parameter is ignored. The host matrix is controlled by `AXCL_ALL_HOSTS`, and the libc matrix by `AXCL_HOST_LIBC_<arch>` in `build/config.mk`.
```

### 2.4. Examples

```bash
# Build all linux hosts (matrix, default x86 + arm64)
make clean all install

# Build and package x86 only with the default libc
make host=x86 clean all install package pac=/absolute/path/to/firmware.pac

# Build and package riscv64 / loongarch64 only
make host=riscv64 clean all install package pac=/absolute/path/to/firmware.pac
make host=loongarch64 clean all install package pac=/absolute/path/to/firmware.pac

# Build and package ax8860 (GNU cross toolchain, no AXCL_TOOLCHAIN_ROOT)
make host=ax8860 clean all install package pac=/absolute/path/to/firmware.pac
```

<a id="build-ax8860"></a>

### 2.5. ax8860 Target

`host=ax8860` always uses the following GNU cross toolchain:

```text
/usr/local/arm-gnu-toolchain-13.3.rel1-x86_64-aarch64-none-linux-gnu/bin/aarch64-none-linux-gnu-
```

`make host=ax8860` does not require `AXCL_TOOLCHAIN_ROOT`. `ax8860` is not part of the `host=all` matrix and must be built on its own.

For release images, the SDK builds this target for you: when you build a Debian rootfs and pack the image in the SDK `build/` directory, for example with `make p=AX8860_emmc ROOTFS_FLAVOR=debian all install axp` (`AX8860_emmc_multi`, `AX8860_ssd`, and `AX8860_ssd_m2` are also supported), it builds the AXCL kernel modules and the `host=ax8860` user space, and bundles them with the system configuration into the image. You only flash the AXP and do not need to install the `axhelix-ax8860` package. Use `make host=ax8860` for standalone development builds and debugging.

### 2.6. Clean and Rebuild

- `make clean`: removes the build and install directories for the current host/libc; with `host=all`, for every host/libc in the matrix.
- If the configuration is inconsistent or the CMake cache is stale, run `rm -rf build/out` in the AXCL root directory to force a full rebuild.

### 2.7. GStreamer Integration

Running `make host=<host> all install` in `axcl/build` (or running `make -C build build/axcl` from the SDK root) automatically builds and installs the **AXCL** flavor of upstream GStreamer, AXCL `gst-axera`, and the Linux `sample` to `out/axcl_<os>_<host>_<libc>/gstreamer-1.0/` after AXCL core and FFmpeg are installed. It reuses AXCL's `host`, `libc`, `debug`, toolchain, and parallelism budget, and **does not build or touch the native outputs in `third-party/gstreamer/out/`**.

```{note}
For `host=x86`, `arm64`, `riscv64`, and `loongarch64`, GStreamer is built with the same LLVM/Clang toolchain and sysroot as AXCL, so its glibc / libstdc++ floor is the same as AXCL itself. `host=ax8860` uses the GNU cross toolchain. GStreamer is not supported on Windows (same as FFmpeg).
```

- In the full SDK, `axcl/3rdparty/gstreamer` and the sibling `third-party/gstreamer` directory build independently (linked by a relative symlink in the development tree and unpacked as standalone directories in release archives); the integrated AXCL build and standalone `third-party/gstreamer` build do not interfere with each other.
- AXCL intermediate build files are under `build/out/axcl_<os>_<host>_<libc>/gstreamer/`; installed outputs are under `out/axcl_<os>_<host>_<libc>/gstreamer-1.0/`, where `gstreamer/` holds upstream GStreamer 1.28 and its dependencies and `gst-axera/` holds the AXCL libraries and plugins. Each prefix keeps the standard install layout (`lib/`, `lib/gstreamer-1.0/`, and so on). Linux builds also compile the AXCL sample automatically and install the executables to `sample/`.
- For Linux release packaging, `gstreamer-1.0/` is **not** shipped inside the AXCL runtime package (`axhelix` / `axhelix-ax8860`). Instead it is packaged as a standalone package (`axhelix-gstreamer` / `axhelix-gstreamer-ax8860`, versioned from `3rdparty/gstreamer/gst-axera/meson.build`) that depends on the matching AXCL runtime package (`>= <AXCL_VERSION>`) and installs built artifacts, `gst-axera` source code, and an opt-in environment script under `/usr/local/axhelix/gstreamer-1.0/`. In SDK Debian images with preinstalled AXCL (`AXCL_HOST_ROOTFS=yes`), upstream GStreamer is installed under `/usr/local/gstreamer-1.0/gstreamer/`, AXCL `gst-axera` libraries and plugins under `/usr/local/gstreamer-1.0/gst-axera-axcl/`, and selected samples under `/usr/local/axhelix/bin/gstreamer/`.
- Device-side NATIVE SDK GStreamer outputs must be built and packaged with the SDK `make -C build build/gstreamer` (or `make -C third-party/gstreamer host=ax8860 all`); they go to `third-party/gstreamer/out/linux_ax8860_gnu/{gstreamer,gst-axera,sample}/` and do not touch `axcl/out/`. In `third-party/gstreamer`, `make host=<host> gstreamer` builds only upstream GStreamer (without `gst-axera` and `sample`); running `make gst-axera-axcl` or `make axcl` directly is rejected.
- **FFmpeg linkage**: `gst-libav` links the FFmpeg produced by AXCL in **both the AXCL and NATIVE SDK builds**. To prepare FFmpeg for other builds first, run `make -C axcl/build host=<host> all install` from the SDK root (not `cd axcl && make ...`).
- Running `clean` removes only the AXCL outputs of the current host/libc and does not affect NATIVE SDK outputs generated separately in `third-party/gstreamer`.
- Switching Debug/Release, toolchain, or install prefix invalidates the GStreamer build stamp, so mismatched outputs are not reused.

At run time both prefixes must be loaded. After installing a standalone `axhelix-gstreamer*` package, run `source /usr/local/axhelix/gstreamer-1.0/env.sh` to load the environment on demand (it is intentionally not written into `/etc/profile.d` or `/etc/ld.so.conf.d`, so the bundled GLib/libffi/PCRE2 libraries do not interfere with host system libraries). For local source build outputs, point `AXCL_PREFIX` at the corresponding `out/axcl_<os>_<host>_<libc>/`:

```bash
AXCL_PREFIX=/path/to/axcl/out/axcl_linux_x64_gnu
GST_UPSTREAM=$AXCL_PREFIX/gstreamer-1.0/gstreamer
GST_AXERA=$AXCL_PREFIX/gstreamer-1.0/gst-axera
export LD_LIBRARY_PATH="$GST_UPSTREAM/lib:$GST_AXERA/lib:$AXCL_PREFIX/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export GST_PLUGIN_SYSTEM_PATH_1_0="$GST_UPSTREAM/lib/gstreamer-1.0:$GST_AXERA/lib/gstreamer-1.0"
export GST_PLUGIN_SCANNER_1_0="$GST_UPSTREAM/libexec/gstreamer-1.0/gst-plugin-scanner"
"$GST_UPSTREAM/bin/gst-inspect-1.0" --version
```

## 3. Package Generation

```bash
# Build, install, and package the current all-host matrix (runtime + standalone GStreamer DEB/RPM)
make host=all clean all install package pac=/absolute/path/to/firmware.pac

# Build, install, and package x86 only (outputs both axhelix and axhelix-gstreamer DEB/RPM)
make host=x86 clean all install package pac=/absolute/path/to/firmware.pac

# Build and package standalone GStreamer only (no pac= required)
# Prerequisite: AXCL Runtime for the same host is already installed in out/axcl_linux_<host>_<libc>/
# (for example via `make host=x86 host.install` or `make host=x86 all install`;
#  if gst-libav is needed, also install matching FFmpeg via `make host=x86 host/ffmpeg.install`)
make host=x86 host.install
make host=x86 host/ffmpeg.install        # optional: required to build gst-libav
make host=x86 package-gstreamer
make host=x86 package-gstreamer-only     # package directly from an existing out/.../gstreamer-1.0/
```

```{note}
`package-gstreamer` runs only `host/gstreamer.install` and `package-gstreamer-only`; it does not build or install AXCL Runtime or FFmpeg. From a clean build tree, you must first install the AXCL Runtime outputs for the **same `host`** into `out/axcl_linux_<host>_<libc>/` (providing `axcl_rt.pc` and related pkg-config files via `make host=<host> host.install` or a full `make host=<host> all install`; for `host=all`, run `make host=all all install` first). If `gst-libav` is needed, you must also install the matching FFmpeg outputs (`make host=<host> host/ffmpeg.install` or full `all install`); otherwise `gst-libav` is skipped.
```

Each AXCL runtime Linux DEB/RPM contains exactly one PAC, installed as `/lib/firmware/axcl/ax8860_card.pac` regardless of the input file name. The PAC goes only into the packages; `all` and `install` do not copy it into `out/`. The standalone GStreamer packages (`axhelix-gstreamer*`) carry neither a PAC nor driver sources, so packaging them does not require `pac=`; they package built artifacts (`gstreamer/`, `gst-axera/`, `sample/`), `gst-axera` source code (`src/gst-axera/`), and an opt-in environment script (`/usr/local/axhelix/gstreamer-1.0/env.sh`), and declare a minimum dependency on the matching runtime package (`Depends` / `Requires` `>= <AXCL_VERSION>`).

Package output directory:
- Default: `out/axcl_linux_<host>_<libc>/package/`
- Override: set `AXCL_PACKAGE_OUTPUT_DIR=/absolute/path/to/output` to copy the final `.deb` and `.rpm` files to another directory.
- Collection script: `scripts/package/package_collect.sh -i <input_dir> -o <output_dir>` places runtime packages, standalone GStreamer packages (`axhelix-gstreamer*`), and Windows/Python artifacts directly in `<output_dir>/`.

The package name depends on the build target. The AXCL runtime version and release come from `AXCL_VERSION` and `AXCL_PACKAGE_RELEASE` in `build/version.mk` (for example `2.0.0` and `1`), while the `axhelix-gstreamer*` version comes from `3rdparty/gstreamer/gst-axera/meson.build` and its release comes from `AXCL_GSTREAMER_PACKAGE_RELEASE` in `build/version.mk` (for example `1.28.6` and `1`), and file names follow the Debian / RPM conventions:

| Build target | Component | Package | DEB example | RPM example |
| ---- | ---- | ---- | ---- | ---- |
| `host=x86` / `arm64` / `riscv64` / `loongarch64`, `libc=gnu` | AXCL Runtime | `axhelix` | `axhelix_2.0.0-1_amd64.deb` | `axhelix-2.0.0-1.x86_64.rpm` |
| `host=x86` / `arm64` / `riscv64` / `loongarch64`, `libc=gnu` | GStreamer | `axhelix-gstreamer` | `axhelix-gstreamer_1.28.6-1_amd64.deb` | `axhelix-gstreamer-1.28.6-1.x86_64.rpm` |
| `host=ax8860` | AXCL Runtime | `axhelix-ax8860` | `axhelix-ax8860_2.0.0-1_arm64.deb` | `axhelix-ax8860-2.0.0-1.aarch64.rpm` |
| `host=ax8860` | GStreamer | `axhelix-gstreamer-ax8860` | `axhelix-gstreamer-ax8860_1.28.6-1_arm64.deb` | `axhelix-gstreamer-ax8860-1.28.6-1.aarch64.rpm` |

`axhelix` and `axhelix-ax8860` conflict with each other (and likewise `axhelix-gstreamer` conflicts with `axhelix-gstreamer-ax8860`), so only one variant can be installed on a host. At install time, `axhelix-ax8860` installs only on a kernel with `CONFIG_AXERA_LOCAL_DEVICE=y`, and `axhelix` only on a kernel without it; otherwise installation fails and names the package to use.

Runtime packages declare a minimum runtime dependency that follows the toolchain (AXCL carries no C++ runtime of its own, so every Host artifact dynamically links the system `libstdc++.so.6` and `libgcc_s.so.1`). GStreamer packages depend on the matching runtime package (`>= <AXCL_VERSION>`, which brings in the C++ runtime floor) plus the same glibc floor:

| Build target | Component | DEB `Depends` (runtime packages also include `kmod, gcc, make`) | RPM `Requires` (runtime packages also include `kmod, gcc, make`) |
| ---- | ---- | ---- | ---- |
| `host=x86` / `arm64` / `riscv64`, `libc=gnu` | AXCL Runtime (`axhelix`) | `libc6 (>= 2.31), libstdc++6 (>= 10), libgcc-s1 (>= 10)` | `glibc >= 2.31, libstdc++ >= 10, libgcc >= 10` |
| `host=loongarch64`, `libc=gnu` | AXCL Runtime (`axhelix`) | `libc6 (>= 2.36), libstdc++6 (>= 12), libgcc-s1 (>= 12)` | `glibc >= 2.36, libstdc++ >= 12, libgcc >= 12` |
| `host=ax8860` | AXCL Runtime (`axhelix-ax8860`) | `libc6 (>= 2.38)` | `glibc >= 2.38` |
| `host=x86` / `arm64` / `riscv64`, `libc=gnu` | GStreamer (`axhelix-gstreamer`) | `axhelix (>= <AXCL_VERSION>), libc6 (>= 2.31)` | `axhelix >= <AXCL_VERSION>, glibc >= 2.31` |
| `host=loongarch64`, `libc=gnu` | GStreamer (`axhelix-gstreamer`) | `axhelix (>= <AXCL_VERSION>), libc6 (>= 2.36)` | `axhelix >= <AXCL_VERSION>, glibc >= 2.36` |
| `host=ax8860` | GStreamer (`axhelix-gstreamer-ax8860`) | `axhelix-ax8860 (>= <AXCL_VERSION>), libc6 (>= 2.38)` | `axhelix-ax8860 >= <AXCL_VERSION>, glibc >= 2.38` |

## 4. Output Directory

```text
out/axcl_linux_<host>_<libc>/
├── bin/          # Executables
├── data/         # Sample and test data (images, video)
├── etc/          # Configuration
├── gstreamer-1.0/ # AXCL GStreamer 1.28 payload (gstreamer/, gst-axera/, sample/)
├── lib/          # AXCL runtime libraries, CMake package (cmake/axcl) and pkg-config files (pkgconfig)
├── include/      # Public headers
├── package/      # .deb/.rpm files (when AXCL_PACKAGE_OUTPUT_DIR is not set)
├── test/         # gtest test programs
└── unstripped/   # Pre-strip debug files used to generate Breakpad symbols
```

Path notes:
- `host=arm64` maps to `out/axcl_linux_aarch64_<libc>/`.
- `host=x86` maps to `out/axcl_linux_x64_<libc>/`.
- `host=ax8860` maps to `out/axcl_linux_ax8860_gnu/`.

<a id="minidump-symbols"></a>

## 5. Minidump

AXCL uses Breakpad to support minidump generation. When a process crashes abnormally, Breakpad can generate a lightweight minidump file that records crash-site information such as threads, registers, and loaded modules for later debugging.

```{note}
Current limitation: upstream Breakpad does not support the loongarch64 CPU context, so `host=loongarch64` builds without minidump crash reporting (no `axcl::minidump` target is provided and `AXCL_HAVE_MINIDUMP` is not defined). The other Linux targets (`x86`, `arm64`, `riscv64`, `ax8860`) are unaffected.
```

A minidump does not contain full debug symbols. AXCL release/install outputs are usually stripped, so debug information such as function names, source files, and line numbers must be preserved separately and converted to Breakpad symbols. To analyze a minidump, prepare:

- The minidump file generated at the crash site;
- Breakpad symbols that match the crashed binaries;
- The `minidump_stackwalk` analysis tool.

AXCL provides `scripts/minidump/collect_symbols.sh` to collect host/device Breakpad symbols and generate archives.

Before running the script, complete the corresponding build and install. `make install` installs stripped `bin`, `lib`, and `test` outputs, and keeps debug files under `unstripped/**/*.debug`. The script scans the `.debug` files, runs `dump_syms` to generate `symbols/**`, and then creates an archive. `dump_syms` and `minidump_stackwalk` are built under `build/out/`, so do not delete `build/out` before collecting; if `dump_syms` is missing, the script prints a warning and skips symbol generation.

```bash
# Collect host symbols only
./scripts/minidump/collect_symbols.sh host --output=/tmp/axcl-minidump-symbols

# Collect device symbols only
./scripts/minidump/collect_symbols.sh device --output=/tmp/axcl-minidump-symbols

# Collect both host and device symbols
./scripts/minidump/collect_symbols.sh all --output=/tmp/axcl-minidump-symbols
```

Common parameters:

| Parameter | Description |
| --- | --- |
| `host`, `device`, `all` | Collection mode. The default is `all`. |
| `--output=<dir>` | Required. Output directory for symbols and archives. Use a dedicated empty directory. |
| `--axcl-dir=<dir>` | AXCL root directory. By default, it is auto-detected from the script path. |
| `--manifest-dir=<dir>` | SDK root directory (defaults to `<axcl-dir>/..`). |

Archive names:

| Mode | Output file |
| --- | --- |
| `host` | `axcl-host-minidump-symbols.tar.gz` |
| `device` | `axcl-device-minidump-symbols.tar.gz` |
| `all` | `axcl-all-minidump-symbols.tar.gz` |

Inside the archive, original variant directory names are preserved (after creating the archive, the script removes the temporary `host/` and `device/` directories under `<output_dir>`, leaving only the `.tar.gz` archive):

```text
host/axcl_linux_x64_gnu/symbols/
host/axcl_linux_x64_gnu/unstripped/lib/
host/axcl_linux_x64_gnu/tools/minidump_stackwalk
host/axcl_linux_x64_gnu/tools/dump_syms
device/arm64_glibc/symbols/
```

Notes:
- Use a dedicated directory for `--output`. The script cleans existing output directories only when the `.axcl-symbols-output` marker is present.
- Host symbols come from `axcl/out/axcl_linux_*`.
- Device symbols come from `<manifest-dir>/msp/out/arm64_glibc` (generated after the SDK `msp` build).

## 6. FAQ

1.
   [Q] Build fails after switching options?<br>
   [A] This is usually caused by stale CMake cache. Run `rm -rf build/out` first, then build again.
2.
   [Q] How do I check or change the default glibc version for a host?<br>
   [A] Each host's glibc/libstdc++ floor is fixed by the sysroot configuration in `build/toolchain/manifest.lock`; see [glibc / libstdc++ matrix](#build-glibc-matrix). Changing it is not recommended; if you really need to, upgrade the sysroot under `AXCL_TOOLCHAIN_ROOT` and re-assess the ABI impact (see `build/toolchain/README.md`).
3.
   [Q] How do I add a new libc?<br>
   [A]
    - Add the new libc name to `AXCL_SUPPORTED_LIBCS` in `build/config.mk`.
    - Add `build/cmake/toolchains/<arch>-linux-<new-libc>-llvm.cmake` (for example `x86_64` or `aarch64`) for each host that should support it, and select it in the matching `build/projects/axcl_linux_<arch>.mk`.
    - If it should be part of the default matrix, update the corresponding `AXCL_HOST_LIBC_<arch>` default.
4.
   [Q] How do I clean up leftovers after a failed DEB installation?<br>
   [A] A failed DEB installation attempts to roll back, but side effects created during `postinst`, such as logs, CMake wrappers, DKMS state, or kernel modules, may remain if a script is interrupted, a downgrade succeeds, or the package manager stays in a half-configured state.

    Run the following script as root to clean up these leftovers (defaults to `axhelix`; pass `axhelix-ax8860` as the first argument to clean that package):

    ```bash
    #!/usr/bin/env bash
    set -euo pipefail

    if [[ ${EUID} -ne 0 ]]; then
       echo "Please run as root" >&2
       exit 1
    fi

    PKG_NAME="${1:-axhelix}"
    KERNEL_RELEASE="$(uname -r)"
    MARKER="# Managed by ${PKG_NAME} package"

    remove_managed_cmake_wrapper_dir() {
       local wrapper_dir="$1"

       [[ -d "$wrapper_dir" ]] || return 0

       for wrapper_file in \
          "$wrapper_dir/axclConfig.cmake" \
          "$wrapper_dir/axclConfigVersion.cmake"
       do
          if [[ -f "$wrapper_file" ]] && grep -Fq "$MARKER" "$wrapper_file" 2>/dev/null; then
             rm -f "$wrapper_file"
          fi
       done

       rmdir "$wrapper_dir" >/dev/null 2>&1 || true
    }

    dpkg --configure -a || true
    apt remove --purge -y "$PKG_NAME" || true

    for src_dir in /usr/src/${PKG_NAME}-*; do
       [[ -d "$src_dir" ]] || continue
       version="${src_dir#/usr/src/${PKG_NAME}-}"
       if command -v dkms >/dev/null 2>&1; then
          dkms remove -m "$PKG_NAME" -v "$version" --all >/dev/null 2>&1 || true
       fi
       rm -rf "$src_dir"
    done

    rm -rf \
       "/var/log/${PKG_NAME}" \
       "/var/lib/${PKG_NAME}" \
       "/lib/modules/${KERNEL_RELEASE}/extra/${PKG_NAME}"

    # Admin-owned overrides under /etc/modules-load.d/ and /etc/modprobe.d/ are left untouched
    rm -f \
       "/etc/profile.d/${PKG_NAME}.sh" \
       "/etc/ld.so.conf.d/${PKG_NAME}.conf" \
       "/usr/lib/modules-load.d/${PKG_NAME}.conf" \
       "/lib/modprobe.d/${PKG_NAME}.conf" \
       "/usr/lib/dracut/dracut.conf.d/${PKG_NAME}.conf" \
       "/lib/udev/rules.d/90-axera-pcie-vnet.rules" \
       "/run/modprobe.d/${PKG_NAME}-reboot-hold.conf" \
       "/lib/firmware/axcl/ax8860_card.pac" \
       /lib/modules/."${PKG_NAME}"-native-*

    remove_managed_cmake_wrapper_dir "/usr/lib/cmake/axcl"
    remove_managed_cmake_wrapper_dir "/usr/lib64/cmake/axcl"

    if command -v ldconfig >/dev/null 2>&1; then
       ldconfig || true
    fi

    if command -v depmod >/dev/null 2>&1; then
       depmod -a "$KERNEL_RELEASE" || true
    fi
    ```
5.
   [Q] Why does `apt install ./axhelix_2.0.0-1_amd64.deb` show an `_apt` sandbox fallback message?<br>
   [A] This happens when the `_apt` user cannot traverse the local `.deb` path, for example when the home directory permission is `750`. Copy the package to a path that `_apt` can access, such as `/tmp/`, and install it from there. For example: `cp ~/Desktop/axhelix_2.0.0-1_amd64.deb /tmp/ && sudo apt install /tmp/axhelix_2.0.0-1_amd64.deb`.

## 7. Appendix

<a id="build-glibc-matrix"></a>

### 7.1. glibc / libstdc++ / dynamic linker matrix

`AXCL_GLIBC_VERSION` is the declared glibc floor in the deb/rpm. "Symbol version ceiling" is the highest `GLIBC_*`/`GLIBCXX_*`/`CXXABI_*`/`GCC_*` symbol version that built artifacts are allowed to reference (for example, Ubuntu 20.04 focal provides `libc.so.6` 2.31, while built artifacts are capped at `GLIBC_2.30`), enforced by `scripts/check_host_abi.sh`.

| host | sysroot | glibc floor (declared) | symbol version ceiling (GLIBC / GLIBCXX / CXXABI / GCC) | libstdc++ floor | `.interp` |
| --- | --- | --- | --- | --- | --- |
| x86 | Ubuntu 20.04 focal | 2.31 | 2.30 / 3.4.28 / 1.3.12 / 7.0.0 | GCC 10 | `/lib64/ld-linux-x86-64.so.2` |
| arm64 | Ubuntu 20.04 focal | 2.31 | 2.30 / 3.4.28 / 1.3.12 / 7.0.0 | GCC 10 | `/lib/ld-linux-aarch64.so.1` |
| riscv64 | Ubuntu 20.04 focal | 2.31 | 2.30 / 3.4.28 / 1.3.12 / 7.0.0 | GCC 10 | `/lib/ld-linux-riscv64-lp64d.so.1` |
| loongarch64 (new-world ABI only) | Debian ports 2023-07 snapshot, glibc 2.36 + GCC 12.2 | 2.36 | 2.36 / 3.4.30 / 1.3.13 / 7.0.0 | GCC 12 | `/lib64/ld-linux-loongarch-lp64d.so.1` |
| ax8860 | arm-gnu-toolchain-13.3 (GCC 13.3, separate from the LLVM sysroot matrix) | 2.38 | — | — | `/lib/ld-linux-aarch64.so.1` |

```{note}
loongarch64 always builds with `-march=loongarch64` (LSX/LASX disabled), with `e_flags` `0x43` (DOUBLE-FLOAT, OBJ-v1). Only the upstream "new world" ABI is supported; old-world LoongArch systems are not.
```

### 7.2. Toolchain File Index

This table lists the officially supported Linux toolchain files. Every host except `ax8860` uses the LLVM toolchain (shared configuration lives in `build/cmake/toolchains/llvm/llvm-toolchain.cmake`; per-arch entry files live under `build/cmake/toolchains/` and read the triple, sysroot, and cflags from `build/toolchain/manifest.lock`). Windows toolchains and other non-default toolchain files are not listed.

| host × libc | Toolchain file under `build/cmake/toolchains/` |
| --- | --- |
| x86 / gnu | `x86_64-linux-gnu-llvm.cmake` |
| arm64 / gnu | `aarch64-linux-gnu-llvm.cmake` |
| riscv64 / gnu | `riscv64-linux-gnu-llvm.cmake` |
| loongarch64 / gnu | `loongarch64-linux-gnu-llvm.cmake` |
| ax8860 / gnu | `ax8860-linux-gnu-gcc.cmake` (GNU cross toolchain, no `AXCL_TOOLCHAIN_ROOT`) |

## 8. Building C/C++ Applications with AXCL

After installing the AXCL runtime package, public headers, shared libraries, CMake package files, and pkg-config files are located under `/usr/local/axhelix` by default (or `out/axcl_linux_<host>_gnu/` for a local source build). When building your own applications against AXCL, **you do not need the LLVM toolchain used to build AXCL itself**; compile directly with the target host's system `g++` or `clang++`.

### 8.1. CMake Integration (Recommended)

AXCL installs `axclConfig.cmake` under `<prefix>/lib/cmake/axcl` (the DEB/RPM packages also register wrapper files in the system CMake search path):

```cmake
cmake_minimum_required(VERSION 3.16)
project(my_axcl_app LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 17)

# For a local source install tree, pass -DCMAKE_PREFIX_PATH=<axcl_out_dir>
find_package(axcl REQUIRED)

add_executable(my_axcl_app main.cpp)
# ${axcl_LIBS} contains the default AXCL targets (includes axcl::minidump on non-loongarch64; excludes opt-in axcl::ccl and axcl::shmem)
target_link_libraries(my_axcl_app PRIVATE ${axcl_LIBS})

# Link axcl::ccl or axcl::shmem explicitly if you use collective communications (AXCCL) or symmetric shared memory (AXSHMEM)
# target_link_libraries(my_axcl_app PRIVATE axcl::ccl)
# target_link_libraries(my_axcl_app PRIVATE axcl::shmem)

# Guard minidump usage: loongarch64 does not provide axcl::minidump
# If linking individual targets (e.g. axcl::rt) instead of ${axcl_LIBS}, link axcl::minidump here as well
if(TARGET axcl::minidump)
    target_compile_definitions(my_axcl_app PRIVATE AXCL_HAVE_MINIDUMP)
    target_link_libraries(my_axcl_app PRIVATE axcl::minidump)
endif()
```

### 8.2. pkg-config Integration

```bash
export PKG_CONFIG_PATH=/usr/local/axhelix/lib/pkgconfig:${PKG_CONFIG_PATH:-}
g++ -std=c++17 main.cpp $(pkg-config --cflags --libs axcl) -o my_axcl_app
```

```{note}
The aggregate `axcl.pc` file does not include `libaxccl`, `libaxshmem`, or `libaxcl_minidump`. To link `libaxccl` or `libaxshmem`, also pass `axccl` or `axshmem` to `pkg-config` (or link `-laxccl` / `-laxshmem` directly); `libaxcl_minidump` (non-`loongarch64` only) has no standalone `.pc` file and should be linked directly with `-laxcl_minidump`.
```

### 8.3. C++ Runtime and ABI Compatibility Requirements

AXCL does not bundle a private C++ runtime: all Host shared libraries dynamically link the target system's `libstdc++.so.6` and `libgcc_s.so.1`. To prevent conflicting C++ runtimes inside the same process, any host application that links or `dlopen`s AXCL must follow these rules:

- **Dynamically link the system `libstdc++.so.6`**: Build the host program with the system `g++` or `clang++ -stdlib=libstdc++` so the host executable and AXCL share a single `libstdc++` / `libgcc_s` runtime and exception unwinder.
- **Do not mix incompatible or statically embedded C++ runtimes**: Do not build host executables or plugins that load AXCL with `-static-libstdc++`, `zig c++`, or `-stdlib=libc++` (especially statically linked `libc++` / `libc++abi` exporting strong symbols); doing so can cause `SIGSEGV` or `SIGABRT` during C++ exception unwinding or `std::bad_alloc`.
- **Process-wide hooks**: If the host process replaces global `operator new` / `operator delete` or installs `std::set_terminate` / `std::set_new_handler`, those replacements also apply to AXCL libraries loaded in the same process.
