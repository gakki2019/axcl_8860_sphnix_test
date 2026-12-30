# PCIe

In host-device mode, the PCIe drivers expose layered diagnostic proc nodes on the host under `/proc/ax_proc/pcie/host/` (jointly created by `ax_pcieh_core` and `ax_pcieh_xfer`). Use these nodes to troubleshoot hardware enumeration, card topology, device boot and handshake, interrupts and address mappings, message channels, and Host DMA engine (HDMA) transfers, as well as to configure log levels, heartbeat timeout detection, and crash memory dump (`sysdump`) settings at runtime.

Run all commands below on the host. If the directory does not exist, verify that `ax_pcieh_core` and `ax_pcieh_xfer` are loaded. If `cardN/devN` exists but is missing `handshake`, `msg`, or `hdma`, `ax_pcieh_xfer` is typically not loaded or has been unloaded.

- **Permissions:** Most read-only status nodes have permissions `0444` (readable by regular users). `hdma/regs` has permissions `0440`, and `heartbeat_timeout` and `sysdump/*` have permissions `0640` (owned by `root:root` by default; root access is typically required). `host/log_level` and `devN/log_level` have permissions `0644` (readable by regular users; root required for writing).
- **Pure C2C host deployments:** On host setups connected purely over C2C without physical PCIe cards, `/proc/ax_proc/pcie/host/` exposes a reduced node set (`version`, `summary`, and `card0/devN/{summary,status,hdma/{status,stats,windows}}`), where `version` reports `backend=c2c`.

Example values are illustrative; actual outputs vary with card configuration, device count, and workload.

## 1. Layered Troubleshooting and Node Overview

When the PCIe link or boot path fails, upper-layer application errors are often indirect. Troubleshoot bottom-up in the following order:

```text
L1 Hardware enumeration   lspci -nn -d 1f4b:8860
L2 Topology and link      /proc/ax_proc/pcie/host/summary, cardN/*, devN/status
L3 Boot and handshake     .../devN/lifecycle, .../devN/handshake, .../devN/keepalive
L4 Interrupts and maps    .../devN/irq, .../devN/bar, .../devN/atu, .../devN/mcap
L5 Message channels       .../devN/msg/{status,rings,ports,stats}
L6 DMA transfers          .../devN/hdma/{status,channels,queues,tasks,stats,windows,regs}
```

### 1.1 Hardware Enumeration Check

Before inspecting proc nodes, confirm that the host OS has enumerated the AX8860 PCIe devices:

```bash
lspci -nn -d 1f4b:8860
```

Each PCIe-attached AX8860 device should appear as one line containing `[1f4b:8860]`. To also check the Subsystem ID (the driver binds devices whose Vendor/Device and Subsystem IDs are both `1f4b:8860`), run:

```bash
lspci -nnv -d 1f4b:8860
```

If no output appears, check card power and physical seating, BIOS/UEFI PCIe slot configuration, and inspect downstream ports and link training messages via `lspci -tv` and `dmesg | grep -i pcie`.

### 1.2 Node Overview

You can print the full list of nodes supported by the loaded driver at any time:

```bash
cat /proc/ax_proc/pcie/host/help
```

| Path (relative to `/proc/ax_proc/pcie/host/`) | Permissions | Purpose |
| --- | --- | --- |
| `help`, `version`, `summary`, `cards` | `0444` | Node inventory, interface version, and global/per-card readiness summaries |
| `log_level` | `0644` | View or adjust core driver (`ax_pcieh_core`) log level |
| `sysdump/{enable,header_source,header_size,data_source,data_size,path}` | `0640` | Configure device crash memory dump (`sysdump`) settings |
| `cardN/{summary,topology,devices}` | `0444` | Inspect per-card summary, chip topology, and device state list |
| `cardN/devN/{status,lifecycle,backend}` | `0444` | Inspect per-device runtime status, lifecycle, firmware wait state, and DMA backend |
| `cardN/devN/{irq,bar,atu,mcap}` | `0444` | Inspect interrupt vectors, BAR (Base Address Register) mappings, outbound ATU (Address Translation Unit) regions, and multi-chip window capability |
| `cardN/devN/{handshake,keepalive}` | `0444` | Inspect host-device handshake page and heartbeat keepalive state |
| `cardN/devN/heartbeat_timeout` | `0640` | Enable/disable heartbeat timeout detection or set the timeout window |
| `cardN/devN/log_level` | `0644` | View or adjust transfer driver (`ax_pcieh_xfer`) log level |
| `cardN/devN/msg/{status,rings,ports,stats}` | `0444` | Inspect message channel status, ring buffer watermarks, port counts, and traffic/error statistics |
| `cardN/devN/hdma/{status,channels,queues,tasks,stats,windows}` | `0444` | Inspect HDMA engine state, hardware channels, queues, active tasks, statistics, and windows |
| `cardN/devN/hdma/regs` | `0440` | Read HDMA hardware channel registers directly (slow node; read on demand) |
| `cardN/devN/axdma/{status,windows,tasks,stats}` | `0444` | Created only for the `axdma` backend (currently reports `unavailable`) |
| `cardN/devN/perf/status` | `0444` | Reserved status node (currently reports `perf=idle`) |

## 2. Global and Card Topology

```bash
cat /proc/ax_proc/pcie/host/version
cat /proc/ax_proc/pcie/host/summary
cat /proc/ax_proc/pcie/host/cards
cat /proc/ax_proc/pcie/host/card0/summary
cat /proc/ax_proc/pcie/host/card0/topology
cat /proc/ax_proc/pcie/host/card0/devices
```

Example output:

```text
# version
module=ax_pcieh_core
proc_abi=3
role=host

# summary
role=host
cards=1
devices=1
ready_devices=1
error_devices=0

# cards
card_id  devices  ready  error
0        1        1      0

# card0/summary
card_id=0
devices=1
ready_devices=1
error_devices=0

# card0/topology
dev_id  domain  node_id  chip_idx   dma_own
0       1       1        0          1

# card0/devices
dev_id  state         generation  io_blocked
0       ready         1           0
```

| Field | Description |
| --- | --- |
| `module` / `proc_abi` / `role` | Driver module providing the root nodes, proc interface ABI version, and role (`host` on the host side). |
| `cards` / `card_id` | Number of detected cards and card index (grouped by C2C interconnect; when a card is removed, remaining cards retain their original `card_id`, so card IDs may be non-contiguous). |
| `devices` / `ready_devices` / `error_devices` | Total devices (chips), ready devices, and devices in error or down state. If `devices > ready_devices` or `error_devices > 0`, inspect per-device status nodes. |
| `dev_id` | Device identifier assigned by the driver to an individual chip. |
| `domain` / `node_id` / `chip_idx` / `dma_own` | Fault-isolation domain ID in driver topology (not the PCI domain), topology node ID, chip index within the card, and DMA Owner node ID handling DMA transfers. |
| `state` / `generation` / `io_blocked` | Current device state, activation generation (increments on rescan or reset reactivation), and I/O block flag (`0` is normal; nonzero indicates reset or teardown in progress). |

## 3. Device Status, Lifecycle, and Handshake

```bash
cat /proc/ax_proc/pcie/host/card0/dev0/status
cat /proc/ax_proc/pcie/host/card0/dev0/lifecycle
cat /proc/ax_proc/pcie/host/card0/dev0/backend
cat /proc/ax_proc/pcie/host/card0/dev0/handshake
cat /proc/ax_proc/pcie/host/card0/dev0/keepalive
```

Example output:

```text
# status
dev_id=0
card_id=0
state=ready
link=up
io_blocked=0
device_generation=1
topology_generation=1
last_error=none

# lifecycle
state=ready
previous_state=handshake_ready
generation=1
pm_state=0
io_blocked=0
first_error=0
first_error_reason=none
fw_waiting=0
fw_wait_retries=0

# backend
backend=hdma
skip_reason=none

# handshake
host_magic=0x50434548
host_state=42405
slave_magic=0x50434548
slave_state=23130
slave_dev_id=0
slave_ctrl_id=0
desc_pool_phys=0x43f0700000
desc_pool_size=1048576

# keepalive
enabled=1
timeout_ms=3000
interval_ms=1000
max_missed=3
missed=0
timeout_count=0
last_rx_jiffies=4382446082
ack_count=128
ping_raw_ns=123456789000
ep_rx_raw_ns=987654321000
ep_tx_raw_ns=987654336000
ack_raw_ns=123456839000
max_rtt_ns=85000
max_ep_ns=20000
```

### 3.1 `status`, `lifecycle`, and `backend` Fields

| Field | Normal Value | Description and Fault Indicators |
| --- | --- | --- |
| `state` / `previous_state` | `ready` / `handshake_ready` | Current and previous device state. Startup progresses through `allocated`, `pci_probed`, `resource_ready`, `link_ready`, `booting`, `handshake_advertise`, and `handshake_ready`. Fault states include `down`, `error`, and `removed`. |
| `link` | `up` | `down` indicates that the underlying PCI device is not enabled. |
| `io_blocked` | `0` | Nonzero indicates I/O is blocked during reset, teardown, or fault handling. |
| `device_generation` / `topology_generation` | Positive integer | Device activation generation and topology generation. |
| `last_error` / `first_error` / `first_error_reason` | `none` / `0` / `none` | `last_error` (in `status`) reports the most recent error reason; `first_error` and `first_error_reason` (in `lifecycle`) record the first fault code and reason string, such as `pac_not_found`, `boot_failed`, `boot_timeout`, `heartbeat_lost`, or `peer_runtime_error`. |
| `pm_state` | `0` | Device power-management state value. |
| `fw_waiting` / `fw_wait_retries` | `0` | `fw_waiting=1` indicates the driver is waiting for the boot firmware package (PAC) and retrying once per second (up to 600 seconds); `fw_wait_retries` counts retries in the current wait cycle, after which the device fails with `pac_not_found`. |
| `backend` / `skip_reason` | `hdma` / `none` | Active DMA transfer backend (`hdma`, `axdma`, `legacy`, or `none`). When inactive or unsupported, `skip_reason` reports the cause (such as `unsupported_hardware` or `unselected`). |

### 3.2 `handshake` and `keepalive` Fields

| Field | Description |
| --- | --- |
| `host_magic` / `slave_magic` | Host and device handshake magic values. Both should match and be nonzero (for example, `0x50434548`). |
| `host_state` / `slave_state` | Host and device internal handshake state codes (both nonzero when ready). |
| `slave_dev_id` / `slave_ctrl_id` | Device ID and controller ID reported by the device. `slave_dev_id` should match `dev_id` in `status`. |
| `desc_pool_phys` / `desc_pool_size` | Physical address and size (in bytes) of the device-side DMA descriptor pool. |
| `enabled` / `timeout_ms` / `interval_ms` / `max_missed` | Timeout policy (default: `1`), configured timeout window, probe interval and consecutive failure threshold (default: 3). |
| `missed` / `timeout_count` / `last_rx_jiffies` | Consecutive failures, cumulative failures and kernel jiffies of the last valid ACK. |
| `ack_count` / `max_rtt_ns` / `max_ep_ns` | Successful probes and peak host round-trip and EP processing times (ns). |
| `ping_raw_ns` / `ep_rx_raw_ns` / `ep_tx_raw_ns` / `ack_raw_ns` | Raw monotonic timestamps (ns) of the last successful probe: host ping send, EP IRQ receive, EP ACK publish, and host ACK receive (independent clocks; never subtract across chips). |

Handshake troubleshooting quick reference:

- **`slave_magic=0x0`:** The device side has not started (firmware not delivered, boot stalled, or device driver not running). Check `lifecycle` and kernel boot logs in `dmesg`.
- **`host_magic=0x0`:** Host handshake shared memory is not yet initialized.
- **Both magics nonzero but `state` never reaches `ready`:** Typically caused by a protocol version mismatch or handshake timeout.
- **`slave_dev_id` does not match `dev_id`:** Indicates a topology or routing mismatch.

## 4. Interrupts and Address Mappings

```bash
cat /proc/ax_proc/pcie/host/card0/dev0/irq
cat /proc/ax_proc/pcie/host/card0/dev0/bar
cat /proc/ax_proc/pcie/host/card0/dev0/atu
cat /proc/ax_proc/pcie/host/card0/dev0/mcap
```

Example output (repetitive DMA interrupt rows in `irq` are abbreviated):

```text
# irq
irq_count=64
msix_enabled=1
msi_enabled=0
vector  state       name
0       enabled     ctrl_rx
1       enabled     data_rx
2       enabled     debug_rx
3       enabled     vnet_rx
4       enabled     pcieh_dma_rd0
...
12      enabled     pcieh_dma_wr0
...

# bar
bar   phys_base           size_bytes          mapped
0     0xa011100000        0x100000            1
2     0x81000000          0x100000            1
4     0xa011000000        0x100000            1

# atu
region  dir     base_addr           target_addr         size_bytes
0       ob      0xffc00000          0x100000000         0x400000
1       ob      0xff800000          0x100400000         0x400000

# mcap
valid=1
generation=1
nr_windows=0
```

| Node | Fields | Description |
| --- | --- | --- |
| `irq` | `irq_count`, `msix_enabled`, `msi_enabled` | Total allocated interrupts and MSI-X / MSI enable flags (`1` means enabled). |
| `irq` | `vector`, `state`, `name` | Registered interrupt vector index, state (`allocated` or `enabled`), and handler name (such as message receive and DMA read/write channels). |
| `bar` | `bar`, `phys_base`, `size_bytes`, `mapped` | PCI BAR index, physical base address, size in hexadecimal bytes, and kernel mapping status (`1` when mapped). |
| `atu` | `region`, `dir`, `base_addr`, `target_addr`, `size_bytes` | Mapped outbound (`ob`) address translation regions for checking host DMA address to device target address mapping. |
| `mcap` | `valid`, `generation`, `nr_windows` | Multi-chip capability validity, generation, and number of HDMA windows. On multi-chip cards with an active mapping aperture, an additional `aperture: chip=... seg=... local=... visible=... size=...` line is printed. |

<a id="pcie-msg-channel"></a>
## 5. Message Channels (`msg/*`)

The PCIe driver provides three underlying message channels (`ctrl`, `data`, and `debug`) for control, data, and debug traffic.

```bash
cat /proc/ax_proc/pcie/host/card0/dev0/msg/status
cat /proc/ax_proc/pcie/host/card0/dev0/msg/rings
cat /proc/ax_proc/pcie/host/card0/dev0/msg/ports
cat /proc/ax_proc/pcie/host/card0/dev0/msg/stats
```

Example output:

```text
# msg/status
channel   enabled   tx_irq    rx_irq    rx_irq_enabled   ports
ctrl      1         1         0         0                2
data      1         0         1         1                0
debug     1         0         2         1                0

# msg/rings
channel   dir   base                size_bytes  wp          rp          used_bytes  free_bytes  high_watermark  valid
ctrl      tx    0xffc00000          524288      1749632     1749632     0           524288      524224          1
ctrl      rx    0xffc80000          524288      1215424     1215424     0           524288      256             1
data      tx    0xff800000          2097152     801958400   801958400   0           2097152     2097088         1
data      rx    0xffa00000          2097152     375239776   375239776   0           2097152     3072            1
debug     tx    0xffd00000          524288      0           0           0           524288      0               1
debug     rx    0xffd80000          524288      0           0           0           524288      0               1

# msg/ports
channel   ports     handles
ctrl      2         2
data      0         0
debug     0         0

# msg/stats
channel   tx_msgs     rx_msgs     tx_bytes      rx_bytes      ring_full   invalid_magic   no_handle   stale_drop
ctrl      25005       16655       902812        635700        0           0               1           0
data      3022365     2930354     678637320     252512243     949         0               0           0
debug     0           0           0             0             0           0               0           0
```

| Node | Fields | Description and Checks |
| --- | --- | --- |
| `msg/status` | `enabled`, `tx_irq`, `rx_irq`, `rx_irq_enabled`, `ports` | Channel initialization state, TX/RX interrupt numbers, RX interrupt enable flag, and registered port count. `enabled=0` means the channel is not initialized. |
| `msg/rings` | `dir`, `base`, `size_bytes`, `wp`, `rp`, `used_bytes`, `free_bytes`, `high_watermark`, `valid` | Per-channel `tx`/`rx` ring buffer base address, capacity, cumulative write pointer (`wp`), cumulative read pointer (`rp`), used/free bytes, historical high watermark, and validity flag. |
| `msg/ports` | `ports`, `handles` | Number of registered ports and active handles per channel. |
| `msg/stats` | `tx_msgs`, `rx_msgs`, `tx_bytes`, `rx_bytes` | Cumulative message and byte counts sent and received. |
| `msg/stats` | `ring_full`, `invalid_magic`, `no_handle`, `stale_drop` | Error counters: TX ring full, invalid header magic, no registered handle for target port, and dropped stale events. Occasional `ring_full` increments under burst load reflect normal backpressure and retry; continuous growth typically indicates congestion, peer anomalies, or session mismatch. |

How to interpret `msg/rings`:

- `wp` and `rp` are monotonic cumulative byte counters (not modulo-wrapped), and `used_bytes = wp - rp`. **`wp == rp` (`used_bytes=0`) means the ring is drained and idle—this is normal.**
- On a `tx` row, `wp > rp` with `rp` failing to advance means the host wrote messages that the device side is not consuming.
- On an `rx` row, `wp > rp` with `rp` failing to advance means the device wrote messages that the host side is not consuming (check `irq` and `msg/status` for receive interrupt issues).
- If `wp - rp > size_bytes`, the ring is marked invalid (`valid=0`) and `used_bytes`/`free_bytes` are displayed as `-`.

<a id="pcie-hdma"></a>
## 6. DMA Transfers (`hdma/*`) and Other Status Nodes

When the device uses the HDMA backend (`backend=hdma`), the following DMA diagnostic nodes are exposed:

```bash
cat /proc/ax_proc/pcie/host/card0/dev0/hdma/status
cat /proc/ax_proc/pcie/host/card0/dev0/hdma/channels
cat /proc/ax_proc/pcie/host/card0/dev0/hdma/queues
cat /proc/ax_proc/pcie/host/card0/dev0/hdma/tasks
cat /proc/ax_proc/pcie/host/card0/dev0/hdma/stats
cat /proc/ax_proc/pcie/host/card0/dev0/hdma/windows
sudo cat /proc/ax_proc/pcie/host/card0/dev0/hdma/regs
```

Example output (idle middle rows in `channels`, `queues`, and `regs` are abbreviated):

```text
# hdma/status
engine=hdma
state=READY
generation=1
rd_channels=8
wr_channels=8
rd_in_use=4
wr_in_use=4
desc_pool=ready
last_error=unavailable

# hdma/channels
id    dir   state            owner     prod      cons      published   completed   aborts  resets  last_hw_status
0     h2d   IDLE             NORMAL    1583      1583      0           452143      0       0       0x00000000
...
8     d2h   IDLE             NORMAL    801       801       0           99105       0       0       0x00000000
...

# hdma/queues
queue   dir   profile   state     target  channel   pending   cq_used   submitted   completed   errors
1       h2d   normal    RUNNING   0       0         0         0         4398        4398        0
...
5       d2h   normal    RUNNING   0       0         0         0         3225        3225        0
...
total=8
shown=8
truncated=0

# hdma/tasks
req_id    queue   state       dir   target  channel   total_bytes   completed_bytes  error
total=0
shown=0
truncated=0

# hdma/stats
dir   req_submit  req_complete  req_error   req_cancel  vec_submit  elem_publish  elem_complete   bytes_submit    bytes_complete
h2d   986501      986501        0           0           1938903     1938903       1938903         73023498587     73023498587
d2h   552519      552519        0           0           759351      759351        759351          26626242014     26626242014
rd.publish_groups=1016356
rd.published_elements=1938903
rd.doorbells=977308
rd.stops=977308
rd.watermarks=99727
rd.frontier_anomalies=0
wr.publish_groups=557125
wr.published_elements=759351
wr.doorbells=545246
wr.stops=545246
wr.watermarks=22674
wr.frontier_anomalies=0

# hdma/windows
id   dir   target  purpose   local_base          visible_base        size_bytes    generation  inflight  switches  defers

# hdma/regs (root)
# PCIe HDMA Registers (Slow Node)
channel   dir   ctrl          status      int_status    cycle
0         h2d   0x00000201  0x00000003  0x00000000  0x00000003
...
8         d2h   0x00000201  0x00000003  0x00000000  0x00000003
```

| Node | Key Fields | Description and Checks |
| --- | --- | --- |
| `hdma/status` | `engine`, `state`, `generation`, `rd_channels`/`wr_channels`, `rd_in_use`/`wr_in_use`, `desc_pool`, `last_error` | Engine state (`READY`/`STOPPING`/`NOT_INITIALIZED`), engine instance generation (`generation`), total and active H2D (read) / D2H (write) hardware channels, and descriptor pool status (`ready`/`not_ready`). In the current version, `last_error` always reports `unavailable`. |
| `hdma/channels` | `id`, `dir`, `state`, `owner`, `prod`/`cons`, `published`/`completed`, `aborts`/`resets`, `last_hw_status` | Hardware channel state (`IDLE`/`RUNNING`), owner class (`FREE`/`NORMAL`/`NET`), descriptor ring producer/consumer indices, inflight and completed elements, abort/reset counts, and last hardware status value. |
| `hdma/queues` | `queue`, `dir`, `profile`, `state`, `target`, `channel`, `pending`, `cq_used`, `submitted`/`completed`/`errors` | Logical queue profile (`normal`/`net`), state (`RUNNING`/`STOPPED`), target device, bound hardware channel, queued pending requests (`pending`), completion-queue entries in use (`cq_used`), and request counts. Shows up to 64 entries, with `total`/`shown`/`truncated` trailing lines. |
| `hdma/tasks` | `req_id`, `queue`, `state`, `dir`, `target`, `channel`, `total_bytes`, `completed_bytes`, `error` | Queued or active requests (`QUEUED`/`INFLIGHT`/`STOPPING`/`DONE`), up to 64 entries. Use this node to inspect stalled transfers and error codes. |
| `hdma/stats` | `req_submit`/`req_complete`/`req_error`/`req_cancel`, `vec_submit`, `elem_publish`/`elem_complete`, `bytes_submit`/`bytes_complete`, `rd.*`/`wr.*` | Per-direction (`h2d`/`d2h`) request, scatter-gather vector, descriptor element, and byte totals, followed by `rd.*` (H2D) and `wr.*` (D2H) descriptor publish, doorbell, stop, watermark, and descriptor-ring progression anomaly (`frontier_anomalies`) counters. |
| `hdma/windows` | `id`, `dir`, `target`, `purpose`, `local_base`, `visible_base`, `size_bytes`, `generation`, `inflight`, `switches`, `defers` | Dynamic DMA window mappings in multi-chip setups; single-chip devices with no active windows print only the header. |
| `hdma/regs` | `channel`, `dir`, `ctrl`, `status`, `int_status`, `cycle` | Reads per-channel hardware control, status, interrupt status, and cycle registers directly. Requires root (`0440`) and is a slow node; read on demand only when diagnosing low-level hardware faults and avoid polling. |

**Combined DMA fault criteria:** Continuously increasing `req_error` or `frontier_anomalies` in `hdma/stats`, increasing `aborts` in `hdma/channels`, or `req_submit` far ahead of `req_complete` with stalled `hdma/tasks`, directly indicates a DMA fault.

**Other status and placeholder nodes:**

- **`cardN/devN/axdma/{status,windows,tasks,stats}`:** Created only when a device uses the `axdma` backend. In the current version, `axdma/status` reports `backend: c2c_axdma` and `state: unavailable`, and the remaining three nodes report `unavailable`.
- **`cardN/devN/perf/status`:** Reserved status node; currently always reports `perf=idle`.

## 7. Writable Configuration Nodes and Crash Dump (`sysdump`)

Writing to proc nodes requires root privileges. Use `echo ... | sudo tee <node>` rather than `sudo echo ... > <node>` (shell redirection runs under the unprivileged user and fails).

### 7.1 Dynamic Log Level

| Node | Permissions | Purpose | Read Format Example |
| --- | --- | --- | --- |
| `/proc/ax_proc/pcie/host/log_level` | `0644` | Core driver (`ax_pcieh_core`) log level | `6 info` |
| `/proc/ax_proc/pcie/host/cardN/devN/log_level` | `0644` | Transfer driver (`ax_pcieh_xfer`) log level | `level=6 name=info` |

Valid values are decimal `0..7` (`0=emerg`, `1=alert`, `2=crit`, `3=err`, `4=warn`, `5=notice`, `6=info`, `7=debug`; default `6`). Raise to `7` temporarily while troubleshooting and restore to `6` afterward:

```bash
echo 7 | sudo tee /proc/ax_proc/pcie/host/log_level
echo 7 | sudo tee /proc/ax_proc/pcie/host/card0/dev0/log_level
```

### 7.2 Heartbeat Timeout (`heartbeat_timeout`)

The node `/proc/ax_proc/pcie/host/cardN/devN/heartbeat_timeout` (`0640`) returns `enabled=<0|1> timeout_ms=<ms>`. Inspect detailed runtime counters in the read-only `keepalive` node in the same directory.

```bash
# View current settings
sudo cat /proc/ax_proc/pcie/host/card0/dev0/heartbeat_timeout

# Enable or disable heartbeat timeout detection
echo "enable 1" | sudo tee /proc/ax_proc/pcie/host/card0/dev0/heartbeat_timeout
echo "enable 0" | sudo tee /proc/ax_proc/pcie/host/card0/dev0/heartbeat_timeout

# Set timeout_ms (valid range 1000..600000; bare integer is also accepted)
echo "timeout 5000" | sudo tee /proc/ax_proc/pcie/host/card0/dev0/heartbeat_timeout
```

Keep the following current behavior limits in mind:

- PCIe host timeout detection is enabled by default (`enabled=1`, `timeout_ms=3000`). Probes and failure counters remain active if manually disabled (`enable 0`), without putting the device into the error state; re-enabling detection resets the consecutive failure count.
- The host targets one probe every 1000 ms and waits up to one interval per reply. With detection enabled, `ceil(timeout_ms / interval_ms)` consecutive failures trigger `heartbeat_lost`. Scheduling delays can affect detection time. Time synchronization runs on a separate 5000 ms cadence.
- For the last successful probe, use `ack_raw_ns - ping_raw_ns` for host round-trip time and `ep_tx_raw_ns - ep_rx_raw_ns` for EP IRQ to ACK preparation (older EPs start at thread entry). Never subtract timestamps across chips.
- If the device explicitly reports a runtime error, the device is marked `peer_runtime_error` regardless of whether timeout detection is enabled.

### 7.3 Crash Dump Configuration (`sysdump/*`)

Nodes under `/proc/ax_proc/pcie/host/sysdump/` (all `0640`) configure automatic host-side memory dump collection (header and data files) when a device recovers from a watchdog reset. The driver checks available disk space before dumping; if multiple chips sharing the same DMA Owner (PCIe endpoint) trigger concurrently, dumps are serialized in order, and any failed dump cleans up partial files so normal boot can proceed.

| Node | Default | Read Format | Write Rules |
| --- | --- | --- | --- |
| `enable` | `1` | `0` or `1` | Boolean toggle (such as `0`/`1`, `true`/`false`) to enable or disable `sysdump`. |
| `header_source` | `0x4004078000` | Hexadecimal | Device physical base address of the dump header; accepts decimal or `0x` hex input. |
| `header_size` | `16384` | Decimal (bytes) | Dump header size; accepts decimal or `0x` hex input, capped at `256 GiB`. |
| `data_source` | `0x4000000000` | Hexadecimal | Device physical base address of dump data; accepts decimal or `0x` hex input. |
| `data_size` | `17179869184` (16 GiB) | Decimal (bytes) | Dump data size; accepts decimal or `0x` hex input, capped at `256 GiB`. |
| `path` | `/tmp` | String | Host output directory; must be an absolute path starting with `/` without line breaks. |

Example: change the output directory or temporarily disable `sysdump`:

```bash
echo /var/crash/axcl | sudo tee /proc/ax_proc/pcie/host/sysdump/path
echo 0 | sudo tee /proc/ax_proc/pcie/host/sysdump/enable
```

> **Tip:** The default `data_size` is `16 GiB`, while `/tmp` on many Linux systems is backed by in-memory `tmpfs` and may lack sufficient free space. When `sysdump` is enabled, point `path` to a disk-backed directory with ample free space. Keep `header_source`, `header_size`, `data_source`, and `data_size` at their defaults unless instructed otherwise by technical support.

## 8. Common Symptoms

| Symptom | Layer | Check First | Next Steps |
| --- | --- | --- | --- |
| No output from `lspci -nn -d 1f4b:8860` | L1 | `lspci -tv`, `dmesg \| grep -i pcie` | Check card power, slot seating, BIOS/UEFI settings, and link training logs. |
| `devices > ready_devices` or `error_devices > 0` | L2 | `summary`, `devN/status`, `devN/lifecycle` | Inspect `state` and `first_error_reason` to identify the stalled stage and first error. |
| `link=down` | L2 | `devN/status`, `dmesg` | PCI device is not enabled or physical link is down. |
| Stuck in `state=booting` | L3 | `devN/lifecycle`, `dmesg` | If `fw_waiting=1`, check that the firmware package is installed; otherwise inspect kernel logs for boot timeout or firmware delivery failures. |
| `slave_magic=0x0` or stuck in handshake | L3 | `devN/handshake`, `devN/status` | Device side did not boot, driver versions mismatch, or handshake timed out. |
| `tx` row in `msg/rings` has `wp > rp` with `rp` stalled | L5 | `devN/msg/rings`, `devN/msg/stats` | Host wrote messages that the device is not consuming; check device status and peer communication services. |
| `rx` row in `msg/rings` has `wp > rp` with `rp` stalled | L5 | `devN/msg/rings`, `devN/irq`, `devN/msg/status` | Host is not draining incoming messages; inspect receive interrupts and upper-layer pipes. |
| Growing `req_error`, `aborts`, or `frontier_anomalies`, or stalled `hdma/tasks` | L6 | `hdma/stats`, `hdma/channels`, `hdma/tasks`, `hdma/regs` | DMA transfer or hardware channel error; save the node snapshots and `dmesg` for further analysis. |

To correlate with upper-layer communication pipes, DMA memory blocks, or application sessions, see [COMM](comm.md) and [RT](rt.md). For the cross-driver troubleshooting workflow and unified diagnostic collection script, see [Driver Debugging Overview](index.rst).
