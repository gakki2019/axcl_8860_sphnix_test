# PCIe

在主从（Host-Device）模式下，PCIe 驱动在主控端 `/proc/ax_proc/pcie/host/` 下提供分层诊断节点（由 `ax_pcieh_core` 与 `ax_pcieh_xfer` 驱动共同创建），用于逐层排查硬件枚举、拓扑识别、设备启动与握手、中断与地址映射、消息通道及主机 DMA 引擎（HDMA）传输问题，并支持在线调整日志级别、心跳超时和异常转储（`sysdump`）配置。

以下命令均在主控端执行。若目录不存在，请先检查 `ax_pcieh_core` 与 `ax_pcieh_xfer` 是否已加载；若 `cardN/devN` 存在但缺少 `handshake`、`msg` 或 `hdma` 子项，通常表示 `ax_pcieh_xfer` 未加载或已被卸载。

- **权限说明**：绝大多数只读状态节点权限为 `0444`（普通用户可读）；`hdma/regs` 权限为 `0440`，`heartbeat_timeout` 与 `sysdump/*` 权限为 `0640`（默认属主/属组为 `root:root`，通常需 root 权限）；`host/log_level` 与 `devN/log_level` 权限为 `0644`（普通用户可读，写入需 root 权限）。
- **纯 C2C 主控场景**：在不通过 PCIe 物理插卡、仅通过 C2C 互联的主控形态下，`/proc/ax_proc/pcie/host/` 仅提供精简节点（`version`、`summary` 及 `card0/devN/{summary,status,hdma/{status,stats,windows}}`，其中 `version` 显示 `backend=c2c`）。

示例数值仅供参考，实际输出随板卡形态、设备数量及运行负载而变化。

## 1. 分层排查与节点总览

PCIe 链路或启动异常时，上层应用报错往往较为间接。建议按以下顺序自底向上逐层排查：

```text
L1 硬件枚举      lspci -nn -d 1f4b:8860
L2 拓扑与链路    /proc/ax_proc/pcie/host/summary、cardN/*、devN/status
L3 启动与握手    .../devN/lifecycle、.../devN/handshake、.../devN/keepalive
L4 中断与映射    .../devN/irq、.../devN/bar、.../devN/atu、.../devN/mcap
L5 消息通道      .../devN/msg/{status,rings,ports,stats}
L6 DMA 传输      .../devN/hdma/{status,channels,queues,tasks,stats,windows,regs}
```

### 1.1 硬件枚举前置检查

进入 proc 节点前，先确认操作系统已枚举到 AX8860 PCIe 设备：

```bash
lspci -nn -d 1f4b:8860
```

正常情况下，每个接入 PCIe 的 AX8860 设备会输出一行带 `[1f4b:8860]` 的记录。如需同时核对 Subsystem ID（驱动绑定要求 Vendor/Device 与 Subsystem ID 均为 `1f4b:8860`），可执行：

```bash
lspci -nnv -d 1f4b:8860
```

若没有任何输出，请优先检查插卡供电与物理接触、主控 BIOS/UEFI 的 PCIe 插槽启用状态，并结合 `lspci -tv` 与 `dmesg | grep -i pcie` 检查下游端口与链路训练日志。

### 1.2 节点总览

随时可运行以下命令查看当前驱动支持的节点清单：

```bash
cat /proc/ax_proc/pcie/host/help
```

| 节点路径（相对于 `/proc/ax_proc/pcie/host/`） | 权限 | 用途 |
| --- | --- | --- |
| `help`、`version`、`summary`、`cards` | `0444` | 节点清单、接口版本、全局与各卡就绪汇总 |
| `log_level` | `0644` | 查看或调整核心驱动（`ax_pcieh_core`）日志级别 |
| `sysdump/{enable,header_source,header_size,data_source,data_size,path}` | `0640` | 配置设备异常复位时的内存转储（`sysdump`）参数 |
| `cardN/{summary,topology,devices}` | `0444` | 查看单张卡的汇总、芯片拓扑关系及设备状态列表 |
| `cardN/devN/{status,lifecycle,backend}` | `0444` | 查看单设备的运行状态、生命周期、固件等待及 DMA 后端类型 |
| `cardN/devN/{irq,bar,atu,mcap}` | `0444` | 查看中断向量、BAR（Base Address Register）映射、出站 ATU（Address Translation Unit）及多芯片窗口能力 |
| `cardN/devN/{handshake,keepalive}` | `0444` | 查看主从握手页与心跳保活状态 |
| `cardN/devN/heartbeat_timeout` | `0640` | 开关心跳超时检测或设置超时窗口 |
| `cardN/devN/log_level` | `0644` | 查看或调整传输驱动（`ax_pcieh_xfer`）日志级别 |
| `cardN/devN/msg/{status,rings,ports,stats}` | `0444` | 查看消息通道状态、环形缓冲区水位、端口计数与收发及错误统计 |
| `cardN/devN/hdma/{status,channels,queues,tasks,stats,windows}` | `0444` | 查看 HDMA 引擎状态、硬件通道、队列、在途任务、统计及窗口 |
| `cardN/devN/hdma/regs` | `0440` | 直接读取 HDMA 硬件通道寄存器（慢节点，按需查看） |
| `cardN/devN/axdma/{status,windows,tasks,stats}` | `0444` | 仅在使用 `axdma` 后端时创建（当前版本固定输出 `unavailable`） |
| `cardN/devN/perf/status` | `0444` | 预留状态节点（当前版本固定输出 `perf=idle`） |

## 2. 全局与板卡拓扑

```bash
cat /proc/ax_proc/pcie/host/version
cat /proc/ax_proc/pcie/host/summary
cat /proc/ax_proc/pcie/host/cards
cat /proc/ax_proc/pcie/host/card0/summary
cat /proc/ax_proc/pcie/host/card0/topology
cat /proc/ax_proc/pcie/host/card0/devices
```

输出示例：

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

| 字段 | 含义 |
| --- | --- |
| `module` / `proc_abi` / `role` | 创建根节点的驱动模块名、proc 接口版本号及角色（主控侧为 `host`）。 |
| `cards` / `card_id` | 已识别的板卡数量及板卡序号（按 C2C 连通关系分组；有卡移除后其余在位卡保持原 `card_id`，卡号可能不连续）。 |
| `devices` / `ready_devices` / `error_devices` | 总设备（芯片）数、已就绪设备数和处于异常/离线状态的设备数。若 `devices > ready_devices` 或 `error_devices > 0`，需下钻查看单设备状态。 |
| `dev_id` | 驱动为单颗芯片分配的设备编号。 |
| `domain` / `node_id` / `chip_idx` / `dma_own` | 驱动拓扑中的容错域编号（非 PCI domain）、拓扑节点编号、卡内芯片索引以及承担 DMA 传输的归属节点（DMA Owner）编号。 |
| `state` / `generation` / `io_blocked` | 设备当前状态、激活代次（每次重扫或复位激活递增）以及 I/O 阻断标记（`0` 为正常，非 `0` 表示处于复位或下线过程中）。 |

## 3. 设备状态、生命周期与握手

```bash
cat /proc/ax_proc/pcie/host/card0/dev0/status
cat /proc/ax_proc/pcie/host/card0/dev0/lifecycle
cat /proc/ax_proc/pcie/host/card0/dev0/backend
cat /proc/ax_proc/pcie/host/card0/dev0/handshake
cat /proc/ax_proc/pcie/host/card0/dev0/keepalive
```

输出示例：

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

### 3.1 `status`、`lifecycle` 与 `backend` 字段

| 字段 | 正常值 | 含义与异常说明 |
| --- | --- | --- |
| `state` / `previous_state` | `ready` / `handshake_ready` | 设备当前状态与上一状态。启动过程依次经过 `allocated`、`pci_probed`、`resource_ready`、`link_ready`、`booting`、`handshake_advertise`、`handshake_ready`；异常状态包括 `down`、`error`、`removed`。 |
| `link` | `up` | `down` 表示对应 PCI 设备尚未处于启用状态。 |
| `io_blocked` | `0` | 非 `0` 表示设备正在复位、下线或异常阻断 I/O。 |
| `device_generation` / `topology_generation` | 正整数 | 设备激活代次与拓扑代次。 |
| `last_error` / `first_error` / `first_error_reason` | `none` / `0` / `none` | `last_error`（位于 `status`）显示最近一次错误原因；`first_error` 与 `first_error_reason`（位于 `lifecycle`）记录首次故障的错误码和原因串，常见原因如 `pac_not_found`、`boot_failed`、`boot_timeout`、`heartbeat_lost`、`peer_runtime_error`。 |
| `pm_state` | `0` | 设备电源管理状态值。 |
| `fw_waiting` / `fw_wait_retries` | `0` | `fw_waiting=1` 表示驱动未找到启动固件（PAC），正在以每秒 1 次的间隔等待（最长 600 秒）；`fw_wait_retries` 为本轮已重试次数，超时后设备将标记为 `pac_not_found`。 |
| `backend` / `skip_reason` | `hdma` / `none` | 当前启用的 DMA 传输后端（`hdma`、`axdma`、`legacy` 或 `none`）；未启用或硬件不支持时在 `skip_reason` 中给出原因（如 `unsupported_hardware`、`unselected`）。 |

### 3.2 `handshake` 与 `keepalive` 字段

| 字段 | 含义 |
| --- | --- |
| `host_magic` / `slave_magic` | 主控侧与设备侧共享握手页魔数。正常应均为非零一致值（如 `0x50434548`）。 |
| `host_state` / `slave_state` | 主控侧与设备侧内部握手状态码（正常就绪时均为非零值）。 |
| `slave_dev_id` / `slave_ctrl_id` | 设备侧上报的设备号与控制器编号；正常情况下 `slave_dev_id` 应与 `status` 中的 `dev_id` 一致。 |
| `desc_pool_phys` / `desc_pool_size` | 设备侧 DMA 描述符池物理地址及大小（字节）。 |
| `enabled` / `timeout_ms` / `interval_ms` / `max_missed` | 失联判定开关（默认 `1`）、超时窗口、探测周期和连续失败阈值（默认 3 次）。 |
| `missed` / `timeout_count` / `last_rx_jiffies` | 连续失败次数、累计失败次数、最近一次有效 ACK 的内核时钟节拍。 |
| `ack_count` / `max_rtt_ns` / `max_ep_ns` | 成功次数、Host 往返和 EP 处理耗时的峰值（纳秒）。 |
| `ping_raw_ns` / `ep_rx_raw_ns` / `ep_tx_raw_ns` / `ack_raw_ns` | 最近一次成功探测的原始单调时间戳（纳秒）：分别为 Host 发送探测、EP 中断接收、EP 发布应答及 Host 收到应答时刻（两端时钟独立，不可跨芯片相减）。 |

握手异常速查：

- **`slave_magic=0x0`**：设备侧尚未启动（固件未下发、启动卡住或设备侧驱动未运行），结合 `lifecycle` 与 `dmesg` 检查启动日志。
- **`host_magic=0x0`**：主控侧握手共享内存尚未建立。
- **两侧魔数均非零但 `state` 未进入 `ready`**：通常为协议版本不匹配或握手超时。
- **`slave_dev_id` 与 `dev_id` 不一致**：提示设备拓扑或路由配置异常。

## 4. 中断与地址映射

```bash
cat /proc/ax_proc/pcie/host/card0/dev0/irq
cat /proc/ax_proc/pcie/host/card0/dev0/bar
cat /proc/ax_proc/pcie/host/card0/dev0/atu
cat /proc/ax_proc/pcie/host/card0/dev0/mcap
```

输出示例（`irq` 中间同类 DMA 向量行已适当精简）：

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

| 节点 | 字段 | 含义 |
| --- | --- | --- |
| `irq` | `irq_count`、`msix_enabled`、`msi_enabled` | 已分配中断总数，以及 MSI-X / MSI 启用状态（`1` 表示启用）。 |
| `irq` | `vector`、`state`、`name` | 已注册的中断向量号、状态（`allocated` 或 `enabled`）和用途名称（如消息接收与 DMA 读写通道）。 |
| `bar` | `bar`、`phys_base`、`size_bytes`、`mapped` | PCI BAR 编号、物理基址、大小（十六进制字节）及内核映射状态（正常为 `1`）。 |
| `atu` | `region`、`dir`、`base_addr`、`target_addr`、`size_bytes` | 已映射的出站（`ob`）地址转换区域，用于核对主控 DMA 地址与设备侧目标地址映射。 |
| `mcap` | `valid`、`generation`、`nr_windows` | 多芯片能力信息是否有效、能力代次和可用 HDMA 窗口数。多芯片卡启用映射窗口（aperture）时，下方另输出 `aperture: chip=... seg=... local=... visible=... size=...`。 |

<a id="pcie-msg-channel"></a>
## 5. 消息通道（`msg/*`）

PCIe 驱动提供 `ctrl`、`data`、`debug` 三条底层消息通道，分别承载控制面、数据面与调试消息。

```bash
cat /proc/ax_proc/pcie/host/card0/dev0/msg/status
cat /proc/ax_proc/pcie/host/card0/dev0/msg/rings
cat /proc/ax_proc/pcie/host/card0/dev0/msg/ports
cat /proc/ax_proc/pcie/host/card0/dev0/msg/stats
```

输出示例：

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

| 节点 | 字段 | 含义与排查要点 |
| --- | --- | --- |
| `msg/status` | `enabled`、`tx_irq`、`rx_irq`、`rx_irq_enabled`、`ports` | 通道是否初始化、发送/接收中断号、接收中断使能状态及注册端口数。`enabled=0` 表示通道未建立。 |
| `msg/rings` | `dir`、`base`、`size_bytes`、`wp`、`rp`、`used_bytes`、`free_bytes`、`high_watermark`、`valid` | 每条通道按 `tx`/`rx` 方向展示环形缓冲区地址、容量、累计写指针（`wp`）、累计读指针（`rp`）、已用/剩余字节数、历史最高水位及有效性标记。 |
| `msg/ports` | `ports`、`handles` | 各通道当前已注册的端口数量和有效句柄数量。 |
| `msg/stats` | `tx_msgs`、`rx_msgs`、`tx_bytes`、`rx_bytes` | 累计收发消息条数与字节数。 |
| `msg/stats` | `ring_full`、`invalid_magic`、`no_handle`、`stale_drop` | 异常计数：发送环满、消息头魔数错误、目标端口无注册句柄、过期事件丢弃。在突发高负载下偶发 `ring_full` 增长属于正常背压重试；若上述计数持续增长，通常反映拥塞、对端异常或会话不同步。 |

阅读 `msg/rings` 时的判断口径：

- `wp` 与 `rp` 均为单调累加的字节计数（不取模），`used_bytes = wp - rp`。**`wp == rp`（即 `used_bytes=0`）表示环形缓冲区已排空，属于正常空闲状态。**
- `tx` 行若持续出现 `wp > rp` 且 `rp` 不再前进，说明主控已写入但设备侧未及时消费。
- `rx` 行若持续出现 `wp > rp` 且 `rp` 不再前进，说明设备侧已写入但主控侧未及时消费（需结合 `irq` 与 `msg/status` 检查接收中断）。
- 若 `wp - rp > size_bytes`，驱动将该环判定为无效，输出 `valid=0`，同时 `used_bytes` 和 `free_bytes` 显示 `-`。

<a id="pcie-hdma"></a>
## 6. DMA 传输（`hdma/*`）与其他状态节点

当设备使用 HDMA 后端（`backend=hdma`）时，提供以下 DMA 诊断节点：

```bash
cat /proc/ax_proc/pcie/host/card0/dev0/hdma/status
cat /proc/ax_proc/pcie/host/card0/dev0/hdma/channels
cat /proc/ax_proc/pcie/host/card0/dev0/hdma/queues
cat /proc/ax_proc/pcie/host/card0/dev0/hdma/tasks
cat /proc/ax_proc/pcie/host/card0/dev0/hdma/stats
cat /proc/ax_proc/pcie/host/card0/dev0/hdma/windows
sudo cat /proc/ax_proc/pcie/host/card0/dev0/hdma/regs
```

输出示例（`channels`、`queues` 与 `regs` 示例已适当精简中间空闲行）：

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

| 节点 | 关键字段 | 含义与排查要点 |
| --- | --- | --- |
| `hdma/status` | `engine`、`state`、`generation`、`rd_channels`/`wr_channels`、`rd_in_use`/`wr_in_use`、`desc_pool`、`last_error` | 引擎就绪状态（`READY`/`STOPPING`/`NOT_INITIALIZED`）、引擎实例代次（`generation`）、H2D（读）/ D2H（写）硬件通道总数与已占用数、描述符池状态（`ready`/`not_ready`）。当前版本 `last_error` 固定显示 `unavailable`。 |
| `hdma/channels` | `id`、`dir`、`state`、`owner`、`prod`/`cons`、`published`/`completed`、`aborts`/`resets`、`last_hw_status` | 各硬件通道状态（`IDLE`/`RUNNING`）、归属类别（`FREE`/`NORMAL`/`NET`）、环形描述符生产/消费索引、在途与完成元素数、异常中止/复位次数及最近硬件状态寄存器值。 |
| `hdma/queues` | `queue`、`dir`、`profile`、`state`、`target`、`channel`、`pending`、`cq_used`、`submitted`/`completed`/`errors` | 逻辑队列类型（`normal`/`net`）、运行状态（`RUNNING`/`STOPPED`）、目标设备、绑定硬件通道、待调度请求数（`pending`）、完成队列已占槽位数（`cq_used`）及请求统计。最多显示 64 条，末尾通过 `total`/`shown`/`truncated` 标明是否截断。 |
| `hdma/tasks` | `req_id`、`queue`、`state`、`dir`、`target`、`channel`、`total_bytes`、`completed_bytes`、`error` | 当前排队或进行中的请求（状态为 `QUEUED`/`INFLIGHT`/`STOPPING`/`DONE`），最多显示 64 条。DMA 卡滞时可在此定位滞留请求与错误码。 |
| `hdma/stats` | `req_submit`/`req_complete`/`req_error`/`req_cancel`、`vec_submit`、`elem_publish`/`elem_complete`、`bytes_submit`/`bytes_complete`、`rd.*`/`wr.*` | 按 `h2d` / `d2h` 统计请求、散列表段、描述符元素与字节总量；下方 `rd.*`（H2D）与 `wr.*`（D2H）展示描述符批次、门铃、停止、水位触发及描述符环推进异常（`frontier_anomalies`）计数。 |
| `hdma/windows` | `id`、`dir`、`target`、`purpose`、`local_base`、`visible_base`、`size_bytes`、`generation`、`inflight`、`switches`、`defers` | 多芯片场景下的动态 DMA 窗口映射状态；单芯片设备无活动窗口时仅输出表头。 |
| `hdma/regs` | `channel`、`dir`、`ctrl`、`status`、`int_status`、`cycle` | 直接读取各通道硬件控制、状态、中断状态与周期寄存器。需 root 权限（`0440`），属于慢节点，仅在排查底层硬件异常时按需读取，避免高频轮询。 |

**DMA 异常综合判据：** 若 `hdma/stats` 中的 `req_error` 或 `frontier_anomalies`、`hdma/channels` 中的 `aborts` 持续增长，或 `req_submit` 远大于 `req_complete` 且 `hdma/tasks` 持续滞留，均表明 DMA 存在异常。

**其他状态与预留节点说明：**

- **`cardN/devN/axdma/{status,windows,tasks,stats}`**：仅在设备采用 `axdma` 后端时创建。当前版本下 `axdma/status` 固定输出 `backend: c2c_axdma` 与 `state: unavailable`，其余三项固定输出 `unavailable`。
- **`cardN/devN/perf/status`**：预留状态节点，当前版本固定输出 `perf=idle`。

## 7. 可写配置节点与异常转储（`sysdump`）

修改可写 proc 节点需要 root 权限。请使用 `echo ... | sudo tee <node>`，避免使用 `sudo echo ... > <node>`（重定向在普通用户 shell 中执行，会因权限不足失败）。

### 7.1 动态日志级别

| 节点 | 权限 | 作用 | 读取格式示例 |
| --- | --- | --- | --- |
| `/proc/ax_proc/pcie/host/log_level` | `0644` | 核心驱动（`ax_pcieh_core`）日志级别 | `6 info` |
| `/proc/ax_proc/pcie/host/cardN/devN/log_level` | `0644` | 传输驱动（`ax_pcieh_xfer`）日志级别 | `level=6 name=info` |

写入范围为十进制 `0..7`（`0=emerg`、`1=alert`、`2=crit`、`3=err`、`4=warn`、`5=notice`、`6=info`、`7=debug`，默认 `6`）。排查问题时可临时开启调试日志，完成后恢复为 `6`：

```bash
echo 7 | sudo tee /proc/ax_proc/pcie/host/log_level
echo 7 | sudo tee /proc/ax_proc/pcie/host/card0/dev0/log_level
```

### 7.2 心跳超时配置（`heartbeat_timeout`）

节点路径为 `/proc/ax_proc/pcie/host/cardN/devN/heartbeat_timeout`（权限 `0640`），读取返回 `enabled=<0|1> timeout_ms=<ms>`；详细统计请查看同目录的只读节点 `keepalive`。

```bash
# 查看当前配置
sudo cat /proc/ax_proc/pcie/host/card0/dev0/heartbeat_timeout

# 开启 / 关闭心跳超时检测
echo "enable 1" | sudo tee /proc/ax_proc/pcie/host/card0/dev0/heartbeat_timeout
echo "enable 0" | sudo tee /proc/ax_proc/pcie/host/card0/dev0/heartbeat_timeout

# 设置 timeout_ms（合法范围 1000..600000，也可直接写入数字）
echo "timeout 5000" | sudo tee /proc/ax_proc/pcie/host/card0/dev0/heartbeat_timeout
```

使用前请注意以下当前行为约束：

- PCIe Host 默认开启失联判定（`enabled=1`，`timeout_ms=3000`）。手动关闭（`enable 0`）时仍继续探测并统计失败，但不会因超时进入错误状态；重新开启时清零连续失败计数。
- 心跳目标周期为 1000 ms，每次最多等待一个周期。开启后连续失败达到 `ceil(timeout_ms / interval_ms)` 次时标记 `heartbeat_lost`。调度延迟会影响实际判定时间。时间同步单独按 5000 ms 周期执行。
- 最近一次成功探测的 Host 往返时间为 `ack_raw_ns - ping_raw_ns`，EP 中断到准备应答的耗时为 `ep_tx_raw_ns - ep_rx_raw_ns`（旧 EP 从线程开始处理时计时）。两端的时钟不能直接相减。
- 若设备侧明确返回运行时错误，无论是否开启超时检测，设备都会被标记为 `peer_runtime_error`。

### 7.3 异常转储配置（`sysdump/*`）

`/proc/ax_proc/pcie/host/sysdump/` 下的节点（权限均为 `0640`）用于在设备发生看门狗异常复位并重新启动时，自动将设备内存快照（header 与 data 文件）导出到主控端目录，供离线分析。导出前驱动会检查目标目录可用空间；共用同一 DMA Owner（PCIe 端点）的多个芯片同时触发时按序串行导出，若某次导出失败会清理半成品文件并继续正常启动。

| 节点 | 默认值 | 读取格式 | 写入说明 |
| --- | --- | --- | --- |
| `enable` | `1` | `0` 或 `1` | 布尔开关（如 `0`/`1`、`true`/`false`），控制是否启用异常转储。 |
| `header_source` | `0x4004078000` | 十六进制 | 设备侧转储头起始物理地址；支持十进制或 `0x` 十六进制写入。 |
| `header_size` | `16384` | 十进制（字节） | 转储头大小；支持十进制或 `0x` 十六进制，上限 `256 GiB`。 |
| `data_source` | `0x4000000000` | 十六进制 | 设备侧转储数据起始物理地址；支持十进制或 `0x` 十六进制写入。 |
| `data_size` | `17179869184`（16 GiB） | 十进制（字节） | 转储数据大小；支持十进制或 `0x` 十六进制，上限 `256 GiB`。 |
| `path` | `/tmp` | 字符串 | 主控端输出目录路径；须为以 `/` 开头的绝对路径，不能包含换行符。 |

示例：调整导出目录或临时关闭 `sysdump`：

```bash
echo /var/crash/axcl | sudo tee /proc/ax_proc/pcie/host/sysdump/path
echo 0 | sudo tee /proc/ax_proc/pcie/host/sysdump/enable
```

> **提示：** 默认 `data_size` 为 `16 GiB`，而许多 Linux 系统的 `/tmp` 挂载为内存文件系统（`tmpfs`），容量可能不足。启用 `sysdump` 时建议将 `path` 指向空间充足的磁盘目录；除非技术支持另有说明，请保持 `header_source`、`header_size`、`data_source` 与 `data_size` 为默认值。

## 8. 常见症状排查

| 症状 | 层级 | 优先查看 | 排查方向 |
| --- | --- | --- | --- |
| `lspci -nn -d 1f4b:8860` 无输出 | L1 | `lspci -tv`、`dmesg \| grep -i pcie` | 检查插卡供电、插槽接触、BIOS/UEFI 配置及链路训练日志。 |
| `devices > ready_devices` 或 `error_devices > 0` | L2 | `summary`、`devN/status`、`devN/lifecycle` | 查看 `state` 与 `first_error_reason`，定位未就绪阶段与首次错误。 |
| `link=down` | L2 | `devN/status`、`dmesg` | PCI 设备未启用或物理链路断开。 |
| `state=booting` 长时间停留 | L3 | `devN/lifecycle`、`dmesg` | 若 `fw_waiting=1`，检查固件文件是否就位；否则结合内核日志检查启动超时或固件下发失败。 |
| `slave_magic=0x0` 或停留在握手阶段 | L3 | `devN/handshake`、`devN/status` | 设备侧未正常启动、驱动版本不匹配或握手超时。 |
| `msg/rings` 中 `tx` 行 `wp > rp` 且 `rp` 不动 | L5 | `devN/msg/rings`、`devN/msg/stats` | 主控写入后设备侧未消费，检查设备侧状态及对端通信服务。 |
| `msg/rings` 中 `rx` 行 `wp > rp` 且 `rp` 不动 | L5 | `devN/msg/rings`、`devN/irq`、`devN/msg/status` | 主控侧未消费接收消息，核对接收中断向量与上层接收管道。 |
| `req_error`、`aborts` 或 `frontier_anomalies` 持续增长，或 `hdma/tasks` 长期滞留 | L6 | `hdma/stats`、`hdma/channels`、`hdma/tasks`、`hdma/regs` | 存在 DMA 传输错误或硬件通道异常，保留上述节点输出与 `dmesg` 进一步分析。 |

如需关联上层通信管道、DMA 内存块或应用会话，请继续查看 [COMM](comm.md) 与 [RT](rt.md)；完整跨驱动联合排查路径与一键采集脚本见 [驱动调试总览](index.rst)。
