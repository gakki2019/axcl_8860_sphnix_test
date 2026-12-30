# 结构体

<a id="axCclRootInfo"></a>

## 1. axCclRootInfo

由 rank 0 生成并广播给所有 rank 的建链信息。

其内容是不透明字节块，不含指针或 Host 句柄，可以安全地通过带外通道（例如 PyTorch 的分布式 store，TCPStore / env://）交换。

```c
typedef struct axCclRootInfo {
    uint8_t internal[AX_CCL_ROOT_INFO_BYTES];
} axCclRootInfo;
```

### 1.1. 字段

| 名称 | 类型 | 说明 |
|---|---|---|
| internal | uint8_t[AX_CCL_ROOT_INFO_BYTES] | - |

<br>

<a id="axclMinidumpConfig"></a>

## 2. axclMinidumpConfig

Minidump 配置结构体。

所有字段均为可选字段，可以为 NULL。

```c
typedef struct {
    const char* dump_dir;   /**< Preferred dump directory. An environment-configured directory takes precedence. */
    const char* dump_type;  /**< Reserved for future use. Currently ignored. */
} axclMinidumpConfig;
```

### 2.1. 字段

| 名称 | 类型 | 说明 |
|---|---|---|
| dump_dir | const char * | 首选 Dump 目录。通过环境变量配置的目录优先。 |
| dump_type | const char * | 保留供将来使用，当前忽略。 |

<br>

<a id="axclYolov5Params"></a>

## 3. axclYolov5Params

[AXCL_CPU_KERNEL_YOLOV5_DECODE](macro.md#AXCL_CPU_KERNEL_YOLOV5_DECODE) kernel 的参数块。

输入为三个 FP32 NHWC head，按 stride 8、16、32 的顺序排列。第 `i` 个 head 的 `dims` 必须为 `{1, modelHeight / (8 << i), modelWidth / (8 << i), 3 * (numClasses + 5)}`。

输出 0 为 `dets`，FP32 `[capacity, 6]`，每行一个检测结果，依次为 `cx, cy, w, h, score, class`，坐标按模型输入尺寸归一化。输出 1 为 `count`，INT32 `[1]`。

非极大值抑制始终按类别进行，每个格点始终有三个 anchor，与 Host 参考实现一致。

```c
typedef struct axclYolov5Params {
    int32_t modelWidth;    /**< Model input width in pixels. */
    int32_t modelHeight;   /**< Model input height in pixels. */
    uint32_t numClasses;   /**< Number of classes the model predicts. */
    float anchors[AXCL_YOLOV5_HEAD_CNT][AXCL_YOLOV5_ANCHORS_PER_CELL * 2]; /**< Per head: w0,h0,w1,h1,w2,h2. */
    float confThreshold;   /**< Score threshold, already clamped by the caller to [0.001, 0.999]. */
    float nmsThreshold;    /**< IoU threshold of the per-class NMS. */
    uint32_t maxDet;       /**< Detections to keep after NMS. Must not exceed the capacity of output 0. */
    uint32_t parallelChunks; /**< Requested decode chunks; 0 uses the framework default. */
} axclYolov5Params;
```

### 3.1. 字段

| 名称 | 类型 | 说明 |
|---|---|---|
| modelWidth | int32_t | 模型输入宽度，单位为像素。 |
| modelHeight | int32_t | 模型输入高度，单位为像素。 |
| numClasses | uint32_t | 模型预测的类别数。 |
| anchors | float[AXCL_YOLOV5_HEAD_CNT][AXCL_YOLOV5_ANCHORS_PER_CELL *2] | 每个 head 依次为：w0,h0,w1,h1,w2,h2。 |
| confThreshold | float | 分数阈值，调用者已夹到 [0.001, 0.999]。 |
| nmsThreshold | float | 按类别 NMS 的 IoU 阈值。 |
| maxDet | uint32_t | NMS 后保留的检测结果个数。不得超过输出 0 的容量。 |
| parallelChunks | uint32_t | 请求的解码分片数；为 0 时使用框架默认值。 |

<br>

<a id="axclrtCpuKernelArgs"></a>

## 4. axclrtCpuKernelArgs

一次 CPU kernel 执行的参数。

```c
typedef struct axclrtCpuKernelArgs {
    uint32_t inputCount;                    /**< Number of entries in inputs. */
    const axclrtCpuKernelTensor *inputs;    /**< Input tensors, in the order declared by the kernel. */
    uint32_t outputCount;                   /**< Number of entries in outputs. */
    const axclrtCpuKernelTensor *outputs;   /**< Output tensors, in the order declared by the kernel. */
    const void *params;                     /**< Kernel-defined parameter block, copied at launch. May be NULL if paramsSize is 0. */
    uint32_t paramsSize;                    /**< Byte length of params. */
} axclrtCpuKernelArgs;
```

### 4.1. 字段

| 名称 | 类型 | 说明 |
|---|---|---|
| inputCount | uint32_t | inputs 中的条目数。 |
| inputs | const axclrtCpuKernelTensor * | 输入张量，顺序由 kernel 声明。 |
| outputCount | uint32_t | outputs 中的条目数。 |
| outputs | const axclrtCpuKernelTensor * | 输出张量，顺序由 kernel 声明。 |
| params | const void * | kernel 自定义的参数块，在执行入队时复制。paramsSize 为 0 时可为 NULL。 |
| paramsSize | uint32_t | params 的字节长度。 |

<br>

<a id="axclrtCpuKernelInfo"></a>

## 5. axclrtCpuKernelInfo

Device 上报的 kernel 信息。

```c
typedef struct axclrtCpuKernelInfo {
    char name[AXCL_CPU_KERNEL_NAME_LEN];         /**< Kernel name. */
    char version[AXCL_CPU_KERNEL_VERSION_LEN];   /**< Kernel version string. */
    uint32_t inputCount;       /**< Number of input tensors the kernel expects. */
    uint32_t outputCount;      /**< Number of output tensors the kernel produces. */
} axclrtCpuKernelInfo;
```

### 5.1. 字段

| 名称 | 类型 | 说明 |
|---|---|---|
| name | char[AXCL_CPU_KERNEL_NAME_LEN] | kernel 名称。 |
| version | char[AXCL_CPU_KERNEL_VERSION_LEN] | kernel 版本字符串。 |
| inputCount | uint32_t | kernel 要求的输入张量个数。 |
| outputCount | uint32_t | kernel 产生的输出张量个数。 |

<br>

<a id="axclrtCpuKernelTensor"></a>

## 6. axclrtCpuKernelTensor

传给 CPU kernel 的单个张量的描述。

```c
typedef struct axclrtCpuKernelTensor {
    void *devPtr;                                  /**< Device memory address (base or interior offset) from axclrtMalloc / axclrtMallocCached, or registered via axclrtMemMapDevAddr. */
    uint64_t size;                                 /**< Byte length used by the kernel, starting at devPtr. */
    AX_ENGINE_DATA_TYPE_T dataType;                /**< Element data type. */
    uint32_t dimCount;                             /**< Number of valid entries in dims. */
    uint32_t dims[AXCL_CPU_KERNEL_MAX_DIM_CNT];    /**< Shape in logical order. */
} axclrtCpuKernelTensor;
```

### 6.1. 字段

| 名称 | 类型 | 说明 |
|---|---|---|
| devPtr | void * | axclrtMalloc / axclrtMallocCached 返回或 axclrtMemMapDevAddr 注册的设备内存地址（基地址或块内偏移地址）。 |
| size | uint64_t | kernel 从 devPtr 起使用的字节长度。 |
| dataType | AX_ENGINE_DATA_TYPE_T | 元素数据类型。 |
| dimCount | uint32_t | dims 中有效条目的个数。 |
| dims | uint32_t[AXCL_CPU_KERNEL_MAX_DIM_CNT] | 按逻辑顺序排列的形状。 |

<br>

<a id="axclrtDevMemDesc"></a>

## 7. axclrtDevMemDesc

用于互操作的外部硬件设备内存描述符。

```c
typedef struct axclrtDevMemDesc {
    int32_t device_id;     /**< Virtual device ID (0, 1, ...). */
    uint32_t flags;        /**< Reserved; must be 0 on input and is set to 0 on output. */
    uint64_t device_pa;    /**< Device PA of the described interval's first byte (must not be 0 or a Device memory address returned by AXCL). */
    uint64_t device_va;    /**< Corresponding Native Device VA, or 0 when no VA is available. Never a Host pointer or a Device memory address returned by AXCL. */
    uint64_t size;         /**< Byte length starting at device_pa/device_va (must be > 0). */
} axclrtDevMemDesc;
```

### 7.1. 字段

| 名称 | 类型 | 说明 |
|---|---|---|
| device_id | int32_t | 虚拟设备 ID（0、1、...）。 |
| flags | uint32_t | 保留字段；输入时必须为 0，输出时置为 0。 |
| device_pa | uint64_t | 所描述区间首字节的 Device 物理地址（不能为 0，也不能是 AXCL 返回的设备内存地址）。 |
| device_va | uint64_t | 对应的 Native Device 虚拟地址；无可用虚拟地址时为 0。不能是 Host 指针或 AXCL 返回的设备内存地址。 |
| size | uint64_t | 从 device_pa/device_va 开始的字节长度（必须大于 0）。 |

<br>

<a id="axclrtEngineIODims"></a>

## 8. axclrtEngineIODims

Engine shape 查询 API 返回的 Tensor 维度。

```c
typedef struct axclrtEngineIODims {
    int32_t dimCount;                           /**< Number of valid dimensions in the shape. */
    int32_t dims[AXCLRT_ENGINE_MAX_DIM_CNT];    /**< Dimension values in logical tensor order. */
} axclrtEngineIODims;
```

### 8.1. 字段

| 名称 | 类型 | 说明 |
|---|---|---|
| dimCount | int32_t | Shape 中有效维度的数量。 |
| dims | int32_t[AXCLRT_ENGINE_MAX_DIM_CNT] | 按逻辑 Tensor 顺序排列的维度值。 |

<br>

<a id="axclrtMemLocation"></a>

## 9. axclrtMemLocation

内存位置信息。

```c
typedef struct axclrtMemLocation {
    axclrtMemLocationType type;  /**< Memory location type. */
    int32_t id;                  /**< Virtual device ID for device memory; otherwise -1. */
} axclrtMemLocation;
```

### 9.1. 字段

| 名称 | 类型 | 说明 |
|---|---|---|
| type | axclrtMemLocationType | 内存位置类型。 |
| id | int32_t | 对于 Device 内存，表示虚拟 Device ID；其他情况为 -1。 |

<br>

<a id="axclrtMemcpyBatchAttr"></a>

## 10. axclrtMemcpyBatchAttr

一段连续的批量分段共用的源、目标内存位置。

```c
typedef struct axclrtMemcpyBatchAttr {
    axclrtMemLocation dstLoc;  /**< Declared location of the destination of every segment in the run. */
    axclrtMemLocation srcLoc;  /**< Declared location of the source of every segment in the run. */
    uint8_t rsv[16];           /**< Reserved; must be all zero. */
} axclrtMemcpyBatchAttr;
```

### 10.1. 字段

| 名称 | 类型 | 说明 |
|---|---|---|
| dstLoc | axclrtMemLocation | 该区间内每一段目标内存的声明位置。 |
| srcLoc | axclrtMemLocation | 该区间内每一段源内存的声明位置。 |
| rsv | uint8_t[16] | 保留，必须全为 0。 |

<br>

<a id="axclrtPtrAttributes"></a>

## 11. axclrtPtrAttributes

[axclrtPointerGetAttributes](../memory_api.md#axclrtPointerGetAttributes) 返回的指针属性。

```c
typedef struct axclrtPtrAttributes {
    axclrtMemLocation location;  /**< Pointer location information. */
    uint32_t flags;              /**< Bitwise combination of @ref axclrtPointerAttributeFlag values. */
    uint32_t rsv[3];             /**< Reserved for future use. */
} axclrtPtrAttributes;
```

### 11.1. 字段

| 名称 | 类型 | 说明 |
|---|---|---|
| location | axclrtMemLocation | 指针位置信息。 |
| flags | uint32_t | [axclrtPointerAttributeFlag](enum.md#axclrtPointerAttributeFlag) 值的按位组合。 |
| rsv | uint32_t[3] | 保留供将来使用。 |

<br>

<a id="axCclComm"></a>

## 12. axCclComm

不透明的 communicator 句柄。一个 communicator 将一个逻辑设备绑定到一个 rank。

```c
typedef struct axCclCommRec* axCclComm
```

<br>

<a id="axclError"></a>

## 13. axclError

```c
typedef int32_t axclError
```

<br>

<a id="axclrtContext"></a>

## 14. axclrtContext

```c
typedef void* axclrtContext
```

<br>

<a id="axclrtCpuKernel"></a>

## 15. axclrtCpuKernel

已加载模块中单个 kernel 的不透明句柄。

```c
typedef void* axclrtCpuKernel
```

<br>

<a id="axclrtCpuKernelModule"></a>

## 16. axclrtCpuKernelModule

Device 上已加载的 CPU kernel 库的不透明句柄。

```c
typedef void* axclrtCpuKernelModule
```

<br>

<a id="axclrtDeviceStateCallback"></a>

## 17. axclrtDeviceStateCallback

Device 状态回调。

```c
typedef void(* axclrtDeviceStateCallback) (uint32_t deviceId, axclrtDeviceState state, void *args)
```

<br>

<a id="axclrtEngineIO"></a>

## 18. axclrtEngineIO

```c
typedef void* axclrtEngineIO
```

<br>

<a id="axclrtEngineIOInfo"></a>

## 19. axclrtEngineIOInfo

```c
typedef void* axclrtEngineIOInfo
```

<br>

<a id="axclrtEngineSet"></a>

## 20. axclrtEngineSet

```c
typedef uint32_t axclrtEngineSet
```

<br>

<a id="axclrtEvent"></a>

## 21. axclrtEvent

```c
typedef void* axclrtEvent
```

<br>

<a id="axclrtStream"></a>

## 22. axclrtStream

```c
typedef void* axclrtStream
```

<br>

<a id="axShmemDeviceCaps"></a>

## 23. axShmemDeviceCaps

单个设备的 SHMEM 硬件能力快照。在选择 `symmetricHeapSize` 与 `symmetricSigCount` 之前查询；所有余量字段均为查询时刻的快照，可能随并发域或 AXCCL 等其他库变化。

```c
typedef struct axShmemDeviceCaps {
    uint32_t structSize;              /**< Must be `sizeof(axShmemDeviceCaps)`. */
    uint32_t chipId;                  /**< Physical chip ID of this device. */
    uint32_t c2cChipCount;            /**< Online remote chips reachable over C2C (excluding local chip, including hardware multi-hop). */
    uint32_t sigSlotsTotal;           /**< Total NeuLink hardware signal slots on this chip (512 on AX8860). */
    uint32_t sigSlotsAvailable;       /**< Available signal slots, or UINT32_MAX when the device cannot report the count. */
    uint32_t availableMappingWindows; /**< Free dynamic DDR windows, or UINT32_MAX when the count is unavailable. */
    uint64_t maxSingleHeapBytes;      /**< All-peer planning size: smallest of the largest known DDR apertures to online peers. A selected subdomain can differ. With incomplete topology data the estimate is 2 GiB. */
    uint32_t flags;                   /**< Bit 0: observed multi-hop route. Bit 1: at least one fixed DDR window observed. */
    uint32_t reserved[3];             /**< Must be zero on input; cleared to zero on output. */
} axShmemDeviceCaps;
```

### 23.1. 字段

| 名称 | 类型 | 说明 |
|---|---|---|
| structSize | uint32_t | 必须设为 `sizeof(axShmemDeviceCaps)`。 |
| chipId | uint32_t | 当前设备的物理芯片 ID。 |
| c2cChipCount | uint32_t | 经由 C2C 可达的在线远端芯片数（不含本地芯片，含硬件多跳）。 |
| sigSlotsTotal | uint32_t | 本芯片 NeuLink 硬件信号槽总数（AX8860 上为 512）。 |
| sigSlotsAvailable | uint32_t | 查询时刻仍可分配的信号槽数量。无法获取时为 `UINT32_MAX`。 |
| availableMappingWindows | uint32_t | 查询时刻空闲的动态 DDR 窗口数。驱动释放最后一个使用者后仍可保持映射，无法确定引用数时返回 `UINT32_MAX`。 |
| maxSingleHeapBytes | uint64_t | 全卡在线对端的规划快照，对每个目标取最大 DDR 窗口容量，再取各目标中的最小值。选取部分 PE 时可有不同上限，拓扑信息不完整时以 2 GiB 估算。 |
| flags | uint32_t | Bit 0 表示观察到多跳路由，bit 1 表示至少一个对端具备固定 DDR 窗口。具体地址能否直访以 `axShmemPtr` 的结果为准。 |
| reserved | uint32_t[3] | 输入时必须清零；输出时置零。 |

<br>

<a id="axShmemHeapInfo"></a>

## 24. axShmemHeapInfo

对称内存堆与硬件信号堆的使用快照。

```c
typedef struct axShmemHeapInfo {
    uint64_t memHeapTotalBytes;  /**< Total symmetric DDR heap size in bytes. */
    uint64_t memHeapFreeBytes;   /**< Logical payload budget: heap size minus bytes in recorded user allocations. Alignment padding and fragmentation can reduce allocatable space. */
    uint64_t maxSingleHeapBytes; /**< Device single-heap limit reported by the device (uses `memHeapTotalBytes` when the capability query is unsupported). */
    uint32_t sigHeapTotalSlots;  /**< Total user hardware signal slots configured for this domain. */
    uint32_t sigHeapFreeSlots;   /**< Remaining unallocated user hardware signal slots. */
    uint64_t memHeapUniqueId;    /**< Domain-wide unique ID for the symmetric DDR memory heap. */
    uint64_t sigHeapUniqueId;    /**< Domain-wide unique ID for the symmetric hardware signal heap. */
} axShmemHeapInfo;
```

### 24.1. 字段

| 名称 | 类型 | 说明 |
|---|---|---|
| memHeapTotalBytes | uint64_t | 对称 DDR 堆总字节数。 |
| memHeapFreeBytes | uint64_t | 逻辑有效载荷余额，等于堆总大小减去已登记的用户分配字节数。对齐填充和碎片会进一步减少可分配的空间。 |
| maxSingleHeapBytes | uint64_t | 设备上报的单堆上限（设备不支持该能力查询时回退为 `memHeapTotalBytes`）。 |
| sigHeapTotalSlots | uint32_t | 本域配置的用户硬件信号槽总数。 |
| sigHeapFreeSlots | uint32_t | 剩余未分配的用户硬件信号槽数量。 |
| memHeapUniqueId | uint64_t | 对称 DDR 内存堆的域级唯一 ID。 |
| sigHeapUniqueId | uint64_t | 对称硬件信号堆的域级唯一 ID。 |

<br>

<a id="axShmemInitAttr"></a>

## 25. axShmemInitAttr

单个 PE 的初始化属性。同一域内每个 PE 必须使用相同的有效堆大小、有效信号槽数、`flags`、`nPes` 和由 PE 0 生成的 `uniqueId`，各 PE 运行在独立进程中并绑定互不相同的物理设备与排名。建议使用 [axShmemSetAttrUniqueIdArgs](../axshmem_api.md#axShmemSetAttrUniqueIdArgs) 完成初始化。

```c
typedef struct axShmemInitAttr {
    uint32_t structSize;        /**< Must equal `sizeof(axShmemInitAttr)`. */
    uint32_t flags;             /**< Bitmask of @ref axShmemInitFlag. */
    uint64_t symmetricHeapSize; /**< Per-PE symmetric DDR heap bytes (4 KiB aligned, < 4 GiB). Zero selects the environment or library default. */
    uint32_t symmetricSigCount; /**< Per-PE user signal slots (0 selects 64). The API limit is 4096. AX8860 reserves `2 * nPes + 2` internal slots out of 512 (e.g., up to 502 on 4 PEs and 446 on 32 PEs), subject to availability. Ignored when the signal heap is disabled. */
    int32_t nPes;               /**< Total PEs in the domain. The API accepts 1 to 32. The driver topology and C2C windows constrain hardware domains. Identical on every PE. */
    int32_t myPe;               /**< This PE's rank in `[0, nPes - 1]`. */
    axShmemUniqueId uniqueId;   /**< Bootstrap blob from @ref axShmemGetUniqueId on PE 0, broadcast out of band. */
    uint32_t reserved[8];       /**< Must be zero. */
} axShmemInitAttr;
```

### 25.1. 字段

| 名称 | 类型 | 说明 |
|---|---|---|
| structSize | uint32_t | 必须等于 `sizeof(axShmemInitAttr)`，用于前向 ABI 校验。 |
| flags | uint32_t | [axShmemInitFlag](enum.md#axShmemInitFlag) 位掩码。 |
| symmetricHeapSize | uint64_t | 每个 PE 的对称 DDR 堆大小（字节，4 KiB 对齐，`< 4 GiB`）。传 0 时依次取环境变量 `AXSHMEM_SYMMETRIC_SIZE`（十进制字节）或库默认值 `256 MiB`。 |
| symmetricSigCount | uint32_t | 每个 PE 的用户硬件信号槽数（0 使用默认 64；Host 参数上限 4096。AX8860 共 512 槽，内部预留 `2 × nPes + 2` 槽。实际数量受空闲硬件资源限制，禁用信号堆时忽略）。 |
| nPes | int32_t | 域内 PE 总数（Host 协议范围 `[1, 32]`），所有 PE 必须一致。 |
| myPe | int32_t | 本 PE 的编号，范围 `[0, nPes - 1]`。 |
| uniqueId | [axShmemUniqueId](#axShmemUniqueId) | 由 PE 0 调用 [axShmemGetUniqueId](../axshmem_api.md#axShmemGetUniqueId) 生成并带外广播的建链数据。 |
| reserved | uint32_t[8] | 必须全为 0。 |

<br>

<a id="axShmemPeerAddrInfo"></a>

## 26. axShmemPeerAddrInfo

面向 Native 与 UserWorker 互操作的对端物理地址 / C2C 窗口可访问性描述符。

```c
typedef struct axShmemPeerAddrInfo {
    int32_t pe;             /**< Target PE rank. */
    uint32_t chipId;        /**< Target physical chip ID. */
    uint64_t localWindowPa; /**< Local PA for self, or mapped C2C window alias (fixed or dynamic) for a directly accessible peer; zero if unavailable. */
    uint64_t remotePa;      /**< Target PE's native physical address. */
    uint64_t heapOffset;    /**< Low 62 bits hold the byte offset. The upper two window-selector bits are zero. */
    uint64_t maxAccessSize; /**< Contiguous bytes from this pointer to the end of its symmetric allocation. */
    uint32_t flags;         /**< Bitmask of `AX_SHMEM_PEER_ADDR_FLAG_*`: Bit 0 direct access (`localWindowPa != 0`), Bit 1 multi-hop (`route_depth > 1`), Bit 2 dynamic DDR C2C window alias. */
    uint32_t reserved[3];   /**< Reserved, set to zero. */
} axShmemPeerAddrInfo;
```

### 26.1. 字段

| 名称 | 类型 | 说明 |
|---|---|---|
| pe | int32_t | 目标 PE 编号。 |
| chipId | uint32_t | 目标物理芯片 ID。 |
| localWindowPa | uint64_t | 当 flags Bit 0 置位时为可直接访问的本地 C2C 窗口地址（自身为本地 PA，远端可为固定或动态 C2C 窗口别名）；不可用时为零。 |
| remotePa | uint64_t | 目标 PE 的本地物理地址。 |
| heapOffset | uint64_t | 对称堆内编码偏移 `{windowSel:2 \| offset:62}`（当前 `windowSel` 为 0）。 |
| maxAccessSize | uint64_t | 从该指针起到所属对称分配末尾的连续可访问字节数。 |
| flags | uint32_t | `AX_SHMEM_PEER_ADDR_FLAG_*` 位掩码：Bit 0 支持 C2C 直访；Bit 1 经由多跳路由（`route_depth > 1`）；Bit 2 表示 `localWindowPa` 为动态 DDR C2C 窗口别名。 |
| reserved | uint32_t[3] | 保留字段，置为 0。 |

<br>

<a id="axShmemPutOp"></a>

## 27. axShmemPutOp

批量单边 Put（可选融合硬件信号）中的单条操作描述符。

```c
typedef struct axShmemPutOp {
    void *remoteDst;       /**< This PE's symmetric `devPtr` identifying the offset on target `pe`. */
    const void *localSrc;  /**< Local device `devPtr` (symmetric or ordinary @ref axclrtMalloc buffer). */
    size_t nbytes;         /**< Byte length to transfer (0 skips payload, still honors `signal` if non-NULL). */
    int32_t pe;            /**< Target PE rank in `[0, nPes - 1]`. */
    axShmemSignal signal;  /**< Optional symmetric hardware signal (`NULL` for a plain Put). */
    uint32_t sigIndex;     /**< Slot index inside `signal`. */
    uint16_t sigValue;     /**< 16-bit value written when `signal` is non-NULL. */
    axShmemSignalOp sigOp; /**< Signal operator (@ref AX_SHMEM_SIGNAL_SET). */
} axShmemPutOp;
```

### 27.1. 字段

| 名称 | 类型 | 说明 |
|---|---|---|
| remoteDst | void * | 本 PE 的对称 `devPtr`，用于定位目标 `pe` 上的偏移。 |
| localSrc | const void * | 本地 Device `devPtr`（对称堆或普通 [axclrtMalloc](../memory_api.md#axclrtMalloc) 缓冲区）。 |
| nbytes | size_t | 传输字节长度（为 0 时跳过负载传输，但 `signal` 非 NULL 时仍执行信号更新）。 |
| pe | int32_t | 目标 PE 编号，范围 `[0, nPes - 1]`。 |
| signal | [axShmemSignal](#axShmemSignal) | 可选对称硬件信号句柄（为 NULL 时执行普通 Put）。 |
| sigIndex | uint32_t | `signal` 内的槽位索引。 |
| sigValue | uint16_t | `signal` 非 NULL 时写入的 16 位信号值。 |
| sigOp | [axShmemSignalOp](enum.md#axShmemSignalOp) | 信号更新算子（[AX_SHMEM_SIGNAL_SET](enum.md#AX_SHMEM_SIGNAL_SET)）。 |

<br>

<a id="axShmemSignal"></a>

## 28. axShmemSignal

一组连续对称硬件信号（16 位槽位）的不透明句柄。

```c
typedef struct axShmemSignalRec *axShmemSignal
```

<br>

<a id="axShmemUniqueId"></a>

## 29. axShmemUniqueId

由 PE 0 生成并带外分发的传输格式稳定的建链字节块。不含指针或 Host 句柄，可通过任意带外通道（文件、管道、socket、MPI 或 TCPStore）跨进程序列化传输。

```c
typedef struct axShmemUniqueId {
    uint8_t internal[AX_SHMEM_UNIQUE_ID_BYTES]; /**< Opaque bootstrap bytes. */
} axShmemUniqueId;
```

### 29.1. 字段

| 名称 | 类型 | 说明 |
|---|---|---|
| internal | uint8_t[AX_SHMEM_UNIQUE_ID_BYTES] | 不透明建链字节块。 |

<br>

<a id="axclrtIpcEventHandle"></a>

## 30. axclrtIpcEventHandle

不透明的 IPC Event 凭证。跨进程传递时，须原样传递完整 64 字节。

axclrtEvent 仅在本进程有效，不能替代该凭证。

```c
typedef struct {
    uint8_t reserved[64];
} axclrtIpcEventHandle;
```

### 30.1. 字段

| 名称 | 类型 | 说明 |
|---|---|---|
| reserved | uint8_t[64] | - |

<br>

<a id="axShmemSignalAddrInfo"></a>

## 31. axShmemSignalAddrInfo

[axShmemSignalPtr](../axshmem_api.md#axShmemSignalPtr) 返回的硬件信号槽描述，供 Native 和 UserWorker 在设备侧使用。

```c
typedef struct axShmemSignalAddrInfo {
    int32_t pe;              /**< Target PE rank. */
    uint32_t chipId;         /**< Target physical chip ID. */
    uint64_t localWindowPa;  /**< Local PA for self, or fixed C2C register-window alias for a remote peer. */
    uint64_t remotePa;       /**< Target PE's native hardware signal physical address. */
    uint32_t heapSlot;       /**< Heap-relative signal slot index (`start_slot + sigIndex`). */
    uint32_t hwSlot;         /**< Target chip's absolute NeuLink hardware signal slot index (`sigHeapStartSlot + heapSlot`). */
    uint32_t remainingSlots; /**< Contiguous slots from `sigIndex` to the end of this signal group (`count - sigIndex`). */
    uint32_t flags;          /**< Bit 0: direct C2C access available (`localWindowPa != 0`); Bit 1: multi-hop route (`route_depth > 1`). */
    uint32_t reserved[4];    /**< Reserved, set to zero. */
} axShmemSignalAddrInfo;
```

### 31.1. 字段

| 名称 | 类型 | 说明 |
|---|---|---|
| pe | int32_t | 目标 PE 编号。 |
| chipId | uint32_t | 目标芯片的 C2C ID。 |
| localWindowPa | uint64_t | 调用设备访问该槽的地址；目标为自身时是本地 PA，远端为固定 C2C 寄存器窗口别名。使用前检查 flags bit 0。 |
| remotePa | uint64_t | 目标芯片上该槽的原生物理地址。 |
| heapSlot | uint32_t | 信号堆内的槽号，等于组起始槽加组内索引。地址相对堆首偏移为 `4 × heapSlot` 字节。 |
| hwSlot | uint32_t | 目标芯片硬件的绝对槽号，等于目标信号堆起始硬件槽号加 `heapSlot`。本地等待使用自身 PE 的查询结果。 |
| remainingSlots | uint32_t | 从所查槽到组末尾的连续槽数，包含当前槽。 |
| flags | uint32_t | bit 0 表示 `localWindowPa` 可用，bit 1 表示跨越多于一跳的 C2C 路由。 |
| reserved | uint32_t[4] | 保留，输出为零。 |

<br>

<a id="axclrtEngineStreamIOAttr"></a>

## 32. axclrtEngineStreamIOAttr

单个 IO 的内存与访问属性描述。

内存布局与 `AX_ENGINE_STREAM_IO_ATTR_T` 一致。

```c
typedef struct axclrtEngineStreamIOAttr {
    uint32_t nMemType;          /**< @ref axclrtEngineStreamMemType. */
    uint32_t nAccess;           /**< @ref axclrtEngineStreamAccessMode. */
} axclrtEngineStreamIOAttr;
```

### 32.1. 字段

| 名称 | 类型 | 说明 |
|---|---|---|
| nMemType | uint32_t | [axclrtEngineStreamMemType](enum.md#axclrtEngineStreamMemType)。 |
| nAccess | uint32_t | [axclrtEngineStreamAccessMode](enum.md#axclrtEngineStreamAccessMode)。 |

<br>

<a id="axclrtEngineStreamRunOptions"></a>

## 33. axclrtEngineStreamRunOptions

[axclrtEngineRunAsync](../engine_api.md#axclrtEngineRunAsync) 的单次提交选项。

内存布局与 `AX_ENGINE_STREAM_RUN_OPTIONS_T` 一致。全零初始化选择 shape group 0。

```c
typedef struct axclrtEngineStreamRunOptions {
    uint32_t nSize;                               /**< sizeof(axclrtEngineStreamRunOptions). */
    uint32_t nVersion;                            /**< AXCL_ENGINE_STREAM_VERSION. */
    uint32_t nInputAttrCount;                     /**< Must equal io->nInputSize (or 0 for default READ). */
    uint32_t nOutputAttrCount;                    /**< Must equal io->nOutputSize (or 0 for default WRITE). */
    const axclrtEngineStreamIOAttr *pInputAttrs;  /**< NULL when nInputAttrCount is 0. */
    const axclrtEngineStreamIOAttr *pOutputAttrs; /**< NULL when nOutputAttrCount is 0. */
    uint32_t nGroupIndex;                         /**< Shape group index of this model; must be 0 initially. */
    uint32_t nReserved32;                         /**< Must be 0. */
    uint64_t u64Reserved[4];                      /**< Must be 0. */
} axclrtEngineStreamRunOptions;
```

### 33.1. 字段

| 名称 | 类型 | 说明 |
|---|---|---|
| nSize | uint32_t | `sizeof(axclrtEngineStreamRunOptions)`。 |
| nVersion | uint32_t | `AXCL_ENGINE_STREAM_VERSION`。 |
| nInputAttrCount | uint32_t | 必须等于 `io->nInputSize`（或设为 0 以使用默认 READ）。 |
| nOutputAttrCount | uint32_t | 必须等于 `io->nOutputSize`（或设为 0 以使用默认 WRITE）。 |
| pInputAttrs | const axclrtEngineStreamIOAttr * | `nInputAttrCount` 为 0 时为 NULL。 |
| pOutputAttrs | const axclrtEngineStreamIOAttr * | `nOutputAttrCount` 为 0 时为 NULL。 |
| nGroupIndex | uint32_t | 当前模型的 shape group 索引；初始必须为 0。 |
| nReserved32 | uint32_t | 必须为 0。 |
| u64Reserved | uint64_t[4] | 必须为 0。 |
