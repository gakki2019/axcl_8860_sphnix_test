# 对称共享内存（AXSHMEM）

AXSHMEM 是同一可达 C2C 域内的对称共享内存通信库。无后缀的单边远程内存访问（RMA）与同步接口（`axShmemPut`、`axShmemGet`、`axShmemQuiet`、`axShmemBarrierAll` 及同类接口）在初始化 Context 的默认 Stream 上执行，并在 Host 侧阻塞等待 Device Worker 报告执行完成；带 `OnStream` 后缀的变体向调用方指定的 Stream 异步提交任务，由设备侧 NeuLink DMA 传输数据。

本文介绍 AXSHMEM 的核心对象、建链与执行模型、对称堆与硬件信号语义以及 NVSHMEM Host-Stream 源码迁移样例。单个接口的参数、返回值和示例见 [AXSHMEM API](../c/axshmem_api.md)。

阅读本文前，建议先阅读 [系统架构](system.md)、[核心概念](concept.md)、[内存管理](memory.md) 和 [编程模型](programming.md)，了解 Host-Device 架构、Device / Context / Stream 对象关系、`devPtr` 内存句柄以及异步提交与同步语义。

## 1. 基本对象

| 对象 | 说明 | 典型接口 |
|---|---|---|
| 进程 PE | 每个 OS 进程最多持有一个 PE（Processing Element），绑定其初始化时的逻辑 Device 与 Context | [axShmemSetAttrUniqueIdArgs](../c/axshmem_api.md#axShmemSetAttrUniqueIdArgs)、[axShmemInitWithAttr](../c/axshmem_api.md#axShmemInitWithAttr)、[axShmemFinalize](../c/axshmem_api.md#axShmemFinalize)、[axShmemAbort](../c/axshmem_api.md#axShmemAbort) |
| PE / `nPes` | `myPe` 是域内编号，`nPes` 是域内成员总数 | [axShmemMyPe](../c/axshmem_api.md#axShmemMyPe)、[axShmemNPes](../c/axshmem_api.md#axShmemNPes) |
| UniqueId（`axShmemUniqueId`） | PE 0 生成、带外广播给所有 PE 的 128 字节不透明建链标识 | [axShmemGetUniqueId](../c/axshmem_api.md#axShmemGetUniqueId) |
| 对称内存（Symmetric Heap） | 每个 PE 在本地分配的等长 DDR 堆，通过 C2C 映射形成跨域对称地址空间 | [axShmemMalloc](../c/axshmem_api.md#axShmemMalloc)、[axShmemCalloc](../c/axshmem_api.md#axShmemCalloc)、[axShmemAlign](../c/axshmem_api.md#axShmemAlign)、[axShmemFree](../c/axshmem_api.md#axShmemFree) |
| 硬件信号组（`axShmemSignal`） | 一组连续的 16 位 NeuLink 硬件信号槽，支持单边通知与设备侧流等待 | [axShmemSignalAlloc](../c/axshmem_api.md#axShmemSignalAlloc)、[axShmemSignalFree](../c/axshmem_api.md#axShmemSignalFree)、[axShmemPutSignal](../c/axshmem_api.md#axShmemPutSignal)、[axShmemSignalWait](../c/axshmem_api.md#axShmemSignalWait) |

Host API 与协议允许 1–32 个 PE。每个 PE 占用独立进程和物理设备，所有设备须位于同一 Linux Host、属于同一两两可达的 C2C 域，并具有域内唯一的 chip ID（若多卡间通过 C2C 互连但复用了相同 chip ID，也无法加入同一域）。当前 AX8860 Linux 驱动的静态拓扑上限为 8 芯，实际建域还取决于 C2C 路由和窗口资源。PE 编号满足 `0 <= myPe < nPes`。在 [axclInit](../c/system_api.md#axclInit) 之后调用 [axShmemInitWithAttr](../c/axshmem_api.md#axShmemInitWithAttr) 创建并使本进程 PE 就绪，并在退出时调用 [axShmemFinalize](../c/axshmem_api.md#axShmemFinalize)（或在不可恢复故障时调用 [axShmemAbort](../c/axshmem_api.md#axShmemAbort)）。在正常 [axShmemFinalize](../c/axshmem_api.md#axShmemFinalize) 释放当前 PE 前，同一进程再次初始化会返回 `AXCL_ERR_SHMEM_INVALID_STATE`。

初始化完成后，同一进程内的多个 Host 线程（包括未绑定当前 Context 的线程）均可并发访问本进程的 PE，且不会改变调用线程原有的 Context 绑定状态。在终结或中止前，应用须保持初始化设备与 Context 有效。正常退出会回收本进程登记状态；若建域结果不确定、集合操作故障或域进入隔离状态，内部会保留仍可能被设备使用的资源。

`axShmemGetHeapInfo` 从同一时刻的分配快照计算本 PE 的可用对称内存字节数和可用用户信号槽数。对齐填充、32 字节取整、碎片以及每 PE 最多 256 个活跃内存分配块的上限都会影响下一次实际可分配的大小。只有设备明确返回不支持能力查询时才用已建堆大小回填 `maxSingleHeapBytes`；传输及其他错误原样报告。

## 2. 建链与初始化

建链通过 `axShmemUniqueId` 完成：PE 0 生成 128 字节建链标识并由应用带外广播（例如文件、管道、socket、MPI 或 TCPStore），各 PE 先用 [axShmemSetAttrUniqueIdArgs](../c/axshmem_api.md#axShmemSetAttrUniqueIdArgs) 初始化 `axShmemInitAttr`，按需覆盖堆大小或信号槽配置，再集体调用 [axShmemInitWithAttr](../c/axshmem_api.md#axShmemInitWithAttr)：

```c
axclInit(NULL);

/* InitWithAttr 捕获调用线程当前绑定的设备与 Context。 */
axclrtSetDevice(deviceId);

axShmemUniqueId uid;
if (myPe == 0) {
    axShmemGetUniqueId(&uid);
}
broadcast(&uid, sizeof(uid));

axShmemInitAttr attr;
axShmemSetAttrUniqueIdArgs(myPe, nPes, &uid, &attr);
attr.symmetricHeapSize = 256ULL << 20; /* 0 -> AXSHMEM_SYMMETRIC_SIZE -> 256 MiB */
attr.symmetricSigCount = 64;           /* 0 -> 64 */

axShmemInitWithAttr(&attr);
```

- 调用 [axShmemInitWithAttr](../c/axshmem_api.md#axShmemInitWithAttr) 前，调用线程必须已激活设备并持有该设备上的当前 Context。AXSHMEM 会绑定该设备与 Context，直至 [axShmemFinalize](../c/axshmem_api.md#axShmemFinalize) 或 [axShmemAbort](../c/axshmem_api.md#axShmemAbort) 返回前须保持有效。
- [axShmemSetAttrUniqueIdArgs](../c/axshmem_api.md#axShmemSetAttrUniqueIdArgs) 会清零整个 `axShmemInitAttr`（包括 `flags` 与 `reserved`），并填入 `structSize`、`myPe`、`nPes` 与 `uniqueId`。
- 有效对称堆大小优先级：非零 `attr.symmetricHeapSize` 优先于环境变量 `AXSHMEM_SYMMETRIC_SIZE`（十进制字节数），均未设置时默认为 `256 MiB`。有效大小必须 4 KiB 对齐且 `< 4 GiB`，所有 PE 的有效堆大小、信号槽数量、标志位和 `nPes` 必须完全一致。
- 建议建堆前先调用 [axShmemQueryDeviceCaps](../c/axshmem_api.md#axShmemQueryDeviceCaps) 查询 `maxSingleHeapBytes`、`sigSlotsAvailable` 和 `availableMappingWindows` 等当前硬件能力快照。
- [axShmemInitWithAttr](../c/axshmem_api.md#axShmemInitWithAttr) 在调用时**立即完成集体建域**：通过同 Host Linux 抽象 Unix domain socket 完成会合（超时由 `AXSHMEM_MULTIPROCESS_TIMEOUT_MS` 控制），集体校验属性、为各 PE 创建对称 DDR 堆与可选硬件信号堆、建立并复核所有 C2C 对端窗口映射，待全部 PE 均成功后才使本 PE 就绪。发生可回滚的明确失败（如属性不一致、建堆 OOM 或 `AXCL_ERR_SHMEM_WINDOW_EXHAUSTED`）时，所有 PE 回滚已建堆与映射并释放进程初始化状态，可使用新的 `UniqueId` 重新初始化。

## 3. 执行模型

AXSHMEM 采用 **对称堆与单边 RMA** 执行模型，控制面与数据面职责分离，设备侧硬件与驱动操作均由设备侧本地库 `libax_shmem.so` 完成：

| 阶段 | 时机 | 作用 |
|---|---|---|
| 集体建域（Collective Init） | [axShmemInitWithAttr](../c/axshmem_api.md#axShmemInitWithAttr) | 跨 PE 校验属性、分配各 PE 对称 DDR 堆与可选 NeuLink 硬件信号堆、注册 Host 侧 `devPtr` 内存句柄、建链并复核全部 C2C 对端窗口后使 PE 就绪 |
| Host 阻塞 RMA 与同步 | 无后缀接口：`axShmemPut`、`Get`、`PutSignal`、`Put2D`、`Get2D`、`PutBatch`、`SignalUpdate`、`SignalWait`、`SignalWaitTimeout`、`SignalWaitBatch`、`Fence`、`Quiet`、`BarrierAll` | 在初始化 Context 默认 Stream 上执行并阻塞 Host 等待 Device Worker 返回执行结果。成功返回时 Put 源缓冲区可复用、Get 目的缓冲区已就绪；执行错误直接通过返回值报告 |
| Stream 异步 RMA 与同步 | `*OnStream` 变体，末尾传入 `axclrtStream`（传 `NULL` 选用初始化 Context 默认 Stream） | Host 发送异步请求后返回。显式 Stream 必须属于初始化 Context；该 Stream 的 Worker 入队错误、Runtime 执行错误及因前序错误导致的跳过均由源 Stream `axclrtSynchronizeStream` 归属并报告 |
| 集体退出 / 中止 | [axShmemFinalize](../c/axshmem_api.md#axShmemFinalize) 或 [axShmemAbort](../c/axshmem_api.md#axShmemAbort) | Finalize 集体排空在途任务、解除对端映射、清理剩余分配并销毁堆后释放本 PE；Abort 非集体关闭提交入口、请求取消本地等待并隔离域 |

建堆、对称分配与释放、建链和本地信号控制使用 PE 内部控制 Stream。阻塞式 `axShmemQuiet` 和 `axShmemBarrierAll` 在收到完成回复后，还会检查 Worker 记录的 SHMEM 执行错误。

启用信号堆时，每个 AX8860 PE 从 512 个槽中为屏障预留两组各 `nPes` 个槽，再为内部传输预留 2 个槽。用户槽数的理论上限为 `512 - 2 × nPes - 2`（4 PE 时 502，32 PE 上限时 446），实际还受设备可用资源限制。Host 参数 `symmetricSigCount` 上限为 4096，传入 0 时使用默认值 64。每次信号组分配成功后，全部槽位（含复用槽位）均清零。

用户信号等待由 Worker 在指定 Stream 内读取本地 16 位硬件槽并按 `AX_SHMEM_CMP_GE` 比较；等待期间可由其他 Stream 的信号更新或 NeuLink DMA 继续推进。`axShmemSignalWait` / `axShmemSignalWaitOnStream` 和 `axShmemSignalWaitBatch` / `axShmemSignalWaitBatchOnStream` 没有截止时间。`axShmemSignalWaitTimeout` / `axShmemSignalWaitTimeoutOnStream` 从 Worker 执行该任务并完成校验后按单调时钟计时，读取和超时均保持槽值不变。超时到期时会再次读取当前信号值，若已满足条件则返回成功，否则返回 `AXCL_ERR_SHMEM_TIMEOUT`。停止或隔离错误优先，底层读取错误原样传播。

异步 Stream 上的信号等待超时时，Stream 同步返回带 Device 来源编码的 `AX_SHMEM_DEVICE_ERROR(AXCL_ERR_SHMEM_TIMEOUT)`，同时域内保留首个 Worker 错误；当阻塞式 `axShmemQuiet`、`axShmemBarrierAll` 或 `axShmemFinalize` 检测到该错误时返回 `AXCL_ERR_SHMEM_TIMEOUT`。`axShmemGetAsyncError` 查询成功返回 `AXCL_SUCC`，并通过 `*err` 给出该 Host 错误码。显式 `axShmemAbort` 或多进程会合首次检测到 `AXCL_ERR_SHMEM_PEER_DEAD` 时，Host 会尽力向本地 Worker 发送带超时的停止通知；Worker 关闭也会唤醒用户等待。若对端故障尚未被发现、控制 Stream 繁忙或通知未送达，无期限等待仍可能持续。

批量等待接口 [axShmemSignalWaitBatch](../c/axshmem_api.md#axShmemSignalWaitBatch) / [axShmemSignalWaitBatchOnStream](../c/axshmem_api.md#axShmemSignalWaitBatchOnStream) 按提交顺序检查各项，不提供逐项超时参数。

`maxSingleHeapBytes` 是建域前的窗口规划快照。完整静态拓扑下，先求本设备到每个在线远端芯片的最大 DDR 窗宽，再取其中最小值，并受 `0xfffff000` 字节上限约束。在线目标仅有寄存器窗口时共同值为 0。缺少完整拓扑或仅本地芯片在线时，规划默认值为 2 GiB。所选 PE 之间能否成功建立连接还取决于其实际堆物理地址、固定映射覆盖范围与可用动态映射。

可用信号槽和窗口计数的未知值为 `UINT32_MAX`。远端硬件信号需要稳定的寄存器窗口。对端异常断开由控制通道主动通知，后续提交会收到错误，应用无需轮询来触发故障隔离；断连发生到被检测到之间存在异步延迟，已提交 DMA 的完成以及被终止进程的物理页回收顺序取决于设备和驱动。

C2C 窗口由底层驱动管理，运行期间的映射稳定性取决于底层驱动。驱动报告窗口资源不足、窗口被驱逐或建链时无法复核全部对端映射时返回 `AXCL_ERR_SHMEM_WINDOW_EXHAUSTED`；远端不可达返回 `AXCL_ERR_SHMEM_PEER_UNREACHABLE`，越界或超过 NeuLink 地址范围返回 `AXCL_ERR_SHMEM_OUT_OF_BOUNDS`。无后缀阻塞接口通过返回值直接报告设备执行错误；`*OnStream` 接口通过 Stream 同步或 [axShmemGetAsyncError](../c/axshmem_api.md#axShmemGetAsyncError) 报告。数据面仅使用 NeuLink DMA，不回退到其他 C2C 拷贝路径。

## 4. 调用约定与内存/信号模型

- **与 Runtime 异步操作混排**：同一条 Stream 可以交替提交 Runtime 异步操作（如 `axclrtMemsetAsync`）与 `axShmemPutBatchOnStream` 并保证按序执行。大批量或非连续批次为保证顺序可能增加一次 Host–Device 往返；无信号、同一目标 PE、本地源且源与目的均在单块分配内连续的批次可合并提交以省去该往返。
- **集体对称分配与释放**：[axShmemMalloc](../c/axshmem_api.md#axShmemMalloc)、[axShmemCalloc](../c/axshmem_api.md#axShmemCalloc)、[axShmemAlign](../c/axshmem_api.md#axShmemAlign) 和 [axShmemFree](../c/axshmem_api.md#axShmemFree) 在非零分配或释放非空指针时由全部 PE 按相同顺序、以相同参数调用。
  - 非零 `Malloc` / `Calloc` / `Align` 先排空本 PE 先前的 SHMEM 任务、在全员相同偏移上完成分配（`Calloc` 还会完成全员清零），并经 Host 协商一致后才返回，确保新分配块返回即可被跨域访问。
  - 非空 `axShmemFree` 先校验指针是否属于当前有效的对称分配，再排空本 PE 先前的 SHMEM 任务并在全员达成 Host 共识后才实际回收，防止空间复用时发生陈旧写入覆盖。[axShmemSignalFree](../c/axshmem_api.md#axShmemSignalFree) 同样在回收信号槽前排空在途信号操作。
  - 所有对称内存集体操作仅依赖 PE 级排空与 Host 共识，即使启用 `AX_SHMEM_INIT_FLAG_DISABLE_SIGNALHEAP` 禁用硬件信号堆也可正常使用。
  - 零大小分配（不含乘法溢出）在输出参数有效时本地成功并写入 `NULL`，不执行集体通信；`axShmemFree(NULL)` 也在本地直接成功，不执行集体通信。`axShmemCalloc` 乘法溢出返回 `AXCL_ERR_SHMEM_OUT_OF_BOUNDS`。
  - 可确认的局部失败（如单边 OOM 或 `Calloc` 清零明确失败）会在全员干净回滚，域保持可用；参数或调用顺序不一致返回 `AXCL_ERR_SHMEM_SYMMETRY_MISMATCH`；所有权无法确认的故障会隔离域。
- **对齐保证**：非零 `axShmemMalloc` 和 `axShmemCalloc` 成功时，内存句柄（`devPtr`）与设备物理地址均按 128 字节对齐。若请求更大对齐值 `A`，所有 PE 的对称堆句柄基址和物理堆基址对 `A` 取模须得到同一余数，才能用相同偏移同时对齐两种地址。此前的普通 Runtime 分配也会影响句柄基址。只要一个 PE 的余数不兼容，所有 PE 都返回 `AXCL_ERR_SHMEM_UNSUPPORT`、输出 NULL，本次请求不占用对称堆空间。业务允许 128 字节对齐时，可在各 PE 一致地改用 `axShmemMalloc`。
- **对称 `devPtr` 与远端寻址**：返回的 `symPtr` 是标准 AXCL 不透明 Device 内存句柄（`devPtr`），Host 不得解引用，可直接用于 AXSHMEM RMA、`axclrtMemcpy` 和 `axclrtEngine*`，并支持块内字节偏移运算，但必须通过 [axShmemFree](../c/axshmem_api.md#axShmemFree) 释放（不可调用 `axclrtFree`）。单边 Put/Get 中，远端参数（`remoteDst` / `remoteSrc`）传入本 PE 的对称 `devPtr`，运行时按对称堆偏移定位到目标 `pe`；本地参数（`localSrc` / `localDst`）可为对称 `devPtr` 或普通 [axclrtMalloc](../c/memory_api.md#axclrtMalloc) / [axclrtMallocCached](../c/memory_api.md#axclrtMallocCached) 缓冲区。
- **本地完成与跨 PE 可见性**：
  - 无后缀接口（如 [axShmemPut](../c/axshmem_api.md#axShmemPut)、[axShmemGet](../c/axshmem_api.md#axShmemGet)）在 Host 阻塞等待 Worker 执行完成；`*OnStream` 接口在 Host 发送完成后返回；
  - Host 需要确认本 PE 所有 Stream 上此前提交的 RMA 对目标 PE 可见时调用 [axShmemQuiet](../c/axshmem_api.md#axShmemQuiet)；在 Stream `B` 上调用 [axShmemQuietOnStream](../c/axshmem_api.md#axShmemQuietOnStream) 仅保序 Stream `B` 自身此前提交的 SHMEM 任务，若需让 `B` 排在 Stream `A` 之后须显式建立跨 Stream 依赖（`axclrtRecordEvent` / `axclrtStreamWaitEvent`）或调用 [axShmemFenceOnStream](../c/axshmem_api.md#axShmemFenceOnStream) / [axShmemBarrierAllOnStream](../c/axshmem_api.md#axShmemBarrierAllOnStream)。[axShmemFence](../c/axshmem_api.md#axShmemFence) 与 [axShmemFenceOnStream](../c/axshmem_api.md#axShmemFenceOnStream) 会汇合并保序本 PE 各 Stream 发往目标 `pe` 的先前生产者任务。
  - 发送 PE 可使用 `PutSignal` / `PutSignalOnStream` 通知接收 PE，接收 PE 使用 `SignalWait` / `SignalWaitOnStream` 按序消费数据。
  - [axShmemBarrierAll](../c/axshmem_api.md#axShmemBarrierAll) 与 [axShmemBarrierAllOnStream](../c/axshmem_api.md#axShmemBarrierAllOnStream) 先汇合本 PE 各 Stream 的先前 RMA，再使用内部保留硬件信号槽（双组交替以跨越 16 位相位边界）完成全域硬件屏障，不消耗用户 `symmetricSigCount` 配额。
- **NATIVE / Engine 互操作**：
  - [axShmemSignalPtr](../c/axshmem_api.md#axShmemSignalPtr) 查询已分配信号槽的地址。NATIVE 或 Userworker 生产者在 flags bit 0 置位时以 `localWindowPa` 写远端槽；接收方以自身 PE 为目标查询 `hwSlot`，用于本地硬件等待。相邻 16 位信号槽的地址间距为 4 字节。
  - [axShmemPtr](../c/axshmem_api.md#axShmemPtr) 在 `info.flags & 1`（`AX_SHMEM_PEER_ADDR_FLAG_DIRECT_ACCESS`）置位时返回可直接访问的 `localWindowPa`（包含固定与动态 DDR C2C 窗口别名）；当 `info.flags & 4`（`AX_SHMEM_PEER_ADDR_FLAG_DYNAMIC_WINDOW`）同时置位时，表示该别名基于动态 DDR C2C 窗口。
  - AX8860 可将对称缓冲区直接用作普通 Engine IO；设备侧 NATIVE 模块如需协同访问对称堆，可通过 `axShmemPtr` 获取设备侧地址元数据并配合设备侧 NATIVE 接口使用。
- **错误归属与异步错误查询**：AXSHMEM 遵循 AXCL 标准的 Stream 错误归属模型。无后缀阻塞接口直接返回提交或执行错误；`*OnStream` 接口返回 Host 发送结果，源 Stream 自身的 Worker 入队错误、Runtime 执行失败以及因前序错误导致的后续 SHMEM 任务跳过（例如 Stream `A` 上先前的非 SHMEM 错误导致 `PutOnStream(..., A)` 被跳过且远端内存未改动）均由源 Stream 同步 `axclrtSynchronizeStream(A)` 归属并报告，无关 Stream `B`（如 `axShmemQuietOnStream(B)`）不重复报告 `A` 的 Runtime 错误。当 SHMEM 操作在设备侧执行失败时，Worker 会在域上记录首个 SHMEM 错误，后续由阻塞式 `axShmemQuiet`、`axShmemBarrierAll`、`axShmemFinalize` 或 [axShmemGetAsyncError](../c/axshmem_api.md#axShmemGetAsyncError) 报告并关闭后续提交（不保证重放其他 Stream 的独立 Runtime 错误）。
- **资源隔离与安全退出**：[axShmemFinalize](../c/axshmem_api.md#axShmemFinalize) 与同 PE 并发提交线程安全互斥且不死锁：关闭新任务入口并等待已进入的提交返回后，在 `AXSHMEM_FINALIZE_TIMEOUT_MS`（默认 30 秒，上限 600 秒）内排空已跟踪的 Stream 与 Worker 状态，再按序完成全员排空、解除对端映射、清理剩余分配和销毁堆。任一阶段失败即停止后续阶段并隔离未确认资源。Finalize 执行期间调用 [axShmemAbort](../c/axshmem_api.md#axShmemAbort) 返回 `AXCL_ERR_SHMEM_BUSY`。

## 5. 接口支持范围与硬件限制

| 能力分类 | 接口 | 当前支持状态与限制 |
|---|---|---|
| 生命周期与建链 | `axShmemQueryDeviceCaps`、`axShmemGetUniqueId`、`axShmemSetAttrUniqueIdArgs`、`axShmemInitWithAttr`、`axShmemFinalize`、`axShmemAbort` | 支持同 Host 多进程（每进程一个 PE）；`nPes` 范围 `[1, 32]`；有效对称堆须 4 KiB 对齐且 `< 4 GiB`（默认 `256 MiB`，可由 `attr.symmetricHeapSize` 或 `AXSHMEM_SYMMETRIC_SIZE` 指定） |
| 拓扑与健康查询 | `axShmemMyPe`、`axShmemNPes`、`axShmemGetDevice`、`axShmemGetHeapInfo`、`axShmemPeAccessible`、`axShmemGetPartnerPe`、`axShmemPeerAlive`、`axShmemGetAsyncError` | 支持；覆盖单跳与硬件多跳 C2C 拓扑 |
| 对称内存管理 | `axShmemMalloc`、`axShmemCalloc`、`axShmemAlign`、`axShmemFree`、`axShmemPtr` | 全 PE 集体操作且不依赖硬件信号堆；保证 128 字节默认对齐；`Align` 接受 `[32, 2^31]` 内的 2 的幂，大于 128 字节的对齐取决于全域堆基址的余数；对称序列不一致返回 `AXCL_ERR_SHMEM_SYMMETRY_MISMATCH` |
| 单边 RMA | 无后缀阻塞版与 `*OnStream` 异步版成对提供：`Put`、`Get`、`PutSignal`、`Put2D`、`Get2D`、`PutBatch` | 支持；`PutBatch` 单次支持 `1..256` 笔操作 |
| 硬件信号与同步 | `axShmemSignalAlloc` / `Free`、`axShmemSignalInitLocal` / `ClearLocal` / `ReadLocal`、`axShmemSignalPtr`；无后缀阻塞版与 `*OnStream` 异步版成对提供：`SignalUpdate`、`SignalWait`、`SignalWaitTimeout`、`SignalWaitBatch`、`Fence`、`Quiet`、`BarrierAll` | 支持 16 位硬件信号（`AX_SHMEM_SIGNAL_SET` 与 `AX_SHMEM_CMP_GE`）；本地控制与批量等待单次上限 64 槽 |
| 版本与诊断 | `axShmemGetVersion`、`axShmemGetErrorString` | 可在初始化前调用 |

### 5.1. 同步范围和 Host 完成时点

| 调用 | 等待范围 | Host 成功返回时 |
|---|---|---|
| `axShmemQuiet()` | 本 PE 在所有 Stream 上此前提交的 RMA | 已实际执行的操作已完成，结果对目标 PE 可见。源 Stream 同步用于检查 Worker 拒绝入队或跳过执行的请求。 |
| `axShmemQuietOnStream(s)` | 仅 `s` 上此前提交的 SHMEM 任务（跨 Stream 保序须显式 Event / Fence / Barrier 依赖） | Host 已发送 Stream `s` 的单流排空请求；`s` 不要求重复报告其他 Stream 的 Runtime 错误 |
| `axShmemFence(pe)` / `axShmemFenceOnStream(pe, s)` | 本 PE 各 Stream 上此前发往目标 `pe` 的生产者任务 | 阻塞版已完成；Host 已发送 Stream `s` 的 OnStream 请求 |
| `axShmemBarrierAll()` | 各参与 PE 先汇合本 PE 各 Stream 的此前 RMA，再执行全域硬件屏障 | 所有 PE 已到达，屏障已完成 |
| `axShmemBarrierAllOnStream(s)` | 同一 PE 级汇合与全域硬件屏障，在本 PE 的 `s` 上排队 | Host 已发送屏障请求。`s` 上的后续任务须等全体 PE 到达 |

每一轮屏障都需要域中所有 PE 以相同顺序参与。每个 PE 使用独立进程与不同物理设备。

## 6. NVSHMEM 源码迁移样例

AXSHMEM SDK 仅安装 `axshmem.h`。应用包含 `<axshmem.h>` 并调用 `axShmem*`。源码目录 `host/sample/shmem_nvshmem/` 中的 `nvshmem.h` 是迁移样例的本地精简包装头文件，由该样例用 `#include "nvshmem.h"` 引入。SDK 和 Runtime 均不提供 `nvshmem_*` 或 `nvshmemx_*` API。

该样例中的 `nvshmem.h` 将 NVSHMEM Host/Stream 用法直接映射到 AXSHMEM 接口：`nvshmemx_init_attr` 直接转发到 `axShmemSetAttrUniqueIdArgs` 与 `axShmemInitWithAttr`（支持 `NVSHMEM_SYMMETRIC_SIZE`）；`nvshmem_malloc` / `calloc` / `align` / `free` 直接调用集体 `axShmem*` 内存接口；无后缀 `nvshmem_putmem` / `getmem` 调用阻塞式 `axShmemPut` / `axShmemGet`，`nvshmemx_*_on_stream` 调用 `axShmem*OnStream`。使用硬件信号请直接调用 AXSHMEM 接口，设备侧互操作可用 `axShmemPtr` 检查直访标志。

## 7. 部署约束

- Host 库 `libaxshmem.so`、AXCL Device Worker 与设备侧 `libax_shmem.so` 必须来自同一发布版本；版本不匹配时，建域可能返回 `AXCL_ERR_SHMEM_UNSUPPORT`；
- 当前面向 Linux 同 Host 的可达 C2C 域，要求所有参与 PE 位于同一 Host（每进程一个 PE）、使用互不相同的物理设备且设备间存在有效 C2C 路由（单跳或硬件多跳）；所有进程须具有相同的有效 UID 和网络命名空间；
- 在 AX8860 四芯 Gen5 ×4 环形拓扑上，应避免两组对角设备同时发起大块双向 Put（可能触发源流同步超时）；建议保留四 PE 域，分阶段每次只让一组对角设备双向传输，并在两侧源流同步完成后再启动另一组；
- `libaxshmem.so` 为可选链接组件（CMake 目标 `axcl::shmem`，pkg-config 文件 `axshmem.pc`，依赖 `axcl_rt`）；
- AXSHMEM 错误使用 `AXCL_SHMEM` 子模块 ID `0x5D`，可通过 [axShmemGetErrorString](../c/axshmem_api.md#axShmemGetErrorString) 查询错误描述。

## 8. 相关文档

- [AXSHMEM API](../c/axshmem_api.md)：AXSHMEM 公共接口的参数、返回值与调用示例；
- [集合通信](collective.md)：面向集体归约与 P2P 的 AXCCL 架构；
- [编程模型](programming.md)：Stream、Event 与异步提交的编程语义；
- [核心概念](concept.md)：Device、Context、Stream、Task、Event 的层级关系；
- [内存管理](memory.md)：Host / Device 内存与 `devPtr` 内存模型。
