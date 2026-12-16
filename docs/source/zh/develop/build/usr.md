# 用户态

本文档描述如何编译 AXCL 主控端用户态组件、示例程序以及生成 deb/rpm 包。
本文路径均以 AXCL 根目录为基准描述，编译入口为 `build/Makefile`，因此 `make` 命令需在 `build/` 目录下执行。

```{note}
以下主控端编译环境以 `Ubuntu 22.04` 为例。
```

## 1. 环境依赖

| 工具  | 版本      | 备注             |
| ----- | --------- | -------------- |
| cmake | >= 3.24   |               |
| make  | >= 4.3    |               |
| ninja | >= 1.13.0 | 默认 generator |
| LLVM/Clang 工具链 + sysroot | 20.1.8 | `x86`、`arm64`、`riscv64`、`loongarch64` 使用，由 `AXCL_TOOLCHAIN_ROOT` 指向（不随源码分发），构建说明见 `build/toolchain/README.md` |
| GNU 交叉工具链 | arm-gnu-toolchain-13.3.rel1 | 仅 `host=ax8860` 使用，固定路径 |
| python3 |         | Host 配置/构建阶段校验版本/变更日志与生成错误码表、GStreamer 构建与打包处理，以及 `package` 时校验 `pac=` 文件 |
| meson | >= 1.4 | GStreamer 1.28.6 构建（其中 `gst-axera` 最低要求 >= 0.62） |
| pkg-config | | GStreamer 依赖解析 |
| autoconf / automake / libtool | | GStreamer 依赖库生成 `configure` |
| nasm | | `x86_64` 主控构建 FFmpeg x86 汇编加速（缺少时自动退化为 `--disable-x86asm`） |
| dpkg-dev |        | 制作 deb 包     |
| gzip  |           | 制作 deb 包时压缩 changelog |
| rpm   |           | 制作 rpm 包     |

### 1.1. 安装

**基础工具**

```bash
sudo apt update
sudo apt install -y cmake make python3 dpkg-dev gzip rpm meson pkg-config autoconf automake libtool nasm
```

```{note}
- `dpkg-dev` 用于提供 deb 包制作相关工具。
- `gzip` 用于在制作 deb 包时压缩 `/usr/share/doc/<pkg>/` 下的 `changelog.Debian.gz` 与 `changelog.gz`。
- `rpm` 用于提供 rpm 包制作相关工具。
- GStreamer 1.28.6 上游模块要求 Meson >= 1.4（`gst-axera` 最低要求 >= 0.62）；若软件源版本较低，请另行安装满足要求的版本，并确保其在 `PATH` 中优先。
- Ubuntu 22.04 软件源中的 `cmake` 版本为 3.22，低于要求的 3.24，使用该版本时 CMake 配置会失败。请从其他渠道安装 CMake 3.24 或更高版本（例如 <https://cmake.org/download/>），并确保其在 `PATH` 中优先。
```

**Ninja**
1. 从 <https://github.com/ninja-build/ninja/releases/> 下载 Ninja。
2. 将 `ninja` 可执行文件放到 `PATH` 可见目录，例如 `/usr/local/bin`。
3. 通过 `ninja --version` 验证安装结果。

**LLVM/Clang 工具链 + sysroot（`host=x86`、`arm64`、`riscv64`、`loongarch64`）**
1. 从 <https://huggingface.co/AXERA-TECH/AXCL/tree/main/AXHELIX/toolchain/3> 下载预构建工具链 `axcl-toolchain-<rev>-linux-x64.tar.xz`（及 `.sha256` 校验文件；也可按 `build/toolchain/README.md` 自行构建），校验后解包到默认位置 `/usr/local/axcl-toolchain/<rev>`（`<rev>` 为 `build/toolchain/manifest.lock` 中的 `rev`，当前为 `3`），或直接使用已生成好的工具链目录（含 `llvm-20.1.8/`、`sysroots/`、`VERSION`）：
   ```bash
   sha256sum -c axcl-toolchain-3-linux-x64.tar.xz.sha256
   sudo install -d -m 0755 /usr/local/axcl-toolchain/3
   sudo tar -xJf axcl-toolchain-3-linux-x64.tar.xz -C /usr/local/axcl-toolchain/3
   ```
2. 工具链在默认位置时无需设置环境变量；放在其他目录时，设置 `AXCL_TOOLCHAIN_ROOT` 指向该目录：
   ```bash
   export AXCL_TOOLCHAIN_ROOT=/path/to/axcl-toolchain
   ```
3. 通过 `cat "${AXCL_TOOLCHAIN_ROOT:-/usr/local/axcl-toolchain/3}/VERSION"` 验证版本号与 `build/toolchain/manifest.lock` 中的 `rev` 一致。

```{note}
- `host=ax8860` 不使用该工具链，固定使用 GNU 交叉工具链（见 [2.5. ax8860 目标](#build-ax8860)）。其余 host（`x86`、`arm64`、`riscv64`、`loongarch64`，包括 `host=all`）均使用 `AXCL_TOOLCHAIN_ROOT`（未设置或为空时取 `/usr/local/axcl-toolchain/<rev>`）；目录不存在，或 `VERSION` 与 `manifest.lock` 的 `rev` 不符时，`make` 会在配置阶段报错并提示 `build/toolchain/README.md`。`host=all` 不包含 `ax8860`。
- 预构建工具链 `axcl-toolchain-<rev>-linux-x64.tar.xz` 运行在 `x86_64` 构建主机上，要求构建机系统满足 `glibc >= 2.30` 与 `libstdc++.so.6 >= GCC 9`（例如 Ubuntu 22.04、Debian 11+、openEuler 22.03 LTS SP3+）。
- LLVM 工具链每个架构固定对应一套 sysroot 与 glibc / libstdc++ 下限（见 [7.1. glibc / libstdc++ 矩阵](#build-glibc-matrix)），不可通过环境变量或 `make` 参数覆盖。
```

**GNU 交叉工具链（仅 `host=ax8860`）**
1. 安装 arm-gnu-toolchain-13.3.rel1 到固定路径 `/usr/local/arm-gnu-toolchain-13.3.rel1-x86_64-aarch64-none-linux-gnu/`。
2. 确认 `/usr/local/arm-gnu-toolchain-13.3.rel1-x86_64-aarch64-none-linux-gnu/bin/aarch64-none-linux-gnu-gcc` 可执行。
3. 构建时始终使用该路径，无需加入 `PATH`。

## 2. 编译

### 2.1. 用法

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

### 2.2. 编译选项

| 参数      | 可选项                                          | 默认值 | 参数说明 |
| --------- | ----------------------------------------------- | ------ | -------- |
| `host=`   | `arm64`、`x86`、`riscv64`、`loongarch64`、`ax8860`、`all` | `all`  | 目标 host。`x86`、`arm64`、`riscv64`、`loongarch64` 使用 LLVM/Clang 工具链（`AXCL_TOOLCHAIN_ROOT`）；`ax8860` 为 aarch64 glibc，固定用 GNU 交叉工具链，只能单独构建，见 [2.5. ax8860 目标](#build-ax8860)。`all` 启用多 host 矩阵（默认 `x86 arm64`，不包含 `ax8860`；见 `AXCL_ALL_HOSTS`）。 |
| `libc=`   | `gnu`                                           | `gnu`  | C 库选择。`host=all` 下此参数被忽略并给出警告，libc 矩阵来自 `build/config.mk` 中的 `AXCL_HOST_LIBC_<arch>`。 |
| `debug=`  | `yes`、`no`                                     | `no`   | `yes` 时设置 `CMAKE_BUILD_TYPE=Debug`，`no` 时设置 `CMAKE_BUILD_TYPE=Release`。 |
| `pac=`    | PAC 文件路径                                    | 无     | Linux 下 `package` 和 `package-only` 必填，未指定时 `make` 会立即停止。文件必须是非空、可读的普通文件，且文件名以 `.pac` 结尾（区分大小写）。支持相对路径、空格和非 ASCII 字符（如中文）；不支持 `"`、`\`、`` ` ``、`$`、制表符和换行符。符号链接会解析到其目标文件，目标文件名同样必须以 `.pac` 结尾。 |

### 2.3. 高级参数

| 参数 | 作用 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `AXCL_BUILD_CPU_LIMIT_PERCENT` | 按在线 CPU 核数的百分比设置构建并发度。 | `80` | `host=all` 下该预算会在各构建任务之间分配。日常构建使用默认值即可；共享编译机或需要降低负载时可设为 `50` 或更低。 |
| `AXCL_ALL_HOSTS` | `host=all` 时构建的 host 列表。 | `x86 arm64` | 可在 `make` 命令行中传入，例如 `AXCL_ALL_HOSTS=x86`，也可修改 `build/config.mk` 中的默认值。不接受 `ax8860`。 |
| `AXCL_HOST_LIBC_<arch>` | `host=all` 下指定某个 arch 的 libc 构建矩阵，例如 `AXCL_HOST_LIBC_x64`、`AXCL_HOST_LIBC_aarch64`。 | `gnu` | 如需调整该矩阵，应修改 `build/config.mk`，不要通过环境变量或 `make` 参数覆盖。 |
| `AXCL_TOOLCHAIN_ROOT` | LLVM 工具链 + sysroot 根目录（`x86`、`arm64`、`riscv64`、`loongarch64` 使用，`host=ax8860` 不需要）。 | `/usr/local/axcl-toolchain/<rev>`（`<rev>` 取自 `build/toolchain/manifest.lock`） | 未设置或为空时使用默认值。目录不存在，或 `VERSION` 与 `build/toolchain/manifest.lock` 的 `rev` 不符时，`make` 在配置阶段报错并提示 `build/toolchain/README.md`。 |
| `AXCL_GLIBC_VERSION` | LLVM 工具链每个架构固定的目标 sysroot glibc 版本（`x86_64`/`aarch64`/`riscv64` 为 `2.31`，`loongarch64` 为 `2.36`）。 | 由 `build/projects/axcl_linux_<arch>.mk` 按架构固定 | 由 `build/toolchain/manifest.lock` 与对应的 `build/cmake/toolchains/<triple>-llvm.cmake` 决定，不可通过环境变量或 `make` 参数覆盖；仅适用于 `libc=gnu`，不适用于 `host=ax8860`。打包（`build/cmake/cpack/CMakeLists.txt`）读取该值生成 deb/rpm 的 glibc 下限，参见下文“[glibc / libstdc++ 矩阵](#build-glibc-matrix)”。 |
| `AXCL_PACKAGE_OUTPUT_DIR` | 覆盖 `.deb` 和 `.rpm` 最终复制目录。 | `out/axcl_linux_<host>_<libc>/package/` | 请使用绝对路径；相对路径以 `build/` 为基准解析。CI 或发布归档时可设置为统一输出目录。 |

通用格式：

```bash
make host=<host> <param>=<value> clean all install
```

典型示例：

```bash
# 限制本次构建最多使用约 50% 在线 CPU
make host=x86 AXCL_BUILD_CPU_LIMIT_PERCENT=50 clean all install

# 指定 package 输出目录
make host=x86 AXCL_PACKAGE_OUTPUT_DIR=/tmp/axcl-package clean all install package pac=/absolute/path/to/firmware.pac
```

```{note}
`host=all` 下，`libc=` 参数会被忽略，host 矩阵由 `AXCL_ALL_HOSTS` 决定，libc 矩阵由 `build/config.mk` 中的 `AXCL_HOST_LIBC_<arch>` 决定。
```

### 2.4. 示例

```bash
# 构建所有 linux host（矩阵，默认 x86 + arm64）
make clean all install

# 仅构建并打包 x86，使用默认 libc
make host=x86 clean all install package pac=/absolute/path/to/firmware.pac

# 仅构建并打包 riscv64 / loongarch64
make host=riscv64 clean all install package pac=/absolute/path/to/firmware.pac
make host=loongarch64 clean all install package pac=/absolute/path/to/firmware.pac

# 构建并打包 ax8860（GNU 交叉工具链，不用 AXCL_TOOLCHAIN_ROOT）
make host=ax8860 clean all install package pac=/absolute/path/to/firmware.pac
```

<a id="build-ax8860"></a>

### 2.5. ax8860 目标

`host=ax8860` 固定使用以下 GNU 交叉工具链：

```text
/usr/local/arm-gnu-toolchain-13.3.rel1-x86_64-aarch64-none-linux-gnu/bin/aarch64-none-linux-gnu-
```

执行 `make host=ax8860` 时不需要设置 `AXCL_TOOLCHAIN_ROOT`。`ax8860` 不在 `host=all` 矩阵中，需要单独构建。

发布镜像中的该目标由 SDK 自动构建：在 SDK `build/` 目录中构建 Debian rootfs 并打包镜像时（例如执行 `make p=AX8860_emmc ROOTFS_FLAVOR=debian all install axp`，也支持 `AX8860_emmc_multi`、`AX8860_ssd` 和 `AX8860_ssd_m2`），会构建 AXCL 内核模块和 `host=ax8860` 用户态，并与系统配置一起编入镜像。您只需烧写 AXP，无需安装 `axhelix-ax8860` 安装包；如需单独构建与调试该目标，可执行 `make host=ax8860`。

### 2.6. 清理与重建

- `make clean`：清理当前 host/libc 的 build 与 install 目录；`host=all` 时清理矩阵中每个 host/libc 的对应目录。
- 当配置异常或 CMake cache 失效时，可在 AXCL 根目录执行 `rm -rf build/out` 强制完全重建。

### 2.7. GStreamer 集成

在 `axcl/build` 执行 `make host=<host> all install`（或在 SDK 根目录执行 `make -C build build/axcl`）会在 AXCL core 和 FFmpeg 安装后自动编译并安装 **AXCL** 版上游 GStreamer、AXCL `gst-axera` 及 Linux `sample` 到 `out/axcl_<os>_<host>_<libc>/gstreamer-1.0/`，沿用 AXCL 的 `host`、`libc`、`debug`、工具链与并行预算，**不构建或触及 `third-party/gstreamer/out/` 中的 native 产物**。

```{note}
`host=x86`、`arm64`、`riscv64`、`loongarch64` 的 GStreamer 与 AXCL 使用同一套 LLVM/Clang 工具链与 sysroot，glibc / libstdc++ 下限与 AXCL 本体相同；`host=ax8860` 使用 GNU 交叉工具链。Windows 不支持 GStreamer（与 FFmpeg 相同）。
```

- 在完整 SDK 中，`axcl/3rdparty/gstreamer` 与同级 `third-party/gstreamer` 相互独立（源码开发树中通过相对软链接关联，发布包解包后为独立目录）；AXCL 集成构建与 `third-party/gstreamer` 独立构建互不干扰。
- AXCL 构建中间文件位于 `build/out/axcl_<os>_<host>_<libc>/gstreamer/`；安装产物位于 `out/axcl_<os>_<host>_<libc>/gstreamer-1.0/`，其中 `gstreamer/` 存放上游 GStreamer 1.28 及依赖，`gst-axera/` 存放 AXCL 版库和插件。两个前缀各自保留 `lib/`、`lib/gstreamer-1.0/` 等标准安装布局。Linux 构建还会自动编译 AXCL 版 sample，可执行文件安装到 `sample/`。
- Linux 发布打包时，`gstreamer-1.0/` **不**随 AXCL runtime 包（`axhelix` / `axhelix-ax8860`）交付，而是单独打包为独立安装包（`axhelix-gstreamer` / `axhelix-gstreamer-ax8860`，版本取自 `3rdparty/gstreamer/gst-axera/meson.build`），通过包管理器依赖对应类型的 AXCL runtime 包（`>= <AXCL_VERSION>`），并安装编译产物、`gst-axera` 源码及按需环境脚本到 `/usr/local/axhelix/gstreamer-1.0/`。在预装 AXCL 的 SDK Debian 镜像中（启用 `AXCL_HOST_ROOTFS=yes`），上游 GStreamer 安装到 `/usr/local/gstreamer-1.0/gstreamer/`，AXCL `gst-axera` 库与插件安装到 `/usr/local/gstreamer-1.0/gst-axera-axcl/`，精选示例安装到 `/usr/local/axhelix/bin/gstreamer/`。
- Device 侧 NATIVE SDK 版 GStreamer 产物须通过 SDK `make -C build build/gstreamer`（或 `make -C third-party/gstreamer host=ax8860 all`）构建与打包，输出到 `third-party/gstreamer/out/linux_ax8860_gnu/{gstreamer,gst-axera,sample}/`，不触及 `axcl/out/`；在 `third-party/gstreamer` 中，`make host=<host> gstreamer` 仅构建上游 GStreamer（不含 `gst-axera` 与 `sample`），直接执行 `make gst-axera-axcl` 或 `make axcl` 会被拒绝。
- **FFmpeg 链接**：`gst-libav` 在 **AXCL 和 NATIVE SDK 两种构建中** 均链接 AXCL 产出的 FFmpeg；如需先为其他构建准备 FFmpeg，请在 SDK 根目录执行 `make -C axcl/build host=<host> all install`（不要直接 `cd axcl && make ...`）。
- 执行 `clean` 只清理当前 host/libc 的 AXCL 构建产物，不影响在 `third-party/gstreamer` 单独生成的 NATIVE SDK 产物。
- 切换 Debug/Release、工具链或安装前缀时会使 GStreamer 构建标记失效，避免复用不匹配的产物。

运行时需同时加载两个前缀。安装独立 `axhelix-gstreamer*` 包后，可直接 `source /usr/local/axhelix/gstreamer-1.0/env.sh` 按需加载环境变量（不写入 `/etc/profile.d` 与 `/etc/ld.so.conf.d`，避免随包携带的 GLib/libffi/PCRE2 影响宿主系统库）；使用本地源码构建产物时，可将 `AXCL_PREFIX` 指向对应的 `out/axcl_<os>_<host>_<libc>/`：

```bash
AXCL_PREFIX=/path/to/axcl/out/axcl_linux_x64_gnu
GST_UPSTREAM=$AXCL_PREFIX/gstreamer-1.0/gstreamer
GST_AXERA=$AXCL_PREFIX/gstreamer-1.0/gst-axera
export LD_LIBRARY_PATH="$GST_UPSTREAM/lib:$GST_AXERA/lib:$AXCL_PREFIX/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export GST_PLUGIN_SYSTEM_PATH_1_0="$GST_UPSTREAM/lib/gstreamer-1.0:$GST_AXERA/lib/gstreamer-1.0"
export GST_PLUGIN_SCANNER_1_0="$GST_UPSTREAM/libexec/gstreamer-1.0/gst-plugin-scanner"
"$GST_UPSTREAM/bin/gst-inspect-1.0" --version
```

## 3. 包制作

```bash
# 构建、安装并打包当前 all-host 矩阵（runtime + standalone GStreamer DEB/RPM）
make host=all clean all install package pac=/absolute/path/to/firmware.pac

# 仅构建、安装并打包 x86（同时输出 axhelix 与 axhelix-gstreamer DEB/RPM）
make host=x86 clean all install package pac=/absolute/path/to/firmware.pac

# 单独编译并打包 GStreamer（无需指定 pac=）
# 前置条件：同 host 的 AXCL Runtime 已安装到 out/axcl_linux_<host>_<libc>/
# （如先执行 make host=x86 host.install 或 make host=x86 all install；
#  如需启用 gst-libav，还须安装对应 FFmpeg：make host=x86 host/ffmpeg.install）
make host=x86 host.install
make host=x86 host/ffmpeg.install        # 可选：需要 gst-libav 时执行
make host=x86 package-gstreamer
make host=x86 package-gstreamer-only     # 基于已安装 out/.../gstreamer-1.0/ 直接打包
```

```{note}
`package-gstreamer` 仅执行 `host/gstreamer.install` 与 `package-gstreamer-only`，不会自动编译安装 AXCL Runtime 或 FFmpeg。首次构建或执行清理后直接运行前，必须先将**同一 `host`** 的 AXCL Runtime 安装到 `out/axcl_linux_<host>_<libc>/`（提供 `axcl_rt.pc` 等依赖，可执行 `make host=<host> host.install` 或完整 `make host=<host> all install`；`host=all` 时需先执行 `make host=all all install`）；如需编入 `gst-libav`，还需先安装同一 `host` 的 FFmpeg 构建产物（`make host=<host> host/ffmpeg.install` 或完整 `all install`），否则 `gst-libav` 会被跳过。
```

每个 AXCL runtime Linux DEB/RPM 只携带一个 PAC，无论输入文件名是什么，都会安装为 `/lib/firmware/axcl/ax8860_card.pac`。PAC 只进入安装包，`all` 和 `install` 不会将其复制到 `out/`；独立的 GStreamer 包（`axhelix-gstreamer*`）不携带 PAC 或驱动源码，打包时无需传入 `pac=`，内置编译产物（`gstreamer/`、`gst-axera/`、`sample/`）、`gst-axera` 源码（`src/gst-axera/`）及按需加载的环境脚本（`/usr/local/axhelix/gstreamer-1.0/env.sh`），并在包管理器元数据中依赖对应变体的 AXCL runtime 包（`Depends` / `Requires` 为 `>= <AXCL_VERSION>`）。

包输出目录：
- 默认：`out/axcl_linux_<host>_<libc>/package/`
- 覆盖方式：设置 `AXCL_PACKAGE_OUTPUT_DIR=/绝对路径/目标目录`，即可把最终 `.deb` 与 `.rpm` 复制到其它目录。
- 汇总脚本：执行 `scripts/package/package_collect.sh -i <input_dir> -o <output_dir>` 时，runtime 包、独立的 GStreamer 包（`axhelix-gstreamer*`）以及 Windows/Python 产物统一收集到 `<output_dir>/`。

包名按构建目标确定。AXCL runtime 版本号与修订号取自 `build/version.mk` 中的 `AXCL_VERSION` 和 `AXCL_PACKAGE_RELEASE`（例如 `2.0.0` 和 `1`），`axhelix-gstreamer*` 版本号取自 `3rdparty/gstreamer/gst-axera/meson.build`，修订号取自 `build/version.mk` 中的 `AXCL_GSTREAMER_PACKAGE_RELEASE`（例如 `1.28.6` 和 `1`），文件名遵循 Debian / RPM 惯例：

| 构建目标 | 组件 | 包名 | DEB 示例 | RPM 示例 |
| ---- | ---- | ---- | ---- | ---- |
| `host=x86` / `arm64` / `riscv64` / `loongarch64`，`libc=gnu` | AXCL Runtime | `axhelix` | `axhelix_2.0.0-1_amd64.deb` | `axhelix-2.0.0-1.x86_64.rpm` |
| `host=x86` / `arm64` / `riscv64` / `loongarch64`，`libc=gnu` | GStreamer | `axhelix-gstreamer` | `axhelix-gstreamer_1.28.6-1_amd64.deb` | `axhelix-gstreamer-1.28.6-1.x86_64.rpm` |
| `host=ax8860` | AXCL Runtime | `axhelix-ax8860` | `axhelix-ax8860_2.0.0-1_arm64.deb` | `axhelix-ax8860-2.0.0-1.aarch64.rpm` |
| `host=ax8860` | GStreamer | `axhelix-gstreamer-ax8860` | `axhelix-gstreamer-ax8860_1.28.6-1_arm64.deb` | `axhelix-gstreamer-ax8860-1.28.6-1.aarch64.rpm` |

`axhelix` 与 `axhelix-ax8860` 互斥（对应的 `axhelix-gstreamer` 与 `axhelix-gstreamer-ax8860` 亦互斥），同一主机只能安装其中一种。安装时，`axhelix-ax8860` 只能安装在启用 `CONFIG_AXERA_LOCAL_DEVICE=y` 的内核上，`axhelix` 只能安装在未启用该配置的内核上；否则安装失败，并提示应使用的包。

Runtime 包按工具链声明运行时依赖下限（AXCL 不自带 C++ 运行时，所有 Host 产物动态链接系统 `libstdc++.so.6` 与 `libgcc_s.so.1`）。GStreamer 包依赖对应的 Runtime 包（`>= <AXCL_VERSION>`，由其带入 C++ 运行时下限），并声明相同的 glibc 下限：

| 构建目标 | 组件 | DEB `Depends`（Runtime 包另含 `kmod, gcc, make`） | RPM `Requires`（Runtime 包另含 `kmod, gcc, make`） |
| ---- | ---- | ---- | ---- |
| `host=x86` / `arm64` / `riscv64`，`libc=gnu` | AXCL Runtime（`axhelix`） | `libc6 (>= 2.31), libstdc++6 (>= 10), libgcc-s1 (>= 10)` | `glibc >= 2.31, libstdc++ >= 10, libgcc >= 10` |
| `host=loongarch64`，`libc=gnu` | AXCL Runtime（`axhelix`） | `libc6 (>= 2.36), libstdc++6 (>= 12), libgcc-s1 (>= 12)` | `glibc >= 2.36, libstdc++ >= 12, libgcc >= 12` |
| `host=ax8860` | AXCL Runtime（`axhelix-ax8860`） | `libc6 (>= 2.38)` | `glibc >= 2.38` |
| `host=x86` / `arm64` / `riscv64`，`libc=gnu` | GStreamer（`axhelix-gstreamer`） | `axhelix (>= <AXCL_VERSION>), libc6 (>= 2.31)` | `axhelix >= <AXCL_VERSION>, glibc >= 2.31` |
| `host=loongarch64`，`libc=gnu` | GStreamer（`axhelix-gstreamer`） | `axhelix (>= <AXCL_VERSION>), libc6 (>= 2.36)` | `axhelix >= <AXCL_VERSION>, glibc >= 2.36` |
| `host=ax8860` | GStreamer（`axhelix-gstreamer-ax8860`） | `axhelix-ax8860 (>= <AXCL_VERSION>), libc6 (>= 2.38)` | `axhelix-ax8860 >= <AXCL_VERSION>, glibc >= 2.38` |

## 4. 产物目录

```text
out/axcl_linux_<host>_<libc>/
├── bin/         # 可执行
├── data/        # 示例与测试数据（图像、视频）
├── etc/         # 配置
├── gstreamer-1.0/ # AXCL GStreamer 1.28 产物（gstreamer/、gst-axera/、sample/）
├── lib/         # AXCL 运行库、CMake package（cmake/axcl）和 pkg-config 文件（pkgconfig）
├── include/     # 对外头文件
├── package/     # .deb/.rpm 文件（未设置 AXCL_PACKAGE_OUTPUT_DIR 时）
├── test/        # gtest 测试程序
└── unstripped/  # strip 前的调试文件，用于生成 Breakpad symbols
```

路径说明：
- `host=arm64` 对应 `out/axcl_linux_aarch64_<libc>/`。
- `host=x86` 对应 `out/axcl_linux_x64_<libc>/`。
- `host=ax8860` 对应 `out/axcl_linux_ax8860_gnu/`。

<a id="minidump-symbols"></a>

## 5. Minidump

AXCL 使用 Breakpad 支持 minidump。进程异常崩溃时，Breakpad 可以生成轻量级 minidump 文件，用于记录崩溃现场的线程、寄存器、加载模块等信息，便于后续定位问题。

```{note}
当前限制：上游 Breakpad 不支持 loongarch64 的 CPU context，因此 `host=loongarch64` 构建不含 minidump 崩溃上报能力（不提供 `axcl::minidump` 目标，且未定义 `AXCL_HAVE_MINIDUMP`），其余 Linux 目标（`x86`、`arm64`、`riscv64`、`ax8860`）不受影响。
```

minidump 本身不包含完整调试符号。AXCL 的发布/安装产物通常会经过 strip，函数名、源文件、行号等调试信息需要单独保存并转换成 Breakpad symbols。分析 minidump 时，需要同时准备：

- 崩溃现场生成的 minidump 文件；
- 与崩溃二进制匹配的 Breakpad symbols；
- `minidump_stackwalk` 分析工具。

AXCL 提供 `scripts/minidump/collect_symbols.sh` 用于抽取 host/device Breakpad symbols，并生成归档文件。

使用前请先完成对应目标的构建和安装。`make install` 会安装已 strip 的 `bin`、`lib`、`test` 产物，并保留 `unstripped/**/*.debug` 调试文件；抽取脚本会扫描 `.debug` 文件，调用 `dump_syms` 生成 `symbols/**`，最后打包输出。`dump_syms` 和 `minidump_stackwalk` 在 `build/out/` 下构建生成，因此抽取前不要删除 `build/out`；如果缺少 `dump_syms`，脚本会打印警告并跳过符号生成。

```bash
# 仅抽取 host symbols
./scripts/minidump/collect_symbols.sh host --output=/tmp/axcl-minidump-symbols

# 仅抽取 device symbols
./scripts/minidump/collect_symbols.sh device --output=/tmp/axcl-minidump-symbols

# 抽取 host 和 device symbols
./scripts/minidump/collect_symbols.sh all --output=/tmp/axcl-minidump-symbols
```

常用参数：

| 参数 | 说明 |
| --- | --- |
| `host`、`device`、`all` | 抽取模式。默认是 `all`。 |
| `--output=<dir>` | 必填。symbols 和压缩包输出目录，建议使用专用空目录。 |
| `--axcl-dir=<dir>` | AXCL 根目录，默认由脚本路径自动识别。 |
| `--manifest-dir=<dir>` | SDK 根目录（默认是 `<axcl-dir>/..`）。 |

输出归档名称：

| 模式 | 输出文件 |
| --- | --- |
| `host` | `axcl-host-minidump-symbols.tar.gz` |
| `device` | `axcl-device-minidump-symbols.tar.gz` |
| `all` | `axcl-all-minidump-symbols.tar.gz` |

归档包内会保留原始 variant 目录名（打包完成后脚本会自动清理 `<output_dir>` 下的临时 `host/`、`device/` 目录，仅保留 `.tar.gz` 压缩包），例如：

```text
host/axcl_linux_x64_gnu/symbols/
host/axcl_linux_x64_gnu/unstripped/lib/
host/axcl_linux_x64_gnu/tools/minidump_stackwalk
host/axcl_linux_x64_gnu/tools/dump_syms
device/arm64_glibc/symbols/
```

注意：
- `--output` 建议指定专用空目录。脚本只会清理带有 `.axcl-symbols-output` 标记文件的既有输出目录。
- host symbols 来自 `axcl/out/axcl_linux_*`。
- device symbols 来自 `<manifest-dir>/msp/out/arm64_glibc`（完成 SDK `msp` 编译后生成）。

## 6. 常见问题

1.
   [Q] 切换选项后编译失败？<br>
   [A] 通常是 CMake cache 残留导致。先执行 `rm -rf build/out`，再重新编译。
2.
   [Q] 如何查看或修改某个 host 的默认 glibc 版本？<br>
   [A] 各 host 的 glibc / libstdc++ 下限由 `build/toolchain/manifest.lock` 对应的 sysroot 配置固定，参见“[glibc / libstdc++ 矩阵](#build-glibc-matrix)”；不建议修改，确需调整需同步升级 `AXCL_TOOLCHAIN_ROOT` 下的 sysroot 并评估 ABI 影响（见 `build/toolchain/README.md`）。
3.
   [Q] 如何新增一个 libc？<br>
   [A]
    - 在 `build/config.mk` 的 `AXCL_SUPPORTED_LIBCS` 中加入新 libc 名。
    - 为每个待支持 host 新增 `build/cmake/toolchains/<arch>-linux-<新libc>-llvm.cmake`（`<arch>` 例如 `x86_64` 或 `aarch64`），并在对应的 `build/projects/axcl_linux_<arch>.mk` 中选用该文件。
    - 如果希望它进入默认矩阵，再更新对应的 `AXCL_HOST_LIBC_<arch>` 默认值。
4.
   [Q] DEB 安装失败后如何清理残留？<br>
   [A] 虽然 DEB 安装失败时会尝试回滚，但 `postinst` 期间创建的日志、CMake wrapper，以及 DKMS 或内核模块这类系统侧副作用，在脚本中断、降级成功或包管理状态半配置时仍可能残留在系统中。

    以 root 身份执行下面的脚本即可统一清理这些残留（默认清理 `axhelix`，也可通过首个参数指定 `axhelix-ax8860`）：

    ```bash
    #!/usr/bin/env bash
    set -euo pipefail

    if [[ ${EUID} -ne 0 ]]; then
       echo "请以 root 身份运行" >&2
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

    # 保留管理员在 /etc/modules-load.d/ 和 /etc/modprobe.d/ 下的自定义配置（脚本不会删除）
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
   [Q] 为什么 `apt install ./axhelix_2.0.0-1_amd64.deb` 会出现 `_apt` 沙盒回退提示？<br>
   [A] 当本地 `.deb` 所在路径对 `_apt` 用户不可遍历时，就会出现该提示，例如 home 目录权限为 `750`。可先把包复制到 `/tmp/` 等 `_apt` 可访问路径，再执行安装，例如 `cp ~/Desktop/axhelix_2.0.0-1_amd64.deb /tmp/ && sudo apt install /tmp/axhelix_2.0.0-1_amd64.deb`。

## 7. 附录

<a id="build-glibc-matrix"></a>

### 7.1. glibc / libstdc++ / 动态链接器矩阵

`AXCL_GLIBC_VERSION` 是 deb/rpm 声明的 glibc 下限（包声明值）；“符号版本上限”是编译产物允许引用的最高 `GLIBC_*`/`GLIBCXX_*`/`CXXABI_*`/`GCC_*` 符号版本节点（例如 Ubuntu 20.04 focal 的 `libc.so.6` 版本为 2.31，但产物的引用上限收敛到 `GLIBC_2.30`），由 `scripts/check_host_abi.sh` 强制检查。

| host  | sysroot | glibc 下限（包声明） | 符号版本上限（GLIBC / GLIBCXX / CXXABI / GCC） | libstdc++ 下限 | `.interp` |
| ----- | ----- | ----- | ----- | ----- | ---------------------------- |
| x86   | Ubuntu 20.04 focal | 2.31 | 2.30 / 3.4.28 / 1.3.12 / 7.0.0 | GCC 10 | `/lib64/ld-linux-x86-64.so.2` |
| arm64 | Ubuntu 20.04 focal | 2.31 | 2.30 / 3.4.28 / 1.3.12 / 7.0.0 | GCC 10 | `/lib/ld-linux-aarch64.so.1` |
| riscv64 | Ubuntu 20.04 focal | 2.31 | 2.30 / 3.4.28 / 1.3.12 / 7.0.0 | GCC 10 | `/lib/ld-linux-riscv64-lp64d.so.1` |
| loongarch64（仅新世界 ABI） | Debian ports 2023-07 快照，glibc 2.36 + GCC 12.2 | 2.36 | 2.36 / 3.4.30 / 1.3.13 / 7.0.0 | GCC 12 | `/lib64/ld-linux-loongarch-lp64d.so.1` |
| ax8860 | arm-gnu-toolchain-13.3（GCC 13.3，独立于 LLVM sysroot 矩阵） | 2.38 | — | — | `/lib/ld-linux-aarch64.so.1` |

```{note}
loongarch64 固定使用 `-march=loongarch64`（禁用 LSX/LASX），`e_flags` 为 `0x43`（DOUBLE-FLOAT、OBJ-v1）；只支持上游“新世界” ABI，不支持旧世界 LoongArch 系统。
```

### 7.2. 工具链文件索引

本表列出正式支持的 Linux 工具链文件。除 `ax8860` 外，其余 host 均使用 LLVM 工具链（公共配置位于 `build/cmake/toolchains/llvm/llvm-toolchain.cmake`，各架构入口文件位于 `build/cmake/toolchains/` 并从 `build/toolchain/manifest.lock` 读取 triple / sysroot / cflags）；本表不包含 Windows 工具链及其他非默认工具链文件。

| host × libc  | 工具链文件（位于 `build/cmake/toolchains/`） |
| ------------ | -------------------------------------------- |
| x86 / gnu    | `x86_64-linux-gnu-llvm.cmake`                |
| arm64 / gnu  | `aarch64-linux-gnu-llvm.cmake`               |
| riscv64 / gnu | `riscv64-linux-gnu-llvm.cmake`              |
| loongarch64 / gnu | `loongarch64-linux-gnu-llvm.cmake`      |
| ax8860 / gnu | `ax8860-linux-gnu-gcc.cmake`（GNU 交叉工具链，不用 `AXCL_TOOLCHAIN_ROOT`） |

## 8. 开发与编译基于 AXCL 的 C/C++ 应用

安装 AXCL Runtime 包后，头文件、共享库、CMake package 与 pkg-config 文件默认位于 `/usr/local/axhelix`（本地源码构建位于 `out/axcl_linux_<host>_gnu/`）。业务程序集成 AXCL 时，**无需使用用于构建 AXCL 自身的 LLVM 工具链**，直接使用目标主控系统自带的 `g++` 或 `clang++` 编译即可。

### 8.1. 使用 CMake 集成（推荐）

AXCL 在 `<prefix>/lib/cmake/axcl` 提供 `axclConfig.cmake`（安装 DEB/RPM 后也会在系统 CMake 搜索路径下创建包装配置）：

```cmake
cmake_minimum_required(VERSION 3.16)
project(my_axcl_app LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 17)

# 如使用本地源码安装树，可通过 -DCMAKE_PREFIX_PATH=<axcl_out_dir> 指定
find_package(axcl REQUIRED)

add_executable(my_axcl_app main.cpp)
# ${axcl_LIBS} 包含常规 AXCL 库目标（非 loongarch64 平台已含 axcl::minidump；不含可选的 axcl::ccl 和 axcl::shmem）
target_link_libraries(my_axcl_app PRIVATE ${axcl_LIBS})

# 如需集合通信库（AXCCL）或对称共享内存库（AXSHMEM），按需显式链接
# target_link_libraries(my_axcl_app PRIVATE axcl::ccl)
# target_link_libraries(my_axcl_app PRIVATE axcl::shmem)

# 如需启用 minidump，注意 loongarch64 不提供 axcl::minidump
# 若按需只链接单个目标（例如 axcl::rt）而非 ${axcl_LIBS}，在此一并链接 axcl::minidump
if(TARGET axcl::minidump)
    target_compile_definitions(my_axcl_app PRIVATE AXCL_HAVE_MINIDUMP)
    target_link_libraries(my_axcl_app PRIVATE axcl::minidump)
endif()
```

### 8.2. 使用 pkg-config 集成

```bash
export PKG_CONFIG_PATH=/usr/local/axhelix/lib/pkgconfig:${PKG_CONFIG_PATH:-}
g++ -std=c++17 main.cpp $(pkg-config --cflags --libs axcl) -o my_axcl_app
```

```{note}
聚合文件 `axcl.pc` 不包含 `libaxccl`、`libaxshmem` 和 `libaxcl_minidump`。需要链接 `libaxccl` 或 `libaxshmem` 时，可额外向 `pkg-config` 传入 `axccl`、`axshmem`（或直接链接 `-laxccl`、`-laxshmem`）；`libaxcl_minidump`（非 `loongarch64`）不提供单独的 `.pc` 文件，直接通过 `-laxcl_minidump` 链接即可。
```

### 8.3. C++ 运行时与 ABI 兼容要求

AXCL 不自带私有 C++ 运行时，全部 Host 共享库动态链接目标系统自身的 `libstdc++.so.6` 与 `libgcc_s.so.1`。为避免进程内出现两套冲突的 C++ 运行时，编译链接或 `dlopen` AXCL 的宿主程序必须遵守以下约束：

- **必须动态链接系统 `libstdc++.so.6`**：使用系统 `g++` 或 `clang++ -stdlib=libstdc++` 编译宿主程序，使宿主与 AXCL 共享同一套 `libstdc++` / `libgcc_s` 运行时与异常栈展开器。
- **禁止混用不兼容或静态内嵌的 C++ 运行时**：不要使用 `-static-libstdc++`、`zig c++` 或 `-stdlib=libc++`（特别是静态链接并导出强符号的 `libc++` / `libc++abi`）编译加载 AXCL 的宿主可执行文件或动态库，否则在触发 C++ 异常展开或 `std::bad_alloc` 等场景时可能导致进程 `SIGSEGV` 或 `SIGABRT`。
- **全局钩子作用域**：宿主进程若替换全局 `operator new` / `operator delete`、或调用 `std::set_terminate` / `std::set_new_handler`，其行为将同时作用于同进程内的 AXCL 共享库。
