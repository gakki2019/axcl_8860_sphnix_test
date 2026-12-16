# 通信测试

`axcl_comm_bench` 是运行在主控侧的 AXCL 通信测试工具，用于验证主控与设备之间的链路是否连通，并测量 AXCL Runtime 层的数据搬运带宽。

工具基于 [axclInit](../c/system_api.md#axclInit)、[axclrtSetDevice](../c/device_api.md#axclrtSetDevice)、[axclrtMalloc](../c/memory_api.md#axclrtMalloc)、[axclrtMemcpy](../c/memory_api.md#axclrtMemcpy) 等公开接口实现，测得的是应用可见的端到端带宽，而非驱动或 PCIe 裸链路带宽。

典型使用场景：

- 新板卡上电或驱动升级后，快速确认主控与设备之间的通信链路可用。
- 评估不同传输方向、不同数据块大小和并发线程数下的带宽表现。
- 对比 [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost) 与标准库 `malloc` 两种主控内存分配方式对传输性能的影响。
- 定位性能问题时，产出可归档、可比对的报告文件。

## 1. 测试项

| 测试项 | 说明 |
| --- | --- |
| `connect` | 连通性检查。依次验证会话建立、内存分配、H2D、D2H、D2D 拷贝和消息回环。 |
| `bandwidth --htod` | 主控到设备（Host to Device）单线程带宽。 |
| `bandwidth --dtoh` | 设备到主控（Device to Host）单线程带宽。 |
| `bandwidth --dtod` | 同卡跨设备 C2C 带宽；显式 `--device` 测设备内部拷贝。 |
| `bandwidth --h2h` | 主控内部（Host to Host）拷贝带宽，用作对照基线。 |
| `sweep` | 多线程并发扫描，覆盖 H2D / D2H / D2D 三个方向。 |
| `message` | 内部消息通道回环时延与带宽。 |
| `compare` | H2D→D2H 数据回环校验。对源数据和回读数据执行 `memcmp`。 |

各测试项的数据规格：

| 测试项 | 数据块大小 | 线程数 | 重复次数 |
| --- | --- | --- | --- |
| `bandwidth --htod` / `--dtoh` / `--dtod --device ID` | 1 KiB、16 KiB、64 KiB、128 KiB、1 MiB、16 MiB、64 MiB、128 MiB | 1 | 1 次预热 + 3 次计时 |
| `bandwidth --h2h` | 同上 | 1 | 1 次预热 + 10 次计时 |
| `sweep` | 1 KiB、16 KiB、64 KiB、128 KiB、1 MiB、16 MiB、64 MiB、128 MiB | 1、2、4、8 | 每组合 1 次 |
| `message` | 32 B、64 B、256 B、512 B | 1 | 1 次预热 + 1000 次回环 |
| `compare` | 1–100 KiB、100 KiB–1 MiB、1–10 MiB、10–100 MiB（数据块大小和源数据均随机） | 1 | 每档 1 次 H2D + 1 次 D2H + `memcmp` |

```{note}
`bandwidth --h2h` 走的是主控 CPU 的 `memcpy`，不经过 PCIe DMA，仅用于给出主控侧内存拷贝的参考基线。该项不包含在全自动流程中，需要显式指定，且固定输出源端和目的端分配方式的四种组合（含同种分配方式的基线），共四段表格。
```

```{note}
`message` 使用内部消息回环接口（非公开 API），单次负载小于 1 KiB，走消息通道而不是 DMA 通道，用于评估小包往返时延。设备或固件不支持时该项输出 `SKIP`。
```

## 2. 用法

```text
axcl_comm_bench [--device <id>] [--out-dir <dir>] [--config <json>]
                [--host-alloc malloc-host,glibc]
axcl_comm_bench bandwidth [htod|dtoh|dtod|--htod|--dtoh|--h2h|--dtod] [--device <id>] [--out-dir <dir>]
                [--config <json>] [--host-alloc malloc-host,glibc]
axcl_comm_bench bandwidth --dtod --src-device <id> --dst-device <id> [--out-dir <dir>]
                          [--config <json>]
axcl_comm_bench sweep    [--device <id>] [--out-dir <dir>] [--config <json>]
axcl_comm_bench connect  [--device <id>] [--out-dir <dir>] [--config <json>]
axcl_comm_bench message  [--device <id>] [--out-dir <dir>] [--config <json>]
axcl_comm_bench compare  [--device <id>] [--out-dir <dir>] [--config <json>]
                [--host-alloc malloc-host,glibc]
```

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `-d` / `--device` | bandwidth: 全部；其他: 0 | 指定逻辑设备号（受 AXCL_VISIBLE_DEVICES 影响），取值范围 [0, 可见设备数 - 1]；bandwidth 未指定设备时遍历全部可见设备，D2D 按卡分组；H2H 使用设备 0。 |
| `--src-device` / `--dst-device` | - | 仅指定一个跨设备 D2D 方向，必须同时提供。 |
| `-o`、`--out-dir` | `./axcl_comm_bench_out` | 报告输出目录，不存在时自动创建。 |
| `-c`、`--config` | 空 | 传给 [axclInit](../c/system_api.md#axclInit) 的 JSON 配置文件路径。 |
| `--host-alloc` | `malloc-host` (bandwidth); `malloc-host,glibc` (full auto / compare) | 主控内存分配方式，支持逗号分隔组合：`malloc-host` 使用 [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost)，`glibc` 使用标准库 `malloc`，`both` 表示两者都测。对全自动流程和 `bandwidth` 的 H2D / D2H 环节以及 `compare` 生效，`sweep`、`connect`、`message`、`--h2h` 和 `--dtod` 不受该参数影响。 |
| `-h`、`--help` | -- | 打印用法并退出。仅作为第一个参数时识别。 |

```{note}
`--htod`、`--dtoh`、`--h2h`、`--dtod` 是 `bandwidth` 子命令的方向选项，不能用于全自动流程；`bandwidth` 未指定方向时执行 H2D、D2H、D2D。
```

## bandwidth 默认行为

`axcl_comm_bench bandwidth` 默认按 H2D → D2H → D2D 顺序执行，不包含 H2H、sweep、message 或 compare。未指定 `--device` 时，H2D/D2H 逐设备串行覆盖所有可见设备，D2D 测各卡内全部有向设备对。指定 `--device N` 时，H2D/D2H 仅测该设备，D2D 测该设备内部拷贝。

~~~bash
axcl_comm_bench bandwidth
axcl_comm_bench bandwidth htod
axcl_comm_bench bandwidth dtoh
axcl_comm_bench bandwidth dtod
axcl_comm_bench bandwidth --device 0
axcl_comm_bench bandwidth htod --host-alloc both
~~~

`htod/dtoh/dtod` 与原来的 `--htod/--dtoh/--dtod` 等价，也可组合。bandwidth 的 Host 内存默认只测 `axclrtMallocHost`，可通过 `--host-alloc glibc` 或 `both` 切换。每个设备的结果记录卡号和源/目的设备 ID，未知卡号显示 unknown，不阻止 H2D/D2H 测试。八档数据量不变。直接执行 `axcl_comm_bench` 的全自动流程保持不变。

## 跨设备 D2D（C2C）

仅 `bandwidth --dtod` 在未提供设备参数时，按 `AXCL_DEVICE_ATTR_CARD_ID` 将所有可见设备分组，每卡串行测量全部 `N × (N − 1)` 个有向组合，不包含自身或跨卡组合。设备 ID 可以不连续；每卡 8 个设备时测 56 个方向。无子命令的全自动流程和 `sweep` 仍执行原来的单设备测试。

~~~bash
# 所有卡内的全部有向设备对。
axcl_comm_bench bandwidth --dtod

# 单个同卡方向；两个参数必须同时提供，不能与 --device 或其他方向选项混用。
axcl_comm_bench bandwidth --dtod --src-device 0 --dst-device 1

# 保留原来的单设备内部拷贝。
axcl_comm_bench bandwidth --dtod --device 0
~~~

源、目的设备必须不同；指定跨卡或越界设备返回 `2`，测试前退出。卡归属未知的设备在自动模式记为 `SKIP_UNSUPPORTED`，拓扑查询失败记为 `FAIL`；其余已知卡继续测试。仅一个可见设备的卡和不支持 C2C 的设备对记为 `SKIP_UNSUPPORTED`。

跨设备 D2D 使用八档：1/16/64/128 KiB、1/16/64/128 MiB。每个设备对两端各分配 128 MiB Device 缓冲区，并在 Host 分配两块 128 MiB 校验缓冲区，所有档位复用；分配失败时该设备对各档记录 `FAIL`，其他设备对继续执行，不静默缩小数据量。

当前 Context 固定在源设备，调用现有访问控制和同步 `axclrtMemcpy` 接口，经 C2C 拷贝，不通过 Host 中转。每档预热后自适应确定重复次数，以每轮约 200 ms 为目标，每轮上限 100000 次，正式测 3 轮。只计同步拷贝调用时间，带宽为总拷贝字节数除以总耗时，延迟为平均单次调用时间；分配、初始化、校准和回读校验不计入。

每档计时后回读目的设备并执行 `memcmp`；校验失败记录 `FAIL`，不输出有效带宽。单设备内部测试保留原来的计时方式，不新增校验。新增功能仅依赖现有 runtime API，不要求修改 runtime、worker 或通信阈值。

CSV 在原有列末尾追加 `card_id,src_device,dst_device,path,repeats,verification`。`path=c2c` 表示跨设备测试，`intra_device` 表示单设备内部带宽测试；`repeats` 为跨设备正式测量三轮的总拷贝次数，校准次数不计入。控制台、`report.log`、`report.md` 按卡和数据量输出矩阵：自身为 `—`，未选中的反向组合为 `NOT_TESTED`，失败和跳过显示 `FAIL` / `SKIP`。

## 3. 典型用法

不带子命令时执行全自动流程，依次运行 `connect`、H2D、D2H、D2D、`sweep`、`message`。`bandwidth --h2h` 和 `compare` 不在其中，需要时请显式执行。

```bash
axcl_comm_bench --device 0
```

单项运行：

```bash
# 仅做连通性检查
axcl_comm_bench connect --device 0

# 只测主控到设备方向，且只用 axclrtMallocHost 分配主控内存
axcl_comm_bench bandwidth --htod --device 0 --host-alloc malloc-host

# 主控内部拷贝基线
axcl_comm_bench bandwidth --h2h --device 0

# 多线程并发扫描，报告输出到指定目录
axcl_comm_bench sweep --device 0 --out-dir /tmp/bench-sweep

# 小包消息回环
axcl_comm_bench message --device 0

# H2D→D2H 数据回环校验
axcl_comm_bench compare --device 0
```

## 4. 输出说明

工具在控制台实时输出结果，结束后在 `--out-dir` 下生成三个文件：

| 文件 | 内容 |
| --- | --- |
| `report.log` | 控制台输出的原文，便于直接查看。 |
| `report.md` | Markdown 汇总结果，包含设备、拓扑、计时和校验字段，以及按卡分组的 D2D 矩阵。 |
| `report.csv` | 逐行结构化数据，便于脚本处理和多次结果比对。 |

`report.csv` 的列定义：

```text
device,mode,direction,host_alloc,src_alloc,dst_alloc,size_bytes,size_label,threads,mean_MBps,latency_us,status,note,card_id,src_device,dst_device,path,repeats,verification
```

其中 `src_alloc` 和 `dst_alloc` 标识源端和目的端的内存来源：`malloc_host` 为 [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost) 分配的主控内存，`glibc_malloc` 为标准库 `malloc` 分配的主控内存，`device` 为设备内存。据此可区分同一方向下不同分配方式的结果。

### 4.1. 连通性检查输出

```text
AXCL Connectivity, device 0
AXCL runtime  (no bandwidth)  threads=1

  Check                      Status
  session                      PASS
  malloc                       PASS
  memcpy H2D                   PASS
  memcpy D2H                   PASS
  memcpy D2D                   PASS
  msg loopback                 PASS

  overall: PASS
```

`overall` 仅由内存分配以及 H2D、D2H 拷贝的结果决定。D2D 和消息回环的结果仅供参考，不影响 `overall`；不支持时显示 `SKIP`。

### 4.2. 带宽测试输出

bandwidth 默认按设备、方向输出一张 axclrtMallocHost 结果表；指定 --host-alloc both 后增加标准库 malloc 对照表。

```text
Host to Device Bandwidth, device 0
AXCL axclrtMemcpy  HOST_TO_DEVICE   threads=1  host_alloc=axclrtMallocHost

  Transfer Size          Bandwidth (MB/s)
  1.00 KiB                            xxx
  16.00 KiB                           xxx
  64.00 KiB                           xxx
  128.00 KiB                          xxx
  1.00 MiB                            xxx
  16.00 MiB                           xxx
  64.00 MiB                           xxx
  128.00 MiB                          xxx

  peak: xxx MB/s at 128.00 MiB  host_alloc=axclrtMallocHost
```

### 4.3. 并发扫描输出

```text
Concurrent Sweep, device 0
AXCL axclrtMemcpy  H2D/D2H/D2D   threads={1,2,4,8}  host_alloc=axclrtMallocHost

  Transfer Size    Threads     H2D (MB/s)     D2H (MB/s)     D2D (MB/s)
  1.00 KiB               1            xxx            xxx            xxx
  ...

  peak H2D: xxx MB/s at 128.00 MiB threads=8
  peak D2H: xxx MB/s at 128.00 MiB threads=8
  peak D2D: xxx MB/s
```

对每个数据量档位，`sweep` 将数据量按线程数均分，各线程同时发起传输，统计到最后一个线程完成为止的耗时，因此结果反映的是并发聚合带宽。

```{note}
`sweep` 总是依次按 `axclrtMallocHost` 和标准库 `malloc` 两种主控内存分配方式各输出一段表格，不受 `--host-alloc` 控制。D2D 不涉及主控内存，仅在第一段实测，第二段直接复用该结果。
```

### 4.4. 消息回环输出

```text
AXCL Message Loopback (internal, not public API), device 0
AXCL internal msg loopback  threads=1  count=1000

  Transfer Size          Latency (us)     Bandwidth (MB/s)
  32 B                            xxx                  xxx
  64 B                            xxx                  xxx
  256 B                           xxx                  xxx
  512 B                           xxx                  xxx

  peak: xxx MB/s at 512 B
```

`Latency (us)` 为 1000 次回环的平均单次往返时延。

### 4.5. 数据校验输出

```text
Data Compare Loopback, device 0
AXCL axclrtMemcpy  H2D -> D2H -> memcmp   random_sizes  host_alloc=axclrtMallocHost

  Transfer Size          Compare
  23616 B                         PASS
  216751 B                        PASS
  5856875 B                       PASS
  15986800 B                      PASS

  overall: PASS
```

每档随机生成长度和源数据，依次执行 H2D、D2H 拷贝并与源数据逐字节比对；使用默认 `--host-alloc` 时，分别按 `axclrtMallocHost` 和标准库 `malloc` 各输出一张表。

## 5. 状态与返回值

每行结果带有状态标识：

| 状态 | 含义 |
| --- | --- |
| `PASS` | 该项执行成功，带宽或时延数据有效。 |
| `FAIL` | 该项执行失败，如有相关信息，`note` 列会记录失败阶段和错误码。 |
| `SKIP_UNSUPPORTED` | 当前设备或固件不支持该能力，控制台显示为 `SKIP`。 |

```{note}
`SKIP` 表示未测试，不等于 0 MB/s。比对报告时应把 `SKIP` 与 `FAIL`、低带宽区分开。
```

进程返回值：`0` 表示所有执行的测试项均未失败；`1` 表示存在失败的测试项，或初始化、设备选择失败；`2` 表示命令行参数错误。`connect` 中仅内存分配以及 H2D、D2H 拷贝计入失败。

## 6. 注意事项

- 带宽单位为 MB/s，按 1 MB = 10^6 字节换算，与报告中的 `MiB` 数据块标签不是同一进制。
- 工具在运行期间会临时调低内核控制台日志级别（写入 `/proc/sys/kernel/printk`），避免内核打印干扰计时，运行结束时恢复原值。无权限时跳过该操作，不影响测试。如果工具被中断（例如按下 `Ctrl+C`），原值不会恢复，必要时请检查 `/proc/sys/kernel/printk` 并手动恢复。
- 除未指定设备的 `bandwidth` 自动遍历所有可见设备（D2D 按卡分组）外，单次运行只针对一个设备；多卡场景需要按 `--device` 分别执行，并用 `--out-dir` 区分报告目录。
- 128 MiB 档位需要在主控和设备侧各分配 128 MiB 内存；D2D 需要源和目的两块缓冲区，因此设备侧需要 256 MiB。compare 最高需要约 200 MiB 主控内存和 100 MiB 设备内存；H2H 需要 256 MiB 主控内存。跨设备 D2D 在两端设备各使用 128 MiB，并使用 256 MiB 主控内存进行校验。运行前请确认主控内存与设备 CMM 余量充足，设备 CMM 可用 [axcl-smi](smi.md) 查看。
- 测试过程中设备上不宜运行其他高负载业务，否则带宽数据不具备可比性。
