# AXSHMEM

面向同一可达 C2C 域内多进程负载的对称堆与单边 RMA（PGAS）通信库。

AXSHMEM V2.5 的 Put/Get、2D 和批量 RMA 全部使用 NeuLink DMA。本地 cached 缓冲通过 NeuLink 描述符设置读源或写目的端的一致性。建链建立 DDR 映射后，会复核整批窗口的芯片、目标物理地址和完整堆跨度。域内微码可使用经验证的动态窗口地址；公开导出远端设备地址要求固定映射。AX8860 的 Host SDK 支持将对称缓冲区用于普通 Engine IO。

C2C 窗口由底层驱动管理。驱动报告窗口资源不足，或者 AXSHMEM 在建链时无法复核全部对端映射，操作返回 `AXCL_ERR_SHMEM_WINDOW_EXHAUSTED`。驱动仍可重配动态窗口，运行期间的映射稳定性取决于底层。

窗口被驱逐或无法验证时建链返回 `AXCL_ERR_SHMEM_WINDOW_EXHAUSTED`。远端不可达返回 `AXCL_ERR_SHMEM_PEER_UNREACHABLE`，越界或超过 NeuLink 地址范围返回 `AXCL_ERR_SHMEM_OUT_OF_BOUNDS`。数据面不回退到 C2C DMA（CE）。

初始化完成后，同一进程内的多个 Host 线程（包括未绑定当前 Context 的线程）均可并发访问本进程的 PE，并在返回后保持调用线程原有的 Context 绑定；初始化 Context 本身须保持有效直至 [axShmemFinalize](#axShmemFinalize) 或 [axShmemAbort](#axShmemAbort) 返回。建域、集体分配与释放、本地信号控制与退出使用内部控制流。无后缀的 RMA 与同步接口在初始化 Context 的默认流上执行并阻塞 Host 等待 Device Worker 返回执行结果；`*OnStream` 变体在 Host 发送异步请求及同流事件标记后返回，传 `NULL` 选用同一默认流，显式流必须属于初始化 Context。采用 AXCL 标准的流与域错误归属模型：源流上的 Worker 入队错误、Runtime 执行或粘性跳过错误（含先前非 SHMEM Runtime 粘性错误导致后续 `PutOnStream` 被跳过）由源流 [流同步](stream_api.md#axclrtSynchronizeStream) 归属并报告；已执行的 SHMEM 业务错误由 Worker 锁存并可通过 [axShmemGetAsyncError](#axShmemGetAsyncError) 或阻塞式 `Quiet`/`BarrierAll`/`Finalize` 观测；Host `axShmemQuiet` 不承诺重放另一条流上独立的（或已消费的）Runtime 错误；跨流顺序通过 [事件记录](event_api.md#axclrtRecordEvent) 和 [跨流等待](event_api.md#axclrtStreamWaitEvent) 建立。

**说明**

- 请使用同一发布版本的 AXCL Host 库、Device Worker 与 MSP `libax_shmem.so`。Host API 与协议允许 1–32 个 PE。每个 PE 占用独立进程和物理设备，所有设备须位于同一 Linux Host、属于同一两两可达的 C2C 域，并具有域内唯一的 chip ID。独立板卡若复用 chip ID，无法加入同一域。当前 AX8860 Linux 驱动的静态拓扑上限为 8 芯，实际建域还取决于 C2C 路由和窗口资源。本次实板覆盖 4 PE，32 PE 仅经过软件验证。
- [axShmemMalloc](#axShmemMalloc)、[axShmemCalloc](#axShmemCalloc) 和 [axShmemAlign](#axShmemAlign) 返回的对称指针是 AXCL 管理的设备内存地址（`devPtr`）。Host 侧不得直接解引用；如需 Native / UserWorker 互操作，请通过 [axShmemPtr](#axShmemPtr) 获取设备侧窗口物理地址，或将 `devPtr` 直接传入 AXSHMEM / AXCL Runtime 接口。
- 在当前 AX8860 硬件版本上，硬件信号操作支持 [AX_SHMEM_SIGNAL_SET](reference/enum.md#AX_SHMEM_SIGNAL_SET) 搭配 [AX_SHMEM_CMP_GE](reference/enum.md#AX_SHMEM_CMP_GE)。
- AXSHMEM SDK 仅安装 `axshmem.h`，应用包含 `<axshmem.h>` 并调用 `axShmem*` 接口。
- 线程安全：同 PE 上的控制面与集体调用在内部串行化；数据面调用支持多线程并发提交，并与 [axShmemFinalize](#axShmemFinalize) 安全协调不死锁。

## 同步接口的完成语义

| 调用 | 等待范围 | Host 成功返回时 |
|---|---|---|
| `axShmemQuiet()` | 本 PE 在所有流上此前提交的 RMA 与信号更新 | 已实际执行的操作已完成，结果对目标 PE 可见。源流同步用于检查 Worker 拒绝入队或跳过执行的请求。 |
| `axShmemQuietOnStream(s)` | 仅 `s` 上此前提交的 SHMEM 任务（跨流保序须显式建立流依赖） | 单流门控（`QUIET_STREAM`）已提交到 `s`；`s` 不要求重复报告其他流的 Runtime 错误 |
| `axShmemFence(pe)` / `axShmemFenceOnStream(pe, s)` | 本 PE 各流上此前发往目标 `pe` 的生产者任务 | 阻塞版已完成；OnStream 版已提交到 `s` |
| `axShmemBarrierAll()` | 各参与 PE 先汇合本 PE 各流的此前 RMA，再执行全域硬件屏障 | 所有 PE 已到达，屏障已完成 |
| `axShmemBarrierAllOnStream(s)` | 同一 PE 级汇合与全域硬件屏障，在本 PE 的 `s` 上排队 | 屏障已提交；`s` 上的后续任务须等全体 PE 到达 |

域内每轮集体操作与屏障需要所有 PE 以相同顺序参与。

## 1. 目录

- [axShmemAbort](#axShmemAbort)：非集体异常中止：关闭提交入口并将当前 PE 隔离（quarantine）。
- [axShmemAlign](#axShmemAlign)：按指定 2 的幂对齐值集体分配对称内存。
- [axShmemBarrierAll](#axShmemBarrierAll)：阻塞等待本 PE 先前 RMA 完成并等待域中全部 PE 到达硬件屏障。
- [axShmemBarrierAllOnStream](#axShmemBarrierAllOnStream)：在指定流上异步提交 PE 级汇合与全域硬件屏障。
- [axShmemCalloc](#axShmemCalloc)：集体分配并清零对称内存。
- [axShmemFence](#axShmemFence)：阻塞保序本 PE 此前发往目标 `pe` 的操作。
- [axShmemFenceOnStream](#axShmemFenceOnStream)：在指定流上异步提交发往目标 `pe` 的保序栅栏。
- [axShmemFinalize](#axShmemFinalize)：集体退出：排空在途任务、解除对端映射、清理剩余分配并销毁对称堆。
- [axShmemFree](#axShmemFree)：集体释放对称内存。
- [axShmemGet](#axShmemGet)：阻塞式单边 Get，将目标 PE 对称堆中的数据读取到本地 Device 内存。
- [axShmemGet2D](#axShmemGet2D)：阻塞式 2D 跨步单边 Get，从目标 PE 对称堆读取矩形数据。
- [axShmemGet2DOnStream](#axShmemGet2DOnStream)：在指定流上异步提交 2D 跨步单边 Get。
- [axShmemGetAsyncError](#axShmemGetAsyncError)：读取并消费当前 PE 的待处理异步错误。
- [axShmemGetDevice](#axShmemGetDevice)：查询当前 PE 初始化时捕获的逻辑设备 ID。
- [axShmemGetErrorString](#axShmemGetErrorString)：返回 AXSHMEM（或任意 AXCL）错误码的可读描述字符串。
- [axShmemGetHeapInfo](#axShmemGetHeapInfo)：查询当前域的对称内存堆和硬件信号堆使用快照。
- [axShmemGetOnStream](#axShmemGetOnStream)：在指定流上异步提交单边 Get。
- [axShmemGetPartnerPe](#axShmemGetPartnerPe)：查询 PREV 或 NEXT 方向上的单跳 C2C 邻居 PE。
- [axShmemGetUniqueId](#axShmemGetUniqueId)：在 PE 0 上生成 128 字节建链 UniqueId，供带外分发。
- [axShmemGetVersion](#axShmemGetVersion)：返回 AXSHMEM 运行时库的构建版本号。
- [axShmemInitWithAttr](#axShmemInitWithAttr)：使用调用线程当前绑定的设备与 Context 集体创建并连接本 PE。
- [axShmemMalloc](#axShmemMalloc)：从域的对称 DDR 堆集体分配对称内存。
- [axShmemMyPe](#axShmemMyPe)：查询当前 PE 的域内编号。
- [axShmemNPes](#axShmemNPes)：查询当前域的 PE 总数。
- [axShmemPeAccessible](#axShmemPeAccessible)：查询目标 `pe` 是否经由 C2C（单跳或硬件多跳）可达且已映射。
- [axShmemPeerAlive](#axShmemPeerAlive)：基于 Host 控制面存活检查查询目标 `pe` 是否存活。
- [axShmemPtr](#axShmemPtr)：将目标 `pe` 的对称 `devPtr` 翻译为 C2C 窗口物理地址元数据。
- [axShmemPut](#axShmemPut)：阻塞式单边 Put，将本地 Device 内存写入目标 PE 的对称堆。
- [axShmemPut2D](#axShmemPut2D)：阻塞式 2D 跨步单边 Put，写入目标 PE 的对称堆。
- [axShmemPut2DOnStream](#axShmemPut2DOnStream)：在指定流上异步提交 2D 跨步单边 Put。
- [axShmemPutBatch](#axShmemPutBatch)：阻塞执行 1 到 256 笔单边 Put / PutSignal 批量操作。
- [axShmemPutBatchOnStream](#axShmemPutBatchOnStream)：在指定流上异步提交 1 到 256 笔单边 Put / PutSignal 批量操作。
- [axShmemPutOnStream](#axShmemPutOnStream)：在指定流上异步提交单边 Put。
- [axShmemPutSignal](#axShmemPutSignal)：阻塞式融合单边 Put 并更新目标 `pe` 的硬件信号。
- [axShmemPutSignalOnStream](#axShmemPutSignalOnStream)：在指定流上异步提交融合单边 Put 并更新硬件信号。
- [axShmemQueryDeviceCaps](#axShmemQueryDeviceCaps)：在创建对称堆之前查询单个设备的 SHMEM 硬件能力。
- [axShmemQuiet](#axShmemQuiet)：阻塞等待本 PE 各流此前提交的所有 RMA 与信号更新完成。
- [axShmemQuietOnStream](#axShmemQuietOnStream)：在指定流上异步提交仅覆盖该流的 Quiet 门控。
- [axShmemSetAttrUniqueIdArgs](#axShmemSetAttrUniqueIdArgs)：按 rank、world size 和 UniqueId 完整初始化 `axShmemInitAttr`。
- [axShmemSignalAlloc](#axShmemSignalAlloc)：集体分配一组连续的 16 位 NeuLink 硬件信号槽。
- [axShmemSignalClearLocal](#axShmemSignalClearLocal)：Host 控制面将本地硬件信号槽清零。
- [axShmemSignalFree](#axShmemSignalFree)：集体释放一组硬件信号槽。
- [axShmemSignalInitLocal](#axShmemSignalInitLocal)：Host 控制面写入本地硬件信号槽（初始化 / 诊断）。
- [axShmemSignalPtr](#axShmemSignalPtr)：查询已分配信号槽在目标 PE 的物理地址、C2C 地址和硬件槽号。
- [axShmemSignalReadLocal](#axShmemSignalReadLocal)：Host 控制面回读本地硬件信号槽（诊断）。
- [axShmemSignalUpdate](#axShmemSignalUpdate)：阻塞式向目标 `pe` 写入硬件信号更新。
- [axShmemSignalUpdateOnStream](#axShmemSignalUpdateOnStream)：在指定流上异步提交硬件信号更新到目标 `pe`。
- [axShmemSignalWait](#axShmemSignalWait)：阻塞等待本地硬件信号槽满足比较条件。
- [axShmemSignalWaitBatch](#axShmemSignalWaitBatch)：阻塞等待同一信号组中的 1 到 64 个槽位全部满足比较条件。
- [axShmemSignalWaitBatchOnStream](#axShmemSignalWaitBatchOnStream)：在指定流上异步提交 1 到 64 个本地硬件信号槽批量等待。
- [axShmemSignalWaitOnStream](#axShmemSignalWaitOnStream)：在指定流上异步提交无期限本地硬件信号等待。
- [axShmemSignalWaitTimeout](#axShmemSignalWaitTimeout)：带设备侧超时的阻塞式本地硬件信号等待。
- [axShmemSignalWaitTimeoutOnStream](#axShmemSignalWaitTimeoutOnStream)：在指定流上异步提交带设备侧超时的本地硬件信号等待。

<br>

## 2. API

<a id="axShmemAbort"></a>

### 2.1. axShmemAbort

非集体异常中止：关闭提交入口并将当前 PE 隔离（quarantine），不等待其他 PE。

#### 2.1.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemAbort(void);
```

#### 2.1.2. 参数

无。

#### 2.1.3. 返回值

- `AXCL_SUCC`：已关闭提交并隔离当前 PE。
- 其他错误：失败（例如未初始化，或 [axShmemFinalize](#axShmemFinalize) 正在执行时返回忙错误）。

#### 2.1.4. 说明

- 用于不可恢复的异常退出路径。无法确认安全释放的设备侧堆与映射资源将保留至设备恢复，当前进程在隔离状态下不能再接受新的提交或重新初始化。

<br>

<a id="axShmemAlign"></a>

### 2.2. axShmemAlign

按指定 2 的幂对齐值集体分配对称内存。

#### 2.2.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemAlign(void **symPtr, size_t alignment, size_t size);
```

#### 2.2.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| symPtr | out | 接收设备内存基地址（`devPtr`）。失败或 `size == 0` 时置为 NULL。 |
| alignment | in | 对齐字节数，取 32 至 2³¹（含）之间的 2 的幂，同时约束返回的设备内存地址与设备物理地址。 |
| size | in | 分配字节数。传 0 时本地直接成功并返回 NULL，不发起跨 PE 通信。 |

#### 2.2.3. 返回值

- `AXCL_SUCC`：对齐的对称内存块已分配（或 `size == 0` 时返回 NULL）。
- `AXCL_ERR_SHMEM_UNSUPPORT`：各 PE 的设备内存堆基址（`devPtr` 基址）和物理堆基址无法使用一个共同对齐偏移。
- 其他错误：失败。

#### 2.2.4. 说明

- 非零分配要求所有 PE 按相同顺序调用，并传入相同的 `alignment` 和 `size`。成功时，返回的设备内存地址和对应的设备物理地址都满足指定对齐。集体在先前 SHMEM 任务排空并经全员确认后完成，可在关闭硬件信号堆时使用。
- 设备内存地址按本进程设备分区内最低地址的可用区间分配。对于大于 128 字节的对齐 `A`，每个 PE 的设备内存堆基址（`devPtr` 基址）和物理堆基址对 `A` 取模都必须得到同一余数。例如，某个 PE 的物理堆基址能被 4096 整除，而此前的普通 Runtime 分配使其设备内存堆基址除以 4096 余 128，则共同偏移无法同时对齐这两个地址。
- 遇到上述余数不兼容，所有 PE 均返回 `AXCL_ERR_SHMEM_UNSUPPORT`、输出 NULL，本次请求不消耗对称堆空间。若业务允许 128 字节对齐，各 PE 可共同改用 [axShmemMalloc](#axShmemMalloc) 或 [axShmemCalloc](#axShmemCalloc)。若算法必须满足更高对齐，应向上层返回此次错误。

<br>

<a id="axShmemBarrierAll"></a>

### 2.3. axShmemBarrierAll

先汇合本 PE 各流此前提交的 RMA，再阻塞调用线程直至域中全部 PE 到达硬件屏障。

#### 2.3.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemBarrierAll(void);
```

#### 2.3.2. 参数

无。

#### 2.3.3. 返回值

- `AXCL_SUCC`：全部 PE 已到达且本轮屏障完成。
- 其他错误：失败。

#### 2.3.4. 说明

- 使用内部保留硬件信号槽，不消耗用户 `symmetricSigCount` 配额。若初始化时设置了 [AX_SHMEM_INIT_FLAG_DISABLE_SIGNALHEAP](reference/enum.md#AX_SHMEM_INIT_FLAG_DISABLE_SIGNALHEAP)，返回不支持错误且不污染域状态。
- 返回前还会检查 Worker 记录的 SHMEM 粘性执行错误并直接报告。

<br>

<a id="axShmemBarrierAllOnStream"></a>

### 2.4. axShmemBarrierAllOnStream

在指定流上异步提交 PE 级汇合与全域硬件屏障。

#### 2.4.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemBarrierAllOnStream(axclrtStream stream);
```

#### 2.4.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| stream | in | 属于初始化 Context 的流；传 `NULL` 选用初始化 Context 默认流。 |

#### 2.4.3. 返回值

- `AXCL_SUCC`：Host 已发送流 `stream` 的屏障请求。
- 其他错误：失败。

#### 2.4.4. 说明

- 在 `stream` 上先等待本 PE 所有已跟踪流上的先前生产者任务，再执行全 PE 硬件屏障。需要启用硬件信号堆。

<br>

<a id="axShmemCalloc"></a>

### 2.5. axShmemCalloc

集体分配并清零对称内存。

#### 2.5.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemCalloc(void **symPtr, size_t count, size_t elemSize);
```

#### 2.5.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| symPtr | out | 接收设备内存基地址（`devPtr`）。非零分配成功时，设备内存基地址和设备物理地址均按 128 字节对齐。失败或任一因子为 0 时置为 NULL。 |
| count | in | 元素个数。 |
| elemSize | in | 单个元素字节数。 |

#### 2.5.3. 返回值

- `AXCL_SUCC`：对称内存块已分配并完成全员清零（或总大小为 0 时返回 NULL）。
- 其他错误：失败（`count * elemSize` 乘法溢出返回越界错误）。

#### 2.5.4. 说明

- 所有 PE 必须以相同的 `count` 和 `elemSize` 按相同顺序调用。集体在全部 PE 完成清零后返回；清零明确失败时全员回滚，清零结果不确定时域进入隔离状态。不依赖硬件信号堆。

<br>

<a id="axShmemFence"></a>

### 2.6. axShmemFence

阻塞保序本 PE 此前发往目标 `pe` 的操作。

#### 2.6.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemFence(int32_t pe);
```

#### 2.6.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| pe | in | 目标 PE 编号，范围 `[0, nPes - 1]`。 |

#### 2.6.3. 返回值

- `AXCL_SUCC`：保序栅栏已完成。
- 其他错误：失败。

#### 2.6.4. 说明

- 覆盖本 PE 在所有流上此前发往目标 `pe` 的生产者任务，在初始化 Context 默认流上执行并阻塞等待完成。

<br>

<a id="axShmemFenceOnStream"></a>

### 2.7. axShmemFenceOnStream

在指定流上异步提交发往目标 `pe` 的保序栅栏。

#### 2.7.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemFenceOnStream(int32_t pe, axclrtStream stream);
```

#### 2.7.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| pe | in | 目标 PE 编号，范围 `[0, nPes - 1]`。 |
| stream | in | 属于初始化 Context 的流；传 `NULL` 选用初始化 Context 默认流。 |

#### 2.7.3. 返回值

- `AXCL_SUCC`：Host 已发送流 `stream` 的栅栏请求。
- 其他错误：失败。

#### 2.7.4. 说明

- 在 `stream` 上先等待本 PE 其他流此前发往目标 `pe` 的生产者任务，再排队保序栅栏。

<br>

<a id="axShmemFinalize"></a>

### 2.8. axShmemFinalize

集体退出：排空在途 SHMEM 任务、解除对端映射、清理剩余分配并销毁对称堆。

#### 2.8.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemFinalize(void);
```

#### 2.8.2. 参数

无。

#### 2.8.3. 返回值

- `AXCL_SUCC`：所有 PE 已完成排空、断连和资源销毁，本进程 PE 槽位已释放。
- 其他错误：失败。

#### 2.8.4. 说明

- 每个 PE 参与一次。退出期间自动释放尚未手动释放的对称内存与信号组；排空预算受 `AXSHMEM_FINALIZE_TIMEOUT_MS`（默认 30 秒，上限 600 秒）控制。
- 若任一阶段无法确认完成，后续阶段停止，未确认资源被保留且域进入隔离状态。成功返回后本进程可重新调用 [axShmemInitWithAttr](#axShmemInitWithAttr)。

<br>

<a id="axShmemFree"></a>

### 2.9. axShmemFree

集体释放对称内存。

#### 2.9.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemFree(void *symPtr);
```

#### 2.9.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| symPtr | in | 由 [axShmemMalloc](#axShmemMalloc)、[axShmemCalloc](#axShmemCalloc) 或 [axShmemAlign](#axShmemAlign) 返回的设备内存基地址。传 `NULL` 直接成功且不发起跨 PE 通信。 |

#### 2.9.3. 返回值

- `AXCL_SUCC`：对称内存块已集体释放（或 `symPtr == NULL`）。
- 其他错误：失败。

#### 2.9.4. 说明

- 非空释放会先校验指针及活跃分配代际，排空本 PE 先前 SHMEM 任务并在全员达成 Host 共识后才回收内存，防止复用时产生陈旧写入覆盖。调用前应停止向该内存块提交新的数据面任务。不依赖硬件信号堆。

<br>

<a id="axShmemGet"></a>

### 2.10. axShmemGet

阻塞式单边 Get，将目标 PE 对称堆中的数据读取到本地 Device 内存。

#### 2.10.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemGet(void *localDst, const void *remoteSrc, size_t nbytes, int32_t pe);
```

#### 2.10.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| localDst | in | 本地 Device `devPtr`（对称内存或普通 [axclrtMalloc](memory_api.md#axclrtMalloc) / [axclrtMallocCached](memory_api.md#axclrtMallocCached) 缓冲区）。 |
| remoteSrc | in | 本 PE 的对称 `devPtr`，用于定位目标 `pe` 上的源偏移。 |
| nbytes | in | 传输字节数（传 0 为空操作）。 |
| pe | in | 目标 PE 编号，范围 `[0, nPes - 1]`（允许等于 `myPe`）。 |

#### 2.10.3. 返回值

- `AXCL_SUCC`：传输已完成，`localDst` 数据已就绪。
- 其他错误：提交或设备执行失败。

<br>

<a id="axShmemGet2D"></a>

### 2.11. axShmemGet2D

阻塞式 2D 跨步单边 Get，从目标 PE 对称堆读取矩形数据到本地 Device 内存。

#### 2.11.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemGet2D(void *localDst, size_t dstPitch, const void *remoteSrc, size_t srcPitch, size_t widthBytes, size_t height, int32_t pe);
```

#### 2.11.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| localDst | in | 本地目的矩形起始 `devPtr`。 |
| dstPitch | in | 目的行跨距（字节，须 `>= widthBytes`）。 |
| remoteSrc | in | 本 PE 对称 `devPtr`，定位目标 `pe` 上的源矩形起点。 |
| srcPitch | in | 源行跨距（字节，须 `>= widthBytes`）。 |
| widthBytes | in | 每行有效传输字节数（面积为 0 时校验已传入端点且不提交任务）。 |
| height | in | 行数（传 0 立即作为空操作返回）。 |
| pe | in | 目标 PE 编号，范围 `[0, nPes - 1]`。 |

#### 2.11.3. 返回值

- `AXCL_SUCC`：传输已完成，`localDst` 数据已就绪。
- 其他错误：提交或设备执行失败。

#### 2.11.4. 说明

- 完整的跨步地址区间必须位于各自所属分配块边界之内，行间填充字节保持不变。

<br>

<a id="axShmemGet2DOnStream"></a>

### 2.12. axShmemGet2DOnStream

在指定流上异步提交 2D 跨步单边 Get。

#### 2.12.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemGet2DOnStream(void *localDst, size_t dstPitch, const void *remoteSrc, size_t srcPitch, size_t widthBytes, size_t height, int32_t pe, axclrtStream stream);
```

#### 2.12.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| localDst | in | 本地目的矩形起始 `devPtr`。 |
| dstPitch | in | 目的行跨距（字节，须 `>= widthBytes`）。 |
| remoteSrc | in | 本 PE 对称 `devPtr`，定位目标 `pe` 上的源矩形起点。 |
| srcPitch | in | 源行跨距（字节，须 `>= widthBytes`）。 |
| widthBytes | in | 每行有效传输字节数。 |
| height | in | 行数。 |
| pe | in | 目标 PE 编号，范围 `[0, nPes - 1]`。 |
| stream | in | 属于初始化 Context 的流；传 `NULL` 选用初始化 Context 默认流。 |

#### 2.12.3. 返回值

- `AXCL_SUCC`：请求已提交至 `stream`。
- 其他错误：失败。

<br>

<a id="axShmemGetAsyncError"></a>

### 2.13. axShmemGetAsyncError

读取并消费当前 PE 的待处理异步错误。

#### 2.13.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemGetAsyncError(axclError *err);
```

#### 2.13.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| err | out | 接收异步错误码：无待处理错误时写入 `AXCL_SUCC`，否则写入具体 Host 位置错误码（如 `AXCL_ERR_SHMEM_TIMEOUT`、`AXCL_ERR_SHMEM_PEER_DEAD`）。 |

#### 2.13.3. 返回值

- `AXCL_SUCC`：查询成功（需检查 `*err` 确认是否存在异步错误）。
- 其他错误：查询本身失败（例如参数无效、未初始化或 Host 存活探针超时）。

#### 2.13.4. 说明

- 语义对应 [axCclCommGetAsyncError](axccl_api.md#axCclCommGetAsyncError)：依次检查 Host 存活、进程锁存错误、提交错误与已执行 SHMEM 业务在 Device Worker 上锁存的粘性执行错误（不承诺重放未进入 SHMEM 业务处理的独立 Runtime 流错误，该类错误归属对应源流的 `axclrtSynchronizeStream`）。通过本接口读到 Worker 粘性错误后会关闭当前域的后续提交；Host 存活探针超时直接返回超时错误而不破坏 rendezvous 连接。

<br>

<a id="axShmemGetDevice"></a>

### 2.14. axShmemGetDevice

查询当前 PE 初始化时捕获的逻辑设备 ID。

#### 2.14.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemGetDevice(int32_t *deviceId);
```

#### 2.14.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| deviceId | out | 接收初始化时捕获的逻辑设备 ID。 |

#### 2.14.3. 返回值

- `AXCL_SUCC`：查询成功。
- 其他错误：失败。

<br>

<a id="axShmemGetErrorString"></a>

### 2.15. axShmemGetErrorString

返回 AXSHMEM（或任意 AXCL）错误码的可读描述字符串。

#### 2.15.1. 函数

```c
AX_SHMEM_EXPORT const char *axShmemGetErrorString(axclError error);
```

#### 2.15.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| error | in | AXSHMEM 或 AXCL 接口返回的错误码（兼容 Host 与 Device 来源编码）。 |

#### 2.15.3. 返回值

- 指向静态分配的以 `\0` 结尾的错误描述字符串指针。

#### 2.15.4. 说明

- 可在 [axShmemInitWithAttr](#axShmemInitWithAttr) 之前调用。非 SHMEM 错误码自动委托给 `axclrtGetErrorString`。

<br>

<a id="axShmemGetHeapInfo"></a>

### 2.16. axShmemGetHeapInfo

查询当前域的对称内存堆和硬件信号堆使用快照。

#### 2.16.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemGetHeapInfo(axShmemHeapInfo *info);
```

#### 2.16.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| info | out | 接收 [axShmemHeapInfo](reference/struct.md#axShmemHeapInfo) 堆使用快照。 |

#### 2.16.3. 返回值

- `AXCL_SUCC`：查询成功。
- 其他错误：失败。

#### 2.16.4. 说明

- `memHeapFreeBytes` 为逻辑有效载荷余额。底层分配器按 32 字节对齐取整并受对齐填充、碎片以及单 PE 最多 256 个活跃内存分配块限制影响。

<br>

<a id="axShmemGetOnStream"></a>

### 2.17. axShmemGetOnStream

在指定流上异步提交单边 Get。

#### 2.17.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemGetOnStream(void *localDst, const void *remoteSrc, size_t nbytes, int32_t pe, axclrtStream stream);
```

#### 2.17.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| localDst | in | 本地 Device `devPtr`（对称内存或普通 Device 缓冲区）。 |
| remoteSrc | in | 本 PE 的对称 `devPtr`，定位目标 `pe` 上的源偏移。 |
| nbytes | in | 传输字节数（传 0 为空操作）。 |
| pe | in | 目标 PE 编号，范围 `[0, nPes - 1]`。 |
| stream | in | 属于初始化 Context 的流；传 `NULL` 选用初始化 Context 默认流。 |

#### 2.17.3. 返回值

- `AXCL_SUCC`：请求已提交至 `stream`。
- 其他错误：失败。

<br>

<a id="axShmemGetPartnerPe"></a>

### 2.18. axShmemGetPartnerPe

查询 PREV 或 NEXT 方向上的单跳 C2C 邻居 PE。

#### 2.18.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemGetPartnerPe(int32_t direction, int32_t *partnerPe);
```

#### 2.18.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| direction | in | `0` 表示 PREV 方向，`1` 表示 NEXT 方向。 |
| partnerPe | out | 接收单跳邻居 PE 编号；无对应单跳邻居时返回 `-1`。 |

#### 2.18.3. 返回值

- `AXCL_SUCC`：查询成功。
- 其他错误：失败。

<br>

<a id="axShmemGetUniqueId"></a>

### 2.19. axShmemGetUniqueId

在 PE 0 上生成 128 字节建链 UniqueId，供带外分发。

#### 2.19.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemGetUniqueId(axShmemUniqueId *uniqueId);
```

#### 2.19.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| uniqueId | out | 接收 [axShmemUniqueId](reference/struct.md#axShmemUniqueId) 不透明建链字节块。 |

#### 2.19.3. 返回值

- `AXCL_SUCC`：UniqueId 生成成功。
- 其他错误：失败。

#### 2.19.4. 说明

- 每次调用生成全新的域标识（group ID、内存堆 UID、信号堆 UID、epoch 与 CRC32）。同一域的所有 PE 必须使用同一次调用产生的完整字节内容。

<br>

<a id="axShmemGetVersion"></a>

### 2.20. axShmemGetVersion

返回 AXSHMEM 运行时库的构建版本号。

#### 2.20.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemGetVersion(int32_t *major, int32_t *minor, int32_t *patch);
```

#### 2.20.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| major | out | 可选，接收主版本号（传 NULL 时跳过）。 |
| minor | out | 可选，接收次版本号（传 NULL 时跳过）。 |
| patch | out | 可选，接收修订号（传 NULL 时跳过）。 |

#### 2.20.3. 返回值

- `AXCL_SUCC`：已写入全部非空输出参数。
- 其他错误：失败。

#### 2.20.4. 说明

- 可在 [axShmemInitWithAttr](#axShmemInitWithAttr) 之前调用。

<br>

<a id="axShmemInitWithAttr"></a>

### 2.21. axShmemInitWithAttr

使用调用线程当前绑定的设备与 Context 集体创建并连接本 PE。

#### 2.21.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemInitWithAttr(const axShmemInitAttr *attr);
```

#### 2.21.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| attr | in | 指向 [axShmemInitAttr](reference/struct.md#axShmemInitAttr)（建议先通过 [axShmemSetAttrUniqueIdArgs](#axShmemSetAttrUniqueIdArgs) 初始化，再按需覆写堆或信号配置）。 |

#### 2.21.3. 返回值

- `AXCL_SUCC`：全部 PE 建堆并验证 C2C 映射完成，本进程 PE 已发布可用。
- 其他错误：失败。

#### 2.21.4. 说明

- 立即集体初始化：每个 PE 须在独立进程中以相同 `uniqueId`、`nPes`、有效堆大小、有效信号槽数与 `flags` 调用本接口，且各自绑定不同物理设备与当前 Context。在 [axShmemFinalize](#axShmemFinalize) 或 [axShmemAbort](#axShmemAbort) 返回前须保持该设备与 Context 有效。
- 有效对称堆大小按以下顺序决定：非零 `attr->symmetricHeapSize` > 环境变量 `AXSHMEM_SYMMETRIC_SIZE`（十进制字节） > 默认值 `256 MiB`。有效大小须为 4 KiB 整数倍且 `< 4 GiB`。
- 同一进程在干净退出前再次调用返回非法状态错误。初始化失败且能确认本地回滚干净时，不会发布 PE，可使用新的 `UniqueId` 重试。

#### 2.21.5. 示例

```c
axclInit(NULL);
axclrtSetDevice(deviceId);

axShmemUniqueId uid;
if (myPe == 0) {
    axShmemGetUniqueId(&uid);
}
broadcast(&uid, sizeof(uid));

axShmemInitAttr attr;
axShmemSetAttrUniqueIdArgs(myPe, nPes, &uid, &attr);
attr.symmetricHeapSize = 64ULL << 20;
attr.symmetricSigCount = 32;
axShmemInitWithAttr(&attr);
```

<br>

<a id="axShmemMalloc"></a>

### 2.22. axShmemMalloc

从域的对称 DDR 堆集体分配对称内存。

#### 2.22.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemMalloc(void **symPtr, size_t size);
```

#### 2.22.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| symPtr | out | 接收设备内存基地址（`devPtr`）。非零分配成功时，设备内存基地址和设备物理地址均按 128 字节对齐。失败或 `size == 0` 时置为 NULL。 |
| size | in | 分配字节数。传 0 时本地直接成功并返回 NULL，不发起跨 PE 通信。 |

#### 2.22.3. 返回值

- `AXCL_SUCC`：对称内存块已分配（或 `size == 0` 时返回 NULL）。
- 其他错误：失败。

#### 2.22.4. 说明

- 所有 PE 必须按相同顺序以相同参数调用所有内存与信号集体接口。非零分配在所有 PE 排空先前 SHMEM 任务并达成共识后返回，不依赖硬件信号堆。
- 返回的 `devPtr` 可直接用于 AXSHMEM RMA、`axclrtMemcpy` 和 `axclrtEngine*`，支持块内字节偏移运算，这类内存通过 [axShmemFree](#axShmemFree) 集体释放。Runtime 会拒绝用 `axclrtFree` 释放或用 `axclrtIpcMemGetExportKey` 导出该设备内存地址。

<br>

<a id="axShmemMyPe"></a>

### 2.23. axShmemMyPe

查询当前 PE 的域内编号。

#### 2.23.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemMyPe(int32_t *pe);
```

#### 2.23.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| pe | out | 接收当前 PE 编号，范围 `[0, nPes - 1]`。 |

#### 2.23.3. 返回值

- `AXCL_SUCC`：查询成功。
- 其他错误：失败。

<br>

<a id="axShmemNPes"></a>

### 2.24. axShmemNPes

查询当前域的 PE 总数。

#### 2.24.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemNPes(int32_t *nPes);
```

#### 2.24.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| nPes | out | 接收当前域的 PE 总数。 |

#### 2.24.3. 返回值

- `AXCL_SUCC`：查询成功。
- 其他错误：失败。

<br>

<a id="axShmemPeAccessible"></a>

### 2.25. axShmemPeAccessible

查询目标 `pe` 是否经由 C2C（单跳或硬件多跳）可达且已映射。

#### 2.25.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemPeAccessible(int32_t pe, int32_t *accessible);
```

#### 2.25.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| pe | in | 目标 PE 编号，范围 `[0, nPes - 1]`。 |
| accessible | out | 若目标为本 PE 或已建立 C2C 映射则返回 `1`，否则返回 `0`。 |

#### 2.25.3. 返回值

- `AXCL_SUCC`：查询成功。
- 其他错误：失败。

<br>

<a id="axShmemPeerAlive"></a>

### 2.26. axShmemPeerAlive

基于 Host 控制面存活检查查询目标 `pe` 是否存活。

#### 2.26.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemPeerAlive(int32_t pe, int32_t *alive);
```

#### 2.26.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| pe | in | 目标 PE 编号，范围 `[0, nPes - 1]`。 |
| alive | out | 存活返回 `1`；域未就绪、已隔离、已失败或对端断连返回 `0`。 |

#### 2.26.3. 返回值

- `AXCL_SUCC`：查询成功。
- 其他错误：失败。

<br>

<a id="axShmemPtr"></a>

### 2.27. axShmemPtr

将目标 `pe` 的对称 `devPtr` 翻译为 C2C 窗口物理地址元数据。

#### 2.27.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemPtr(const void *symPtr, int32_t pe, axShmemPeerAddrInfo *info);
```

#### 2.27.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| symPtr | in | 本 PE 的对称 `devPtr`（基地址或块内偏移地址）。 |
| pe | in | 目标 PE 编号，范围 `[0, nPes - 1]`。 |
| info | out | 接收 [axShmemPeerAddrInfo](reference/struct.md#axShmemPeerAddrInfo) 地址元数据。 |

#### 2.27.3. 返回值

- `AXCL_SUCC`：地址元数据查询成功。
- 其他错误：失败。

#### 2.27.4. 说明

- 当 `info->flags & AX_SHMEM_PEER_ADDR_FLAG_DIRECT_ACCESS`（Bit 0）置位时，`localWindowPa` 可供设备侧（包括编译进 mcode）直接访问；若 `info->flags & AX_SHMEM_PEER_ADDR_FLAG_DYNAMIC_WINDOW`（Bit 2）同时置位，表示该地址基于动态 DDR C2C 窗口映射，在无并发域或库重映射该窗口期间保持有效。`remotePa` 与 `maxAccessSize` 始终有效。

<br>

<a id="axShmemPut"></a>

### 2.28. axShmemPut

阻塞式单边 Put，将本地 Device 内存写入目标 PE 的对称堆。

#### 2.28.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemPut(void *remoteDst, const void *localSrc, size_t nbytes, int32_t pe);
```

#### 2.28.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| remoteDst | in | 本 PE 的对称 `devPtr`，定位目标 `pe` 上的目的偏移。 |
| localSrc | in | 本地 Device `devPtr`（对称内存或普通 [axclrtMalloc](memory_api.md#axclrtMalloc) / [axclrtMallocCached](memory_api.md#axclrtMallocCached) 缓冲区）。 |
| nbytes | in | 传输字节数（传 0 为空操作）。 |
| pe | in | 目标 PE 编号，范围 `[0, nPes - 1]`（允许等于 `myPe`）。 |

#### 2.28.3. 返回值

- `AXCL_SUCC`：传输已完成，`localSrc` 可安全复用。
- 其他错误：提交或设备执行失败。

<br>

<a id="axShmemPut2D"></a>

### 2.29. axShmemPut2D

阻塞式 2D 跨步单边 Put，将本地矩形数据写入目标 PE 的对称堆。

#### 2.29.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemPut2D(void *remoteDst, size_t dstPitch, const void *localSrc, size_t srcPitch, size_t widthBytes, size_t height, int32_t pe);
```

#### 2.29.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| remoteDst | in | 本 PE 对称 `devPtr`，定位目标 `pe` 上的目的矩形起点。 |
| dstPitch | in | 目的行跨距（字节，须 `>= widthBytes`）。 |
| localSrc | in | 本地源矩形起始 `devPtr`。 |
| srcPitch | in | 源行跨距（字节，须 `>= widthBytes`）。 |
| widthBytes | in | 每行有效传输字节数（面积为 0 时校验已传入端点且不提交任务）。 |
| height | in | 行数（传 0 立即作为空操作返回）。 |
| pe | in | 目标 PE 编号，范围 `[0, nPes - 1]`。 |

#### 2.29.3. 返回值

- `AXCL_SUCC`：传输已完成，`localSrc` 可安全复用。
- 其他错误：提交或设备执行失败。

<br>

<a id="axShmemPut2DOnStream"></a>

### 2.30. axShmemPut2DOnStream

在指定流上异步提交 2D 跨步单边 Put。

#### 2.30.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemPut2DOnStream(void *remoteDst, size_t dstPitch, const void *localSrc, size_t srcPitch, size_t widthBytes, size_t height, int32_t pe, axclrtStream stream);
```

#### 2.30.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| remoteDst | in | 本 PE 对称 `devPtr`，定位目标 `pe` 上的目的矩形起点。 |
| dstPitch | in | 目的行跨距（字节，须 `>= widthBytes`）。 |
| localSrc | in | 本地源矩形起始 `devPtr`。 |
| srcPitch | in | 源行跨距（字节，须 `>= widthBytes`）。 |
| widthBytes | in | 每行有效传输字节数。 |
| height | in | 行数。 |
| pe | in | 目标 PE 编号，范围 `[0, nPes - 1]`。 |
| stream | in | 属于初始化 Context 的流；传 `NULL` 选用初始化 Context 默认流。 |

#### 2.30.3. 返回值

- `AXCL_SUCC`：请求已提交至 `stream`。
- 其他错误：失败。

#### 2.30.4. 一次提交多行数据

当所有行都已就绪、目的 PE 相同，且行之间没有依赖或单独的完成通知时，可把逐行 Put 改成一次二维传输。例如，每行写 64 字节，相邻两行之间留空 128 字节，行跨距为 192 字节。以下代码在已初始化的流上提交 1,024 行。

```c
axclError rc = axShmemPut2DOnStream(dst, 192, src, 192, 64, 1024, pe, stream);
if (rc == AXCL_SUCC) {
    rc = axclrtSynchronizeStream(stream);
}
```

源、目的各自的分配必须覆盖完整跨度，本例至少为 `1023 * 192 + 64` 字节。只写每行的有效部分，目的端的行间空隙保持不变。应在流成功完成后再复用源缓冲区。接收方仍需通过双方约定的同步方式确认数据可读，参见 `host/sample/shmem/main.cpp` 的 `stage_put_2d`。

<br>

<a id="axShmemPutBatch"></a>

### 2.31. axShmemPutBatch

阻塞执行 1 到 256 笔单边 Put / PutSignal 批量操作。

#### 2.31.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemPutBatch(const axShmemPutOp *ops, size_t numOps);
```

#### 2.31.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| ops | in | 指向长度为 `numOps` 的 [axShmemPutOp](reference/struct.md#axShmemPutOp) 数组。 |
| numOps | in | 操作条数（`1 <= numOps <= 256`）。 |

#### 2.31.3. 返回值

- `AXCL_SUCC`：整批操作已执行完成。
- 其他错误：提交或设备执行失败。

#### 2.31.4. 说明

- 提交前会对整批参数进行完整校验；若设备侧在执行中间某条时失败，之前已执行的条目可能已生效。
- 对于同一远端 PE 上等宽、固定步距、互不重叠且不带信号的行，`axShmemPutBatch` 和 `axShmemPutBatchOnStream` 可在校验通过后将整批提交为一次二维传输。源和目的行跨距可以不同。带信号、跨分配或不规则的批次仍按原有规则处理。
- 每批上限仍为 256 笔。若已有完整矩形，且无需中间同步，可直接调用 [axShmemPut2DOnStream](#axShmemPut2DOnStream)，省去逐行构造描述符和多次提交。

<br>

<a id="axShmemPutBatchOnStream"></a>

### 2.32. axShmemPutBatchOnStream

在指定流上异步提交 1 到 256 笔单边 Put / PutSignal 批量操作。

#### 2.32.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemPutBatchOnStream(const axShmemPutOp *ops, size_t numOps, axclrtStream stream);
```

#### 2.32.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| ops | in | 指向长度为 `numOps` 的 [axShmemPutOp](reference/struct.md#axShmemPutOp) 数组。 |
| numOps | in | 操作条数（`1 <= numOps <= 256`）。 |
| stream | in | 属于初始化 Context 的流；传 `NULL` 选用初始化 Context 默认流。 |

#### 2.32.3. 返回值

- `AXCL_SUCC`：批量请求已提交至 `stream`。
- 其他错误：失败。

<br>

<a id="axShmemPutOnStream"></a>

### 2.33. axShmemPutOnStream

在指定流上异步提交单边 Put。

#### 2.33.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemPutOnStream(void *remoteDst, const void *localSrc, size_t nbytes, int32_t pe, axclrtStream stream);
```

#### 2.33.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| remoteDst | in | 本 PE 的对称 `devPtr`，定位目标 `pe` 上的目的偏移。 |
| localSrc | in | 本地 Device `devPtr`（对称内存或普通 Device 缓冲区）。 |
| nbytes | in | 传输字节数（传 0 为空操作）。 |
| pe | in | 目标 PE 编号，范围 `[0, nPes - 1]`。 |
| stream | in | 属于初始化 Context 的流；传 `NULL` 选用初始化 Context 默认流。 |

#### 2.33.3. 返回值

- `AXCL_SUCC`：Host 已发送流 `stream` 的请求（Worker 入队错误、Runtime 执行与粘性跳过错误由源流 `axclrtSynchronizeStream(stream)` 报告）。
- 其他错误：提交/参数校验失败。

<br>

<a id="axShmemPutSignal"></a>

### 2.34. axShmemPutSignal

阻塞式融合单边 Put，并在数据落盘后更新目标 `pe` 的硬件信号。

#### 2.34.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemPutSignal(void *remoteDst, const void *localSrc, size_t nbytes, axShmemSignal signal, uint32_t sigIndex, uint16_t sigValue, axShmemSignalOp sigOp, int32_t pe);
```

#### 2.34.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| remoteDst | in | 本 PE 的对称 `devPtr`（`nbytes == 0` 时可为 NULL）。 |
| localSrc | in | 本地 Device `devPtr`（`nbytes == 0` 时可为 NULL）。 |
| nbytes | in | 数据载荷字节数（为 0 时跳过数据传输，仅执行信号更新）。 |
| signal | in | 对称硬件信号组句柄。 |
| sigIndex | in | 信号组内槽位索引。 |
| sigValue | in | 写入目标信号槽的 16 位值。 |
| sigOp | in | 信号更新算子（[AX_SHMEM_SIGNAL_SET](reference/enum.md#AX_SHMEM_SIGNAL_SET)）。 |
| pe | in | 目标 PE 编号，范围 `[0, nPes - 1]`。 |

#### 2.34.3. 返回值

- `AXCL_SUCC`：数据与信号更新已完成。
- 其他错误：提交或设备执行失败。

<br>

<a id="axShmemPutSignalOnStream"></a>

### 2.35. axShmemPutSignalOnStream

在指定流上异步提交融合单边 Put 并更新目标 `pe` 的硬件信号。

#### 2.35.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemPutSignalOnStream(void *remoteDst, const void *localSrc, size_t nbytes, axShmemSignal signal, uint32_t sigIndex, uint16_t sigValue, axShmemSignalOp sigOp, int32_t pe, axclrtStream stream);
```

#### 2.35.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| remoteDst | in | 本 PE 的对称 `devPtr`（`nbytes == 0` 时可为 NULL）。 |
| localSrc | in | 本地 Device `devPtr`（`nbytes == 0` 时可为 NULL）。 |
| nbytes | in | 数据载荷字节数（为 0 时仅更新信号）。 |
| signal | in | 对称硬件信号组句柄。 |
| sigIndex | in | 信号组内槽位索引。 |
| sigValue | in | 写入目标信号槽的 16 位值。 |
| sigOp | in | 信号更新算子（[AX_SHMEM_SIGNAL_SET](reference/enum.md#AX_SHMEM_SIGNAL_SET)）。 |
| pe | in | 目标 PE 编号，范围 `[0, nPes - 1]`。 |
| stream | in | 属于初始化 Context 的流；传 `NULL` 选用初始化 Context 默认流。 |

#### 2.35.3. 返回值

- `AXCL_SUCC`：请求已提交至 `stream`。
- 其他错误：失败。

<br>

<a id="axShmemQueryDeviceCaps"></a>

### 2.36. axShmemQueryDeviceCaps

在创建对称堆之前查询单个设备的 SHMEM 硬件能力快照。

#### 2.36.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemQueryDeviceCaps(int32_t deviceId, axShmemDeviceCaps *caps);
```

#### 2.36.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| deviceId | in | 逻辑设备 ID，范围 `[0, axclrtGetDeviceCount() - 1]`。 |
| caps | out | 接收 [axShmemDeviceCaps](reference/struct.md#axShmemDeviceCaps)。调用前须将 `caps->structSize` 设为 `sizeof(axShmemDeviceCaps)` 且 `caps->reserved` 清零。 |

#### 2.36.3. 返回值

- `AXCL_SUCC`：能力快照查询成功。
- 其他错误：失败。

#### 2.36.4. 说明

- 须在 `axclInit` 之后调用。若目标设备尚未激活，本接口会临时激活其默认 Context 查询 Worker，并在返回前恢复调用线程原有的 Context。

<br>

<a id="axShmemQuiet"></a>

### 2.37. axShmemQuiet

阻塞调用线程，等待本 PE 在所有流上此前提交的所有 RMA 与信号更新完成。

#### 2.37.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemQuiet(void);
```

#### 2.37.2. 参数

无。

#### 2.37.3. 返回值

- `AXCL_SUCC`：本 PE 先前所有 RMA 与信号更新均已完成并对目标 PE 可见。
- 其他错误：失败（返回实际观测到的 SHMEM 执行错误、传输错误或排空同步错误；不承诺重放其他流上独立或已消费的非 SHMEM Runtime 流错误）。

<br>

<a id="axShmemQuietOnStream"></a>

### 2.38. axShmemQuietOnStream

在指定流上异步提交仅覆盖该流先前 SHMEM 任务的完成门控。

#### 2.38.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemQuietOnStream(axclrtStream stream);
```

#### 2.38.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| stream | in | 属于初始化 Context 的流；传 `NULL` 选用初始化 Context 默认流。 |

#### 2.38.3. 返回值

- `AXCL_SUCC`：Host 已发送流 `stream` 的 Quiet 请求。
- 其他错误：失败。

#### 2.38.4. 说明

- 仅等待 `stream` 自身此前提交的 SHMEM 任务（使用 `QUIET_STREAM`），不引入对其他无关流的等待；若需对另一条流 `A` 保序，须显式建立事件依赖（`axclrtRecordEvent` / `axclrtStreamWaitEvent`）或调用 [axShmemFenceOnStream](#axShmemFenceOnStream) / [axShmemBarrierAllOnStream](#axShmemBarrierAllOnStream)。`stream` 不要求重复报告其他流上的 Runtime 错误。若需跨流等待本 PE 所有先前 RMA，请使用 [axShmemQuiet](#axShmemQuiet)。

<br>

<a id="axShmemSetAttrUniqueIdArgs"></a>

### 2.39. axShmemSetAttrUniqueIdArgs

按 rank、world size 和 UniqueId 完整初始化 [axShmemInitAttr](reference/struct.md#axShmemInitAttr)。

#### 2.39.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemSetAttrUniqueIdArgs(int32_t myPe, int32_t nPes, const axShmemUniqueId *uid, axShmemInitAttr *attr);
```

#### 2.39.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| myPe | in | 本 PE 编号，范围 `[0, nPes - 1]`。 |
| nPes | in | 域内 PE 总数，Host 协议范围为 `[1, 32]`。 |
| uid | in | PE 0 生成并分发给全体 PE 的 [axShmemUniqueId](reference/struct.md#axShmemUniqueId)（允许与 `attr->uniqueId` 地址重叠）。 |
| attr | out | 接收完整初始化的属性结构体：自动清零 `flags`、`symmetricHeapSize`、`symmetricSigCount` 与 `reserved`，并填入 `structSize`、`myPe`、`nPes`、`uniqueId`。 |

#### 2.39.3. 返回值

- `AXCL_SUCC`：属性初始化成功。
- 其他错误：失败。

<br>

<a id="axShmemSignalAlloc"></a>

### 2.40. axShmemSignalAlloc

集体分配一组连续的 16 位 NeuLink 硬件信号槽。

#### 2.40.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemSignalAlloc(axShmemSignal *signal, uint32_t slotCount);
```

#### 2.40.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| signal | out | 接收不透明硬件信号组句柄。成功时所有槽位（含复用槽位）均清零；失败时置为 NULL。 |
| slotCount | in | 连续 16 位信号槽数量，必须大于 0。 |

#### 2.40.3. 返回值

- `AXCL_SUCC`：硬件信号组分配成功。
- 其他错误：失败（禁用信号堆时返回不支持错误，余量不足返回信号耗尽错误）。

<br>

<a id="axShmemSignalClearLocal"></a>

### 2.41. axShmemSignalClearLocal

Host 控制面将本地硬件信号槽清零。

#### 2.41.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemSignalClearLocal(axShmemSignal signal, uint32_t startIdx, uint32_t count);
```

#### 2.41.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| signal | in | 属于当前 PE 的硬件信号组句柄。 |
| startIdx | in | 组内起始槽位索引。 |
| count | in | 清零槽位数（`count <= 64` 且 `startIdx + count <= slotCount`）。 |

#### 2.41.3. 返回值

- `AXCL_SUCC`：本地信号槽已清零。
- 其他错误：失败。

<br>

<a id="axShmemSignalFree"></a>

### 2.42. axShmemSignalFree

集体释放一组硬件信号槽。

#### 2.42.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemSignalFree(axShmemSignal signal);
```

#### 2.42.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| signal | in | 由 [axShmemSignalAlloc](#axShmemSignalAlloc) 返回的信号组句柄，不可为 NULL。 |

#### 2.42.3. 返回值

- `AXCL_SUCC`：硬件信号组已集体释放。
- 其他错误：失败。

#### 2.42.4. 说明

- 所有 PE 必须释放同一活跃代际的信号组。回收槽位前会自动排空在途信号更新与等待并达成全员 Host 共识；进入本调用前应停止向该信号组提交新的操作。

<br>

<a id="axShmemSignalInitLocal"></a>

### 2.43. axShmemSignalInitLocal

Host 控制面写入本地硬件信号槽（初始化 / 诊断）。

#### 2.43.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemSignalInitLocal(axShmemSignal signal, uint32_t startIdx, uint32_t count, const uint16_t *values);
```

#### 2.43.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| signal | in | 属于当前 PE 的硬件信号组句柄。 |
| startIdx | in | 组内起始槽位索引。 |
| count | in | 写入槽位数（`count <= 64` 且 `startIdx + count <= slotCount`）。 |
| values | in | 长度为 `count` 的 16 位初始值数组（仅 `count == 0` 时允许为 NULL）。 |

#### 2.43.3. 返回值

- `AXCL_SUCC`：本地信号槽已写入。
- 其他错误：失败。

<br>

<a id="axShmemSignalPtr"></a>

### 2.44. axShmemSignalPtr

在调用进程上查询已分配信号组中一个槽位在目标 PE 的地址。该查询无需其他 PE 参与。

#### 2.44.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemSignalPtr(axShmemSignal signal, uint32_t sigIndex,
                                           int32_t pe, axShmemSignalAddrInfo *info);
```

#### 2.44.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| signal | in | 由 [axShmemSignalAlloc](#axShmemSignalAlloc) 返回、尚未释放的信号组。 |
| sigIndex | in | 组内从 0 起计的索引，小于该组的槽数。 |
| pe | in | 目标 PE 的编号，可以是本 PE。 |
| info | out | 非空的 [axShmemSignalAddrInfo](reference/struct.md#axShmemSignalAddrInfo) 输出指针，结果仅在调用成功后有效。 |

#### 2.44.3. 返回值

成功返回 `AXCL_SUCC`。禁用信号堆时返回 `AXCL_ERR_SHMEM_UNSUPPORT`，目标 PE 越界返回 `AXCL_ERR_SHMEM_INVALID_PE`，组内索引越界返回 `AXCL_ERR_SHMEM_OUT_OF_BOUNDS`。

#### 2.44.4. 说明

Native / UserWorker 生产者查询目标 PE，使用 `flags` bit 0 置位时的 `localWindowPa` 发起远端信号写；接收方查询本 PE，使用 `hwSlot` 发起本地硬件等待。`remotePa` 属于目标设备的物理地址空间。Host 不应解引用这些地址。

每个 16 位信号占一个 4 字节硬件槽。例如组从相对堆首的第 3 槽开始，查询组内索引 1 会得到 `heapSlot = 4`。若目标芯片的堆从绝对槽 20 开始，则 `hwSlot = 24`，`remotePa` 为该芯片信号堆首地址加 16 字节。完成所有使用这些地址的设备任务后，再释放信号组或结束通信域。

<br>

<a id="axShmemSignalReadLocal"></a>

### 2.45. axShmemSignalReadLocal

Host 控制面回读本地硬件信号槽（诊断）。

#### 2.45.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemSignalReadLocal(axShmemSignal signal, uint32_t startIdx, uint32_t count, uint16_t *values);
```

#### 2.45.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| signal | in | 属于当前 PE 的硬件信号组句柄。 |
| startIdx | in | 组内起始槽位索引。 |
| count | in | 读取槽位数（`1 <= count <= 64` 且 `startIdx + count <= slotCount`）。 |
| values | out | 接收 `count` 个 16 位槽值的缓冲区。 |

#### 2.45.3. 返回值

- `AXCL_SUCC`：读取成功。
- 其他错误：失败。

<br>

<a id="axShmemSignalUpdate"></a>

### 2.46. axShmemSignalUpdate

阻塞式向目标 `pe` 写入独立的硬件信号更新。

#### 2.46.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemSignalUpdate(axShmemSignal signal, uint32_t sigIndex, uint16_t sigValue, axShmemSignalOp sigOp, int32_t pe);
```

#### 2.46.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| signal | in | 对称硬件信号组句柄。 |
| sigIndex | in | 槽位索引。 |
| sigValue | in | 待写入的 16 位值。 |
| sigOp | in | 信号更新算子（[AX_SHMEM_SIGNAL_SET](reference/enum.md#AX_SHMEM_SIGNAL_SET)）。 |
| pe | in | 目标 PE 编号，范围 `[0, nPes - 1]`。 |

#### 2.46.3. 返回值

- `AXCL_SUCC`：信号更新已完成。
- 其他错误：提交或设备执行失败。

<br>

<a id="axShmemSignalUpdateOnStream"></a>

### 2.47. axShmemSignalUpdateOnStream

在指定流上异步提交硬件信号更新到目标 `pe`。

#### 2.47.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemSignalUpdateOnStream(axShmemSignal signal, uint32_t sigIndex, uint16_t sigValue, axShmemSignalOp sigOp, int32_t pe, axclrtStream stream);
```

#### 2.47.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| signal | in | 对称硬件信号组句柄。 |
| sigIndex | in | 槽位索引。 |
| sigValue | in | 待写入的 16 位值。 |
| sigOp | in | 信号更新算子（[AX_SHMEM_SIGNAL_SET](reference/enum.md#AX_SHMEM_SIGNAL_SET)）。 |
| pe | in | 目标 PE 编号，范围 `[0, nPes - 1]`。 |
| stream | in | 属于初始化 Context 的流；传 `NULL` 选用初始化 Context 默认流。 |

#### 2.47.3. 返回值

- `AXCL_SUCC`：请求已提交至 `stream`。
- 其他错误：失败。

<br>

<a id="axShmemSignalWait"></a>

### 2.48. axShmemSignalWait

阻塞等待本地硬件信号槽满足比较条件。

#### 2.48.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemSignalWait(axShmemSignal signal, uint32_t sigIndex, axShmemSignalCmp cmp, uint16_t cmpVal);
```

#### 2.48.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| signal | in | 对称硬件信号组句柄。 |
| sigIndex | in | 槽位索引。 |
| cmp | in | 比较条件（[AX_SHMEM_CMP_GE](reference/enum.md#AX_SHMEM_CMP_GE)）。 |
| cmpVal | in | 16 位比较阈值。 |

#### 2.48.3. 返回值

- `AXCL_SUCC`：条件已满足。
- 其他错误：提交或设备执行失败。

#### 2.48.4. 说明

- 无截止时间；需要设备侧超时保护时请使用 [axShmemSignalWaitTimeout](#axShmemSignalWaitTimeout)。等待不会修改信号槽值。

<br>

<a id="axShmemSignalWaitBatch"></a>

### 2.49. axShmemSignalWaitBatch

阻塞等待同一信号组中的 1 到 64 个槽位按顺序全部满足比较条件。

#### 2.49.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemSignalWaitBatch(axShmemSignal signal, const uint32_t *sigIndices, const axShmemSignalCmp *cmps, const uint16_t *cmpVals, size_t count);
```

#### 2.49.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| signal | in | 对称硬件信号组句柄。 |
| sigIndices | in | 长度为 `count` 的槽位索引数组。 |
| cmps | in | 长度为 `count` 的比较条件数组（[AX_SHMEM_CMP_GE](reference/enum.md#AX_SHMEM_CMP_GE)）。 |
| cmpVals | in | 长度为 `count` 的 16 位阈值数组。 |
| count | in | 等待项数（`1 <= count <= 64`）。 |

#### 2.49.3. 返回值

- `AXCL_SUCC`：全部等待条件均已满足。
- 其他错误：提交或设备执行失败。

<br>

<a id="axShmemSignalWaitBatchOnStream"></a>

### 2.50. axShmemSignalWaitBatchOnStream

在指定流上异步提交 1 到 64 个本地硬件信号槽批量等待。

#### 2.50.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemSignalWaitBatchOnStream(axShmemSignal signal, const uint32_t *sigIndices, const axShmemSignalCmp *cmps, const uint16_t *cmpVals, size_t count, axclrtStream stream);
```

#### 2.50.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| signal | in | 对称硬件信号组句柄。 |
| sigIndices | in | 长度为 `count` 的槽位索引数组。 |
| cmps | in | 长度为 `count` 的比较条件数组（[AX_SHMEM_CMP_GE](reference/enum.md#AX_SHMEM_CMP_GE)）。 |
| cmpVals | in | 长度为 `count` 的 16 位阈值数组。 |
| count | in | 等待项数（`1 <= count <= 64`）。 |
| stream | in | 属于初始化 Context 的流；传 `NULL` 选用初始化 Context 默认流。 |

#### 2.50.3. 返回值

- `AXCL_SUCC`：批量等待已提交至 `stream`。
- 其他错误：失败。

<br>

<a id="axShmemSignalWaitOnStream"></a>

### 2.51. axShmemSignalWaitOnStream

在指定流上异步提交无期限本地硬件信号槽等待。

#### 2.51.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemSignalWaitOnStream(axShmemSignal signal, uint32_t sigIndex, axShmemSignalCmp cmp, uint16_t cmpVal, axclrtStream stream);
```

#### 2.51.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| signal | in | 对称硬件信号组句柄。 |
| sigIndex | in | 槽位索引。 |
| cmp | in | 比较条件（[AX_SHMEM_CMP_GE](reference/enum.md#AX_SHMEM_CMP_GE)）。 |
| cmpVal | in | 16 位比较阈值。 |
| stream | in | 属于初始化 Context 的流；传 `NULL` 选用初始化 Context 默认流。 |

#### 2.51.3. 返回值

- `AXCL_SUCC`：等待任务已提交至 `stream`。
- 其他错误：失败。

<br>

<a id="axShmemSignalWaitTimeout"></a>

### 2.52. axShmemSignalWaitTimeout

带设备侧超时的阻塞式本地硬件信号等待。

#### 2.52.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemSignalWaitTimeout(axShmemSignal signal, uint32_t sigIndex, axShmemSignalCmp cmp, uint16_t cmpVal, uint64_t timeoutUs);
```

#### 2.52.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| signal | in | 对称硬件信号组句柄。 |
| sigIndex | in | 槽位索引。 |
| cmp | in | 比较条件（[AX_SHMEM_CMP_GE](reference/enum.md#AX_SHMEM_CMP_GE)）。 |
| cmpVal | in | 16 位比较阈值。 |
| timeoutUs | in | 正微秒超时预算（Worker 执行并校验该任务后按单调时钟计时）。 |

#### 2.52.3. 返回值

- `AXCL_SUCC`：条件在截止前满足。
- 其他错误：超时（`AXCL_ERR_SHMEM_TIMEOUT`）或其他提交 / 执行失败。

#### 2.52.4. 说明

- 超时时只读复采一次信号槽并保持槽值不变。

<br>

<a id="axShmemSignalWaitTimeoutOnStream"></a>

### 2.53. axShmemSignalWaitTimeoutOnStream

在指定流上异步提交带设备侧超时的本地硬件信号等待。

#### 2.53.1. 函数

```c
AX_SHMEM_EXPORT axclError axShmemSignalWaitTimeoutOnStream(axShmemSignal signal, uint32_t sigIndex, axShmemSignalCmp cmp, uint16_t cmpVal, uint64_t timeoutUs, axclrtStream stream);
```

#### 2.53.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| signal | in | 对称硬件信号组句柄。 |
| sigIndex | in | 槽位索引。 |
| cmp | in | 比较条件（[AX_SHMEM_CMP_GE](reference/enum.md#AX_SHMEM_CMP_GE)）。 |
| cmpVal | in | 16 位比较阈值。 |
| timeoutUs | in | 正微秒超时预算（Worker 执行并校验该任务后按单调时钟计时）。 |
| stream | in | 属于初始化 Context 的流；传 `NULL` 选用初始化 Context 默认流。 |

#### 2.53.3. 返回值

- `AXCL_SUCC`：限时等待任务已提交至 `stream`。
- 其他错误：失败。

#### 2.53.4. 说明

- 若在设备侧超时，流同步返回 `AX_SHMEM_DEVICE_ERROR(AXCL_ERR_SHMEM_TIMEOUT)`，随后 [axShmemGetAsyncError](#axShmemGetAsyncError) 可读到 `AXCL_ERR_SHMEM_TIMEOUT`。
