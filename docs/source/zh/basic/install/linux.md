# Linux

本文说明如何在 Linux 主控端通过 AXCL 发布包安装、验证和卸载 AXCL 运行环境，适用于 `.deb` 和 `.rpm` 两类包。安装包会安装 AXCL 库、工具和固件，并在安装阶段为当前运行内核构建主控端内核驱动模块。

```{note}
本文以包名 `axhelix`、示例文件 `axhelix_2.0.0-1_amd64.deb` 和 `axhelix-2.0.0-1.x86_64.rpm` 为例。实际包名、版本和架构以实际发布包为准；使用 `axhelix-ax8860` 时，将命令中的包名替换为对应包名。
```

## 1. 硬件安装

安装驱动包前，请先确认主控已正确接入加速卡硬件：

1. 关闭主控电源。
2. 将 M.2 模组或 PCIe 板卡安装到主控对应插槽，并确认固定牢靠。
3. 重新启动主控。
4. 使用 `lspci` 检查设备是否已被系统识别。

```bash
$ lspci
0000:01:00.0 Processing accelerators: Axera Semiconductor Co., Ltd Device 8860 (rev 01)
```

如果 `lspci` 输出中无法看到对应的设备，请先检查硬件安装、主控 BIOS/UEFI PCIe 配置、插槽供电和线缆连接，再继续安装软件包。

## 2. 安装包

请先确认已经拿到适配当前主控的 AXCL 安装包。例如：

```bash
ls axhelix*.deb
ls axhelix*.rpm
```

包文件名按 Debian / RPM 惯例命名：

- DEB：`<包名>_<版本>-<修订>_<架构>.deb`，例如 `axhelix_2.0.0-1_amd64.deb`
- RPM：`<包名>-<版本>-<release>.<架构>.rpm`，例如 `axhelix-2.0.0-1.x86_64.rpm`

按主控选择要安装的包：

| 主控 | DEB | RPM |
| ---- | --- | --- |
| x86_64（`uname -m` 显示 `x86_64`） | `axhelix_<版本>_amd64.deb` | `axhelix-<版本>.x86_64.rpm` |
| ARM64 通用主控（`uname -m` 显示 `aarch64`），通过 PCIe 连接 AX8860 加速卡 | `axhelix_<版本>_arm64.deb` | `axhelix-<版本>.aarch64.rpm` |
| RISC-V 64 通用主控（`uname -m` 显示 `riscv64`），通过 PCIe 连接 AX8860 加速卡 | `axhelix_<版本>_riscv64.deb` | `axhelix-<版本>.riscv64.rpm` |
| LoongArch64 通用主控（`uname -m` 显示 `loongarch64`，仅新世界 ABI），通过 PCIe 连接 AX8860 加速卡 | `axhelix_<版本>_loong64.deb` | `axhelix-<版本>.loongarch64.rpm` |
| 主控本身是 AX8860 芯片 | 直接烧写 AXP 系统镜像 | 直接烧写 AXP 系统镜像 |

```{note}
DEB 与 RPM 对同一 CPU 架构的写法不同：x86_64 在 DEB 中记作 `amd64`，ARM64 记作 `arm64`，LoongArch64 记作 `loong64`，RISC-V 64 两侧均为 `riscv64`。`uname -m` 输出的是 CPU 名称（`x86_64`、`aarch64`、`riscv64`、`loongarch64`），不一定与包文件名中的架构字段相同。

通用 ARM64 主控与 AX8860 芯片主控的 `uname -m` 都是 `aarch64`，按主控本身是不是 AX8860 芯片区分：主控本身是 AX8860 时，驱动、用户态库和配置已随 rootfs 提供，直接烧写对应版本的 AXP 系统固件镜像包（`.axp`）即可，无需安装 AXCL 包。
```

| 字段 | 示例 | 说明 |
| ---- | ---- | ---- |
| 包名 | `axhelix` | AXCL 包管理器名称，按主控类型区分，见下表。 |
| 版本 | `2.0.0-1` | 软件版本与打包修订号。 |
| 架构 | `amd64` / `x86_64` | 主控 CPU 架构：DEB 为 `amd64`、`arm64`、`riscv64` 或 `loong64`；RPM 为 `x86_64`、`aarch64`、`riscv64` 或 `loongarch64`。 |

请按实际主控选择包名：

| 包名 | 适用主控 | 运行时依赖（glibc / libstdc++） |
| ---- | ---- | ---- |
| `axhelix` | 通用 x86_64 / ARM64 / RISC-V 64 主控，通过 PCIe 连接 AX8860 加速卡 | glibc ≥ 2.31，`libstdc++.so.6` ≥ GCC 10，`libgcc_s.so.1` |
| `axhelix`（`loong64` / `loongarch64`） | 通用 LoongArch64 主控（仅新世界 ABI），通过 PCIe 连接 AX8860 加速卡 | glibc ≥ 2.36，`libstdc++.so.6` ≥ GCC 12，`libgcc_s.so.1` |
| `axhelix-ax8860` | 主控本身是 AX8860 芯片，直接驱动本片设备（Local Device） | glibc ≥ 2.38 |

```{important}
两个包互斥，同一台主控只能安装其中一个。`axhelix` 与 `axhelix-ax8860` 的 ARM64 包架构相同，装错时安装脚本会拒绝安装并提示应使用哪个包，不会解包或修改系统配置。

AX8860 的 SDK 支持把 AXCL 直接编进 Debian rootfs（构建方式见 [用户态构建指南](../../develop/build/usr.md)）。这种情况下烧写 AXP 后驱动、用户态库和配置都已就位，无需再安装 `axhelix-ax8860` 包；如仍安装，该包会接管同路径的文件。

两个包的安装路径、日志、状态文件和 DKMS 模块名都相同（`/usr/local/axhelix`、`/var/log/axhelix`、`axhelix` 等），下文命令中只有包名需要替换。
```

## 3. 安装环境

安装脚本会为当前运行内核构建并安装内核驱动模块，因此主控需要具备：

- `gcc` 和 `make`。包依赖这两个工具，`apt` / `dnf` 会自动安装。
- `dkms`。安装脚本优先使用 DKMS；如果未安装 DKMS 或 DKMS 构建失败，会回退到 native make 构建。native make 构建的模块不会在内核升级后自动重建。包将 `dkms` 声明为推荐依赖（DEB 和 RPM 的 `Recommends`），`apt` / `dnf` 默认会在软件源提供 `dkms` 时一并安装；RHEL / CentOS / Rocky 等系统的 `dkms` 位于 EPEL。
- 与 `uname -r` 完全匹配的内核头文件或 kernel-devel。
- `kmod`，提供 `depmod` 和 `modprobe`。包依赖该工具。

```{warning}
内核头文件必须与当前运行内核匹配。若 `/lib/modules/$(uname -r)/build` 不存在，安装过程会在写入任何文件前终止，并提示 `kernel build tree missing`；若头文件不完整，模块构建会失败。
```

## 4. DEB

本节适用于 Ubuntu、Debian 等使用 APT/dpkg 的系统。以下命令以 Ubuntu 22.04 为例。

### 4.1. 环境

```bash
# 刷新 APT 包索引
sudo apt update

# 安装 gcc、make 和 DKMS
sudo apt install gcc make dkms

# 安装与当前运行内核匹配的 headers
sudo apt install linux-headers-$(uname -r)
```

### 4.2. 安装

在安装包所在目录执行：

```bash
sudo apt install ./axhelix_2.0.0-1_amd64.deb
```

安装过程中，安装包会完成以下工作：

1. 将 AXCL 文件安装到 `/usr/local/axhelix`。
2. 将设备固件安装到 `/lib/firmware/axcl/ax8860_card.pac`。
3. 将驱动源码安装到 `/usr/src/axhelix-<version>`。
4. 通过 DKMS 或 native make 构建并安装内核模块。
5. 刷新动态链接器缓存（`ldconfig`），并安装供 `find_package(axcl)` 使用的系统级 CMake package 文件。
6. 加载驱动。
7. 写入安装状态文件 `/var/lib/axhelix/install-state`。

模块参数（`modprobe.d`）、initrd 排除（`dracut.conf.d`）、udev 规则、动态链接器和 shell 环境配置文件（以及 `axhelix-ax8860` 的开机模块加载配置）均属于包的一部分，归包管理器所有，可用 `dpkg -S` 或 `rpm -qf` 查询所属的包。

```{note}
如果 `apt install ./xxx.deb` 提示 `_apt` 沙盒无法访问本地文件，通常是因为当前目录对 `_apt` 用户不可遍历。可先将 `.deb` 拷贝到 `/tmp` 等可访问目录后再安装，例如：`cp axhelix_2.0.0-1_amd64.deb /tmp/ && sudo apt install /tmp/axhelix_2.0.0-1_amd64.deb`。
```

:::{important}
安装完成后，请在当前 shell 执行一次以下命令，让 `/etc/profile.d/axhelix.sh` 中的 AXCL 环境配置立即生效：

```bash
source /etc/profile
```

后续新登录的 shell 会自动加载该配置。
:::

### 4.3. 验证

安装完成后，可使用以下命令检查包管理状态、安装状态、安装目录和模块加载情况：

```bash
# 查看 APT 包元数据
apt show axhelix

# 查看 dpkg 安装状态
dpkg -s axhelix

# 查看 AXCL 安装状态
cat /var/lib/axhelix/install-state

# 查看安装目录
ls /usr/local/axhelix

# 查看内核模块是否已加载
lsmod | grep -E '^ax'
```

`/var/lib/axhelix/install-state` 中常见字段如下：

| 字段 | 说明 |
| ---- | ---- |
| `state` | 安装状态。`success` 表示安装成功；`degraded-success` 表示模块已构建并安装，但加载失败；`failure` 表示安装失败。 |
| `version` | 已安装的 AXCL 包版本。 |
| `method` | 内核模块构建方式：`dkms` 或 `native-make`。`unknown` 表示安装在任何模块构建成功前就已失败。 |
| `kernel` | 安装时使用的运行内核版本。 |
| `reason` | 状态原因。`state=success` 时为 `ok`，或 `reboot-required`，表示旧驱动正被使用、未能卸载，新驱动在重启后加载（见 4.5 节）。`state=degraded-success` 时为 `modprobe-failed`。`state=failure` 时，若失败发生在 native make 路径上，为 `native-make` 或 `dkms-fallback`（DKMS 失败后尝试了 native make），否则通常为 `unknown`。 |

```{note}
`/etc/profile.d/axhelix.sh` 属于包的一部分。若当前 shell 无法找到 AXCL 命令，请先在该 shell 中执行 `source /etc/profile`。
```

### 4.4. 卸载

如需卸载 AXCL 包内容，但保留包管理器配置文件（如果存在），执行：

```bash
sudo apt remove axhelix
```

如需彻底清理包内容和包管理器配置文件，执行：

```bash
sudo apt purge axhelix
```

包内的模块、initrd、udev、动态链接器和 shell 环境配置文件由包管理器删除。卸载脚本删除通过 DKMS 或 native make 构建的内核模块、驱动源码、系统级 CMake package 文件和安装状态文件。该包不声明 conffile，`apt remove` 与 `apt purge` 删除的文件相同。

卸载还会删除 `/lib/firmware/axcl/ax8860_card.pac`，删除后若 `/lib/firmware/axcl` 为空，则一并删除该目录。安装前该路径已存在的文件会被覆盖，不备份、不恢复。

卸载时会卸载 AXCL 内核模块。`axhelix-ax8860` 会先停止正在运行的 `axcl-slave-daemon` 服务（该服务会保持设备处于打开状态），卸载模块后再启动该服务，服务随后等待驱动重新安装。如果仍有程序占用 AXCL 设备，其模块无法卸载，卸载照常完成，终端会显示 `WARNING: AXCL kernel modules are still loaded`，模块保持加载；停止相关程序后手动卸载模块，或重启系统。详细信息见 `/var/log/axhelix/uninstall.log`。

### 4.5. 升级与重装

升级到新版本、重装同一版本或降级，都直接安装目标安装包：

```bash
# 从软件源升级
sudo apt update && sudo apt upgrade

# 使用本地安装包升级或降级
sudo apt install ./axhelix_<version>_amd64.deb

# 重装当前版本
sudo apt install --reinstall axhelix
```

安装脚本先构建并安装新版本的模块（不加载），之后再删除旧版本的模块与驱动源码。升级或降级时构建失败，旧版本的驱动安装保持不变。构建成功后，若旧驱动已加载，安装脚本检查 AXCL 设备是否仍被占用（`axhelix-ax8860` 先停止正在运行的 `axcl-slave-daemon` 服务）：

- 没有程序打开 AXCL 设备时，安装脚本卸载旧驱动并加载新驱动，设备随之复位并加载新固件，`install-state` 记为 `reason=ok`，无需重启。手动加载的 `ax_vtty` 不会被重新加载，与重启后一致。
- 仍有程序占用 AXCL 设备时，旧驱动保持运行，终端显示 `ACTION REQUIRED: reboot to load the new AXCL driver`，`install-state` 记为 `state=success`、`reason=reboot-required`。卸载过程中有程序打开设备、导致部分模块未能卸载时，同样如此处理。请重启系统加载新驱动；重启前不要运行 AXCL 程序，新版本的库与旧驱动可能不兼容。也可以停止占用设备的程序后再重装一次，以免重启。

安装时未加载任何 AXCL 模块的，安装脚本直接加载新驱动，无需重启。

## 5. RPM

本节适用于 CentOS、openEuler 等使用 DNF/RPM 的系统。不同发行版的软件源和内核开发包命名可能略有差异，请以发行版实际包名为准。

### 5.1. 环境

```bash
# 安装 gcc、make 和 DKMS
sudo dnf install gcc make dkms

# 安装与当前运行内核匹配的 kernel-devel 和 kernel-headers
sudo dnf install kernel-devel-$(uname -r) kernel-headers-$(uname -r)
```

### 5.2. 安装

在安装包所在目录执行：

```bash
sudo dnf install ./axhelix-2.0.0-1.x86_64.rpm
```

RPM 包执行的安装步骤与 DEB 包相同（见 4.2 节）。

:::{important}
安装完成后，请在当前 shell 执行一次以下命令，让 `/etc/profile.d/axhelix.sh` 中的 AXCL 环境配置立即生效：

```bash
source /etc/profile
```

后续新登录的 shell 会自动加载该配置。
:::

### 5.3. 验证

```bash
# 查看 DNF 包元数据
dnf info axhelix

# 查看 RPM 安装状态
rpm -qi axhelix

# 查看 AXCL 安装状态
cat /var/lib/axhelix/install-state

# 查看安装目录
ls /usr/local/axhelix

# 查看内核模块是否已加载
lsmod | grep -E '^ax'
```

### 5.4. 卸载

推荐通过 DNF 卸载：

```bash
sudo dnf remove axhelix
```

也可以直接通过 RPM 卸载：

```bash
sudo rpm -e axhelix
```

卸载时的模块卸载与告警同 4.4 节。

### 5.5. 升级与重装

```bash
# 从软件源升级
sudo dnf upgrade axhelix

# 使用本地安装包升级
sudo dnf upgrade ./axhelix-<version>.x86_64.rpm

# 使用本地安装包降级
sudo dnf downgrade ./axhelix-<version>.x86_64.rpm

# 重装当前版本
sudo dnf reinstall axhelix
```

升级和重装后是否需要重启，同 4.5 节。

## 6. 可选组件：GStreamer

`axhelix-gstreamer`（以及适用于 AX8860 主控的 `axhelix-gstreamer-ax8860`）是独立发布的可选安装包，内置 GStreamer 1.28.6、`gst-axera` 插件与源码以及示例程序，安装到 `/usr/local/axhelix/gstreamer-1.0/`。该包依赖对应类型的 AXCL 运行时包（`>= <AXCL 版本>`，例如 `2.0.0`）：

| GStreamer 包名 | 依赖的运行时包 | 适用主控 |
| ---- | ---- | ---- |
| `axhelix-gstreamer` | `axhelix (>= 2.0.0)` | 通用 x86_64 / ARM64 / RISC-V 64 / LoongArch64（新世界 ABI）主控，通过 PCIe 连接 AX8860 加速卡 |
| `axhelix-gstreamer-ax8860` | `axhelix-ax8860 (>= 2.0.0)` | 主控本身是 AX8860 芯片 |

```{note}
`axhelix-gstreamer` 与 `axhelix-gstreamer-ax8860` 互斥，需与所选的运行时包类型保持一致。下文以 `axhelix-gstreamer` 为例；使用 `axhelix-ax8860` 时，将命令中的包名替换为 `axhelix-gstreamer-ax8860`。
```

### 6.1. 本地包安装

使用本地 `.deb` 或 `.rpm` 文件安装时，需先安装对应的 `axhelix` 运行时包，再安装 `axhelix-gstreamer`；也可以在一条 `apt install` 或 `dnf install` 命令中同时传入两个本地包文件：

```bash
# DEB：先安装运行时包，再安装 GStreamer 包
sudo apt install ./axhelix_2.0.0-1_amd64.deb
sudo apt install ./axhelix-gstreamer_1.28.6-1_amd64.deb

# DEB：或在一条命令中同时安装两个本地包
sudo apt install ./axhelix_2.0.0-1_amd64.deb ./axhelix-gstreamer_1.28.6-1_amd64.deb
```

```bash
# RPM：先安装运行时包，再安装 GStreamer 包
sudo dnf install ./axhelix-2.0.0-1.x86_64.rpm
sudo dnf install ./axhelix-gstreamer-1.28.6-1.x86_64.rpm

# RPM：或在一条命令中同时安装两个本地包
sudo dnf install ./axhelix-2.0.0-1.x86_64.rpm ./axhelix-gstreamer-1.28.6-1.x86_64.rpm
```

### 6.2. 软件源安装（APT / DNF）

当 `axhelix` 和 `axhelix-gstreamer` 均已发布到已配置的 APT 或 DNF 软件源（包括本地搭建的软件源）时，直接安装 `axhelix-gstreamer` 会由包管理器自动拉取并优先安装匹配的 `axhelix` 运行时包：

```bash
# DEB（APT 软件源）
sudo apt update
sudo apt install axhelix-gstreamer

# RPM（DNF 软件源）
sudo dnf install axhelix-gstreamer
```

### 6.3. 启用环境

为避免内置的 GLib、libffi、PCRE2 等依赖库影响宿主系统，`axhelix-gstreamer` 不会写入 `/etc/profile.d/` 或 `/etc/ld.so.conf.d/`。使用前请在当前 shell 按需执行以下命令启用环境变量：

```bash
source /usr/local/axhelix/gstreamer-1.0/env.sh
```

## 7. 常见问题

### 7.1. 安装失败后如何定位原因？

优先查看包脚本日志和安装状态：

```bash
cat /var/lib/axhelix/install-state
sudo cat /var/log/axhelix/install.log
```

如果日志中提示 `kernel build tree missing`，请安装与当前运行内核匹配的 headers 或 kernel-devel，确保 `/lib/modules/$(uname -r)/build` 存在，然后重新安装。如果针对当前运行内核的 DKMS 构建失败，其构建日志保存在 `/var/log/axhelix/dkms-make.log`；后续安装不会删除该文件，请留意文件时间。

### 7.2. `state=degraded-success` 是否表示安装失败？

不是。`degraded-success` 表示内核模块已经构建并安装，但安装脚本未能加载这些模块。请根据 `/var/log/axhelix/install.log` 中的错误信息排查设备、Secure Boot（日志中记录了其状态）或模块依赖问题。排除原因后，重新安装该包（例如 `sudo apt install --reinstall axhelix` 或 `sudo dnf reinstall axhelix`）或重启系统，再确认 `ax_pcieh_core`、`ax_pcieh_xfer`、`ax_pcieh_dbg`、`ax_comm` 和 `axcl_rt` 模块已加载（`axhelix-ax8860` 还会加载 `axcl_dev` 和 `axcl_wk_monitor`）：

```bash
lsmod | grep -E '^ax'
```

### 7.3. 如何确认使用了 DKMS 还是 native make？

查看安装状态文件中的 `method` 字段：

```bash
grep '^method=' /var/lib/axhelix/install-state
```

`method=dkms` 表示通过 DKMS 构建和安装内核模块，内核更新后 DKMS 会为新内核重新构建；`method=native-make` 表示直接从驱动源码构建，仅适用于当前运行内核。

### 7.4. 卸载后为什么当前 shell 仍然保留 AXCL 环境变量？

卸载时包管理器会删除 `/etc/profile.d/axhelix.sh`，但正在运行的 shell 会保留已加载的环境变量。请重新登录，或新开一个 shell。

### 7.5. 提示 "package targets ... hosts but kernel ... is ..." 怎么办？

说明安装包与当前主控不匹配。按提示换包即可：

| 提示 | 含义 | 处理 |
| ---- | ---- | ---- |
| `install the generic axhelix package instead` | 装了 `axhelix-ax8860`，但主控不是 AX8860 芯片 | 改装 `axhelix` |
| `install the axhelix-ax8860 package instead` | 装了 `axhelix`，但主控是 AX8860 芯片 | 改装 `axhelix-ax8860` |

如果看到 `cannot read kernel configuration: ...`，说明内核 build tree 中的内核配置文件
`include/config/auto.conf` 缺失或不可读，安装脚本无法判断主控类型，因此终止安装。
请重新安装与当前内核匹配的 headers 或 kernel-devel 后重试。

该检查在解包前完成，不会安装任何文件、不会修改系统配置，也不会写入安装状态。请安装正确的包。

```{note}
检查前脚本已开始记录日志，因此 `/var/log/axhelix/install.log` 仍会被创建，上一轮的日志会被移为 `install.log.prev`，并替换更早的同名文件。如果需要保留之前的安装日志用于排查，请先备份再重试安装。
```

### 7.6. 如何在已安装的主控上更换包？

两个包互斥，例如在 AX8860 主控上误装了 `axhelix` 需要换成 `axhelix-ax8860`。

DEB 系统直接安装新包即可，APT 会先完整卸载冲突的旧包，再安装新包：

```bash
sudo apt install ./axhelix-ax8860_<version>_arm64.deb
```

RPM 系统必须先卸载、再安装，分两条命令执行：

```bash
sudo dnf remove axhelix
sudo dnf install ./axhelix-ax8860-<version>.aarch64.rpm
```

```{warning}
RPM 系统不要使用 `dnf swap` 或 `dnf install --allowerasing` 一步切换。RPM 在同一事务中先安装新包，再执行旧包的卸载脚本，旧包会删除新包刚创建的内核模块、驱动源码、系统级 CMake package 文件和安装状态文件。
```

### 7.7. 安装时提示 `ldconfig failed` 或 `ldconfig not found` 怎么办？

AXCL 库位于 `/usr/local/axhelix/lib`，不在系统默认库搜索路径中。包内的 AXCL 程序无需该缓存即可找到这些库，不受影响。按库名加载这些库的程序（例如在运行时加载 `libaxcl_*.so` 的 `ffmpeg`）以及用户自行编译、链接 AXCL 的程序，需要安装脚本执行 `ldconfig` 刷新的缓存。

安装脚本执行 `ldconfig` 失败时不会终止安装，只会在安装结束时提示。按提示排除原因（例如根文件系统只读或磁盘已满）后，手动执行：

```bash
sudo ldconfig
ldconfig -p | grep /usr/local/axhelix/lib
```

第二条命令能列出 `libaxcl_rt.so` 等库即表示已恢复。

### 7.8. 开机日志出现 `Failed to find module 'ax_...'` 怎么办？

通用包（`axhelix`）不再安装 `/usr/lib/modules-load.d/axhelix.conf`，开机时由真实根文件系统的 `udev` 按 PCI 设备 modalias 自动加载 `ax_pcieh_core`，再由 `/lib/modprobe.d/axhelix.conf` 中的 `softdep` 联动加载其余驱动；仅 AX8860 主控包（`axhelix-ax8860`）保留 `/usr/lib/modules-load.d/axhelix.conf`。

若开机日志中仍出现该提示，当前内核下没有对应模块时系统照常继续启动（systemd 245 及以上服务仍为成功；更早版本如 systemd 239 会标记为 failed）。常见原因：

- 安装的是 `axhelix-ax8860` 包，它仍通过 `/usr/lib/modules-load.d/axhelix.conf` 在开机时加载驱动。
- 管理员此前在 `/etc/modules-load.d/axhelix.conf` 留有手工覆盖文件（安装时会打印 `legacy override` 告警），或旧 initrd 中仍残留旧版 `modules-load.d` 配置：若需禁用自动加载，请按 7.10 改为在 `/etc/modprobe.d/` 下添加 `blacklist ax_pcieh_core`，删除 `/etc/modules-load.d/axhelix.conf` 后按需重建 initrd（例如执行 `sudo dracut --force`）。
- 安装未完成（例如安装脚本失败后包处于半配置状态）：按 7.1 排查。DEB 系统修复后执行 `sudo dpkg --configure -a`；RPM 系统先用 `sudo dnf remove` 卸载该包，修复后重新安装。
- 升级内核后未安装新内核的 headers，DKMS 无法为新内核构建模块：安装与当前内核匹配的 headers 或 kernel-devel 后执行 `sudo dkms autoinstall`。

### 7.9. 使用 dracut 的系统升级内核后冷启动加速卡无法就绪，日志有 `pac_not_found` 怎么办？

RHEL/openEuler/麒麟/统信等系统以及 Ubuntu 25.10 起使用 dracut 生成 initrd。旧版本的包会让 dracut 把 AXCL 驱动打进 initrd，驱动在根文件系统挂载前加载，读不到 `/lib/firmware/axcl/ax8860_card.pac`。新版本的包通过 `/usr/lib/dracut/dracut.conf.d/axhelix.conf` 把 AXCL 驱动排除在 initrd 外，安装时还会检查当前内核和其他已安装 DKMS 模块的内核的 initrd，发现 AXCL 驱动时自动原地重建。

手动检查和修复：

```bash
sudo lsinitrd /boot/initramfs-$(uname -r).img | grep -E 'ax_|axcl_'   # Ubuntu 为 /boot/initrd.img-$(uname -r)
sudo dracut --force /boot/initramfs-$(uname -r).img $(uname -r)
```

在 chroot 或容器中安装时不会自动重建，安装时会打印对应的 `dracut --force` 命令，请在目标主机上执行。

### 7.10. 如何关闭开机自动加载 AXCL 驱动？

- 通用包 `axhelix`：在 `/etc/modprobe.d/` 下任一配置文件中写入 `blacklist ax_pcieh_core`。如果此前用 `/etc/modules-load.d/axhelix.conf` 覆盖过，该文件已不再生效，请删除它并按需重建 initrd（例如执行 `sudo dracut --force`），否则 `systemd-modules-load` 和 dracut 仍会读取它。
- `axhelix-ax8860` 包：在 `/etc/modules-load.d/` 下放置同名空文件 `axhelix.conf`（或将其软链到 `/dev/null`）以屏蔽 `/usr/lib/modules-load.d/axhelix.conf`。

### 7.11. 未插卡的主机重启后 `axclInit()` 失败？

属于预期行为。通用包只在检测到 AX8860 PCIe 设备时加载驱动；未插卡的主机重启后不加载 AXCL 驱动，`/dev/axcl_rt` 不存在，`axclInit()` 返回 `AXCL_ERR_RT_FAIL`，日志提示 `AXCL driver not loaded: no AX8860 PCIe device detected, or the driver failed to load`。安装完成后到下次重启前，安装脚本已显式加载过驱动，因此这段时间内 `/dev/axcl_rt` 存在。插卡后或执行 `echo 1 | sudo tee /sys/bus/pci/rescan` 发现设备后，驱动会自动加载。

### 7.12. 加速卡启动慢，`lifecycle` 显示 `fw_waiting=1`？

驱动加载时如果 `/lib/firmware/axcl/ax8860_card.pac` 还不可见（例如驱动在 initrd 中提前加载，或 `/lib/firmware` 位于尚未挂载的独立分区），会每 1s 重试一次，最长等待 600s。等待期间 `/proc/ax_proc/pcie/host/card<X>/dev<Y>/lifecycle` 显示 `fw_waiting=1` 和递增的 `fw_wait_retries`；固件出现后自动继续启动加速卡，`dmesg` 中打印 `pac_found_after_wait`。

超过 600s 仍读不到固件时，设备以 `pac_not_found` 标错。确认固件就位后，按依赖逆序卸载全部 AXCL 模块，再执行 `sudo modprobe ax_pcieh_core`（通用包由 `softdep` 带出其余模块；`axhelix-ax8860` 需按 `modules-load.d` 中的列表逐个加载），无需复位加速卡。替换固件文件时请使用同一文件系统内的 `mv`，不要直接 `cp` 覆盖，避免驱动读到写了一半的文件。

## 8. 高级说明

### 8.1. 安装后的系统路径

AXCL 包安装后会写入或使用以下系统路径。排查安装、运行或卸载问题时，可优先查看这些位置。

| 路径 | 说明 |
| ---- | ---- |
| `/usr/local/axhelix` | AXCL 默认安装目录，包含 `bin`、`lib`、`include`、`test` 等子目录。 |
| `/lib/firmware/axcl/ax8860_card.pac` | 驱动加载的设备固件。 |
| `/usr/local/axhelix/bin/axcl.json` | AXCL 包配置文件。 |
| `/usr/local/axhelix/src/drv` | 包内携带的驱动源码。 |
| `/usr/src/axhelix-<version>` | 安装脚本创建的驱动源码目录，用于 DKMS 或 native make 构建。 |
| `/lib/modules/$(uname -r)/extra/axhelix`、`/lib/modules/$(uname -r)/updates/dkms` | 当前内核下 AXCL 内核模块安装目录（native make 与部分发行版 DKMS 安装在 `extra/axhelix`，Debian/Ubuntu 的 DKMS 安装在 `updates/dkms`）。 |
| `/var/lib/axhelix/install-state` | 安装状态记录。 |
| `/var/log/axhelix/install.log` | 安装日志。上一次的日志保留为 `install.log.prev`。 |
| `/var/log/axhelix/uninstall.log` | 卸载日志。上一次的日志保留为 `uninstall.log.prev`。 |
| `/etc/profile.d/axhelix.sh` | 随包安装的 shell 环境配置，设置 `PATH`、`CMAKE_PREFIX_PATH`、`PKG_CONFIG_PATH`。 |
| `/etc/ld.so.conf.d/axhelix.conf` | 随包安装的动态链接器配置。 |
| `/usr/lib/modules-load.d/axhelix.conf` | 仅 AX8860 主控包（`axhelix-ax8860`）随包安装的开机模块加载配置；通用包不再安装该文件，改由 PCI modalias 与 `modprobe.d` `softdep` 自动加载。如需调整，在 `/etc/modules-load.d/` 下放置同名文件覆盖。 |
| `/lib/modprobe.d/axhelix.conf` | 随包安装的模块软依赖（`softdep`）与参数配置。如需调整或禁用自动加载，可在 `/etc/modprobe.d/` 下放置同名覆盖文件或添加 `blacklist ax_pcieh_core`（见 7.10）。 |
| `/lib/udev/rules.d/90-axera-pcie-vnet.rules` | 随包安装的 udev 规则，使 NetworkManager 不接管 PCIe 虚拟网卡接口。如需调整，在 `/etc/udev/rules.d/` 下放置同名文件覆盖。 |
| `/usr/lib/dracut/dracut.conf.d/axhelix.conf` | 随包安装的 `dracut` 排除配置（`omit_drivers`），防止 AXCL 内核模块被打入 initrd 而在根文件系统挂载前提前加载。如需调整，在 `/etc/dracut.conf.d/` 下放置同名文件覆盖。 |
| `/usr/lib/cmake/axcl`、`/usr/lib64/cmake/axcl` | 系统级 CMake package 文件，使 `find_package(axcl)` 无需设置 `CMAKE_PREFIX_PATH` 即可找到 AXCL。仅当 `/usr/lib64` 存在时才会创建 `/usr/lib64/cmake/axcl`。 |
