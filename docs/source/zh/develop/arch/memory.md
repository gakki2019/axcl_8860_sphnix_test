# 内存管理

本文介绍 AXCL 在主从架构下的内存模型，以及内存分配、数据搬运和同步边界相关的 runtime API。

在单 SoC 场景中，应用通常面对本地操作系统、本地进程地址空间和本地设备内存层次。AXCL 面向主从架构，Host 侧运行应用和 AXCL runtime，Device 侧提供 AI 计算、媒体处理等硬件能力；两侧地址空间不同，跨端数据访问由 AXCL runtime API 完成。

与单 SoC 场景相比，AXCL 的内存管理更强调 Host 和 Device 之间的边界。Host 虚拟地址和 Device 内存地址具有不同语义，`devPtr` 是由 AXCL Runtime 管理的设备内存地址，用于 AXCL API，支持在单块分配或注册范围内进行字节偏移运算，但不可在 Host 侧解引用，也并非 Device PA 或 Device VA。

AXCL 提供同步和异步两类拷贝接口，用于在 Host / Device 之间搬运数据。同步拷贝接口返回时，本次拷贝已经完成；异步拷贝接口返回时，拷贝只是已经提交，数据是否可用需要通过对应的 Stream、Event 或 Device 同步接口确认。

```{image} ../../asserts/memory.svg
:alt: AXCL Host-Device 内存关系示意图
:align: center
```

上图展示 AXCL 主从架构下的基本内存访问边界：

- Host 应用只能直接访问 Host buffer；
- Device memory 不能在 Host 中直接解引用，需要通过 AXCL runtime API 完成 Host / Device 数据搬运。

## 1. 内存对象

### 1.1. Device 内存

AXCL 提供 [axclrtMalloc](../c/memory_api.md#axclrtMalloc) 和 [axclrtMallocCached](../c/memory_api.md#axclrtMallocCached) 在调用线程当前 Context 所属的 Device 上分配内存，并通过 `devPtr` 返回已分配内存的设备内存基地址。两个接口返回的是同一种设备内存地址，区别仅在于是否带 cache。`devPtr` 既不是 Device 物理地址（Device PA），也不是 Device 虚拟地址（Device VA），不能直接传给 NATIVE SDK 接口；转换方法参见 [外部 Device 内存互操作](memory.md#memory-external-device-memory)。

| 操作 | API | 说明 |
|---|---|---|
| 分配 Device 内存 | [axclrtMalloc](../c/memory_api.md#axclrtMalloc) | 分配不带 cache（非 cached）的物理连续 Device 内存，Device CPU 与 NPU / DMA 之间无需用户维护 cache 一致性 |
| 分配 cached Device 内存 | [axclrtMallocCached](../c/memory_api.md#axclrtMallocCached) | 分配带 cache（cached）的物理连续 Device 内存，cached 属性可通过 [axclrtPointerGetAttributes](../c/memory_api.md#axclrtPointerGetAttributes) 查询。需要时使用 [axclrtMemFlush](../c/memory_api.md#axclrtMemFlush) 和 [axclrtMemInvalidate](../c/memory_api.md#axclrtMemInvalidate) 维护 cache 一致性 |
| 释放 Device 内存 | [axclrtFree](../c/memory_api.md#axclrtFree) | 释放 `axclrtMalloc` / `axclrtMallocCached` 分配的内存，或释放 `axclrtIpcMemImportByKey` 导入的本地设备内存地址映射 |

```{important}
- `devPtr` 不是 Host 进程中的可访问地址，不能在 Host 侧解引用，也不是 Device PA 或 Device VA。
- 支持在单块分配或注册范围内对 `devPtr` 进行字节偏移运算（如 `(uint8_t *)devPtr + offset`），偏移后的设备内存地址可用于数据搬运、置位、比较、cache 维护、推理及地址导出等操作。
- [axclrtFree](../c/memory_api.md#axclrtFree)、[axclrtIpcMemGetExportKey](../c/memory_api.md#axclrtIpcMemGetExportKey) 和 [axclrtMemUnmapDevAddr](../c/memory_api.md#axclrtMemUnmapDevAddr) 必须传入分配、导入或注册时返回的基地址，偏移后的地址会被拒绝。
- 频繁分配和释放会降低性能，建议尽量预先分配内存。
```

### 1.2. Host 内存

AXCL 提供 [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost) 在 Host 侧分配内存，并由 Host 应用直接读写。

| 操作 | API | 说明 |
|---|---|---|
| 分配 Host 虚拟内存 | [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost) | 分配已为 AXCL 数据传输准备好的 Host 内存，Host 访问方式与 `malloc` 分配的内存相同 |
| 释放 Host 虚拟内存 | [axclrtFreeHost](../c/memory_api.md#axclrtFreeHost) | 释放 `axclrtMallocHost` 分配的内存 |

```{note}
1. 支持使用标准库 `malloc` 分配的内存用于 Host ↔ Device 拷贝，但推荐使用 [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost)：`malloc` 分配的内存在每次传输时都要 pin 和 unpin，而 [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost) 分配的内存已为 DMA 准备好。其属性可通过 [axclrtPointerGetAttributes](../c/memory_api.md#axclrtPointerGetAttributes) 查询。
2. Host 内存需要按分配接口配对释放：[axclrtMallocHost](../c/memory_api.md#axclrtMallocHost) 分配的内存使用 [axclrtFreeHost](../c/memory_api.md#axclrtFreeHost) 释放；标准库 `malloc` 分配的内存使用标准库 `free` 释放。两组接口不能混用。
3. [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost) 分配的内存属于进程，不属于某个 Device 或 Context。分配和释放时都不需要当前 Context，但进程内至少需要有一个可用的已激活 Device。该内存可用于进程内任意已激活的 Device，在被释放或进程内最后一个已激活的 Device 被释放之前一直有效。
```

```{important}
- 调用 [axclrtFreeHost](../c/memory_api.md#axclrtFreeHost) 前，必须确保所有使用该内存的异步操作已经完成。
- [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost) / [axclrtFreeHost](../c/memory_api.md#axclrtFreeHost) 需要与关闭设备的操作以及 [axclFinalize](../c/system_api.md#axclFinalize) 串行调用。关闭设备的操作包括 [axclrtResetDevice](../c/device_api.md#axclrtResetDevice)、[axclrtResetDeviceForce](../c/device_api.md#axclrtResetDeviceForce)，以及释放设备最后一个激活引用的 [axclrtDestroyContext](../c/context_api.md#axclrtDestroyContext)。
```

### 1.3. 外部 Device 内存

NATIVE SDK 接口（例如 `AX_XXX_YYYY` 类接口）使用 Device 物理地址和 Device 虚拟地址描述内存，与 AXCL 的设备内存地址（`devPtr`）不同。AXCL 提供以下接口，在两者之间转换同一块 Device 内存，使 NATIVE SDK 接口和 AXCL runtime API 可以配合使用。地址和大小通过 [axclrtDevMemDesc](../c/reference/struct.md#axclrtDevMemDesc) 传递。

| 操作 | API | 说明 |
|---|---|---|
| 导出 Device 地址 | [axclrtMemGetDevAddr](../c/memory_api.md#axclrtMemGetDevAddr) | 由 `devPtr` 导出 Device 物理地址和虚拟地址，供 NATIVE SDK 接口使用 |
| 注册外部 Device 内存 | [axclrtMemMapDevAddr](../c/memory_api.md#axclrtMemMapDevAddr) | 将 NATIVE SDK 接口返回的 Device 物理地址和虚拟地址注册为设备内存地址（`devPtr`） |
| 注销外部 Device 内存 | [axclrtMemUnmapDevAddr](../c/memory_api.md#axclrtMemUnmapDevAddr) | 注销由 `axclrtMemMapDevAddr` 注册的设备内存基地址（`devPtr`） |
| 查询地址范围 | [axclrtMemGetAddressRange](../c/memory_api.md#axclrtMemGetAddressRange) | 查询 `devPtr` 所属分配或注册的基地址和总大小 |

```{important}
- [axclrtMemMapDevAddr](../c/memory_api.md#axclrtMemMapDevAddr) 只创建设备内存地址（`devPtr`），不创建 NATIVE 虚拟地址映射，也不接管外部内存的所有权。传入的物理地址必须是 Device 物理地址，不能是 `devPtr`；调用者需要保证物理地址和虚拟地址对应同一块有效内存。
- [axclrtMemUnmapDevAddr](../c/memory_api.md#axclrtMemUnmapDevAddr) 只注销该设备内存地址，不释放 NATIVE 内存。外部内存需要在所有使用该设备内存地址的操作完成后，通过对应的 NATIVE SDK 接口释放。
- 设备被 reset 后，该设备上已注册的设备内存地址全部失效，不能再使用，也不能再传给 [axclrtMemUnmapDevAddr](../c/memory_api.md#axclrtMemUnmapDevAddr)。
```

典型调用流程参见 [外部 Device 内存互操作](memory.md#memory-external-device-memory)。

### 1.4. 跨进程共享内存

AXCL 提供以下接口，在多个进程之间共享同一块 Device 内存。分配内存的进程（Producer）导出 IPC Key，其他进程（Consumer）凭 IPC Key 导入，得到本进程内可用的设备内存基地址（`devPtr`）。双方访问的是同一块 Device 内存，不需要拷贝数据。

| 操作 | API | 说明 |
|---|---|---|
| 导出 | [axclrtIpcMemGetExportKey](../c/memory_api.md#axclrtIpcMemGetExportKey) | Producer 导出本进程通过 `axclrtMalloc` / `axclrtMallocCached` 分配的设备内存基地址，得到 IPC Key。同一分配同一时刻最多只有一个已导出的 Key。导入得到的设备内存地址、`axclrtMemMapDevAddr` 注册的设备内存地址以及 AXSHMEM 对称堆中的设备内存地址均不能导出。 |
| 设置导入白名单 | [axclrtIpcMemSetImportPid](../c/memory_api.md#axclrtIpcMemSetImportPid) | Producer 设置允许导入该 IPC Key 的进程（Host TGID）。每次调用都会替换之前的白名单。如需跳过白名单检查，改为在导出时使用 [AXCL_IPC_EXPORT_FLAG_DISABLE_PID_VALIDATION](../c/reference/macro.md#AXCL_IPC_EXPORT_FLAG_DISABLE_PID_VALIDATION) |
| 查询 Host TGID | [axclrtDeviceGetBareTgid](../c/device_api.md#axclrtDeviceGetBareTgid) | Consumer 查询自身在初始 PID 命名空间中的 TGID，供 Producer 设置白名单 |
| 导入 | [axclrtIpcMemImportByKey](../c/memory_api.md#axclrtIpcMemImportByKey) | Consumer 凭 IPC Key 导入，得到本进程的设备内存基地址（`devPtr`）。拥有该内存的 Device 必须已在 Consumer 进程中激活。每次导入持有一个 IPC 引用，并返回一个新的基地址 |
| 关闭 | [axclrtIpcMemClose](../c/memory_api.md#axclrtIpcMemClose) | Producer 和 Consumer 各自释放 IPC 引用，每次导出或导入对应一次调用。Producer 关闭该 Key 后，新的导入会失败 |

```{important}
- 共享内存的生命周期由 Producer 决定。Producer 不得在所有 Consumer 使用结束前释放该内存，否则 Consumer 的 Device 访问结果未定义。Consumer 关闭 IPC Key 或释放设备内存地址，不会延长 Producer 内存的生命周期。
- 对同一个 IPC Key，所有 Consumer 应先于 Producer 调用 [axclrtIpcMemClose](../c/memory_api.md#axclrtIpcMemClose)。
- Consumer 调用 [axclrtFree](../c/memory_api.md#axclrtFree) 只释放本进程的本地设备内存地址映射，不释放 Device 物理内存。每次导入都必须同时通过 [axclrtIpcMemClose](../c/memory_api.md#axclrtIpcMemClose) 和 [axclrtFree](../c/memory_api.md#axclrtFree) 释放。
- 白名单中的 TGID 仅对添加时已在运行的进程生效，因此需在 Consumer 启动后再设置白名单。
- 在 Docker、Kubernetes 等容器环境中，白名单必须使用 [axclrtDeviceGetBareTgid](../c/device_api.md#axclrtDeviceGetBareTgid) 返回的 Host TGID，不能使用 `getpid` 返回的容器内 PID。
```

典型调用流程参见 [跨进程共享内存](memory.md#memory-ipc-shared-memory)。

## 2. 数据搬运

典型任务流程通常包含 Host 准备输入、Host-to-Device 拷贝、Device 侧任务执行、Device-to-Host 拷贝四个阶段。

以 CNN 检测模型为例，Host 将输入图像拷贝到 Device，Device 完成推理后，再将检测结果拷贝回 Host。

```{image} ../../asserts/memory_cnn_flow.svg
:alt: CNN 检测模型 Host-Device 数据搬运示意图
:align: center
```

### 2.1. 拷贝方向

AXCL 使用 [axclrtMemcpyKind](../c/reference/enum.md#axclrtMemcpyKind) 描述拷贝方向：

| 拷贝类型 | 方向 |
|---|---|
| [AXCL_MEMCPY_HOST_TO_HOST](../c/reference/enum.md#AXCL_MEMCPY_HOST_TO_HOST) | Host 虚拟内存到 Host 虚拟内存 |
| [AXCL_MEMCPY_HOST_TO_DEVICE](../c/reference/enum.md#AXCL_MEMCPY_HOST_TO_DEVICE) | Host 虚拟内存到 Device 内存（`devPtr`） |
| [AXCL_MEMCPY_DEVICE_TO_HOST](../c/reference/enum.md#AXCL_MEMCPY_DEVICE_TO_HOST) | Device 内存（`devPtr`）到 Host 虚拟内存 |
| [AXCL_MEMCPY_DEVICE_TO_DEVICE](../c/reference/enum.md#AXCL_MEMCPY_DEVICE_TO_DEVICE) | Device 内存到 Device 内存，可在同一 Device 内，或同卡内已启用 Peer Access 的两个 Device 之间 |

拷贝涉及的 Device 内存必须属于当前 Context 所属的 Device（[axclrtMemcpy](../c/memory_api.md#axclrtMemcpy)），或 Stream 所属的 Device（[axclrtMemcpyAsync](../c/memory_api.md#axclrtMemcpyAsync)）。两个 Device 之间的 Device-to-Device 拷贝除外，参见 [设备间拷贝](memory.md#memory-inter-device-copy)。

<a id="memory-synchronous-copy"></a>

### 2.2. 同步拷贝

[axclrtMemcpy](../c/memory_api.md#axclrtMemcpy) 是同步拷贝接口，支持所有拷贝方向。调用成功返回表示本次拷贝已经完成。调用线程必须已有当前 Context。

以下示例展示核心调用顺序，省略 [axclInit](../c/system_api.md#axclInit) / [axclFinalize](../c/system_api.md#axclFinalize) 和错误码检查。

```c
void *hostMem = NULL;
void *devMem = NULL;
size_t size = 1024 * 1024;

axclrtSetDevice(0);

axclrtMallocHost(&hostMem, size);
axclrtMalloc(&devMem, size, AXCL_MEM_MALLOC_HUGE_FIRST);

/* Host 侧填充 hostMem 后，同步拷贝到 Device。 */
axclrtMemcpy(devMem, hostMem, size, AXCL_MEMCPY_HOST_TO_DEVICE);

axclrtFree(devMem);
axclrtFreeHost(hostMem);
axclrtResetDevice(0);
```

<a id="memory-asynchronous-copy"></a>

### 2.3. 异步拷贝

[axclrtMemcpyAsync](../c/memory_api.md#axclrtMemcpyAsync) 把拷贝提交到指定 [axclrtStream](../c/reference/struct.md#axclrtStream)。拷贝与该 Stream 中的其他 Task 按提交顺序执行，Host-to-Host 拷贝也是如此。

```c
axclrtStream stream;
void *hostIn = NULL;
void *hostOut = NULL;
void *devIn = NULL;
void *devOut = NULL;
size_t size = 1024 * 1024;

axclrtSetDevice(0);
axclrtCreateStream(&stream);

axclrtMallocHost(&hostIn, size);
axclrtMallocHost(&hostOut, size);
axclrtMalloc(&devIn, size, AXCL_MEM_MALLOC_HUGE_FIRST);
axclrtMalloc(&devOut, size, AXCL_MEM_MALLOC_HUGE_FIRST);

/* H2D 拷贝进入 stream。 */
axclrtMemcpyAsync(devIn, hostIn, size, AXCL_MEMCPY_HOST_TO_DEVICE, stream);

/* 同一 stream 中后续推理会在 H2D 拷贝之后执行，并写入 devOut。 */
axclrtEngineExecuteAsync(..., stream);

/* D2H 拷贝会在前序推理写入 devOut 之后执行。 */
axclrtMemcpyAsync(hostOut, devOut, size, AXCL_MEMCPY_DEVICE_TO_HOST, stream);

/* 等待 stream 中所有已提交任务完成。 */
axclrtSynchronizeStream(stream);

axclrtFree(devOut);
axclrtFree(devIn);
axclrtFreeHost(hostOut);
axclrtFreeHost(hostIn);
axclrtDestroyStream(stream);
axclrtResetDevice(0);
```

```{important}
- [axclrtMemcpyAsync](../c/memory_api.md#axclrtMemcpyAsync) 成功返回时，拷贝只是提交到了该 Stream，数据可能尚未拷贝。可通过同步该 Stream、等待在拷贝之后记录到该 Stream 上的 Event，或同步 Device 来确认完成。
- Device 接受或执行该拷贝时产生的错误，由该 Stream 上的下一次 [axclrtSynchronizeStream](../c/stream_api.md#axclrtSynchronizeStream) 返回。
- 在拷贝完成前，源内存和目标内存都必须保持有效；在此之前不得读取目标内存，也不得释放任一缓冲区。
```

<a id="memory-2d-copy"></a>

### 2.4. 二维拷贝

[axclrtMemcpy2d](../c/memory_api.md#axclrtMemcpy2d) 和 [axclrtMemcpy2dAsync](../c/memory_api.md#axclrtMemcpy2dAsync) 在 Host 与 Device 内存之间拷贝一个二维矩形：共 `height` 行，每行 `width` 字节，源和目的各自按 `spitch` / `dpitch` 换行，行与行之间的填充区（padding）不读不写。适用于图像行对齐、按固定间距存放的多段数据等场景，一次调用代替逐行拷贝。

二维拷贝只支持 [AXCL_MEMCPY_HOST_TO_DEVICE](../c/reference/enum.md#AXCL_MEMCPY_HOST_TO_DEVICE) 和 [AXCL_MEMCPY_DEVICE_TO_HOST](../c/reference/enum.md#AXCL_MEMCPY_DEVICE_TO_HOST)。同步、异步接口的完成语义和 Device 归属规则与一维拷贝相同。

```c
/* 把 Host 上按 1024 字节换行的 1000 x 256 矩形，拷贝到 Device 上按 2048 字节换行的位置。 */
axclrtMemcpy2d(devMem, 2048, hostMem, 1024, 1000, 256, AXCL_MEMCPY_HOST_TO_DEVICE);
```

```{important}
- 每一端的跨度为 `(height - 1) * pitch + width` 字节。Device 端的跨度必须落在同一块 Device 内存分配内；Host 端的跨度（包括 padding）必须是已映射的内存，Device-to-Host 拷贝时还必须可写。
- 拷贝完成前，CPU 不能读写 Host 端跨度内的任何字节，包括 padding。
- 在非 DMA coherent 的设备上（例如 AX8860 本片设备），Device-to-Host 二维拷贝的目的内存需要使用 [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost) 分配；写入普通 `malloc` 内存会返回 `AXCL_ERR_COMM_UNSUPPORT`（两端 pitch 都等于 `width` 或只有一行时不受此限制）。
- 行很短、行数很多时，拷贝速度明显低于相同数据量的一次连续拷贝。
```

<a id="memory-batch-copy"></a>

### 2.5. 批量拷贝

[axclrtMemcpyBatch](../c/memory_api.md#axclrtMemcpyBatch) 和 [axclrtMemcpyBatchAsync](../c/memory_api.md#axclrtMemcpyBatchAsync) 在一次调用里搬运多个互不相关的内存段：第 i 段把 `sizes[i]` 字节从 `srcs[i]` 拷贝到 `dsts[i]`，一次最多 256 段。两侧地址都不连续、各段长度又不相同时（例如一组尺寸不等的 Tensor、散落存放的多个 ROI），无法用二维拷贝的固定行距描述，批量拷贝一次调用即可代替逐段调用，省去每段一次 Host-Device 往返。

每段内存位于何处由 `attrs` 声明，`attrsIndexes` 指出每条声明从第几段开始生效，因此相邻的多段可以共用一条声明：

```c
/* 8 段：第 0 ~ 2 段用 attrs[0] 的位置声明，第 3 ~ 7 段用 attrs[1] 的。 */
size_t attrsIndexes[2] = {0, 3};
axclrtMemcpyBatch(dsts, srcs, sizes, 8, attrs, attrsIndexes, 2);
```

声明的位置必须与指针的实际类型一致，三者互不兼容：[axclrtMallocHost](../c/memory_api.md#axclrtMallocHost) 分配的内存是 `AXCL_MEM_LOCATION_TYPE_HOST`，`malloc` 等普通内存是 `AXCL_MEM_LOCATION_TYPE_UNREGISTERED`，[axclrtMalloc](../c/memory_api.md#axclrtMalloc) / [axclrtMallocCached](../c/memory_api.md#axclrtMallocCached) 分配的内存是 `AXCL_MEM_LOCATION_TYPE_DEVICE`，声明与实际不符返回 `AXCL_ERR_RT_ILLEGAL_PARAM`。指针类型不确定时可用 [axclrtPointerGetAttributes](../c/memory_api.md#axclrtPointerGetAttributes) 查询。Device 端声明里的 `id` 是逻辑设备 ID。

同步、异步接口的完成语义和 Device 归属规则与一维拷贝相同：[axclrtMemcpyBatch](../c/memory_api.md#axclrtMemcpyBatch) 的 Device 端必须属于当前 Context 所属的 Device，[axclrtMemcpyBatchAsync](../c/memory_api.md#axclrtMemcpyBatchAsync) 的 Device 端必须属于 Stream 所属的 Device，并与该 Stream 上的其他任务按提交顺序执行。

以下示例把 Host 上 64 个 4 KiB 的数据块拷贝到 Device 内存中间隔 8 KiB 排列的 64 个位置，再拷贝回 Host。段与段之间的间隙不会被写入。示例省略 [axclInit](../c/system_api.md#axclInit) / [axclFinalize](../c/system_api.md#axclFinalize) 和错误码检查。

```c
#define SEGMENTS 64
#define SEG_SIZE 4096
#define SEG_STRIDE 8192

void *hostSrc = NULL;
void *hostDst = NULL;
void *devMem = NULL;
void *dsts[SEGMENTS];
void *srcs[SEGMENTS];
size_t sizes[SEGMENTS];
axclrtMemcpyBatchAttr attrs[1];
size_t attrsIndexes[1] = {0};

axclrtSetDevice(0);

axclrtMallocHost(&hostSrc, SEGMENTS * SEG_SIZE);
axclrtMallocHost(&hostDst, SEGMENTS * SEG_SIZE);
axclrtMalloc(&devMem, SEGMENTS * SEG_STRIDE, AXCL_MEM_MALLOC_HUGE_FIRST);

/* Host -> Device：Host 上连续存放，Device 上按 SEG_STRIDE 间隔排列。一条声明覆盖全部段。 */
memset(attrs, 0, sizeof(attrs));
attrs[0].dstLoc.type = AXCL_MEM_LOCATION_TYPE_DEVICE;
attrs[0].dstLoc.id = 0;
attrs[0].srcLoc.type = AXCL_MEM_LOCATION_TYPE_HOST;
attrs[0].srcLoc.id = -1;
for (size_t i = 0; i < SEGMENTS; i++) {
    dsts[i] = (uint8_t *)devMem + i * SEG_STRIDE;
    srcs[i] = (uint8_t *)hostSrc + i * SEG_SIZE;
    sizes[i] = SEG_SIZE;
}
axclrtMemcpyBatch(dsts, srcs, sizes, SEGMENTS, attrs, attrsIndexes, 1);

/* Device -> Host：方向相反，两条位置声明互换。 */
attrs[0].dstLoc.type = AXCL_MEM_LOCATION_TYPE_HOST;
attrs[0].dstLoc.id = -1;
attrs[0].srcLoc.type = AXCL_MEM_LOCATION_TYPE_DEVICE;
attrs[0].srcLoc.id = 0;
for (size_t i = 0; i < SEGMENTS; i++) {
    dsts[i] = (uint8_t *)hostDst + i * SEG_SIZE;
    srcs[i] = (uint8_t *)devMem + i * SEG_STRIDE;
}
axclrtMemcpyBatch(dsts, srcs, sizes, SEGMENTS, attrs, attrsIndexes, 1);

axclrtFree(devMem);
axclrtFreeHost(hostDst);
axclrtFreeHost(hostSrc);
axclrtResetDevice(0);
```

[axclrtMemcpyBatchAsync](../c/memory_api.md#axclrtMemcpyBatchAsync) 把同样的两批拷贝提交到一个 Stream，并在该 Stream 上按提交顺序执行。每次调用返回后即可重新填写参数数组，但在同步该 Stream 之前，`hostSrc`、`hostDst` 和 `devMem` 必须保持有效，且不能访问 Host 内存。

```c
axclrtStream stream;

axclrtCreateStream(&stream);

/* 按上文填好 Host -> Device 的 attrs、dsts、srcs 和 sizes 后提交。 */
axclrtMemcpyBatchAsync(dsts, srcs, sizes, SEGMENTS, attrs, attrsIndexes, 1, stream);

/* 数组可以立即复用：按上文改填为 Device -> Host 后再次提交。 */
axclrtMemcpyBatchAsync(dsts, srcs, sizes, SEGMENTS, attrs, attrsIndexes, 1, stream);

/* 等待两批拷贝完成。返回之前不能访问 hostSrc 或 hostDst。 */
axclrtSynchronizeStream(stream);

axclrtDestroyStream(stream);
```

```{important}
- 整批只能是一个方向，Host-to-Device 或 Device-to-Host，不能在一批中混用。本版本不支持 Host-to-Host 和 Device-to-Device，传入返回 `AXCL_ERR_RT_UNSUPPORT`。
- 各段互相独立，可以并发、乱序执行。任意两段的目的范围不能重叠，目的范围也不能与任何源范围重叠，否则结果未定义；runtime 不做这项检查。
- 每段的 Device 端范围必须完整落在同一块 Device 内存分配内。`sizes` 某项为 0 表示跳过该段；在 `sizes` 非空且 `numBatches` 合法的前提下，全为 0 时调用直接返回 `AXCL_SUCC`，不检查其他参数。
- 失败时源和目的内存的内容都不确定。一批拷贝可能中途停止：可能已经执行了若干个前导段（数量不报告），其余段从未开始。必须把整批作为一个整体重试或放弃，不要假定任何前缀已经生效。`AXCL_ERR_COMM_TIMEOUT` 在这里也**不**表示没有搬运任何数据。
- 若提交调用在请求已发出后的收尾步骤返回错误，该批次仍可能正在执行；安全起见，即使 [axclrtMemcpyBatchAsync](../c/memory_api.md#axclrtMemcpyBatchAsync) 返回失败，在同步 `stream` 之前也不要释放或访问相关源和目的缓冲区。
- 分段越多、每段越短，相同数据量的耗时越长于一次连续拷贝。条件允许时请合并相邻的段。
```

<a id="memory-inter-device-copy"></a>

### 2.6. 设备间拷贝

两个 Device 之间的 Device-to-Device 拷贝在当前 Device（[axclrtMemcpy](../c/memory_api.md#axclrtMemcpy)）或 Stream 所属的 Device（[axclrtMemcpyAsync](../c/memory_api.md#axclrtMemcpyAsync)）上执行。该 Device 必须拥有源内存或目标内存之一，并且必须已通过 [axclrtDeviceEnablePeerAccess](../c/device_api.md#axclrtDeviceEnablePeerAccess) 开启从该 Device 到另一 Device 的 Peer Access。Peer Access 是单向的，作用于整个进程，并在调用 [axclrtDeviceDisablePeerAccess](../c/device_api.md#axclrtDeviceDisablePeerAccess) 之前一直保持开启。[axclrtDeviceCanAccessPeer](../c/device_api.md#axclrtDeviceCanAccessPeer) 用于查询该能力，要求源 Device 已激活。设备间直接拷贝只支持同一张加速卡上的 Device；不同加速卡上的 Device 之间直接拷贝返回错误，需经 Host 中转。

以下示例演示将 Device 0 上的内存复制到 Device 1。应用先激活 Device 0，确认两个 Device 之间支持 Peer Access，再分别开启两个方向的访问权限。以下代码省略错误处理。

```c
axclInit(NULL);

/* 先激活 Device 0；能力查询需要在已激活的 Device 上执行。 */
axclrtSetDevice(0);

int32_t canAccessPeer = 0;
axclrtDeviceCanAccessPeer(&canAccessPeer, 0, 1);
if (canAccessPeer == 1) {
    uint32_t reserved = 0U;

    axclrtDeviceEnablePeerAccess(1, reserved);

    void *dev0Mem = NULL;
    axclrtMalloc(&dev0Mem, 10, AXCL_MEM_MALLOC_NORMAL_ONLY);

    axclrtSetDevice(1);
    axclrtDeviceEnablePeerAccess(0, reserved);

    void *dev1Mem = NULL;
    axclrtMalloc(&dev1Mem, 10, AXCL_MEM_MALLOC_NORMAL_ONLY);

    /* 拷贝在当前 Device 1 上执行：Device 1 拥有目标内存，并已开启到 Device 0 的 Peer Access。 */
    axclrtMemcpy(dev1Mem, dev0Mem, 10, AXCL_MEMCPY_DEVICE_TO_DEVICE);

    axclrtDeviceDisablePeerAccess(0);
    axclrtFree(dev1Mem);
    axclrtResetDevice(1);

    /* 通过 axclrtSetDevice 切回 Device 0 会再增加一次引用，因此需要释放两次。 */
    axclrtSetDevice(0);
    axclrtDeviceDisablePeerAccess(1);
    axclrtFree(dev0Mem);
    axclrtResetDevice(0);
    axclrtResetDevice(0);
} else {
    axclrtResetDevice(0);
}

axclFinalize();
```

<a id="memory-external-device-memory"></a>

### 2.7. 外部 Device 内存互操作

以下示例展示 AXCL 内存与 NATIVE SDK 接口之间互相传递内存的两个方向，`AX_XXX_YYYY` 表示 NATIVE SDK 接口。以下代码省略错误码检查。

AXCL 分配的内存传给 NATIVE SDK 接口：

```c
void *devMem = NULL;
axclrtDevMemDesc desc = {0};
size_t size = 1024 * 1024;

axclrtSetDevice(0);
axclrtMalloc(&devMem, size, AXCL_MEM_MALLOC_HUGE_FIRST);

/* 导出 devMem 对应的 Device 物理地址和虚拟地址。access_size 为 0 表示导出到该分配末尾。 */
axclrtMemGetDevAddr(devMem, 0, &desc);

/* 将 Device 地址传给 NATIVE SDK 接口。接口执行期间，devMem 必须保持有效。 */
AX_XXX_YYYY(..., desc.device_pa, desc.device_va, ...);

axclrtFree(devMem);
axclrtResetDevice(0);
```

NATIVE SDK 接口输出的内存交给 AXCL 使用：

```c
void *hostMem = NULL;
void *devMem = NULL;
axclrtDevMemDesc desc = {0};
uint64_t phyAddr = 0;
uint64_t virAddr = 0;
size_t size = 1024 * 1024;

axclrtSetDevice(0);
axclrtMallocHost(&hostMem, size);

/* NATIVE SDK 接口输出一块内存，得到 Device 物理地址 phyAddr 和虚拟地址 virAddr。virAddr 可以为 0。 */
AX_XXX_YYYY(..., &phyAddr, &virAddr, ...);

desc.device_id = 0;
desc.device_pa = phyAddr;
desc.device_va = virAddr;
desc.size = size;

/* 将这块内存注册为设备内存地址（devPtr），之后可传给 AXCL runtime API。 */
axclrtMemMapDevAddr(&desc, &devMem);
axclrtMemcpy(hostMem, devMem, size, AXCL_MEMCPY_DEVICE_TO_HOST);

/* 先注销设备内存地址，再通过 NATIVE SDK 接口释放这块内存。 */
axclrtMemUnmapDevAddr(devMem);
AX_XXX_YYYY_Release(...);

axclrtFreeHost(hostMem);
axclrtResetDevice(0);
```

<a id="memory-ipc-shared-memory"></a>

### 2.8. 跨进程共享内存

以下示例展示 Producer 进程分配内存，Consumer 进程导入并读取。两个进程之间传递 TGID 和 IPC Key 的方式由应用自行选择，示例中用 `send_to_xxx` / `receive_from_xxx` 表示。以下代码省略错误码检查。

Producer 进程：

```c
void *devMem = NULL;
char key[AXCL_IPC_KEY_MAX_LEN];
int32_t consumerTgid = 0;
size_t size = 1024 * 1024;

axclrtSetDevice(0);
axclrtMalloc(&devMem, size, AXCL_MEM_MALLOC_HUGE_FIRST);

/* 导出 devMem，得到 IPC Key。 */
axclrtIpcMemGetExportKey(devMem, key, sizeof(key), AXCL_IPC_EXPORT_FLAG_DEFAULT);

/* 获取 Consumer 的 Host TGID，并设置为允许导入该 IPC Key 的进程。 */
receive_from_consumer(&consumerTgid);
axclrtIpcMemSetImportPid(key, &consumerTgid, 1);

/* 将 IPC Key 传给 Consumer，等待所有 Consumer 使用结束。 */
send_to_consumer(key);
wait_for_consumer_done();

axclrtIpcMemClose(key);
axclrtFree(devMem);
axclrtResetDevice(0);
```

Consumer 进程：

```c
void *hostMem = NULL;
void *devMem = NULL;
char key[AXCL_IPC_KEY_MAX_LEN];
int32_t bareTgid = 0;
size_t size = 1024 * 1024;

axclrtSetDevice(0);
axclrtMallocHost(&hostMem, size);

/* 获取本进程的 Host TGID，并通知 Producer。容器环境中必须使用该接口，不能使用 getpid。 */
axclrtDeviceGetBareTgid(&bareTgid);
send_to_producer(bareTgid);

/* 收到 IPC Key 后导入，得到本进程可用的设备内存基地址（devPtr）。 */
receive_from_producer(key);
axclrtIpcMemImportByKey(&devMem, key);

axclrtMemcpy(hostMem, devMem, size, AXCL_MEMCPY_DEVICE_TO_HOST);

/* 先关闭 IPC Key，再释放本进程的映射，最后通知 Producer。 */
axclrtIpcMemClose(key);
axclrtFree(devMem);
notify_producer_done();

axclrtFreeHost(hostMem);
axclrtResetDevice(0);
```

<a id="memory-copy-error-codes"></a>

### 2.9. 拷贝错误码

一维、二维和批量拷贝均通过底层 DMA 驱动完成传输。下表汇总用户常见的拷贝错误码及排查建议：

| 错误码 | 常见原因 | 建议处理方式 |
|---|---|---|
| `AXCL_ERR_COMM_ILLEGAL_PARAM` | 拷贝地址、长度或几何参数非法（通常在参数校验阶段即被拦截） | 检查源/目的指针、`pitch`、`width`、`height`、段数及位置声明是否合法 |
| `AXCL_ERR_COMM_NO_MEMORY` | 主控端或内核 DMA 传输所需临时内存不足 | 降低单次并发拷贝规模或检查主控可用内存后重试 |
| `AXCL_ERR_COMM_IO` | Host 端存在未映射的内存页，或 Device-to-Host 拷贝的目标包含只读内存页 | 确认 Host 缓冲区已分配、长度未越界且目标内存可写 |
| `AXCL_ERR_COMM_BUSY` | 一维/二维拷贝遇到提交队列瞬时背压（正常背压，非硬件故障），或 PCIe 通道处于异常/复位状态 | 稍后重试；若持续报错，检查设备与 PCIe 链路状态 |
| `AXCL_ERR_COMM_TIMEOUT` | 批量拷贝在队列持续满时等待约 5 秒超时（可能已执行部分分段，不代表零搬运），或目标 Device 已离线 | 检查设备在线状态；批量拷贝超时后应将整批作为整体重试或放弃 |
| `AXCL_ERR_COMM_CANCELED` | 拷贝进行期间设备被重置、DMA 通道正在关闭，或底层 DMA 传输被中止 | 确保在重置设备或释放资源前完成所有同步与异步拷贝，并检查设备与链路状态 |
| `AXCL_ERR_COMM_CLOSED` | 目标 Device 不存在或已被移除 | 检查硬件连接、驱动加载及设备状态 |
| `AXCL_ERR_COMM_UNSUPPORT` | 当前传输方向或内存类型不受支持（例如非 DMA coherent 设备的 Device-to-Host 二维拷贝使用了普通 `malloc` 内存） | 改用受支持的传输方式，或使用 [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost) 分配 Host 内存 |
| `AXCL_ERR_COMM_FAIL` | 拷贝过程中进程收到致命信号或 DMA 通道正在关闭 | 检查进程退出信号及设备释放时序，确保在设备关闭前完成所有拷贝 |

```{note}
- 同步接口直接返回上述错误码；异步接口调用本身仅校验 Host 参数与设备内存地址并提交任务，上表中的传输错误统一由 `stream` 上的下一次 [axclrtSynchronizeStream](../c/stream_api.md#axclrtSynchronizeStream) 返回。
- 一次调用存在多处错误时，返回最先发现的错误，不报告出错的分段下标。
```

## 3. 其他内存操作

AXCL 还提供 Device 内存置位和比较接口：

| 操作 | 同步 API | 异步 API | 说明 |
|---|---|---|---|
| Device 内存置位 | [axclrtMemset](../c/memory_api.md#axclrtMemset) | [axclrtMemsetAsync](../c/memory_api.md#axclrtMemsetAsync) | 将一段 Device 内存的每个字节设置为指定值。两个接口都仅支持 Device 内存 |
| Device 内存比较 | [axclrtMemcmp](../c/memory_api.md#axclrtMemcmp) | [axclrtMemcmpAsync](../c/memory_api.md#axclrtMemcmpAsync) | 比较同一 Device 上的两段 Device 内存。同步接口仅在内容相同时返回 `AXCL_SUCC`；失败既可能表示内容不同，也可能表示执行出错。异步接口不报告两段内存是否相同 |

## 4. 重要 API

| API | 功能 | 内存对象 |
|---|---|---|
| [axclrtMalloc](../c/memory_api.md#axclrtMalloc) | 分配非 cached Device 内存 | Device 内存 |
| [axclrtMallocCached](../c/memory_api.md#axclrtMallocCached) | 分配 cached Device 内存 | Device 内存 |
| [axclrtFree](../c/memory_api.md#axclrtFree) | 释放 `axclrtMalloc` / `axclrtMallocCached` 分配的内存，或释放 `axclrtIpcMemImportByKey` 导入的本地设备内存地址映射 | Device 内存 |
| [axclrtMemFlush](../c/memory_api.md#axclrtMemFlush) | 将一段 cached Device 内存的 cache 数据写回 DDR | Device 内存 |
| [axclrtMemInvalidate](../c/memory_api.md#axclrtMemInvalidate) | 使一段 cached Device 内存对应的 cache 内容失效 | Device 内存 |
| [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost) | 分配已为 AXCL 数据传输准备好的 Host 虚拟内存 | Host 内存 |
| [axclrtFreeHost](../c/memory_api.md#axclrtFreeHost) | 释放 `axclrtMallocHost` 分配的内存 | Host 内存 |
| [axclrtMemGetAddressRange](../c/memory_api.md#axclrtMemGetAddressRange) | 查询 `devPtr` 所属分配或注册的基地址和总大小 | Device 内存 |
| [axclrtMemGetDevAddr](../c/memory_api.md#axclrtMemGetDevAddr) | 由 `devPtr` 导出 Device 物理地址和虚拟地址 | Device 内存 |
| [axclrtMemMapDevAddr](../c/memory_api.md#axclrtMemMapDevAddr) | 将外部 Device 内存注册为设备内存地址（`devPtr`） | Device 内存 |
| [axclrtMemUnmapDevAddr](../c/memory_api.md#axclrtMemUnmapDevAddr) | 注销由 `axclrtMemMapDevAddr` 注册的设备内存基地址 | Device 内存 |
| [axclrtIpcMemGetExportKey](../c/memory_api.md#axclrtIpcMemGetExportKey) | 导出 Device 内存并获取 IPC Key | Device 内存 |
| [axclrtIpcMemSetImportPid](../c/memory_api.md#axclrtIpcMemSetImportPid) | 设置允许导入 IPC Key 的进程白名单 | Device 内存 |
| [axclrtIpcMemImportByKey](../c/memory_api.md#axclrtIpcMemImportByKey) | 凭 IPC Key 导入共享 Device 内存 | Device 内存 |
| [axclrtIpcMemClose](../c/memory_api.md#axclrtIpcMemClose) | 关闭 IPC Key 并释放 IPC 引用 | Device 内存 |
| [axclrtMemcpy](../c/memory_api.md#axclrtMemcpy) | 同步拷贝 Host / Device 数据 | Host 内存、Device 内存 |
| [axclrtMemcpyAsync](../c/memory_api.md#axclrtMemcpyAsync) | 向 Stream 提交异步拷贝请求 | Host 内存、Device 内存 |
| [axclrtMemcpy2d](../c/memory_api.md#axclrtMemcpy2d) | 同步拷贝 Host / Device 之间的二维矩形 | Host 内存、Device 内存 |
| [axclrtMemcpy2dAsync](../c/memory_api.md#axclrtMemcpy2dAsync) | 向 Stream 提交异步二维矩形拷贝请求 | Host 内存、Device 内存 |
| [axclrtMemcpyBatch](../c/memory_api.md#axclrtMemcpyBatch) | 同步拷贝 Host / Device 之间的多个独立内存段 | Host 内存、Device 内存 |
| [axclrtMemcpyBatchAsync](../c/memory_api.md#axclrtMemcpyBatchAsync) | 向 Stream 提交异步批量拷贝请求 | Host 内存、Device 内存 |
| [axclrtMemset](../c/memory_api.md#axclrtMemset) | 同步设置 Device 内存内容 | Device 内存 |
| [axclrtMemsetAsync](../c/memory_api.md#axclrtMemsetAsync) | 向 Stream 提交异步 Device 内存设置请求 | Device 内存 |
| [axclrtMemcmp](../c/memory_api.md#axclrtMemcmp) | 同步比较两段 Device 内存 | Device 内存 |
| [axclrtMemcmpAsync](../c/memory_api.md#axclrtMemcmpAsync) | 向 Stream 提交异步 Device 内存比较请求 | Device 内存 |
| [axclrtGetMemInfo](../c/memory_api.md#axclrtGetMemInfo) | 查询当前 Device 内存容量信息的快照 | Device 内存 |
| [axclrtPointerGetAttributes](../c/memory_api.md#axclrtPointerGetAttributes) | 查询 AXCL runtime 所跟踪内存的位置和 flags | Host 内存、Device 内存 |
