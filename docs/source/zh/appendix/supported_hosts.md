# 主控

本页列出 AXCL 当前支持的 Host 操作系统、架构和内核版本。AXCL 不自带 C++ 运行时，所有 Host 侧库与工具均动态链接目标系统自身的 `libstdc++.so.6` 与 `libgcc_s.so.1`，因此目标系统必须满足下表对应架构的 glibc / libstdc++ 下限。

| 架构 | 操作系统 / rootfs | 支持的内核版本 | 前提条件（glibc / libstdc++ / libgcc_s） |
|---|---|---|---|
| x86_64 | openEuler 22.03 LTS SP3+、Ubuntu 22.04+、Debian 12+ | 5.15+ | glibc ≥ 2.31（`GLIBC_2.30`），`libstdc++.so.6` ≥ GCC 10（`GLIBCXX_3.4.28`、`CXXABI_1.3.12`），`libgcc_s.so.1`（`GCC_7.0.0`） |
| aarch64 | Debian 12+（含 Debian 13）；以及满足前提条件的裸 Linux rootfs | 5.15+ | 同上 |
| riscv64 | 满足前提条件的发行版与裸 rootfs，例如 Ubuntu 20.04+、Debian 13+、openEuler 24.03+ | 无特定最低限制（需满足内核头文件与下限要求） | glibc ≥ 2.31（`GLIBC_2.30`），`libstdc++.so.6` ≥ GCC 10（`GLIBCXX_3.4.28`、`CXXABI_1.3.12`），`libgcc_s.so.1`（`GCC_7.0.0`） |
| loongarch64（仅支持“新世界”上游 ABI） | openEuler 24.03 LTS（SP1–SP4）、Anolis OS 23、OpenCloudOS 9、Loongnix Server 23 / Loongnix 25、deepin 23/25、openKylin 2.0+、Debian loong64 等新世界发行版 | ≥ 5.19 | glibc ≥ 2.36（`GLIBC_2.36`），`libstdc++.so.6` ≥ GCC 12（`GLIBCXX_3.4.30`、`CXXABI_1.3.13`），`libgcc_s.so.1`（`GCC_7.0.0`）；**不支持旧世界系统**（如银河麒麟 V10、统信 UOS 20、Loongnix 20） |

## 裸 Linux rootfs 的前提条件

没有现成发行版、只跑裸 rootfs（例如 buildroot 生成的镜像，类似 AX8860 本身的 rootfs）时，必须自行确认目标 rootfs 满足：

- 存在目标架构对应的动态加载器（`PT_INTERP`：x86_64 为 `/lib64/ld-linux-x86-64.so.2`，aarch64 为 `/lib/ld-linux-aarch64.so.1`，riscv64 为 `/lib/ld-linux-riscv64-lp64d.so.1`，loongarch64 为 `/lib64/ld-linux-loongarch-lp64d.so.1`）；
- `glibc`（`libc.so.6`）版本与导出的 `GLIBC_*` 符号版本节点达到上表对应架构的下限；
- `libstdc++.so.6` 对应的 GCC 版本达到上表对应架构的下限，导出的 `GLIBCXX_*`、`CXXABI_*` 符号版本节点满足要求；
- 存在 `libgcc_s.so.1` 且导出 `GCC_7.0.0`。

buildroot 等工具链打开 C++ 支持（启用 libstdc++）即可满足上述条件。

### 自检方法

#### 1. 离线检查已挂载或解包的 rootfs 镜像（推荐）

如果检查的是构建机上挂载或解包的离线 rootfs 目录 `<rootfs-dir>`，请使用 AXCL 源码树中的检查脚本（`<arch>` 可取 `x86_64` / `aarch64` / `riscv64` / `loongarch64`，支持别名 `x86` / `x64` / `arm64` / `loong64`）：

```bash
scripts/check_host_abi.sh --rootfs <rootfs-dir> <arch>
```

该脚本会在 `<rootfs-dir>` 内解析绝对/相对符号链接，并完整校验目标架构的动态加载器以及 `libc.so.6`、`libstdc++.so.6`、`libgcc_s.so.1` 是否导出所需版本节点（`GLIBC_*`、`GLIBCXX_*`、`CXXABI_*`、`GCC_*`）。

```{warning}
不要在构建机上对未 `chroot` 的 `<rootfs-dir>` 直接执行 `find <rootfs-dir>/...` 再把路径交给 `strings` 或 `readelf`：离线 rootfs 中的绝对符号链接（例如 `lib64/libc.so.6 -> /lib/x86_64-linux-gnu/libc.so.6`）会指向**构建机自身**的系统库，导致缺少库或加载器的目标镜像被误判为兼容。如果离线环境没有 AXCL 源码树，请先将符号链接解析限制在 `<rootfs-dir>` 内（或在 `chroot <rootfs-dir>` 中检查），并同时确认动态加载器存在。
```

#### 2. 在目标系统本机手动检查

仅在**目标系统本机**（直接运行在目标 rootfs 上，不要对离线挂载的 `<rootfs-dir>` 目录使用）可执行以下命令（兼容 `/lib*` 及 Debian/Ubuntu multiarch `/lib/<triple>` 布局）：

```bash
# 1) 检查目标架构对应的动态加载器是否存在（按实际架构任选其一）
# x86_64:      /lib64/ld-linux-x86-64.so.2
# aarch64:     /lib/ld-linux-aarch64.so.1
# riscv64:     /lib/ld-linux-riscv64-lp64d.so.1
# loongarch64: /lib64/ld-linux-loongarch-lp64d.so.1
ls -L /lib64/ld-linux-x86-64.so.2

# 2) 检查 glibc 版本及导出的最高 GLIBC 符号版本节点（有 GNU ldd 时也可运行 ldd --version | head -n1）
LIBC=$(find /lib* /usr/lib* -maxdepth 2 -name 'libc.so.6' \( -type f -o -type l \) 2>/dev/null | head -n1)
echo "LIBC=$LIBC"
[ -n "$LIBC" ] && strings -a "$LIBC" | grep -m1 '^GNU C Library'
[ -n "$LIBC" ] && readelf -V "$LIBC" | grep -oE 'Name: GLIBC_[0-9.]+' | sed 's/Name: //' | sort -uV | tail -n1

# 3) 检查 libstdc++.so.6 导出的最高 GLIBCXX / CXXABI 符号版本节点
LIBSTDCXX=$(find /lib* /usr/lib* -maxdepth 2 -name 'libstdc++.so.6' \( -type f -o -type l \) 2>/dev/null | head -n1)
echo "LIBSTDCXX=$LIBSTDCXX"
[ -n "$LIBSTDCXX" ] && readelf -V "$LIBSTDCXX" | grep -oE 'Name: GLIBCXX_[0-9.]+' | sed 's/Name: //' | sort -uV | tail -n1
[ -n "$LIBSTDCXX" ] && readelf -V "$LIBSTDCXX" | grep -oE 'Name: CXXABI_[0-9.]+' | sed 's/Name: //' | sort -uV | tail -n1

# 4) 检查 libgcc_s.so.1 是否存在及其导出的最高 GCC 符号版本节点
LIBGCC=$(find /lib* /usr/lib* -maxdepth 2 -name 'libgcc_s.so.1' \( -type f -o -type l \) 2>/dev/null | head -n1)
echo "LIBGCC=$LIBGCC"
[ -n "$LIBGCC" ] && readelf -V "$LIBGCC" | grep -oE 'Name: GCC_[0-9.]+' | sed 's/Name: //' | sort -uV | tail -n1
```

将上述输出与上表对应架构的动态加载器及版本下限逐项比对即可（也可将末尾的 `| sort -uV | tail -n1` 替换为 `| grep -qxF '<所需节点>'`，例如 `GLIBC_2.30`、`GLIBCXX_3.4.28`、`CXXABI_1.3.12`、`GCC_7.0.0`，以精确核验所需版本节点是否存在）。

```{note}
AX8860 本身作为 Host（在设备本机运行 AXCL Host 组件）时固定使用 arm-gnu-toolchain-13.3（glibc 2.38），本页的裸 rootfs 自检方法不适用于该场景，详见 [用户态构建指南](../develop/build/usr.md)。
```
