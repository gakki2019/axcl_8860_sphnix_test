# Host

This page lists the Host operating systems, architectures, and kernel versions currently supported by AXCL. AXCL carries no C++ runtime of its own: all Host libraries and binaries dynamically link the target system's own `libstdc++.so.6` and `libgcc_s.so.1`, so the target system must meet the glibc / libstdc++ floor for its architecture below.

| Architecture | Operating system / rootfs | Supported kernel version | Prerequisite (glibc / libstdc++ / libgcc_s) |
|---|---|---|---|
| x86_64 | openEuler 22.03 LTS SP3+, Ubuntu 22.04+, Debian 12+ | 5.15+ | glibc >= 2.31 (`GLIBC_2.30`), `libstdc++.so.6` >= GCC 10 (`GLIBCXX_3.4.28`, `CXXABI_1.3.12`), `libgcc_s.so.1` (`GCC_7.0.0`) |
| aarch64 | Debian 12+ (including Debian 13); and any bare Linux rootfs meeting the prerequisite | 5.15+ | Same as above |
| riscv64 | Any distribution or bare rootfs meeting the prerequisite, for example Ubuntu 20.04+, Debian 13+, openEuler 24.03+ | No fixed minimum (must meet kernel header and runtime floors) | glibc >= 2.31 (`GLIBC_2.30`), `libstdc++.so.6` >= GCC 10 (`GLIBCXX_3.4.28`, `CXXABI_1.3.12`), `libgcc_s.so.1` (`GCC_7.0.0`) |
| loongarch64 (upstream "new world" ABI only) | New-world distributions such as openEuler 24.03 LTS (SP1-SP4), Anolis OS 23, OpenCloudOS 9, Loongnix Server 23 / Loongnix 25, deepin 23/25, openKylin 2.0+, Debian loong64 | >= 5.19 | glibc >= 2.36 (`GLIBC_2.36`), `libstdc++.so.6` >= GCC 12 (`GLIBCXX_3.4.30`, `CXXABI_1.3.13`), `libgcc_s.so.1` (`GCC_7.0.0`); **old-world systems are not supported** (e.g. Kylin V10, UOS 20, Loongnix 20) |

## Prerequisites for a bare Linux rootfs

When there is no off-the-shelf distribution and only a bare rootfs is run (for example a buildroot image, similar to the AX8860's own rootfs), you must confirm the target rootfs provides:

- the dynamic linker (`PT_INTERP`) for its architecture (`/lib64/ld-linux-x86-64.so.2` for x86_64, `/lib/ld-linux-aarch64.so.1` for aarch64, `/lib/ld-linux-riscv64-lp64d.so.1` for riscv64, `/lib64/ld-linux-loongarch-lp64d.so.1` for loongarch64);
- a `glibc` (`libc.so.6`) version and exported `GLIBC_*` symbol version nodes at or above the floor for its architecture in the table above;
- a `libstdc++.so.6` built from a GCC version at or above the floor for its architecture, exporting the required `GLIBCXX_*` and `CXXABI_*` symbol version nodes;
- `libgcc_s.so.1` exporting `GCC_7.0.0`.

Enabling C++ support in a toolchain such as buildroot (i.e. enabling libstdc++) is sufficient.

### Self-check

#### 1. Offline check against a mounted or extracted rootfs (recommended)

When inspecting an offline rootfs directory `<rootfs-dir>` mounted or extracted on a build host, use the script from the AXCL source tree (`<arch>` is `x86_64` / `aarch64` / `riscv64` / `loongarch64`; aliases `x86` / `x64` / `arm64` / `loong64` are also accepted):

```bash
scripts/check_host_abi.sh --rootfs <rootfs-dir> <arch>
```

The script resolves both absolute and relative symbolic links inside `<rootfs-dir>`, checks the architecture's dynamic linker, and verifies that `libc.so.6`, `libstdc++.so.6`, and `libgcc_s.so.1` export the exact required version nodes (`GLIBC_*`, `GLIBCXX_*`, `CXXABI_*`, `GCC_*`).

```{warning}
Do **not** run `find <rootfs-dir>/...` on a build host against an un-chrooted `<rootfs-dir>` and pass the results directly to `strings` or `readelf`: absolute symbolic links inside the offline rootfs (for example `lib64/libc.so.6 -> /lib/x86_64-linux-gnu/libc.so.6`) resolve against the **build host's** libraries and can falsely report an incompatible image as compatible. If the AXCL source tree is unavailable offline, resolve symlinks relative to `<rootfs-dir>` (or inspect inside `chroot <rootfs-dir>`) and verify the dynamic linker as well.
```

#### 2. Manual check directly on the target system

Run the following **only on the target system itself** (running directly on the target rootfs, not against an offline mounted `<rootfs-dir>` directory; compatible with both `/lib*` and Debian/Ubuntu multiarch `/lib/<triple>` layouts):

```bash
# 1) Confirm the architecture's dynamic linker exists (pick the one for your arch)
# x86_64:      /lib64/ld-linux-x86-64.so.2
# aarch64:     /lib/ld-linux-aarch64.so.1
# riscv64:     /lib/ld-linux-riscv64-lp64d.so.1
# loongarch64: /lib64/ld-linux-loongarch-lp64d.so.1
ls -L /lib64/ld-linux-x86-64.so.2

# 2) glibc version and highest exported GLIBC symbol version node (when GNU ldd is installed, you can also run: ldd --version | head -n1)
LIBC=$(find /lib* /usr/lib* -maxdepth 2 -name 'libc.so.6' \( -type f -o -type l \) 2>/dev/null | head -n1)
echo "LIBC=$LIBC"
[ -n "$LIBC" ] && strings -a "$LIBC" | grep -m1 '^GNU C Library'
[ -n "$LIBC" ] && readelf -V "$LIBC" | grep -oE 'Name: GLIBC_[0-9.]+' | sed 's/Name: //' | sort -uV | tail -n1

# 3) Highest GLIBCXX / CXXABI symbol version nodes exported by libstdc++.so.6
LIBSTDCXX=$(find /lib* /usr/lib* -maxdepth 2 -name 'libstdc++.so.6' \( -type f -o -type l \) 2>/dev/null | head -n1)
echo "LIBSTDCXX=$LIBSTDCXX"
[ -n "$LIBSTDCXX" ] && readelf -V "$LIBSTDCXX" | grep -oE 'Name: GLIBCXX_[0-9.]+' | sed 's/Name: //' | sort -uV | tail -n1
[ -n "$LIBSTDCXX" ] && readelf -V "$LIBSTDCXX" | grep -oE 'Name: CXXABI_[0-9.]+' | sed 's/Name: //' | sort -uV | tail -n1

# 4) Whether libgcc_s.so.1 exists and its highest exported GCC symbol version node
LIBGCC=$(find /lib* /usr/lib* -maxdepth 2 -name 'libgcc_s.so.1' \( -type f -o -type l \) 2>/dev/null | head -n1)
echo "LIBGCC=$LIBGCC"
[ -n "$LIBGCC" ] && readelf -V "$LIBGCC" | grep -oE 'Name: GCC_[0-9.]+' | sed 's/Name: //' | sort -uV | tail -n1
```

Compare the output against the dynamic linker and floor for the matching architecture above (you can also replace `| sort -uV | tail -n1` with `| grep -qxF '<required-node>'`, for example `GLIBC_2.30`, `GLIBCXX_3.4.28`, `CXXABI_1.3.12`, `GCC_7.0.0`, to verify the exact required version node is present).

```{note}
When AX8860 acts as a Host (running AXCL Host components on the device itself), it uses the fixed arm-gnu-toolchain-13.3 (glibc 2.38) toolchain, and the bare-rootfs self-check on this page does not apply; see the [User Space Build Guide](../develop/build/usr.md).
```
