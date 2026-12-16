# axcl-smi

`axcl-smi` is the AXCL device management command-line tool. It runs on the host and lets you view device status, inspect and update onboard SPL firmware online, run commands on a device, transfer files between the host and a device, and collect device logs.


## 1. Capabilities

| Capability          | Description                                                                                         |
| ------------------- | --------------------------------------------------------------------------------------------------- |
| Device summary      | Lists the firmware version, temperature, CPU/NPU utilization, and memory usage of every device, along with the host processes using them. |
| Device details      | Shows detailed information about a device, including the UID, SPL version and slot, module frequencies, per-core NPU utilization, and PCI information. |
| Live monitoring     | Periodically refreshes the temperature, utilization, and memory usage of each device.               |
| Remote shell        | Runs a shell command on a device and shows its output.                                              |
| File transfer       | Uploads and downloads files or directories between the host and a device.                           |
| Log collection      | Packages the device logs and downloads them to the host, for one device or, with `--all`, for every device. |
| Device count        | Prints the number of devices as a single integer, for use in scripts.                               |
| Topology            | Shows where each card sits in the host PCIe tree, the C2C links between chips, and the interconnect type between every two devices. |
| Firmware management | Queries the onboard SPL version and A/B slot state of PCIe accelerator cards, and updates the onboard SPL of a card online (64-bit Linux host only). |


## 2. Command Overview

```text
axcl-smi [command [args...]] [options]
```

| Command       | Description                                                       | `-d` required    |
| ------------- | ----------------------------------------------------------------- | ---------------- |
| (no command)  | Shows the device summary; enters live monitoring when `-n` is given | No               |
| `info`        | Shows device details                                              | No               |
| `watch`       | Monitors device status in real time                               | No               |
| `sh`          | Runs a shell command on a device                                  | Yes              |
| `push`        | Uploads a file or directory to a device                           | Yes              |
| `pull`        | Downloads a file or directory from a device                       | Yes              |
| `collect-log` | Collects device logs and downloads them to the host               | Yes (or `--all`) |
| `query-device-count` | Prints the number of devices as a plain integer            | No               |
| `topo`        | Shows card topology                                               | No (`-d` not supported) |
| `fw status`   | Shows the onboard SPL version and A/B slot state of cards         | No (`-d` not supported) |
| `fw update`   | Updates the onboard SPL of every chip on a card online            | No (`-d` not supported; `-c` required) |

Global options:

| Option             | Default | Description                                                                                                                     |
| ------------------ | ------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `-d`, `--device`   | None    | Device index, starting from `0`. Without it, `info`, `watch`, and the summary show every device; `sh`, `push`, and `pull` require one device; `collect-log` requires `-d` or `--all`; `topo` and `fw` do not support this option. |
| `-n`, `--interval` | `2`     | Refresh interval of live monitoring in seconds; `0` is treated as `2`.                                                          |
| `-v`, `--version`  | --      | Shows the version and exits.                                                                                                    |
| `-h`, `--help`     | --      | Shows the help and exits.                                                                                                       |

```{note}
- Device indexes always cover every device on the host and ignore `AXCL_VISIBLE_DEVICES`. In the output below, the `Dev` part of `Card/Dev`, the `Dev` column of the process table, and `device N` in messages are device indexes; the `Card` part is the physical card number (see Section 3).
- To keep the tables readable, `axcl-smi` does not print runtime logs to the terminal by default; set `AXCL_HOST_CONSOLE_LEVEL` to turn them on when troubleshooting, for example `AXCL_HOST_CONSOLE_LEVEL=3 axcl-smi info -d 0`.
- Press `Ctrl+C` once and `axcl-smi` exits after the current operation or refresh completes. If it does not respond for a long time (for example, the device is unresponsive), press `Ctrl+C` again to force it to quit, which may leave a partially transferred file behind. During `fw update`, the update flow cannot be interrupted and `Ctrl+C` is ignored until the update finishes and prints the summary.
```

## 3. Device Summary

Without a command, `axcl-smi` shows the summary of every device and the host processes using them:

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

Fields:

| Field                  | Description                                                  |
| ---------------------- | ------------------------------------------------------------ |
| `Card/Dev`             | `<physical card>/<device index>`. The driver assigns physical cards by C2C connectivity, so chips connected over C2C belong to one card; an unknown card is shown as `-`. Rows are sorted by card and device index, devices of one card are separated by a dashed line, and each card ends with a thick line. |
| `Name`                 | Chip model, up to 8 characters.                              |
| `Firmware`             | Device firmware version.                                     |
| `Driver`               | Host driver version.                                         |
| `Bus-Id`               | PCIe address of the device on the host. A chip that is reached over C2C and has no PCIe address of its own is shown as `C2C(<C2C chip ID>)`, or `C2C(-)` if the chip ID is unknown. On an AX8860 host, the chip running AXCL itself (Local Device) is shown as `Local`. |
| `Temp`                 | Chip temperature in degrees Celsius.                         |
| `CPU` / `NPU`          | Device CPU and NPU utilization (NPU is the average of all cores). |
| `Memory-Usage`         | Used and total device system memory.                         |
| `CMM-Usage`            | Used and total device CMM memory.                            |
| `Fan`, `Pwr:Usage/Cap` | Not supported in the current version; shown as `--`.         |
| `Dev`                  | Device index, in the process table.                          |
| `PID`                  | Host process ID using the device.                            |
| `Process Name`         | Host process path, shortened when too long.                  |
| `NPU Memory Usage`     | Device NPU memory used by the host process.                  |


## 4. Device Details

`info` shows detailed information about a device. Compared with the summary, it adds the UID, onboard SPL version and running slot, module frequencies, per-core NPU utilization, and PCI information (some frequency entries are omitted in the example below):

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

Without `-d`, every device is shown in turn. Power and fan speed are not supported in the current version and are shown as `--`.

The `SPL` group shows the onboard boot firmware (SPL) version and running slot (`A` or `B`) used on the chip's latest boot; if the running slot is in an uncommitted trial state, `(trial)` is appended. The `Firmware` line still reports the device system firmware version. Local Devices omit the `SPL` group. If the loaded host driver does not support SPL queries, the running SPL does not support A/B firmware queries, or the boot cache is unavailable, both `Version` and `Running Slot` show `--`. Use `axcl-smi fw status` to view full A/B slot metadata.

The utilization of each NPU core is the average of its virtual NPUs (VNPUs), so a task that occupies the whole core counts as 100%. When a device has multiple NPU clusters, `Utilization(%)` prints overall `NPU`, each `Cluster<n>` average, and indented `Core<n>` utilization in order.

## 5. Live Monitoring

`watch` refreshes the display at the interval given by `-n`, which is handy for watching load changes:

```bash
# Refresh the status of every device every 2 seconds
axcl-smi watch -n 2

# Watch device 0 only, refreshing every second
axcl-smi watch -d 0 -n 1
```

Output format:

```text
Card/Dev Chip     Pwr(W)     Temp(C)     CPU (%)     NPU(%)     Memory(%)     CMM(%)
0/0      ax8860   --         35          16          19         2             8
```

`Memory(%)` and `CMM(%)` are the used amount as a percentage of the total. Press `Ctrl+C` to exit.

```{note}
Without a command but with `-n`, `axcl-smi` also enters live monitoring, the same as `axcl-smi watch -n <interval>`. Without `-n`, it shows the summary once.
```

## 6. Remote Shell

`sh` runs a shell command on the specified device and shows the output on the host. Wrap the whole command in double quotes; otherwise arguments starting with `-` are taken as `axcl-smi` options, and characters such as spaces, `*`, `|`, and `>` are handled by the host shell first. Use single quotes when the command contains `$` or backticks; otherwise they are expanded on the host first:

```bash
axcl-smi sh -d 0 "free"
axcl-smi sh -d 0 "ls -l /opt/data"
```

```{warning}
The command is passed to the device as is, without any checking or filtering, and usually runs as root. Operations such as `rm -rf`, `dd`, `mkfs`, or overwriting system files take effect immediately and cannot be undone, and may corrupt the device file system or even require reflashing the firmware.

Only run commands whose effects you understand, and never build the command from external input, configuration files, network data, or scripts of unknown origin.
```

- The command times out after 10 seconds by default; adjust it with [AXCL_SMI_SHELL_TIMEOUT](../../appendix/environment_variables.md#AXCL_SMI_SHELL_TIMEOUT).
- At most 1 MiB of output is returned and the rest is truncated; adjust it with [AXCL_SHELL_CMD_OUTPUT_LIMIT](../../appendix/environment_variables.md#AXCL_SHELL_CMD_OUTPUT_LIMIT).
- Interactive commands such as `top` and `vi` are not supported.
- If the command fails (exits with a non-zero status, is terminated, or times out), its output so far is still shown (or, when there is none, the reason, such as `shell command exited with status 1`), followed by `shell command failed on device N`, and `axcl-smi` returns non-zero. After `shell RPC timed out`, the command may still be running on the device.

To run device commands from a program, use [axclrtControlExecuteShellCmd](../c/control_api.md#axclrtControlExecuteShellCmd).

## 7. File Transfer

`push` uploads a file or directory from the host to a device, and `pull` downloads from a device to the host:

```bash
# Upload a single file
axcl-smi push -d 0 ./model.axmodel /tmp/model.axmodel

# Download a single file
axcl-smi pull -d 0 /tmp/runtime.log ./runtime.log

# When the destination is a directory, the file keeps its name inside it; same as /opt/bin/model.axmodel
axcl-smi push -d 0 ./model.axmodel /opt/bin/
```

Transferring a directory requires `-r` or `--recursive`:

```bash
# If /tmp/deploy exists, the result is /tmp/deploy/assets
axcl-smi push -d 0 -r ./assets /tmp/deploy
axcl-smi pull -d 0 --recursive /tmp/deploy/assets ./download
```

Notes:

- Each transfer works with a single device.
- Without `-r`, only a single regular file can be transferred, and empty files are not supported; with `-r`, only a directory, and empty files inside it are transferred normally.
- Without `-r`, when the destination is an existing directory or ends with `/`, the file keeps its name inside that directory. When uploading to a directory on the device, end the destination with `/`; otherwise the tool first checks whether the destination is a directory and does not transfer if the check fails.
- With `-r`, if the destination directory exists, the source directory is placed inside it as a whole; if it does not exist, it is created and receives the contents of the source directory. In both cases, the parent of the destination directory must already exist.
- Without `-r`, `push` requires the parent directory of the destination file to already exist on the device, while `pull` creates missing parent directories on the host.
- A single file must not exceed 4 GiB. Device files, pipes, and other special files are not supported.
- A file with the same name is overwritten; other files already in the destination directory are kept.
- Before downloading, `pull` checks that the destination on the host can be written; if not, it reports an error right away.
- File transfer requires the host package and the device firmware to be of matching versions; otherwise the transfer fails.

For more details, see [File API](../c/file_api.md).

## 8. Log Collection

`collect-log` packages the `AXSyslog` and `axclLog` directories under `/opt/data` on the device, together with the device kernel log, into a `tar.gz` and downloads it to the host:

```bash
# Download to the current directory
axcl-smi collect-log -d 0

# Download to a given directory
axcl-smi collect-log -d 0 /tmp/axcl-logs

# Collect every device, one file per device
axcl-smi collect-log --all /tmp/axcl-logs
```

The file name follows the `device<index>_log_<date>_<time>_<milliseconds>.tar.gz` format and extracts into a directory with the same name:

```text
device0_log_20260923_101530_204.tar.gz
└── device0_log_20260923_101530_204/
    ├── AXSyslog/
    ├── axclLog/
    └── dmesg.txt
```

Notes:

- Collection does not interrupt logs that are being written on the device; the archive holds their content at the time of collection.
- `dmesg.txt` is the device kernel log. If it cannot be obtained, a notice is shown and the archive does not include it.
- Collection fails when neither `AXSyslog` nor `axclLog` exists on the device.
- Progress and warning messages go to stderr, tagged with the device index. If a log file is rotated or deleted during collection, it is reported there as well, and that file may be incomplete in the archive.
- If the output directory cannot be written, an error is reported right away. When running in a directory without write permission (such as `/usr/local/axhelix/bin`), specify an output directory, for example `axcl-smi collect-log -d 0 /tmp`.
- `--all` collects the devices one by one and cannot be combined with `-d`. A failed device does not affect the others. The command ends with `collect-log: <succeeded>/<total> devices succeeded` (devices skipped because they did not respond count toward the total) and returns non-zero if any device failed. Pressing `Ctrl+C` during collection stops after the current device; if devices remain, they are skipped, the summary line ends with `(interrupted)`, and the command returns non-zero.
- Packaging may time out when there are many logs; increase [AXCL_SMI_SHELL_TIMEOUT](../../appendix/environment_variables.md#AXCL_SMI_SHELL_TIMEOUT) in that case.
- Temporary files on the device are always cleaned up, whether or not the download succeeds. If packaging times out, a `.collect_*` directory or an unfinished `device*_log_*.tar.gz` may be left under `/opt/data` on the device; after making sure no other collection is running, remove it with `axcl-smi sh`.

## 9. Device Count

`query-device-count` prints the number of devices on the host as one decimal integer followed by a newline, and nothing else on stdout, so that a script can use the output directly:

```bash
count=$(axcl-smi query-device-count) || exit 1
echo "devices: $count"
```

Notes:

- Every device the host detects is counted, including one that does not respond. When `AXCL_VISIBLE_DEVICES` is not set, this is the same number that an application gets from `axclrtGetDeviceCount`. Run `axcl-smi` without a command to see whether each device responds.
- `-d` has no effect on this command.
- If AXCL cannot be initialized (for example, the driver is not loaded), nothing is printed to stdout, the error is printed to stderr, and the command returns non-zero.

## 10. Topology

`topo` shows card topology: where each chip sits in the host PCIe tree, which chips are reached over C2C behind another chip, and the interconnect type between every two devices. It only reads the topology held by the host driver; it does not probe devices or start processes on them, so it also works when a device is offline.

```text
axcl-smi topo [-c <card_id>] [-m | -t]
```

| Option           | Description                                                                          |
| ---------------- | ------------------------------------------------------------------------------------ |
| `-c`, `--card`   | Shows only the given card. Card numbers start from `0` and match the card in `Card/Dev` of the summary. |
| `-m`, `--matrix` | Shows only the interconnect matrix and the legend.                                   |
| `-t`, `--tree`   | Shows only the topology tree.                                                        |

`topo` does not support `-d`; to look at a device, give the card it belongs to with `-c`.

The example below is a 4-chip card on which one chip is wired to the host and the other three are connected over C2C:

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

Output:

- Cards are assigned by the driver from C2C connectivity. Chips without C2C links are separate cards, even when they sit below the same PCIe switch.
- The topology tree starts at the host Root Port and lists PCIe switches, switch ports, and chips. A chip wired to the host shows its PCIe address and link speed; a chip connected over C2C is listed below the chip that proxies its host access, with `C2C(<C2C chip ID>)` and its hops to that chip. In PCIe topologies, the chip proxying C2C children is tagged `DMA Owner` (`Local SoC` chips do not show this tag).
- On an AX8860 host, the chip running AXCL itself is a card of its own under `Local SoC`, with `Mode: Local SoC`. When chips are connected to it over C2C, they are listed below it, `Mode` shows `Local SoC + C2C (<type>)`, and `<type>` is the reported C2C topology (`SINGLE`, `CHAIN`, `RING`, or `MESH`; `unknown` when not reported). For PCIe cards, when the driver reports a C2C topology type, `Mode` also shows that reported type (for example, `PCIe Switch + C2C (CHAIN)`), falling back to `RING` only when unreported. A ring that lost a chip is reported as `CHAIN`.
- The legend shows the PCIe rows only when the topology has a chip wired to the host, and the `Local` row only when it has a local chip.
- In the interconnect matrix, two devices on the same card connected by a direct 1-hop C2C link show `C2C`; two devices both wired to the host without a direct C2C link show their PCIe distance; if at least one of two devices on the same card is reached only over C2C (not directly wired to the host) and they are multiple hops apart, the cell shows `C2C<hops>`; devices on different cards show their PCIe distance (taking the `DMA Owner` for a chip connected over C2C), except cross-card pairs involving a `Local SoC` card have no host PCIe endpoint and show `-`.
- The PCIe distance is derived from the paths of the two chips to their Root Ports: `PIX` means both pass only through downstream ports of the same switch level, `PXB` means more than one switch level, `PHB` means different Root Ports of one Root Complex, and `SYS` means different Root Complexes. `SYS` does not indicate NUMA distance.
- When the driver reports the C2C links of a card, hops and the `C2C Links` list follow those links (with an uppercase type in the heading, such as `Card 0 C2C Links (RING):`). Otherwise, PCIe accelerator cards fall back to the 4-chip ring (heading `Card 0 C2C Links (Ring):`, where a chip's position is its C2C chip ID), while `Local SoC` cards do not fall back, show `-` for hops, and omit `C2C Links`. When some chips of a card were not discovered or are offline, `Mode` adds `partial` and hops are counted around the missing chips. When a C2C chip ID or the hops are unknown, the related matrix cells and `hop` show `-`.
- The interconnect matrix is not shown when there is only one device, unless `-m` is given.

## 11. Firmware Management

The `fw` subcommands inspect and update the onboard NOR Flash boot firmware (SPL, with A/B dual-slot switching and trial-boot verification) of PCIe accelerator cards.

- Supported on 64-bit Linux hosts only; Local Devices are not supported.
- Targets are addressed strictly by physical card number (`-c <card_id>`); `-d` is not supported.

### 11.1 Checking Firmware Status (`fw status`)

`fw status` shows each card's onboard SPL version, current running slot, target active slot, and A/B slot metadata:

```text
axcl-smi fw status [-c <card_id>]
```

| Option         | Description                                                                                                |
| -------------- | ---------------------------------------------------------------------------------------------------------- |
| `-c`, `--card` | Shows only the given card. Card numbers start from `0` and match the card in `Card/Dev` of the summary; omit it to list all cards. |

Example (one 4-chip PCIe accelerator card and one Local Device card):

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

Output:

- Card-level fields show `Profile` (board profile), `Boot Mode` (boot storage mode), `Slot Size` (capacity per slot), and `A/B Update` (whether A/B online update is supported); when an update is in progress on the card, `Status : Updating` is also shown. A Local Device shows only `Profile : Local SoC` and `A/B Update : Not Supported`, with no chip table.
- In the chip table, `Card/Dev` is `<physical card>/<device index>`, `Chip` is the C2C chip ID (`-` if unknown), `SPL Version` is the running SPL version, `Running` is the currently running slot (`A` or `B`, with `(trial)` when uncommitted), and `Active` is the target slot for the next boot.
- `Slot A` and `Slot B` list per-slot metadata: `Pri` (boot priority), `Tries` (remaining trial attempts), and `OK` (`1` for confirmed good, `0` for unconfirmed).
- If a chip is offline, updating, fails to query, or runs an older SPL without A/B support, its row shows `-- (offline)`, `-- (updating)`, `-- (query failed)`, or `Unsupported` with `--` in the remaining columns, without interrupting the rest of the output.

### 11.2 Updating Firmware Online (`fw update`)

`fw update` writes the new SPL to the standby slot of **every chip** on the target card, resets the card for a trial boot and verification, and commits the new slot once all chips pass verification:

```text
axcl-smi fw update -c <card_id> [-f | --force] <image>
```

| Option / Argument | Description                                                                                                          |
| ----------------- | -------------------------------------------------------------------------------------------------------------------- |
| `-c`, `--card`    | Required. Target physical card number, starting from `0`. The update always applies to every chip on that card.      |
| `-f`, `--force`   | Forces the update: bypasses active AXCL process checks on the card, and accepts a raw SPL `.bin` without card profile metadata. |
| `<image>`         | Required. Firmware image path. An `.axp` firmware package matching the card model is recommended; with `--force`, a signed raw SPL `.bin` is also accepted. |

```{warning}
- Running `fw update` requires root privileges.
- The update **resets the entire accelerator card** and interrupts all workloads on it. It may take several minutes depending on the number of chips on the card. **Do not power off or reboot the host or hot-unplug the card during the update**; `Ctrl+C` is ignored until the update completes and prints its summary.
- Stop applications using the target card before updating. If you force an update with `-f` / `--force`, existing application sessions on that card will not recover automatically and must be restarted after the update.
- Do not run multiple `fw update` commands concurrently on the same card, and do not operate on the same card with another firmware flashing or update tool at the same time; otherwise a second operation may reset and reflash the card again after the first finishes.
- Use an official `.axp` firmware package whenever possible so the tool can verify package integrity and card model (for example, 1-chip vs. 4-chip) before resetting the card. A raw SPL `.bin` contains no card profile metadata; pass it with `--force` only when you are certain it matches the hardware.
```

Example (updating a 4-chip card):

```bash
sudo axcl-smi fw update -c 0 ./AX8860_card_pcie_4c_V0.12.0.axp
```

Live progress is written to `stderr` (the format is identical for interactive terminals and redirected files; a single-chip card prints `commit` without `k/N`; timestamps below are for format illustration only, and actual duration varies by card and environment):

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

The summary is written to `stdout`:

```text
Card 0 Firmware Update
  Image          : ./AX8860_card_pcie_4c_V0.12.0.axp
  AXP Entry      : spl_4c_signed.bin (184320 bytes, version=V0.12.0)
  Updated Chips  : 4
  Committed Chips: 4
  Slot Switch    : A -> B (final=B)
  Result         : SUCCESS (SPL committed; card is reloading firmware in background)
```

Notes:

- **A/B trial boot and automatic rollback**: After writing to the standby slot, the card resets into the new slot and verifies every chip. If any chip fails to boot the new slot, the card rolls back automatically to the previous stable slot; the summary marks `ROLLED BACK` and the command exits non-zero.
- **Exit code and background reload**: The command exits `0` only when every chip has been written and committed; any failure, rollback, or partial commit exits non-zero. **Exit code `0` means only that the onboard SPL has been committed—not that the device system firmware and services are ready for workloads yet.** After returning, the card reloads its system firmware in the background. Automation scripts should wait until the devices are ready (for example, until `axcl-smi` without a subcommand or `axcl-smi info` succeeds) before starting workloads.
- **Raw `.bin` summary**: When updating from a raw SPL `.bin` with `--force`, the `AXP Entry` line is replaced by `Image Size : <bytes> bytes (raw SPL)`.
- **Other commands during an update**: Devices on the card go offline while updating. Running other `axcl-smi` commands (including `fw status`) during this window may wait until the card reloads online or fail with an initialization timeout; `fw` subcommands also print a hint that a card may be offline, held in SPL, or being updated.
- **Post-update check**: Once the card is back online, run `axcl-smi fw status -c <card_id>` (or `axcl-smi info`) to confirm the new SPL version, switched running slot, and absence of `(trial)`.

## 12. Related Environment Variables

| Environment variable                                                                               | Description                                                                  |
| -------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| [AXCL_SMI_SHELL_TIMEOUT](../../appendix/environment_variables.md#AXCL_SMI_SHELL_TIMEOUT)           | Timeout, in milliseconds, of commands that `sh`, `collect-log`, and `push` (when checking whether the destination is a directory) run on the device. |
| [AXCL_SHELL_CMD_OUTPUT_LIMIT](../../appendix/environment_variables.md#AXCL_SHELL_CMD_OUTPUT_LIMIT) | Maximum output returned by `sh`.                                             |
| [AXCL_HOST_CONSOLE_LEVEL](../../appendix/environment_variables.md#AXCL_HOST_CONSOLE_LEVEL)         | When set, runtime logs are shown in the terminal, which helps troubleshooting. |
| [AXCL_HOST_LOG_DIR](../../appendix/environment_variables.md#AXCL_HOST_LOG_DIR)                     | Host log directory; the log path given in error messages is in this directory. |

## 13. Troubleshooting

When showing device information, a single field that cannot be obtained does not stop the output. That field is shown as `--`, and the reason and the runtime log location are printed to stderr; this does not affect the return value. In multi-device setups, if some devices fail the reachability pre-check (such as unresponsive, offline, or `slave_daemon` not running), the tool still prints the remaining reachable devices but exits with a non-zero status.

| Symptom                                                       | Possible cause                                           | Suggested action                                                     |
| ------------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------------------- |
| `failed to initialize AXCL, ret = 0x...`                      | The driver is not loaded, no device is detected, or the AXCL environment variables are not set in the current shell | Make sure the driver is loaded, run `source /etc/profile`, and retry. |
| `no AXCL devices available`                                   | No usable device was found                               | Make sure the device is installed correctly and powered on.          |
| `invalid device index: N`                                     | The device given by `-d` does not exist                  | Run `axcl-smi` to see the actual device indexes.                     |
| `failed to create context for device N, ret = 0x...`          | The device cannot be reached                             | Check the runtime log given in the message.                          |
| `axcl-smi: device N: not responding (no reply within 1000 ms)` | The path from the host to the device is broken, or the device kernel does not respond | Check `dmesg` and `/proc/ax_proc/comm/info` on the host; reboot the device if needed. |
| `axcl-smi: device N: offline`                                 | The device is offline                                    | Check `dmesg` on the host, confirm the device state, then reboot the device. |
| `axcl-smi: device N: slave_daemon not running`                | The path is fine, but `slave_daemon` on the device is not running (not started, exited, or crashed) | Check the `slave_daemon` process and its log on the device. |
| `axcl-smi: device N: status check failed, ret = 0x...`        | Checking the device status failed                        | Rerun with `AXCL_HOST_CONSOLE_LEVEL=3` and check the runtime log.    |
| `axcl-smi: device N unavailable: ...`                         | Some information of the device cannot be obtained        | Make sure the device firmware matches the host package; if the problem persists, collect logs with `collect-log` and report it. |
| `'<command>' requires -d <device>`                            | No device was given for `sh`, `push`, or `pull`          | Add `-d <device>`.                                                   |
| `'collect-log' requires -d <device> or --all`                 | `collect-log` was given neither `-d` nor `--all`         | Add `-d <device>` or `--all`.                                        |
| `'collect-log' accepts either -d <device> or --all, not both` | Both `-d` and `--all` were given                         | Keep only one of them.                                               |
| `collect-log: cannot write to output directory '<dir>': ...`  | No write permission on the output directory (the current directory by default) | Change to a writable directory, or give an output directory such as `/tmp` at the end of the command. |
| `failed to check whether '<path>' is a directory on device N ...` | The `push` destination does not end with `/` and checking whether it is a directory failed | If the destination is a directory, add `/` at the end. |
| `pull: cannot write '<path>': ...`                            | The destination on the host cannot be written, or the parent of a `-r` destination does not exist | Use a writable destination path, or create the missing parent directory first. |
| `'topo' does not support -d; use -c <card_id>`                | `-d` was given to `topo`                                 | Use `-c <card_id>` instead.                                          |
| `'topo' accepts either -m or -t, not both`                    | Both `-m` and `-t` were given                            | Keep only one of them.                                               |
| `axcl-smi: invalid card id N, card count M`                   | The card given by `-c` does not exist                    | Run `axcl-smi topo` or `axcl-smi fw status` to see the actual card numbers. |
| `axcl-smi: topology query is not supported by the loaded driver` | The host driver is too old to support topology query  | Install the host package that matches `axcl-smi`.                    |
| `axcl-smi: no AXCL card topology found`                       | No card is connected to the host, and the host is not running AXCL as a Local Device | Make sure the device is installed correctly and powered on.          |
| `axcl-smi: failed to query topology, ret = 0x...`             | Failed to query driver topology information              | Check host driver status and `dmesg`, or rerun with `AXCL_HOST_CONSOLE_LEVEL=3` to inspect runtime logs. |
| `'fw' requires a subcommand: status or update`                | `axcl-smi fw` was invoked without a subcommand           | Specify `axcl-smi fw status` or `axcl-smi fw update`.                |
| `'fw <status\|update>' does not support -d; use -c <card_id>` | `-d` was given to a `fw` subcommand                      | Remove `-d` and use `-c <card_id>` instead.                          |
| `axcl-smi: firmware management is not supported by the loaded driver` / `firmware update is not supported by the loaded driver` | The loaded host driver is too old, or the host is not 64-bit Linux | Make sure the host is 64-bit Linux and install the host package matching `axcl-smi`. |
| `axcl-smi: firmware update requires root (CAP_SYS_ADMIN)`     | Insufficient privileges                                  | Rerun with `sudo` or as root (the card was not reset).               |
| `axcl-smi: a card may be offline, held in SPL or being updated; wait for it or check 'dmesg'` | Initialization timed out because a card is updating, offline, or held in SPL | If an update is running, wait for it to finish and reload online; otherwise check `dmesg` on the host. |
| `axcl-smi: no AXCL card found`                                | No AXCL card was found on the host                       | Make sure the card is installed, powered on, and the driver is loaded. |
| `axcl-smi: card N is a Local SoC device; PCIe-NOR SPL update is not supported` | The target card is a Local Device                        | Online PCIe-NOR SPL update is not supported for Local Devices.       |
| `axcl-smi: card N is in use by active AXCL processes:`        | Active AXCL processes are using the target card          | Stop the listed processes before updating, or pass `--force` (and restart those processes afterward). |
| `axcl-smi: card N has a firmware update in progress` / `card N is busy (another firmware update may be in progress); retry later` | Another update is running on the card, or an active process just exited | Wait until the active update completes and the card reloads online; do not run concurrent updates on the same card. |
| `axcl-smi: raw SPL binary '<path>' has no card profile metadata; use an .axp package or pass --force to proceed` | A raw SPL `.bin` was supplied without `--force`          | Use an official `.axp` package, or pass `--force` only after confirming the raw `.bin` matches the hardware. |
| `axcl-smi: firmware variant mismatch on device D: ...`        | The `.axp` card profile does not match the target card (for example, 1-chip vs. 4-chip) | Use the `.axp` package built for the target card model (`--force` does not bypass this check). |
| `axcl-smi: device D of card N runs an SPL without A/B update support; ...` | The chip is running an older SPL without A/B update support | Flash an A/B-capable firmware image using the standard flashing method first, then use online update. |
| `axcl-smi: device D of card N runs an uncommitted trial SPL in slot <A\|B>; ...` | The chip is still running an uncommitted trial slot      | Reset the card or reboot the host until `axcl-smi fw status -c N` shows no `(trial)` chip, then retry the update. |
| `Result : FAILED (trial boot failed; card rolled back to slot <A\|B>)` | Trial boot failed and the card rolled back automatically to the previous stable slot | Wait for the card to finish reloading its system firmware in the background, verify the firmware package version and integrity, and retry. |
| `Committed Chips: K / N (PARTIAL COMMIT)` / `Result : FAILED (uncommitted chips remain in trial state)` | Commit failed partway on a multi-chip card, leaving some chips in an uncommitted trial state | Reset the card or reboot the host until `axcl-smi fw status -c N` shows no `(trial)` chip, then rerun the update; if the issue persists, inspect `dmesg` and contact technical support. |
| `Result : FAILED (card may be held in SPL and is not reloading firmware)` | A reset or trial-boot failure left the card unable to reload its system firmware automatically | Reboot the host and inspect `dmesg`; if the card still does not recover, contact technical support. |

The command returns `0` on success and non-zero on failure.
