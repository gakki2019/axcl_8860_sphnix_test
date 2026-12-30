# axcl-smi

`axcl-smi` 是 AXCL 的设备管理命令行工具，在主控上运行，用于查看设备状态、查询与在线升级板载 SPL 固件、复位重启加速卡或单颗独立设备、在设备上执行命令、在主控和设备之间传输文件，以及收集设备日志。


## 1. 功能概述

| 能力       | 说明                                                                                     |
| ---------- | ---------------------------------------------------------------------------------------- |
| 设备概览   | 列出所有设备的固件版本、温度、CPU/NPU 利用率、内存使用情况，以及使用这些设备的主控进程。     |
| 设备详情   | 显示单个设备的完整信息，包括 UID、SPL 版本与槽位、各模块频率、各 NPU 核利用率和 PCI 信息。 |
| 实时监控   | 定时刷新显示各设备的温度、利用率和内存占用。                                               |
| 远端 shell | 在设备上执行一条 shell 命令并显示输出。                                                  |
| 文件传输   | 在主控和设备之间上传、下载文件或目录。                                                   |
| 日志收集   | 把设备日志打包下载到主控，可收集单个设备，也可用 `--all` 收集全部设备。                     |
| 设备数量   | 以单个整数输出设备数量，供脚本使用。                                                       |
| 拓扑查询   | 显示各卡在主控 PCIe 树中的位置、芯片间的 C2C 互联关系，以及设备两两之间的互联类型。          |
| 固件管理   | 查询 PCIe 加速卡或单设备的板载 SPL 固件版本与 A/B 槽位状态，或按整卡／单颗独立设备在线升级板载 SPL 固件（仅 64 位 Linux 主控）。 |
| 设备/整卡重启 | 复位重启指定的 PCIe 加速卡或单颗独立设备，并等待其重新上线（仅 Linux 主控）。             |


## 2. 命令总览

```text
axcl-smi [command [args...]] [options]
```

| 命令          | 说明                                     | 目标选择参数 |
| ------------- | ---------------------------------------- | ----------------- |
| （无命令）    | 显示设备概览；指定 `-n` 时进入实时监控   | `-d` 可选 |
| `info`        | 显示设备详情                             | `-d` 可选 |
| `watch`       | 实时监控设备状态                         | `-d` 可选 |
| `sh`          | 在设备上执行 shell 命令                  | 必须 `-d` |
| `push`        | 上传文件或目录到设备                     | 必须 `-d` |
| `pull`        | 从设备下载文件或目录                     | 必须 `-d` |
| `collect-log` | 收集设备日志并下载到主控                 | 必须 `-d` 或 `--all` |
| `query-device-count` | 以纯整数输出设备数量              | 忽略 `-d` |
| `topo`        | 显示卡的拓扑                             | `-c` 可选（不支持 `-d`） |
| `fw status`   | 显示卡或指定设备的板载 SPL 版本与 A/B 槽位状态 | `-c` 或 `-d` 可选（互斥） |
| `fw update`   | 在线升级整卡或单颗独立设备的板载 SPL 固件 | 必须 `-c` 或 `-d`（互斥） |
| `reboot`      | 复位重启整卡或单颗独立设备               | 必须 `-c` 或 `-d`（互斥） |

全局选项：

| 选项               | 默认值 | 说明                                                                                                                       |
| ------------------ | ------ | -------------------------------------------------------------------------------------------------------------------------- |
| `-d`、`--device`   | 无     | 设备索引，从 `0` 开始。`info`、`watch` 和概览不指定时显示所有设备；`sh`、`push`、`pull` 必须指定一个设备；`collect-log` 需指定 `-d` 或 `--all`；`fw status`、`fw update`、`reboot` 可用 `-d` 指定单个设备（与 `-c` 互斥）；`topo` 不支持此选项。 |
| `-n`、`--interval` | `2`    | 实时监控的刷新间隔，单位为秒，`0` 按 `2` 秒处理。                                                                          |
| `-v`、`--version`  | --     | 显示版本并退出。                                                                                                           |
| `-h`、`--help`     | --     | 显示帮助并退出。                                                                                                           |

```{note}
- 设备索引始终按主控上的全部设备编号，不受 `AXCL_VISIBLE_DEVICES` 影响。下文输出中 `Card/Dev` 的 `Dev` 部分、进程表的 `Dev` 列和提示信息中的 `device N` 都是设备索引；`Card` 部分是物理卡号（见第 3 节）。
- 为了不打乱表格输出，`axcl-smi` 默认不在终端打印 Runtime 日志；排查问题时可通过 `AXCL_HOST_CONSOLE_LEVEL` 打开，如 `AXCL_HOST_CONSOLE_LEVEL=3 axcl-smi info -d 0`。
- 按一次 `Ctrl+C`，`axcl-smi` 会在当前操作或当前一轮刷新完成后退出。长时间没有反应时（例如设备无响应）可再按一次强制退出，此时可能留下未传完的文件。执行 `fw update` 期间升级流程不可中断，`Ctrl+C` 会被忽略直至升级完成并输出结果摘要。
```

## 3. 设备概览

不带命令执行时，显示所有设备的概览以及使用这些设备的主控进程：

```bash
root:/# axcl-smi
+------------------------------------------------------------------------------------------------+
| AXCL-SMI  V0.2.0                                                                Driver  V0.2.0 |
+-----------------------------------------+--------------+---------------------------------------+
| Card/Dev Name                  Firmware | Bus-Id       |                          Memory-Usage |
| Fan      Temp             Pwr:Usage/Cap | CPU      NPU |                             CMM-Usage |
|=========================================+==============+=======================================|
| 0/0      ax8860                  V0.2.0 | 0000:02:00.0 |                337 MiB /    15461 MiB |
| --       35C                    -- / -- | 18%      19% |               4259 MiB /    49152 MiB |
+=========================================+==============+=======================================+

+------------------------------------------------------------------------------------------------+
| Processes:                                                                                     |
| Dev       PID  Process Name                                                   NPU Memory Usage |
|================================================================================================|
|    0     9237  /usr/local/axhelix/bin/aibox/aibox                                    10260 KiB |
+------------------------------------------------------------------------------------------------+
```

字段说明：

| 字段                   | 说明                                               |
| ---------------------- | -------------------------------------------------- |
| `Card/Dev`             | `<物理卡号>/<设备索引>`。物理卡号由驱动按 C2C 互联关系划分，经 C2C 互联的芯片属于同一张卡；卡号未知时显示 `-`。有卡被移除后，其余卡保留原物理卡号（卡号可能不连续）。行按卡号、设备索引排序，同一张卡的设备之间用虚线分隔，每张卡结束处用粗线分隔。 |
| `Name`                 | 芯片型号，最多显示 8 个字符。                      |
| `Firmware`             | 设备固件版本。                                     |
| `Driver`               | 主控驱动版本。                                     |
| `Bus-Id`               | 设备在主控上的 PCIe 地址。经 C2C 互联、没有自己的 PCIe 地址的芯片显示为 `C2C(<C2C 芯片 ID>)`，芯片 ID 未知时显示 `C2C(-)`。AX8860 作为主控时，运行 AXCL 的本片设备（Local Device）显示为 `Local`。 |
| `Temp`                 | 芯片温度，单位为摄氏度。                           |
| `CPU` / `NPU`          | 设备 CPU 和 NPU 利用率（NPU 为各核平均值）。       |
| `Memory-Usage`         | 设备系统内存的已用量和总量。                       |
| `CMM-Usage`            | 设备 CMM 内存的已用量和总量。                      |
| `Fan`、`Pwr:Usage/Cap` | 当前版本不支持，显示为 `--`。                      |
| `Dev`                  | 进程表中为设备索引。                               |
| `PID`                  | 使用该设备的主控侧进程号。                         |
| `Process Name`         | 主控侧进程路径，过长时会截短显示。                 |
| `NPU Memory Usage`     | 该主控进程在设备上占用的 NPU 内存。                |


## 4. 设备详情

`info` 显示单个设备的完整信息，比概览多出 UID、板载 SPL 版本与运行槽位、各模块频率、各 NPU 核利用率和 PCI 信息（以下示例省略了部分频率项）：

```bash
root:/# axcl-smi info -d 0
================ axcl-smi V0.2.0 ================
Card/Dev                : 0/0
Product Name            : ax8860
UID                     : 0000000000000000
Driver                  : V0.2.0
Firmware                : V0.2.0
SPL
    Version             : V0.12.0
    Running Slot        : B
Temperature(C)
    Chip                : 35
Frequency(MHz)
    DDR                 : 7496 Mbps
    CPU_CLST0_0         : 1650
    CPU_CLST0_1         : 1650
    ...
    DSU                 : 1200
    CPU_FAB_PCIE        : 1200
    NPU0_MAIN0          : 1000
    NPU0_CONV0          : 1000
    ...
    VENC                : 500
    VDEC0               : 1000
    IVE0                : 800
    ...
Utilization(%)
    CPU                 : 19
    NPU0                : 20
    NPU1                : 0
    NPU2                : 0
    NPU3                : 0
Memory Usage(MB)
    Total               : 15461
    Used                : 337
    Free                : 15124
CMM Usage(MB)
    Total               : 49152
    Used                : 4259
    Free                : 44892
Power(W)
    Usage               : --
    Cap                 : --
    Max                 : --
    Min                 : --
Fan Speed(%)            : --
PCI
    Vendor ID           : 0x1F4B
    Device ID           : 0x8860
    Sub-Vendor ID       : 0x1F4B
    Sub-Device ID       : 0x8860
    Domain              : 0000
    Bus                 : 02
    Device              : 00
    Function            : 00
    Max Speed(GT/s)     : 32.0 (Gen 5)
    Max Width(x)        : 8
    Current Speed(GT/s) : 8.0  (Gen 3)
    Current Width(x)    : 4
```

不指定 `-d` 时依次显示所有设备。功耗和风扇转速当前版本不支持，显示为 `--`。

`SPL` 分组显示该芯片本次启动运行的板载引导固件（SPL）版本与运行槽位（`A` 或 `B`）；若运行槽位处于未提交的试跑状态，槽位后会标注 `(trial)`。`Firmware` 行仍表示设备侧系统固件版本。本片设备（Local Device）不显示 `SPL` 分组；主控驱动版本不支持、当前 SPL 不支持 A/B 固件查询或启动缓存不可用时，`Version` 与 `Running Slot` 均显示为 `--`。查看完整的 A/B 槽位元数据请使用 `axcl-smi fw status`。

每个 NPU 核的利用率是该核各虚拟 NPU（VNPU）利用率的平均值，占满整核的任务记为 100%。若设备包含多个 NPU Cluster，`Utilization(%)` 会依次输出整体 `NPU`、各 `Cluster<n>` 平均利用率以及缩进的 `Core<n>` 利用率。

## 5. 实时监控

`watch` 按 `-n` 指定的间隔刷新显示，适合观察负载变化：

```bash
# 每 2 秒刷新一次所有设备的状态
axcl-smi watch -n 2

# 只看 0 号设备，每 1 秒刷新一次
axcl-smi watch -d 0 -n 1
```

输出格式：

```text
Card/Dev Chip     Pwr(W)     Temp(C)     CPU (%)     NPU(%)     Memory(%)     CMM(%)
0/0      ax8860   --         35          16          19         2             8
```

`Memory(%)` 和 `CMM(%)` 为已用量占总量的百分比。按 `Ctrl+C` 退出。

```{note}
不带命令但指定了 `-n` 时，同样进入实时监控，等同于 `axcl-smi watch -n <间隔>`；不指定 `-n` 时只显示一次概览。
```

## 6. 远端 shell

`sh` 在指定的设备上执行一条 shell 命令，并把输出显示在主控上。请用双引号括起整条命令，否则以 `-` 开头的参数会被 `axcl-smi` 当成自己的选项，空格、`*`、`|`、`>` 等字符也会先被主控的 shell 处理。命令中含 `$` 或反引号时请改用单引号，否则它们会先在主控上展开：

```bash
axcl-smi sh -d 0 "free"
axcl-smi sh -d 0 "ls -l /opt/data"
```

```{warning}
命令会原样交给设备执行，不做任何检查或过滤，并且通常以 root 权限运行。`rm -rf`、`dd`、`mkfs`、覆盖系统文件等操作会立即生效且无法撤销，可能损坏设备文件系统，甚至需要重新烧写固件。

只执行清楚后果的命令；不要把外部输入、配置文件、网络数据或来源不明的脚本内容拼接进命令。
```

- 命令默认 10 秒超时，可通过 [AXCL_SMI_SHELL_TIMEOUT](../../appendix/environment_variables.md#AXCL_SMI_SHELL_TIMEOUT) 调整。
- 输出最多返回 1 MiB，超出部分会被截断，可通过 [AXCL_SHELL_CMD_OUTPUT_LIMIT](../../appendix/environment_variables.md#AXCL_SHELL_CMD_OUTPUT_LIMIT) 调整。
- 不支持 `top`、`vi` 等交互式命令。
- 命令执行失败（返回非 `0`、被终止或超时）时，仍会显示命令已有的输出（没有输出时显示失败原因，如 `shell command exited with status 1`），随后提示 `shell command failed on device N`，`axcl-smi` 返回非 `0`。提示 `shell RPC timed out` 时，设备上的命令可能仍在运行。

在程序中执行设备命令可使用 [axclrtControlExecuteShellCmd](../c/control_api.md#axclrtControlExecuteShellCmd)。

## 7. 文件传输

`push` 把主控上的文件或目录上传到设备，`pull` 从设备下载到主控：

```bash
# 上传单个文件
axcl-smi push -d 0 ./model.axmodel /tmp/model.axmodel

# 下载单个文件
axcl-smi pull -d 0 /tmp/runtime.log ./runtime.log

# 目标是目录时，文件按原名放入该目录，等同于 /opt/bin/model.axmodel
axcl-smi push -d 0 ./model.axmodel /opt/bin/
```

传输目录时必须加 `-r` 或 `--recursive`：

```bash
# /tmp/deploy 已存在时，上传后为 /tmp/deploy/assets
axcl-smi push -d 0 -r ./assets /tmp/deploy
axcl-smi pull -d 0 --recursive /tmp/deploy/assets ./download
```

注意事项：

- 每次只能对一个设备传输。
- 不加 `-r` 时只能传单个普通文件，且不支持空文件；加 `-r` 时只能传目录，目录中的空文件可以正常传输。
- 不加 `-r` 时，目标是已存在的目录或以 `/` 结尾，文件按原名放入该目录。上传到设备上的目录时建议以 `/` 结尾，否则会先检查目标是否为目录，检查失败则不传输。
- 加 `-r` 时，目标目录已存在，源目录整个放到它下面；目标目录不存在，则新建该目录并放入源目录的内容。两种情况下，目标目录的上一级目录都必须已存在。
- 不加 `-r` 时，`push` 要求设备上目标文件的上一级目录已存在；`pull` 会在主控上自动创建缺失的上级目录。
- 单个文件不超过 4 GiB，不支持设备文件、管道等特殊文件。
- 同名文件会被覆盖，目标目录中原有的其他文件保留。
- `pull` 下载前会先检查主控上的目标位置能否写入，不能写入时直接报错。
- 文件传输要求主控软件包与设备固件版本配套，否则传输会失败。

更多细节参见 [文件接口](../c/file_api.md)。

## 8. 日志收集

`collect-log` 把设备上 `/opt/data` 下的 `AXSyslog`、`axclLog` 目录和设备内核日志打包成 `tar.gz`，下载到主控：

```bash
# 下载到当前目录
axcl-smi collect-log -d 0

# 下载到指定目录
axcl-smi collect-log -d 0 /tmp/axcl-logs

# 收集全部设备，每个设备生成一个文件
axcl-smi collect-log --all /tmp/axcl-logs
```

文件名格式为 `device<设备索引>_log_<日期>_<时间>_<毫秒>.tar.gz`，解压后是一个同名目录：

```text
device0_log_20260923_101530_204.tar.gz
└── device0_log_20260923_101530_204/
    ├── AXSyslog/
    ├── axclLog/
    └── dmesg.txt
```

说明：

- 收集不会打断设备上正在写入的日志，归档中的日志为收集时刻的内容。
- `dmesg.txt` 是设备的内核日志。获取失败时只给出提示，归档中不含该文件。
- 设备上 `AXSyslog` 和 `axclLog` 都不存在时，收集失败。
- 收集过程中的提示信息会打印到 stderr，并标明设备索引。收集期间若有日志文件被轮转或删除，也会在这里提示，对应文件在归档中可能不完整。
- 输出目录不能写入时直接报错。在没有写权限的目录（如 `/usr/local/axhelix/bin`）下执行时，请指定输出目录，如 `axcl-smi collect-log -d 0 /tmp`。
- `--all` 逐个设备收集，不能与 `-d` 同时使用。某个设备失败不影响其他设备，结束时显示 `collect-log: <成功数>/<总数> devices succeeded`（无响应而被跳过的设备计入总数），有设备失败时返回非 `0`。收集中按 `Ctrl+C`，会在当前设备完成后停止；若还有未收集的设备，这些设备会被跳过，汇总行末尾带 `(interrupted)` 并返回非 `0`。
- 日志较多时打包可能超时，可调大 [AXCL_SMI_SHELL_TIMEOUT](../../appendix/environment_variables.md#AXCL_SMI_SHELL_TIMEOUT)。
- 无论下载是否成功，设备上的临时文件都会被清理。打包超时时，设备上 `/opt/data` 下可能留下 `.collect_*` 目录或未完成的 `device*_log_*.tar.gz`，确认没有其他收集任务在进行后，可用 `axcl-smi sh` 删除。

## 9. 设备数量

`query-device-count` 输出主控上的设备数量：一个十进制整数加换行，stdout 上没有其他内容，脚本可以直接使用：

```bash
count=$(axcl-smi query-device-count) || exit 1
echo "devices: $count"
```

说明：

- 统计主控检测到的全部设备，没有响应的设备也计入。未设置 `AXCL_VISIBLE_DEVICES` 时，与应用通过 `axclrtGetDeviceCount` 得到的数量相同。要查看各设备是否响应，请执行不带命令的 `axcl-smi`。
- `-d` 对该命令无效。
- AXCL 无法初始化时（例如驱动未加载），stdout 不输出任何内容，错误信息打印到 stderr，并返回非 `0`。

## 10. 拓扑查询

`topo` 显示卡的拓扑：芯片位于主控 PCIe 树的什么位置、哪些芯片经 C2C 挂在其他芯片之后，以及任意两个设备之间的互联类型。它只读取主控驱动中的拓扑信息，不探测设备，也不启动设备上的进程，设备离线时同样可以查询。

```text
axcl-smi topo [-c <card_id>] [-m | -t]
```

| 选项             | 说明                                                                 |
| ---------------- | -------------------------------------------------------------------- |
| `-c`、`--card`   | 只显示指定的卡。卡号从 `0` 开始，与概览中 `Card/Dev` 的卡号一致；有卡移除后卡号可能不连续，可先执行 `axcl-smi topo` 查看实际卡号。 |
| `-m`、`--matrix` | 只显示互联矩阵和图例。                                               |
| `-t`、`--tree`   | 只显示拓扑树。                                                       |

`topo` 不支持 `-d`，要查看某个设备，请用 `-c` 指定它所在的卡。

以一张 4 芯卡为例，其中 1 颗芯片直连主控，其余 3 颗经 C2C 互联：

```text
root:/# axcl-smi topo
AXCL-SMI Topology (1 Card, 4 Devices, Generation 1)

Card 0: 4 chips | Mode: Single PCIe EP + C2C (RING)
Host Root Port 0000:00:06.0
  `-- Dev 0  [Chip 2]  0000:02:00.0  Gen4 x4 (Max Gen5 x4)  DMA Owner  ONLINE
      |-- Dev 1  C2C(1)  hop 1  ONLINE
      |-- Dev 2  C2C(0)  hop 2  ONLINE
      `-- Dev 3  C2C(3)  hop 1  ONLINE

Interconnect Matrix:
        Dev0    Dev1    Dev2    Dev3
Dev0    X       C2C     C2C2    C2C
Dev1    C2C     X       C2C     C2C2
Dev2    C2C2    C2C     X       C2C
Dev3    C2C     C2C2    C2C     X

Card 0 C2C Links (Ring):
  Dev 2 (Chip 0) <-- C2C --> Dev 1 (Chip 1)
  Dev 1 (Chip 1) <-- C2C --> Dev 0 (Chip 2)
  Dev 0 (Chip 2) <-- C2C --> Dev 3 (Chip 3)
  Dev 3 (Chip 3) <-- C2C --> Dev 2 (Chip 0)

Legend:
  X       = Self
  C2C     = Direct C2C link; C2C# = C2C path of # hops
  PIX     = Both PCIe endpoints below the same switch level (downstream ports only)
  PXB     = PCIe path crosses more than one switch level, within one Root Port
  PHB     = PCIe path crosses the Root Complex between Root Ports
  SYS     = Different PCIe Root Complexes
  -       = Unknown
  C2C(x)  = No Host PCIe BDF; reached over C2C through its DMA owner, x = C2C chip ID
  hop N   = C2C hops from the DMA owner
```

输出说明：

- 卡由驱动按 C2C 互联关系划分。没有 C2C 互联的芯片各自是一张卡，即使它们位于同一个 PCIe Switch 下。有卡被移除后，其余在位卡保持原有卡号不重排（卡号集合可能不连续）；新接入的卡会优先复用最小的空闲卡号。
- 拓扑树从主控的 Root Port 开始，依次列出 PCIe Switch、Switch 端口和芯片。直连主控的芯片显示 PCIe 地址和链路速率；经 C2C 互联的芯片挂在为它代理主控访问的芯片之下，显示 `C2C(<C2C 芯片 ID>)` 及其到该芯片的跳数。在 PCIe 拓扑中，代理其他 C2C 芯片访问的芯片行会标注 `DMA Owner`（`Local SoC` 芯片不显示该标记）。
- AX8860 作为主控时，运行 AXCL 的本片芯片单独成一张卡，挂在 `Local SoC` 下，`Mode` 为 `Local SoC`。有芯片经 C2C 与它互联时，这些芯片挂在本片之下，`Mode` 显示 `Local SoC + C2C (<类型>)`，`<类型>` 为上报的 C2C 拓扑（`SINGLE`、`CHAIN`、`RING` 或 `MESH`，未上报时为 `unknown`）。对于 PCIe 卡，若驱动上报了 C2C 拓扑类型，`Mode` 同样显示上报的类型（如 `PCIe Switch + C2C (CHAIN)`），未上报时回退为 `RING`。环上有芯片掉线时上报为 `CHAIN`。
- 图例只在拓扑中有直连主控的芯片时显示 PCIe 各行，只在有本片芯片时显示 `Local` 行。
- 互联矩阵中，同卡内经 C2C 直连（1 跳）的两个设备显示 `C2C`；都直连主控但不直连 C2C 时显示两者的 PCIe 距离；同卡内至少有一颗芯片仅经 C2C 接入（未直连主控）且两者相距多跳时显示 `C2C<跳数>`；位于不同卡时显示两者的 PCIe 距离（经 C2C 互联的芯片按其 `DMA Owner` 计算），但涉及 `Local SoC` 卡的跨卡单元没有主控 PCIe 端点，显示 `-`。
- PCIe 距离按两颗芯片到 Root Port 的路径判断：`PIX` 表示两者只经过同一级 Switch 的下游端口，`PXB` 表示经过多级 Switch，`PHB` 表示位于同一 Root Complex 的不同 Root Port 下，`SYS` 表示位于不同 Root Complex。`SYS` 不表示 NUMA 距离。
- 驱动上报了卡的 C2C 链路时，跳数和 `C2C Links` 列表按上报的链路计算（标题括号中为全大写类型，如 `Card 0 C2C Links (RING):`）；未上报时，PCIe 加速卡回退按 4 芯环计算（标题为 `Card 0 C2C Links (Ring):`，芯片在环上的位置即其 C2C 芯片 ID），`Local SoC` 卡不回退，相关跳数显示 `-` 且不输出 `C2C Links`。卡上有芯片未被发现或已掉线时，`Mode` 追加 `partial`，跳数绕开缺失的芯片计算。C2C 芯片 ID 或跳数未知时，相关的矩阵单元格和 `hop` 显示 `-`。
- 只有一个设备时不显示互联矩阵，指定 `-m` 时仍显示。

## 11. 固件管理

`fw` 子命令用于查询和在线升级 PCIe 加速卡的板载 NOR Flash 引导固件（SPL，支持 A/B 双槽切换与试跑核验）。

- 仅支持 64 位 Linux 主控；不支持本片设备（Local Device）。
- 支持按物理卡号 `-c <card_id>` 或按设备索引 `-d <device>` 选择目标（两者互斥）。其中 `fw update -d <device>` 仅支持可独立操作的 PCIe 设备；C2C 级联卡上的芯片（含代理 C2C 芯片访问的主控直连芯片及经 C2C 互联的芯片）须使用 `-c <card_id>` 整卡升级。

### 11.1 查询固件状态（`fw status`）

`fw status` 显示各卡或指定设备的板载 SPL 固件版本、当前运行槽位、目标活动槽位及 A/B 槽位元数据：

```text
axcl-smi fw status [-c <card_id> | -d <device>]
```

| 选项             | 说明                                                                   |
| ---------------- | ---------------------------------------------------------------------- |
| `-c`、`--card`   | 只显示指定的卡。卡号与概览中 `Card/Dev` 的卡号一致（有卡移除后可能不连续）；与 `-d` 互斥。 |
| `-d`、`--device` | 只显示指定设备所在卡的卡级信息及该设备的芯片行；与 `-c` 互斥。          |

不指定 `-c` 与 `-d` 时列出所有卡。

示例（包含一张 4 芯 PCIe 加速卡和一张本片设备卡）：

```text
root:/# axcl-smi fw status
SPL Firmware Status (2 Cards, 5 Devices)

Card 0
    Profile             : AX8860_card_pcie_4c
    Boot Mode           : NOR_G0
    Slot Size           : 256 KiB
    A/B Update          : Supported

                                                               Slot A          Slot B
    Card/Dev  Chip  SPL Version             Running    Active  Pri  Tries  OK  Pri  Tries  OK
    0/0       2     V0.12.0_20261214113541  B          B        14      7   1   15      7   1
    0/1       1     V0.12.0_20261214113541  B          B        14      7   1   15      7   1
    0/2       0     V0.12.0_20261214113541  B (trial)  B        14      7   1   15      1   0
    0/3       3     V0.12.0_20261214113541  B          B        14      7   1   15      7   1

Card 1
    Profile             : Local SoC
    A/B Update          : Not Supported
```

输出说明：

- 卡级信息包括 `Profile`（板型标识）、`Boot Mode`（启动介质模式）、`Slot Size`（单个槽位容量）和 `A/B Update`（是否支持 A/B 在线升级）；若该卡正在升级，还会额外显示 `Status : Updating`。本片设备（Local Device）只显示 `Profile : Local SoC` 与 `A/B Update : Not Supported`，不显示芯片表。
- 芯片表中，`Card/Dev` 为 `<物理卡号>/<设备索引>`，`Chip` 为 C2C 芯片号（未知时显示 `-`），`SPL Version` 为当前运行 SPL 版本，`Running` 为当前运行槽位（`A` 或 `B`，处于未提交试跑状态时标注 `(trial)`），`Active` 为下次启动的目标槽位。
- `Slot A` 与 `Slot B` 分别列出两个槽位的元数据：`Pri`（启动优先级）、`Tries`（剩余试跑次数）和 `OK`（`1` 表示已确认可用，`0` 表示未确认）。
- 某颗芯片离线、升级中、查询失败或运行不支持 A/B 的旧版 SPL 时，该行依次显示 `-- (offline)`、`-- (updating)`、`-- (query failed)` 或 `Unsupported`，其余列显示 `--`，不影响其他芯片和卡的显示。

### 11.2 在线升级固件（`fw update`）

`fw update` 对指定加速卡的**全部芯片**（`-c <card_id>`）或**单颗独立设备**（`-d <device>`）写入新 SPL 到备用槽、复位试跑并核验，核验通过后提交新槽位：

```text
axcl-smi fw update (-c <card_id> | -d <device>) [-f | --force] <image>
```

| 选项 / 参数      | 说明                                                                                              |
| ---------------- | ------------------------------------------------------------------------------------------------- |
| `-c`、`--card`   | 目标物理卡号（与 `-d` 二选一）。升级作用于该卡的全部芯片。                                          |
| `-d`、`--device` | 目标设备索引（与 `-c` 二选一）。仅升级该单颗独立 PCIe 设备（如单芯卡或直连主控且下方无 C2C 级联芯片的芯片）；本片设备与 C2C 级联芯片不支持单独升级，须改用 `-c <card_id>`。 |
| `-f`、`--force`  | 强制执行：忽略正在使用目标卡或目标设备的 AXCL 进程；同时允许传入不含板型元数据的裸 SPL `.bin` 镜像。 |
| `<image>`        | 必填。固件镜像路径。推荐使用与加速卡型号匹配的 `.axp` 固件包；配合 `--force` 时也支持已签名的裸 SPL `.bin`。 |

```{warning}
- 执行 `fw update` 需要 root 权限。
- 升级会**复位目标卡（`-c`）或目标设备（`-d`）**并中断其上所有正在运行的任务，过程可能持续数分钟（视芯片数量而定）。**期间请勿断电、重启主机或热拔插加速卡**；命令会自动忽略 `Ctrl+C` 直至升级结束并输出摘要。
- 升级前请先停止使用目标的业务进程。使用 `-f` / `--force` 强制升级时，正在运行中的业务进程不会自动恢复，升级后必须重启对应进程。
- 请勿对同一张卡并发执行 `fw update` 或 `reboot`，也不要同时通过其他固件升级或烧录工具操作同一张卡。
- 强烈推荐使用与板卡型号配套的 `.axp` 固件包，工具会在复位前校验包完整性和板型（如 1 芯 / 4 芯）是否匹配；裸 SPL `.bin` 不包含板型信息，仅在确认镜像与硬件完全一致时配合 `--force` 使用。
```

示例：

```bash
# 整卡升级 0 号卡（如 4 芯卡）
sudo axcl-smi fw update -c 0 ./AX8860_card_pcie_4c_V0.12.0.axp

# 单独升级 0 号独立 PCIe 设备（如单芯卡或 PCIe Switch 下的独立芯片）
sudo axcl-smi fw update -d 0 ./AX8860_card_pcie_1c_V0.12.0.axp
```

整卡升级时，实时进度输出到 `stderr`（终端和重定向到文件格式一致；单芯卡在提交阶段只显示 `commit`；示例中的时间戳仅用于说明输出格式，实际耗时视板卡与环境而定）：

```text
axcl-smi: updating SPL of card 0. This may take several minutes; do not power off the host.
[    0.5s] reboot-spl
[    9.8s] query-info
[   10.3s] flashing chip 1/4 (dev=0)
[   31.6s] flashing chip 2/4 (dev=1)
...
[  110.2s] flashed chip 4/4 (dev=3)
[  112.4s] trial-boot
[  160.2s] commit 0/4
[  161.1s] commit 1/4
...
[  164.0s] commit 4/4
[  165.7s] resuming card
```

整卡升级结果摘要输出到 `stdout`：

```text
Card 0 Firmware Update
  Image          : ./AX8860_card_pcie_4c_V0.12.0.axp
  AXP Entry      : spl_4c_signed.bin (184320 bytes, version=V0.12.0)
  Updated Chips  : 4
  Committed Chips: 4
  Slot Switch    : A -> B (final=B)
  Result         : SUCCESS (SPL committed; card is reloading firmware in background)
```

使用 `-d <device>` 单设备升级时，进度提示首行为 `axcl-smi: updating SPL of device <device>...`，恢复阶段显示 `resuming device`，结果摘要标题为 `Device <device> Firmware Update`，结果说明中的对象相应显示为 `device`（例如 `SUCCESS (SPL committed; device is reloading firmware in background)`）。

说明：

- **A/B 试跑与自动回滚**：写入备用槽后，目标卡或设备会复位进入新槽试跑并核验。若任意目标芯片未能正常启动新槽，会自动回滚到原来的稳定槽，摘要中会标注 `ROLLED BACK` 并返回非 `0`。
- **退出码与后台重载**：仅当目标芯片全部成功写入并提交时返回 `0`；其他失败、回滚或部分提交情况均返回非 `0`。**退出码 `0` 仅表示板载 SPL 已提交，不代表设备系统固件与业务服务已立即可用**——命令返回后，目标卡或设备会在后台重新加载系统固件。自动化脚本应等待设备恢复可用（例如执行不带子命令的 `axcl-smi` 或 `axcl-smi info` 正常返回）后再启动业务。
- **裸 `.bin` 摘要**：使用 `--force` 刷写裸 SPL `.bin` 时，摘要中的 `AXP Entry` 行会改为 `Image Size : <字节数> bytes (raw SPL)`。
- **升级期间的其他命令**：升级期间受影响的设备暂时离线，此时执行其他 `axcl-smi` 命令（含 `fw status`）可能等待至目标重载上线或初始化超时报错，其中 `fw` 子命令还会附带提示“卡可能离线、停留在 SPL 或正在升级”。
- **升级后核验**：待目标恢复在线后，执行 `axcl-smi fw status -c <card_id>`（或 `axcl-smi fw status -d <device>`、`axcl-smi info`），确认 SPL 版本已更新、运行槽位已切换且无 `(trial)` 标记。

## 12. 设备与整卡重启（`reboot`）

`reboot` 用于复位重启指定的 PCIe 加速卡或单颗独立 PCIe 设备，并等待目标芯片重新加载系统固件并恢复在线（`ONLINE`）。

- 仅支持 Linux 主控；不支持本片设备（Local Device）。
- 执行 `reboot` 需要 root 权限。

```text
axcl-smi reboot (-c <card_id> | -d <device>) [-f | --force]
```

| 选项             | 说明                                                                                              |
| ---------------- | ------------------------------------------------------------------------------------------------- |
| `-c`、`--card`   | 目标物理卡号（与 `-d` 二选一）。复位该卡的全部芯片并等待全部芯片重新上线。                          |
| `-d`、`--device` | 目标设备索引（与 `-c` 二选一）。仅复位该单颗独立 PCIe 设备并等待其重新上线；本片设备与 C2C 级联芯片（含代理 C2C 芯片访问的主控直连芯片及经 C2C 互联的芯片）不支持单独重启，须改用 `-c <card_id>`。 |
| `-f`、`--force`  | 强制执行：忽略目标卡或目标设备上正在运行的 AXCL 进程。                                             |

```{warning}
- `reboot` 会中断目标卡或目标设备上所有正在运行的任务。执行前请先停止业务进程；若使用 `-f` / `--force` 强制重启，原有业务会话不会自动恢复，重启完成后需重新启动相关进程。
- `-f` / `--force` 仅用于绕过活动 AXCL 进程占用检查，不能绕过 root 权限要求、同卡并发重启／固件升级互斥保护或单设备拓扑限制。
- 请勿对同一张卡并发执行 `reboot` 或 `fw update`。
```

示例：

```bash
# 整卡重启 0 号卡
sudo axcl-smi reboot -c 0

# 重启 0 号独立 PCIe 设备
sudo axcl-smi reboot -d 0

# 忽略当前活动 AXCL 进程强制重启 0 号卡
sudo axcl-smi reboot -c 0 --force
```

输出示例：

```text
axcl-smi: rebooting card 0...
Card 0 rebooted and returned ONLINE.
```

单设备重启成功时输出：

```text
axcl-smi: rebooting device 0...
Device 0 rebooted and returned ONLINE.
```

说明：

- 命令触发复位后会等待目标设备重新上线（最长约 60 秒）。成功上线返回 `0`；若等待超时，命令会提示复位已触发但等待上线超时并返回非 `0`，可稍后通过 `axcl-smi` 或主控 `dmesg` 确认设备状态。
- 整卡或单设备重启后，主控上原有卡号与设备索引的可用性可通过 `axcl-smi` 或 `axcl-smi topo` 确认；重启完成后建议执行 `axcl-smi` 确认设备侧服务已正常响应。

## 13. 相关环境变量

| 环境变量                                                                                           | 说明                                                         |
| -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| [AXCL_SMI_SHELL_TIMEOUT](../../appendix/environment_variables.md#AXCL_SMI_SHELL_TIMEOUT)           | `sh`、`collect-log` 以及 `push`（检查目标路径是否为目录）在设备上执行命令的超时时间，单位为毫秒。 |
| [AXCL_SHELL_CMD_OUTPUT_LIMIT](../../appendix/environment_variables.md#AXCL_SHELL_CMD_OUTPUT_LIMIT) | `sh` 返回输出的上限。                                        |
| [AXCL_HOST_CONSOLE_LEVEL](../../appendix/environment_variables.md#AXCL_HOST_CONSOLE_LEVEL)         | 设置后在终端显示 Runtime 日志，用于排查问题。                |
| [AXCL_HOST_LOG_DIR](../../appendix/environment_variables.md#AXCL_HOST_LOG_DIR)                     | 主控日志目录，出错提示中给出的日志路径即在此目录下。         |

## 14. 故障排查

显示设备信息时，某项字段获取失败不会中断输出，而是把该项显示为 `--`，并在 stderr 提示原因和 Runtime 日志位置；这种情况不影响命令返回值。若多设备场景下部分设备未通过连通性预检（如无响应、离线或 `slave_daemon` 未运行），工具仍会继续显示其余可达设备，但最终返回非 `0`。

| 现象                                                         | 可能原因                                   | 处理建议                                                        |
| ------------------------------------------------------------ | ------------------------------------------ | --------------------------------------------------------------- |
| `failed to initialize AXCL, ret = 0x...`                     | 驱动未加载、未识别到设备或环境变量未生效   | 确认驱动已加载，执行 `source /etc/profile` 后重试。             |
| `no AXCL devices available`                                  | 没有找到可用的设备                         | 确认设备已正确安装并上电。                                      |
| `invalid device index: N`                                    | `-d` 指定的设备索引不存在                  | 先执行 `axcl-smi` 查看实际设备索引。                            |
| `failed to create context for device N, ret = 0x...`         | 无法连接该设备                             | 查看提示中的 Runtime 日志。                                     |
| `axcl-smi: device N: not responding (no reply within 1000 ms)` | 主控到设备的通路不通，或设备内核无响应 | 查看主控 `dmesg` 与 `/proc/ax_proc/comm/info`，必要时重启该设备。 |
| `axcl-smi: device N: offline`                                | 该设备已离线                               | 查看主控 `dmesg`，确认设备状态后重启该设备。                     |
| `axcl-smi: device N: slave_daemon not running`               | 通路正常，但设备上的 `slave_daemon` 未运行（未启动、已退出或崩溃） | 检查设备上的 `slave_daemon` 进程及其日志。                       |
| `axcl-smi: device N: status check failed, ret = 0x...`       | 检查设备状态失败                           | 用 `AXCL_HOST_CONSOLE_LEVEL=3` 重新执行，查看 Runtime 日志。    |
| `axcl-smi: device N unavailable: ...`                        | 该设备的部分信息获取失败                   | 确认设备固件与主控软件包版本配套；仍有问题时用 `collect-log` 收集日志反馈。 |
| `'<command>' requires -d <device>`                           | `sh`、`push`、`pull` 未指定设备            | 加上 `-d <device>`。                                            |
| `'collect-log' requires -d <device> or --all`                | `collect-log` 未指定 `-d` 或 `--all`       | 加上 `-d <device>` 或 `--all`。                                 |
| `'collect-log' accepts either -d <device> or --all, not both` | 同时指定了 `-d` 和 `--all`                | 只保留其中一个。                                                |
| `collect-log: cannot write to output directory '<目录>': ...` | 输出目录（默认为当前目录）没有写权限      | 换到有写权限的目录，或在命令末尾指定输出目录，如 `/tmp`。       |
| `failed to check whether '<路径>' is a directory on device N ...` | `push` 的目标不以 `/` 结尾，检查目标是否为目录失败 | 目标是目录时在末尾加 `/`。                                      |
| `pull: cannot write '<路径>': ...`                           | 主控上的目标位置无法写入；或使用 `-r` 时目标的上一级目录不存在 | 改用有写权限的目标路径，或先创建缺失的上一级目录。              |
| `'topo' does not support -d; use -c <card_id>`               | `topo` 指定了 `-d`                         | 改用 `-c <card_id>`。                                           |
| `'topo' accepts either -m or -t, not both`                   | 同时指定了 `-m` 和 `-t`                    | 只保留其中一个。                                                |
| `axcl-smi: card id N not found (card count M)`               | `-c` 指定的卡号不存在（有卡移除后卡号可能不连续） | 先执行 `axcl-smi topo` 或 `axcl-smi fw status` 查看实际卡号。   |
| `axcl-smi: topology query is not supported by the loaded driver` | 主控驱动版本过旧，不支持拓扑查询       | 安装与 `axcl-smi` 配套的主控软件包。                            |
| `axcl-smi: no AXCL card topology found`                      | 主控上没有连接的卡，也没有以本片设备（Local Device）运行 AXCL | 确认设备已正确安装并上电。                                      |
| `axcl-smi: failed to query topology, ret = 0x...`            | 查询驱动拓扑信息失败                       | 检查主控驱动状态及 `dmesg`，用 `AXCL_HOST_CONSOLE_LEVEL=3` 查看 Runtime 日志。 |
| `'fw' requires a subcommand: status or update`               | 直接执行 `axcl-smi fw` 未带子命令          | 明确指定 `axcl-smi fw status` 或 `axcl-smi fw update`。         |
| `'fw <status\|update>' accepts either -c <card_id> or -d <device>, not both` | 同时指定了 `-c` 和 `-d`                    | 只保留其中一个。                                                |
| `'fw update' requires -c <card_id> or -d <device>`           | `fw update` 未指定目标卡或目标设备         | 加上 `-c <card_id>` 或 `-d <device>`。                          |
| `axcl-smi: device D not found or has no card id (ret = 0x...)` | `fw status` / `fw update` 指定的 `-d` 设备不存在或无法关联到所属卡 | 先执行 `axcl-smi` 或 `axcl-smi topo` 确认当前有效的设备索引。 |
| `axcl-smi: firmware management is not supported by the loaded driver` / `firmware update is not supported by the loaded driver` | 主控驱动版本过旧，或当前环境非 64 位 Linux | 确认主控为 64 位 Linux，并安装与 `axcl-smi` 配套的主控软件包。 |
| `axcl-smi: device D cannot be updated independently (Local SoC, C2C cascade chip, or unsupported driver); use 'axcl-smi fw update -c N <image>'` | 目标设备不支持单独升级（如 C2C 级联芯片、本片设备或驱动版本过旧） | C2C 级联卡请改用 `axcl-smi fw update -c N <image>` 整卡升级；本片设备不支持 SPL 在线升级；驱动过旧时升级主控软件包。 |
| `axcl-smi: firmware update requires root (CAP_SYS_ADMIN)`    | 当前用户无 root 权限                       | 使用 `sudo` 或 root 账户重新执行（目标未被复位）。               |
| `axcl-smi: a card may be offline, held in SPL or being updated; wait for it or check 'dmesg'` | 初始化超时，可能有卡正在升级、离线或停留在 SPL | 若有升级正在进行，待其完成且卡重新上线后再试；否则查看主控 `dmesg`。 |
| `axcl-smi: no AXCL card found`                               | 主控未发现任何 AXCL 卡                     | 确认加速卡已正确安装并上电，驱动已正常加载。                    |
| `axcl-smi: card N is a Local SoC device; PCIe-NOR SPL update is not supported` / `device D belongs to a Local SoC card; ...` | 目标为本片设备（Local Device）             | 本片设备不支持 PCIe-NOR SPL 在线升级。                          |
| `axcl-smi: <card N\|device D> is in use by active AXCL processes:` | 目标上有正在运行的 AXCL 进程               | 先停止提示中列出的进程再操作；或加 `--force` 强制执行（完成后需重启这些进程）。 |
| `axcl-smi: card N has a firmware update in progress` / `<card N\|device D> is busy (another reboot or firmware update may be in progress); retry later` | 目标卡正在执行重启或固件升级，或占用进程刚退出 | 等待当前重启或升级完成且设备恢复上线后再试；勿对同卡并发操作。 |
| `axcl-smi: raw SPL binary '<路径>' has no card profile metadata; use an .axp package or pass --force to proceed` | 传入了裸 SPL `.bin` 但未加 `--force`       | 改用官方 `.axp` 固件包；确认裸 `.bin` 与硬件完全匹配时再加 `--force`。 |
| `axcl-smi: firmware variant mismatch on device D: ...`       | `.axp` 固件包板型与目标卡不匹配（如 1 芯与 4 芯混用） | 更换与目标卡板型一致的 `.axp` 固件包（加 `--force` 也不会放行）。 |
| `axcl-smi: device D of card N runs an SPL without A/B update support; ...` | 卡上当前运行的旧版 SPL 不支持 A/B 在线升级 | 先按传统烧录方式升级到支持 A/B 的固件版本，再使用在线升级。      |
| `axcl-smi: device D of card N runs an uncommitted trial SPL in slot <A\|B>; ...` | 该芯片仍处于未提交的试跑状态               | 复位目标卡或重启主机，待 `axcl-smi fw status -c N` 确认不再有 `(trial)` 标记后再重试升级。 |
| `Result : FAILED (trial boot failed; <card\|device> rolled back to slot <A\|B>)` | 新 SPL 试跑失败，目标已自动回滚到原稳定槽  | 待目标在后台重新加载系统固件上线后，核对固件包版本与完整性，再重新升级。 |
| `Committed Chips: K / N (PARTIAL COMMIT)` / `Result : FAILED (uncommitted chips remain in trial state)` | 多芯卡提交阶段中途失败，部分芯片滞留未提交试跑态 | 复位目标卡或重启主机，待 `axcl-smi fw status -c N` 确认全部芯片均无 `(trial)` 标记后再重新升级；若仍异常请查看 `dmesg` 并联系技术支持。 |
| `Result : FAILED (<card\|device> may be held in SPL and is not reloading firmware)` | 复位或试跑阶段失败，目标未能自动重新加载系统固件 | 请重启主机并查看主控 `dmesg`；若重启后仍未恢复，请联系技术支持。 |
| `'reboot' accepts either -c <card_id> or -d <device>, not both` / `'reboot' requires -c <card_id> or -d <device>` | `reboot` 同时指定了 `-c` 和 `-d`，或两者均未指定 | 按需指定 `-c <card_id>` 或 `-d <device>` 之一。                  |
| `axcl-smi: card N does not support reboot (Local SoC card or unsupported driver)` | 目标卡为本片设备，或主控驱动版本过旧       | 本片设备不支持 `reboot`；PCIe 卡请确认已安装配套的主控软件包。   |
| `axcl-smi: device D cannot be rebooted independently (Local SoC or C2C cascade chip); use 'axcl-smi reboot -c <card_id>'` | 目标设备为本片设备或 C2C 级联芯片，无法单独重启 | C2C 级联卡请改用 `axcl-smi reboot -c <card_id>` 整卡重启；本片设备不支持 `reboot`。 |
| `axcl-smi: card N not found or unreachable` / `device D not found, already removed, or unreachable` | 目标卡或设备不存在、已移除或不可达         | 执行 `axcl-smi` 或 `axcl-smi topo` 确认当前有效的卡号和设备索引。 |
| `axcl-smi: <card N\|device D> reboot triggered, but timed out waiting ... to return ONLINE` | 复位已下发，但等待设备恢复在线超时         | 检查主控 `dmesg` 并稍后执行 `axcl-smi` 确认设备是否恢复上线。    |
| `axcl-smi: failed to reboot <card N\|device D>, ret = 0x...`（非 root 执行时附加 `(may require root / CAP_SYS_ADMIN)`） | 权限不足或底层复位失败                     | 确认使用 `sudo` 或 root 权限执行；仍有失败时查看主控 `dmesg` 与 Runtime 日志。 |

命令成功时返回 `0`，失败时返回非 `0`。
