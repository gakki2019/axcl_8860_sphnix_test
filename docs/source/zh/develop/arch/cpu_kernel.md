# CPU Kernel

CPU Kernel 是 AXCL 提供的设备侧 CPU 计算能力：应用将纯 C ABI 的计算逻辑编译为面向设备架构（ARM64 Linux）的动态库（`.so`），加载到设备后，在指定的 `axclrtStream` 上发起异步执行。计算在设备 CPU 上就地完成，无需将大体积中间数据搬回 Host。

在典型的目标检测流水线中，NPU 输出的特征图可直接留在设备内存里，由紧随其后的 CPU Kernel 完成解码与 NMS，Host 侧只取回紧凑的检测框结果（例如 YOLOv5s 每帧 D2H 搬运量可从数 MB 降至数百字节）。

本文面向使用或编写 CPU Kernel 的应用开发者，介绍执行模型、Host 侧调用流程、运行约束、内置 `yolov5_decode` 的用法，以及如何开发、交叉编译和排查自定义 CPU Kernel。Host 侧单个接口的完整签名和参数说明见 [CPU Kernel API](../c/cpu_kernel_api.md)。

阅读本文前，建议先阅读 [系统架构](system.md)、[核心概念](concept.md)、[内存管理](memory.md) 和 [编程模型](programming.md)，了解 Host-Device 架构、Device / Context / Stream 对象关系、Device 内存与 cache 语义，以及异步提交与同步等待模型。

## 1. 基本对象与执行模型

### 1.1. 核心对象

| 对象 / 概念 | 所在侧 | 说明 | 相关接口 / 定义 |
|---|---|---|---|
| 模块句柄（`axclrtCpuKernelModule`） | Host | 指向已加载到某个 Device 上的一个 kernel `.so` 库，可包含 1 到 64 个 kernel | [axclrtCpuKernelLoadModule](../c/cpu_kernel_api.md#axclrtCpuKernelLoadModule)、[axclrtCpuKernelUnloadModule](../c/cpu_kernel_api.md#axclrtCpuKernelUnloadModule) |
| Kernel 句柄（`axclrtCpuKernel`） | Host | 指向模块内某个具名 kernel，生命周期归属其模块 | [axclrtCpuKernelGet](../c/cpu_kernel_api.md#axclrtCpuKernelGet)、[axclrtCpuKernelGetInfo](../c/cpu_kernel_api.md#axclrtCpuKernelGetInfo) |
| 张量描述（`axclrtCpuKernelTensor`） | Host → Device | 描述输入/输出张量的设备内存地址、字节长度、数据类型和逻辑维度 | [axclrtCpuKernelTensor](../c/reference/struct.md#axclrtCpuKernelTensor) |
| 参数块（`params`） | Host → Device | 由 kernel 作者自定义的纯数据参数结构，发起执行时按字节复制并透传到 Device | [axclrtCpuKernelArgs](../c/reference/struct.md#axclrtCpuKernelArgs) |
| 运行时服务（`axclCpuKernelServices`） | Device | 框架在调用 kernel 时注入的服务表，当前提供多核并行调度接口 `parallelFor` | `axcl_cpu_kernel.h` |

### 1.2. 模块归属与去重规则

- **归属于 Device，而非 Context**：模块一旦通过 [axclrtCpuKernelLoadModule](../c/cpu_kernel_api.md#axclrtCpuKernelLoadModule) 加载到当前线程 Context 所属的 Device 上，其模块句柄与 kernel 句柄可在该 Device 的任意 Context 与任意 Stream 上使用；销毁创建时的 Context 不会卸载模块。
- **自动去重与引用计数**：在同一个 Device 上重复加载同一个内置库名，或内容完全相同（SHA-256 一致）的 Host 文件时，框架会返回相同的模块句柄并递增引用计数。因此，**每一次成功的 [axclrtCpuKernelLoadModule](../c/cpu_kernel_api.md#axclrtCpuKernelLoadModule) 都必须与一次 [axclrtCpuKernelUnloadModule](../c/cpu_kernel_api.md#axclrtCpuKernelUnloadModule) 配对**。
- **按内容识别重建**：Host 上传方式以文件内容的 SHA-256 作为去重依据，而非路径名。开发调试期间重新编译覆盖了同路径的 `.so` 后再次加载，框架会识别到内容变化并上传加载新库。

### 1.3. 执行模型与线程调度

在典型推理后处理场景下，CPU Kernel 作为普通异步任务串接在同一条 Stream 上：

```text
Host 提交（均异步返回，仅代表已发出，不代表已完成）:
  axclrtMemcpyAsync (H2D 图像输入)
    -> axclrtEngineExecuteAsync (NPU 推理，结果留在 Device 内存)
    -> axclrtLaunchCpuKernelAsync (Device CPU 就地后处理)
    -> axclrtMemcpyAsync (D2H 仅拷贝后处理结果)
    -> axclrtSynchronizeStream (等待整条链路完成并检查错误)
```

Device 侧执行机制如下：

- **Stream 内保序，跨 Stream 并发**：同一 Stream 中的任务按提交顺序依次在该 Stream 的消费线程上执行；不同 Stream 可并发调用同一个 kernel。
- **共享线程池并行**：每个设备工作进程维护一个共享线程池，最大并发度为 `min(设备在线 CPU 核数, 8)`。kernel 通过 `services->parallelFor` 拆分工作时，调用线程自身也会参与计算，辅助线程与 Stream 消费线程一样以 `SCHED_OTHER` 策略运行。该线程池在多路并发 Stream 之间共享，并非为单条 Stream 独占预留。

## 2. Host 侧使用流程

Host 侧接口声明在 `axcl_rt_cpu_kernel.h` 中，包含 `axcl.h` 时会自动引入；仅在需要直接调用内置 YOLO 后处理时，再额外包含 `axcl_cpu_kernel_yolo.h`。

### 2.1. 加载内置库与上传自定义库

[axclrtCpuKernelLoadModule](../c/cpu_kernel_api.md#axclrtCpuKernelLoadModule) 根据 `path` 参数中是否包含 `'/'` 自动区分加载方式：

| `path` 形式 | 示例 | 行为说明 |
|---|---|---|
| 不含 `'/'`（纯文件名） | `"libaxcl_cpu_kernel_yolo.so"` | 加载预装在设备 `/opt/lib/` 目录下的内置库 |
| 含 `'/'`（相对或绝对路径） | `"./libmy_kernel.so"`、`"/opt/app/libmy_kernel.so"` | 自动上传该 Host 文件到设备临时目录，完成加载后立即删除设备侧临时文件，不在设备上残留文件 |

### 2.2. 标准调用流程

完整生命周期为：**初始化与选择设备 → 创建 Stream → 加载模块与查询 kernel → 准备 Device 内存与参数 → 异步 Launch → 同步 Stream → 取回结果 → 卸载模块与释放资源**。

以下示例演示了 Host 侧最小调用闭环（以示例算子 `vector_add` 为例，完整可运行代码可参见 SDK 中的 `host/sample/cpu_kernel/main.cpp`）：

```c
#include <stdint.h>
#include <stdio.h>
#include "axcl.h"

/* 参数结构体须与 Device 侧 kernel 定义保持一致 */
typedef struct {
    float scale;
    uint32_t chunks;
} my_kernel_params;

int run_example(int32_t device_id) {
    axclInit("");
    axclrtSetDevice(device_id);

    axclrtStream stream = NULL;
    axclrtCreateStream(&stream);

    /* 1. 加载 kernel 库（不含 '/' 加载设备内置库；含 '/' 上传 Host 文件） */
    axclrtCpuKernelModule module = NULL;
    axclError ret = axclrtCpuKernelLoadModule("libaxcl_sample_cpu_kernel.so", &module);
    if (ret != AXCL_SUCC) {
        fprintf(stderr, "load failed: %s\n", axclrtGetErrorString(ret));
        axclrtDestroyStream(stream);
        axclrtResetDevice(device_id);
        axclFinalize();
        return -1;
    }

    /* 2. 按名称获取 kernel 句柄，并可查询元信息 */
    axclrtCpuKernel kernel = NULL;
    axclrtCpuKernelInfo info = {0};
    axclrtCpuKernelGet(module, "vector_add", &kernel);
    axclrtCpuKernelGetInfo(kernel, &info);
    printf("kernel=%s v%s, inputs=%u, outputs=%u\n",
           info.name, info.version, info.inputCount, info.outputCount);

    /* 3. 分配并准备 Device 内存（输入 a、b 和输出 out） */
    const uint32_t elems = 4096;
    const size_t bytes = elems * sizeof(float);
    void *dev_a = NULL, *dev_b = NULL, *dev_out = NULL;
    axclrtMalloc(&dev_a, bytes, AXCL_MEM_MALLOC_HUGE_FIRST);
    axclrtMalloc(&dev_b, bytes, AXCL_MEM_MALLOC_HUGE_FIRST);
    axclrtMalloc(&dev_out, bytes, AXCL_MEM_MALLOC_HUGE_FIRST);
    /* 此处省略向 dev_a / dev_b 拷贝输入数据的 axclrtMemcpy 调用 */

    /* 4. 组装张量描述与参数块，异步提交到 Stream */
    axclrtCpuKernelTensor inputs[2] = {
        {.devPtr = dev_a, .size = bytes, .dataType = AX_ENGINE_DT_FLOAT32, .dimCount = 1, .dims = {elems}},
        {.devPtr = dev_b, .size = bytes, .dataType = AX_ENGINE_DT_FLOAT32, .dimCount = 1, .dims = {elems}},
    };
    axclrtCpuKernelTensor outputs[1] = {
        {.devPtr = dev_out, .size = bytes, .dataType = AX_ENGINE_DT_FLOAT32, .dimCount = 1, .dims = {elems}},
    };
    my_kernel_params params = {.scale = 2.0f, .chunks = 0};
    axclrtCpuKernelArgs args = {
        .inputCount = 2,
        .inputs = inputs,
        .outputCount = 1,
        .outputs = outputs,
        .params = &params,
        .paramsSize = sizeof(params),
    };

    /* Launch 只表示请求已发出；args 中的描述符和 params 会在调用返回前被拷贝 */
    ret = axclrtLaunchCpuKernelAsync(kernel, &args, stream);
    if (ret == AXCL_SUCC) {
        /* 5. 同步 Stream，kernel 内部的执行失败在此处上报 */
        ret = axclrtSynchronizeStream(stream);
    }

    /* 此处可将 dev_out 拷贝回 Host 使用 */

    /* 6. 确保所有引用该模块的 Stream 均已同步后，再卸载模块 */
    axclrtCpuKernelUnloadModule(module);
    axclrtFree(dev_out);
    axclrtFree(dev_b);
    axclrtFree(dev_a);
    axclrtDestroyStream(stream);
    axclrtResetDevice(device_id);
    axclFinalize();
    return (ret == AXCL_SUCC) ? 0 : -1;
}
```

### 2.3. 编译链接 Host 应用

在已按 [Linux 安装指南](../../basic/install/linux.md) 安装 AXCL 软件包的 Host 环境（默认安装路径 `/usr/local/axhelix`）下，CPU Kernel Host 接口已包含在 `libaxcl_rt.so` 中，无需链接额外库：

- **CMake 工程**：

  ```cmake
  find_package(axcl REQUIRED)
  add_executable(my_app main.cpp)
  target_link_libraries(my_app PRIVATE axcl::rt)
  ```

- **pkg-config / 命令行编译**：

  ```bash
  g++ -O2 main.cpp $(pkg-config --cflags --libs axcl_rt) -o my_app
  ```

## 3. 调用约定与运行约束

在生产环境中集成 CPU Kernel 时，请重点注意以下运行时约束：

### 3.1. Device 内存要求

CPU Kernel 在设备 CPU 上直接解引用 `tensor.data`，因此传入 [axclrtCpuKernelTensor](../c/reference/struct.md#axclrtCpuKernelTensor) 的 `devPtr` 必须对应**当前目标 Device 上具有有效设备虚拟地址（VA）的设备内存**：

- **支持**：通过 [axclrtMalloc](../c/memory_api.md#axclrtMalloc)、[axclrtMallocCached](../c/memory_api.md#axclrtMallocCached) 分配的设备内存，以及通过 [axclrtMemMapDevAddr](../c/memory_api.md#axclrtMemMapDevAddr) 注册且带有有效设备 VA 的外部设备内存（例如绑定了 VA 的图像帧缓冲区）。
- **不支持**：通过 [axclrtIpcMemImportByKey](../c/memory_api.md#axclrtIpcMemImportByKey) 跨进程导入的设备内存地址。这类地址仅有物理地址（PA）且设备 VA 为 `0`，传入 [axclrtLaunchCpuKernelAsync](../c/cpu_kernel_api.md#axclrtLaunchCpuKernelAsync) 会直接返回 [AXCL_ERR_CPU_KERNEL_ILLEGAL_PARAM](../c/reference/error.md#AXCL_ERR_CPU_KERNEL_ILLEGAL_PARAM)。
- `devPtr` 与 `stream` 必须属于同一个 Device，且 `tensor.size` 不能为 `0`。

<a id="cpu-kernel-cache"></a>

### 3.2. Cache 一致性维护

[axclrtLaunchCpuKernelAsync](../c/cpu_kernel_api.md#axclrtLaunchCpuKernelAsync) 根据张量内存属性在 Device 的目标 `stream` 上按顺序自动完成 cache 维护：

- **非 cached 内存（[axclrtMalloc](../c/memory_api.md#axclrtMalloc)）**：设备 CPU 与 NPU/DMA 直接读写物理内存，不执行任何 cache 操作，零额外开销（推荐小体积输出张量使用）。
- **cached 内存（[axclrtMallocCached](../c/memory_api.md#axclrtMallocCached)）**：
  - 输入张量：Device 在 `stream` 上调用 kernel `run()` 之前逐个自动执行 cache invalidate，确保设备 CPU 读到前序 NPU 或 DMA 写入的最新数据。
  - 输出张量：kernel `run()` 成功返回后，Device 在 `stream` 上逐个自动执行 cache flush，后续直接发起 D2H DMA 或交给硬件引擎读取时无需在 Host 侧额外调用 [axclrtMemFlush](../c/memory_api.md#axclrtMemFlush)。
  - 子切片对齐：若将单块 `axclrtMallocCached` 缓冲区切分为多个张量切片，请将切片偏移与长度按 64 字节 cache line 对齐，避免与并发读写的其他区域共享同一条 cache line。
- **外部注册内存（[axclrtMemMapDevAddr](../c/memory_api.md#axclrtMemMapDevAddr)）**：外部注册的设备内存地址不携带缓存属性标记，框架不对其执行 cache 维护，一致性由外部内存持有方保证。

关于 Device 内存属性和 cache 维护的完整说明，请参见 [内存管理](memory.md)。

### 3.3. 异步执行与错误报告

- `stream` 参数不能为 `NULL`，且必须属于加载该模块的 Device。
- [axclrtLaunchCpuKernelAsync](../c/cpu_kernel_api.md#axclrtLaunchCpuKernelAsync) 是单向调用：Device 不回应答，因此返回值只覆盖 Host 侧。若参数校验未通过（例如张量数量与 kernel 声明不符、内存非法等），会立即返回错误且不发送；请求发出之后，Device 侧失败会在该 Stream 的下一次 [axclrtSynchronizeStream](../c/stream_api.md#axclrtSynchronizeStream) 调用时报告为带 `AXCL_ID_DEVICE`（位 `[23:16]` 为 `0x31`）的错误码：模块在 Launch 到达前已被卸载时报告 [AXCL_ERR_CPU_KERNEL_NOT_FOUND](../c/reference/error.md#AXCL_ERR_CPU_KERNEL_NOT_FOUND)（`0x80315C20`），Stream 队列满时报告 [AXCL_ERR_WORKER_ENQUEUE](../c/reference/error.md#AXCL_ERR_WORKER_ENQUEUE)（`0x80315670`），kernel 自身返回非 `0`（或 cached 张量 cache 维护失败）时报告 [AXCL_ERR_CPU_KERNEL_EXECUTE](../c/reference/error.md#AXCL_ERR_CPU_KERNEL_EXECUTE)（`0x80315C22`）。按 `axclrtSynchronizeStream` 约定，在 Host 侧识别特定异步错误时请比对低 16 位，例如 `(err & 0xFFFF) == (AXCL_ERR_CPU_KERNEL_EXECUTE & 0xFFFF)`。
- 与其他异步任务一致，某个任务出错后，该 Stream 中尚未开始执行的后续任务会被跳过，直到同步并取走错误。

### 3.4. 卸载时机与并发规则

- 当模块仍有在途（排队中或执行中）的 Launch 任务时，释放**最后一个**模块引用会返回 [AXCL_ERR_CPU_KERNEL_BUSY](../c/reference/error.md#AXCL_ERR_CPU_KERNEL_BUSY)；此时引用计数保持不变，模块仍然有效，同步相关 Stream 后再次调用 [axclrtCpuKernelUnloadModule](../c/cpu_kernel_api.md#axclrtCpuKernelUnloadModule) 即可完成卸载。
- 最后一个引用释放成功后，该模块句柄及其派生出的全部 kernel 句柄立即失效，不可继续使用。
- 不要在多线程中并发对同一个模块调用 Launch 与最后一次 Unload。

### 3.5. 规格上限

下表汇总了 CPU Kernel 的公开上限（定义见 [宏定义](../c/reference/macro.md)）：

| 项目 | 宏 / 约束 | 上限值 |
|---|---|---|
| 单个张量最大维度数 | [AXCL_CPU_KERNEL_MAX_DIM_CNT](../c/reference/macro.md#AXCL_CPU_KERNEL_MAX_DIM_CNT) | `8` |
| 单次 Launch 最大输入 / 输出张量数 | [AXCL_CPU_KERNEL_MAX_TENSOR_CNT](../c/reference/macro.md#AXCL_CPU_KERNEL_MAX_TENSOR_CNT) | 各 `32` 个 |
| 单次 Launch 参数块最大字节数 | [AXCL_CPU_KERNEL_MAX_PARAMS_SIZE](../c/reference/macro.md#AXCL_CPU_KERNEL_MAX_PARAMS_SIZE) | `16384` B（16 KiB） |
| Kernel 名称缓冲区长度（含结尾 `'\0'`） | [AXCL_CPU_KERNEL_NAME_LEN](../c/reference/macro.md#AXCL_CPU_KERNEL_NAME_LEN) | `64` B（有效名称 `< 64` 字节） |
| Kernel 版本缓冲区长度（含结尾 `'\0'`） | [AXCL_CPU_KERNEL_VERSION_LEN](../c/reference/macro.md#AXCL_CPU_KERNEL_VERSION_LEN) | `32` B（有效版本 `< 32` 字节） |
| 单个 `.so` 模块最多导出的 kernel 数 | 设备侧加载校验 | `64` 个 |

## 4. 内置 Kernel：YOLOv5 / YOLOv7 后处理（`yolov5_decode`）

AXCL 固件在设备 `/opt/lib/` 下预装了面向 anchor-based YOLOv5 / YOLOv7 检测模型的后处理库，应用无需自行编译 kernel，只需包含 `axcl_cpu_kernel_yolo.h` 即可直接调用。

- **内置库名**：[AXCL_CPU_KERNEL_YOLO_LIB](../c/reference/macro.md#AXCL_CPU_KERNEL_YOLO_LIB)（`"libaxcl_cpu_kernel_yolo.so"`）
- **Kernel 名称**：[AXCL_CPU_KERNEL_YOLOV5_DECODE](../c/reference/macro.md#AXCL_CPU_KERNEL_YOLOV5_DECODE)（`"yolov5_decode"`）

### 4.1. 张量布局契约

`yolov5_decode` 固定接收 **3 个输入张量**和 **2 个输出张量**，每格固定 [AXCL_YOLOV5_ANCHORS_PER_CELL](../c/reference/macro.md#AXCL_YOLOV5_ANCHORS_PER_CELL)（`3`）个 anchor，并执行 per-class NMS：

| 方向 | 索引 | 含义 | 数据类型 | 逻辑维度（`dims`） | 说明 |
|---|---|---|---|---|---|
| 输入 | `0` | stride 8 特征图 | `AX_ENGINE_DT_FLOAT32` | `{1, H/8, W/8, 3*(C+5)}` | NHWC 排布，`H = modelHeight`，`W = modelWidth`，`C = numClasses` |
| 输入 | `1` | stride 16 特征图 | `AX_ENGINE_DT_FLOAT32` | `{1, H/16, W/16, 3*(C+5)}` | NHWC 排布，按 stride 8 / 16 / 32 顺序传入 |
| 输入 | `2` | stride 32 特征图 | `AX_ENGINE_DT_FLOAT32` | `{1, H/32, W/32, 3*(C+5)}` | NHWC 排布，`H` 与 `W` 须能被 32 整除 |
| 输出 | `0` | `dets`（检测框） | `AX_ENGINE_DT_FLOAT32` | `{capacity, 6}` | 每行 6 个 `float`：`cx, cy, w, h, score, class`，坐标按模型输入宽高归一化；`capacity >= maxDet` |
| 输出 | `1` | `count`（有效框数） | `AX_ENGINE_DT_SINT32` | `{1}` | 写入经 NMS 过滤后的实际检测框条数，范围 `[0, maxDet]` |

### 4.2. 参数结构体（`axclYolov5Params`）

参数块类型 [axclYolov5Params](../c/reference/struct.md#axclYolov5Params) 字段说明如下：

| 字段 | 类型 | 说明与要求 |
|---|---|---|
| `modelWidth`、`modelHeight` | `int32_t` | 模型输入宽、高（像素），须为正数且能被 32 整除 |
| `numClasses` | `uint32_t` | 分类数量，有效范围 `[1, 4096]` |
| `anchors[3][6]` | `float` | 对应 stride 8、16、32 三个 head 的 anchor，每行按 `w0, h0, w1, h1, w2, h2` 排列 |
| `confThreshold` | `float` | 置信度阈值，调用方需预先裁剪到 `[0.001f, 0.999f]` |
| `nmsThreshold` | `float` | per-class NMS 的 IoU 阈值 |
| `maxDet` | `uint32_t` | NMS 后保留的最大检测框数，须 `> 0` 且不超过输出 `dets` 的 `capacity` |
| `parallelChunks` | `uint32_t` | 并行分片数；填 `0` 由框架自动选择默认并发度 |

### 4.3. 与 Engine 推理衔接示例

以下片段展示如何在同一条 Stream 上将 [axclrtEngineExecuteAsync](../c/engine_api.md#axclrtEngineExecuteAsync) 的 3 个输出 buffer 直接作为 `yolov5_decode` 的输入，最后只把 `dets` 和 `count` 拷回 Host：

```c
#include "axcl.h"
#include "axcl_cpu_kernel_yolo.h"

/* 假设已完成模型加载、stream 创建，并已获取 NPU 输出的 3 个设备指针 head_dev[0..2] */
axclrtCpuKernelModule yolo_mod = NULL;
axclrtCpuKernel yolo_kernel = NULL;
axclrtCpuKernelLoadModule(AXCL_CPU_KERNEL_YOLO_LIB, &yolo_mod);
axclrtCpuKernelGet(yolo_mod, AXCL_CPU_KERNEL_YOLOV5_DECODE, &yolo_kernel);

const uint32_t max_det = 100;
const size_t dets_bytes = max_det * 6 * sizeof(float);
const size_t count_bytes = sizeof(int32_t);
void *dev_dets = NULL, *dev_count = NULL;
axclrtMalloc(&dev_dets, dets_bytes, AXCL_MEM_MALLOC_HUGE_FIRST);
axclrtMalloc(&dev_count, count_bytes, AXCL_MEM_MALLOC_HUGE_FIRST);

axclYolov5Params params = {
    .modelWidth = 640,
    .modelHeight = 640,
    .numClasses = 80,
    .anchors = {
        {10.f, 13.f, 16.f, 30.f, 33.f, 23.f},
        {30.f, 61.f, 62.f, 45.f, 59.f, 119.f},
        {116.f, 90.f, 156.f, 198.f, 373.f, 326.f},
    },
    .confThreshold = 0.25f,
    .nmsThreshold = 0.45f,
    .maxDet = max_det,
    .parallelChunks = 0,
};

const uint32_t ch = AXCL_YOLOV5_ANCHORS_PER_CELL * (params.numClasses + 5);
axclrtCpuKernelTensor inputs[AXCL_YOLOV5_HEAD_CNT] = {
    {.devPtr = head_dev[0], .size = 80 * 80 * ch * sizeof(float),
     .dataType = AX_ENGINE_DT_FLOAT32, .dimCount = 4, .dims = {1, 80, 80, ch}},
    {.devPtr = head_dev[1], .size = 40 * 40 * ch * sizeof(float),
     .dataType = AX_ENGINE_DT_FLOAT32, .dimCount = 4, .dims = {1, 40, 40, ch}},
    {.devPtr = head_dev[2], .size = 20 * 20 * ch * sizeof(float),
     .dataType = AX_ENGINE_DT_FLOAT32, .dimCount = 4, .dims = {1, 20, 20, ch}},
};
/* dev_dets 与 dev_count 必须是不同的缓冲区：kernel 先写检测框、后写 count，
   同一块缓冲区会让 count 覆盖掉第一个框 */
axclrtCpuKernelTensor outputs[2] = {
    {.devPtr = dev_dets, .size = dets_bytes,
     .dataType = AX_ENGINE_DT_FLOAT32, .dimCount = 2, .dims = {max_det, 6}},
    {.devPtr = dev_count, .size = count_bytes,
     .dataType = AX_ENGINE_DT_SINT32, .dimCount = 1, .dims = {1}},
};
axclError ret;
axclrtCpuKernelArgs args = {
    .inputCount = AXCL_YOLOV5_HEAD_CNT,
    .inputs = inputs,
    .outputCount = 2,
    .outputs = outputs,
    .params = &params,
    .paramsSize = sizeof(params),
};

/* 1. 同一 Stream 上紧接推理执行设备侧后处理。
      两个调用都只表示请求已发出；若 launch 在 Host 侧被拒绝则 kernel 不会执行，没有结果可回传，错误立即返回 */
if ((ret = axclrtEngineExecuteAsync(model_id, ctx_id, group, io, stream)) != AXCL_SUCC) {
    goto out;
}
if ((ret = axclrtLaunchCpuKernelAsync(yolo_kernel, &args, stream)) != AXCL_SUCC) {
    goto out;
}

/* 2. 仅将紧凑的 count 和 dets 拷贝回 Host 并同步 */
if ((ret = axclrtMemcpyAsync(host_count, dev_count, count_bytes, AXCL_MEMCPY_DEVICE_TO_HOST, stream)) != AXCL_SUCC) {
    goto out;
}
if ((ret = axclrtMemcpyAsync(host_dets, dev_dets, dets_bytes, AXCL_MEMCPY_DEVICE_TO_HOST, stream)) != AXCL_SUCC) {
    goto out;
}

/* 3. kernel 内部的失败在这里报告，而不是在上面的 launch。只有本次同步成功后才能读 host_count 与
      host_dets：在此之前 Device 可能尚未写入 */
ret = axclrtSynchronizeStream(stream);

out:
    /* ret != AXCL_SUCC 时检测结果无效，不要使用 */
```

```{note}
即使 NPU 输出分配为 `axclrtMallocCached` 内存，框架也会在 `stream` 上于 `yolov5_decode` 执行前自动完成 cache invalidate，因此可以直接将 `axclrtEngineExecuteAsync` 与 `axclrtLaunchCpuKernelAsync` 连续提交到同一条 Stream，无需在中间插入同步或 `axclrtMemInvalidate`。详见 [3.2. Cache 一致性维护](#cpu-kernel-cache)。
```

## 5. 开发自定义 CPU Kernel

当内置 kernel 无法覆盖业务算子（如自定义模型后处理、特征聚合、稀疏筛选等）时，开发者可以自行编写并编译 `.so` 动态库，由 Host 应用直接加载到设备上执行。

### 5.1. Device 侧纯 C ABI 概览

自定义 kernel 库只需要包含单个公共头文件 `axcl_cpu_kernel.h`（已随 AXCL 安装到 `/usr/local/axhelix/include/`），**不依赖也不应链接任何 AXCL 运行库**。其核心定义如下：

- **唯一导出入口**：

  ```c
  AXCL_CPU_KERNEL_API int32_t axclCpuKernelGetApiV1(const axclCpuKernelApi **apis, uint32_t *count);
  ```

  框架 `dlopen` 动态库后只会查找 `axclCpuKernelGetApiV1`（宏 `AXCL_CPU_KERNEL_ENTRY`）。入口函数通过 `*apis` 返回静态数组指针、通过 `*count` 返回 kernel 个数，成功返回 `0`。

  头文件已在 C 链接区块内声明该入口，C 与 C++ 用同一种定义写法即可：C++ 源文件只要先包含 `axcl_cpu_kernel.h` 再定义入口，定义就沿用声明的 C 链接，导出未经名称修饰的 `axclCpuKernelGetApiV1`。

- **`AXCL_CPU_KERNEL_API` 导出标记**：

  ```{important}
  当使用 `-fvisibility=hidden` 编译动态库时（推荐做法，可避免内部符号冲突），**必须在 `axclCpuKernelGetApiV1` 定义处加上 `AXCL_CPU_KERNEL_API`**。漏加该标记时，编译、链接甚至 `dlopen` 都不会报错，只会在运行时因找不到入口符号而返回 [AXCL_ERR_CPU_KERNEL_INVALID_MODULE](../c/reference/error.md#AXCL_ERR_CPU_KERNEL_INVALID_MODULE)。
  ```

- **ABI 版本与结构体自描述**：
  - 每个 `axclCpuKernelApi` 元素必须将 `structSize` 设为 `sizeof(axclCpuKernelApi)`，将 `abiVersion` 设为 `AXCL_CPU_KERNEL_ABI_VERSION`（当前主版本 `1`、次版本 `0`）。
  - 框架严格校验主版本号（major 不同直接拒绝加载）；后续次版本（minor）只会在自带 `structSize`、以指针传递的结构体（`axclCpuKernelArgs`、`axclCpuKernelServices`）末尾追加字段。kernel 在 `run()` 中可通过检查 `args->structSize` 和 `args->services->structSize` 保持向后兼容。
  - 以数组形式传递的结构体在整个主版本内大小固定，因为两侧各自按自己的步长遍历：kernel 遍历 `args->inputs` / `args->outputs` 中的 `axclCpuTensor`，框架遍历库返回的 `axclCpuKernelApi` 表。因此 `axclCpuKernelApi::structSize` 必须严格等于 `sizeof(axclCpuKernelApi)`，大小不符的表项会被直接拒绝，而不是按错误的偏移解析。要扩展这两个结构体需要新的入口函数，而非新的次版本。

- **`axclCpuKernelArgs` 与 `axclCpuTensor`**：

  ```c
  typedef struct axclCpuTensor {
      uint32_t dataType;                          /* AX_ENGINE_DATA_TYPE_T 枚举值 */
      uint32_t dimCount;                          /* dims 中有效维度数 */
      uint32_t dims[AXCL_CPU_KERNEL_MAX_DIM_CNT]; /* 逻辑形状 */
      uint64_t size;                              /* 可安全访问的字节长度 */
      void *data;                                 /* Device CPU 地址，仅在 run() 期间有效 */
  } axclCpuTensor;

  typedef struct axclCpuKernelArgs {
      uint32_t structSize;
      uint32_t inputCount;
      const axclCpuTensor *inputs;
      uint32_t outputCount;
      axclCpuTensor *outputs;
      const void *params;                         /* Host 传入的参数块副本 */
      uint32_t paramsSize;
      const axclCpuKernelServices *services;      /* 非 NULL */
  } axclCpuKernelArgs;
  ```

  由于 Host（如 x86_64）与 Device（ARM64）可能属于不同 CPU 架构，**自定义 `params` 结构体应全部使用定长基础类型（`int32_t`、`uint32_t`、`float` 等），避免 `long`、`size_t` 或指针成员**，并在两侧用 `static_assert`（或 `_Static_assert`）锁定 `sizeof` 和各字段 `offsetof`。

### 5.2. 使用 `services->parallelFor` 多核并行

框架通过 `args->services` 向 kernel 注入多核并行原语：

```c
typedef void (*axclCpuKernelRangeFn)(void *arg, uint64_t begin, uint64_t end);

typedef struct axclCpuKernelServices {
    uint32_t structSize;
    uint32_t cpuCount;  /* 最大并行度（含调用线程），非单 Stream 独占 */
    void (*parallelFor)(uint64_t total, uint32_t chunks,
                        axclCpuKernelRangeFn body, void *arg);
} axclCpuKernelServices;
```

使用要点：

- **分段规则**：将 `[0, total)` 均匀拆分为不超过 `min(chunks, cpuCount)` 段分发到线程池。`chunks == 0` 时由框架决定段数：只有一个 Stream 调用时最多 `cpuCount` 段，多个 Stream 同时调用时减少段数，最少在调用线程上执行整个区间。需要固定分段时请传入非 0 的 `chunks`。
- **同步返回**：`parallelFor` 会阻塞等待所有分段全部执行完毕后才返回，不会抛出异常。
- **参数语义**：回调中的 `begin` 和 `end` 是**工作项索引范围**，而不是线程编号。
- **禁止依赖嵌套并行**：在 `body` 内部再次调用 `parallelFor` 时，为避免共享线程池死锁，框架会直接在当前线程串行跑完整个范围（安全但不会获得额外并行度），因此请只在最合适的一层并行。
- **归约类计算保证确定性**：如果 kernel 需要做求和等归约操作（如 `reduce_sum`），应为每个分段准备独立的局部槽位，在 `parallelFor` 返回后按固定分段顺序合并，避免原子竞争，并保证相同分片下结果完全可复现。

### 5.3. `run()` 实现必须遵守的 5 条契约

`axcl_cpu_kernel.h` 对 `run()` 的运行行为约定了 5 条硬性规则，违反可能导致进程崩溃或数据竞争：

1. **纯计算，无副作用**：只读写 `inputs[i].data` 与 `outputs[i].data`，按需调用 `services->parallelFor`。不要在 kernel 内调用任何 AXCL API，不要自行维护 cache，不要将 `data` 指针缓存到静态变量并在 `run()` 返回后继续访问。
2. **自行校验输入输出**：框架只校验张量总数是否匹配声明以及内存地址是否有效；`structSize`、张量的 `dataType`、`dimCount`、`dims`、`size` 以及 `paramsSize` 均由 kernel 自行校验，不匹配时返回非 `0` 错误码（该值会记录到 Device 日志中便于排查）。
3. **完全可重入（线程安全）**：不同 Stream 可能在同一时刻并发调用同一个 kernel。临时缓冲区必须按次持有（栈上或单次调用内局部申请），严禁跨调用共享可变全局/静态缓冲区。
4. **不可阻塞**：`run()` 运行在 Stream 消费线程上，严禁执行文件/网络 I/O、`sleep` 或长时间等待锁，以免卡死整条 Stream。
5. **异常不得逃逸**：若使用 C++ 编写 kernel，**绝对不能让任何 C++ 异常逃逸出 `run()` 或 `parallelFor` 回调函数**。框架侧不会捕获异常，未捕获异常会直接终止设备 Worker 进程。必须在 `run()` 与回调内部 `try / catch`，通过 `arg` 标记失败并由 `run()` 返回非 `0`。

### 5.4. 最小完整示例（纯 C）

下面的代码实现了一个单文件、零外部依赖的自定义 kernel 库 `my_scale_kernel.c`，支持输入张量逐元素缩放：

```c
#include <stdint.h>
#include <stddef.h>
#include "axcl_cpu_kernel.h"

#define AX_DT_FLOAT32 3 /* 对应 ax_engine_type.h 中的 AX_ENGINE_DT_FLOAT32 */

typedef struct {
    float factor;
    uint32_t chunks;
} scale_params_t;

typedef struct {
    const float *in;
    float *out;
    float factor;
} scale_work_t;

static void scale_range(void *arg, uint64_t begin, uint64_t end) {
    const scale_work_t *w = (const scale_work_t *)arg;
    for (uint64_t i = begin; i < end; ++i) {
        w->out[i] = w->in[i] * w->factor;
    }
}

static int32_t scale_run(const axclCpuKernelArgs *args) {
    if (!args || args->structSize < sizeof(axclCpuKernelArgs) ||
        !args->services || args->services->structSize < sizeof(axclCpuKernelServices) ||
        !args->services->parallelFor) {
        return -1;
    }
    if (!args->params || args->paramsSize != sizeof(scale_params_t)) {
        return -2;
    }
    if (args->inputCount != 1 || args->outputCount != 1 || !args->inputs || !args->outputs) {
        return -3;
    }

    const axclCpuTensor *in = &args->inputs[0];
    axclCpuTensor *out = &args->outputs[0];
    if (!in->data || !out->data ||
        (uintptr_t)in->data % sizeof(float) != 0 ||
        (uintptr_t)out->data % sizeof(float) != 0 ||
        in->dataType != AX_DT_FLOAT32 || out->dataType != AX_DT_FLOAT32 ||
        in->dimCount == 0 || in->dimCount != out->dimCount) {
        return -4;
    }

    /* 先按缓冲区算出元素预算，再逐维对照预算累乘：dims 由调用方给出，直接连乘会回绕 */
    const uint64_t in_budget = in->size / sizeof(float);
    const uint64_t out_budget = out->size / sizeof(float);
    const uint64_t budget = (in_budget < out_budget) ? in_budget : out_budget;

    uint64_t elems = 1;
    for (uint32_t d = 0; d < in->dimCount; ++d) {
        const uint32_t dim = in->dims[d];
        if (dim == 0 || dim != out->dims[d]) {
            return -5;
        }
        if (elems > budget / dim) {
            return -6;
        }
        elems *= dim;
    }

    /* 允许独立缓冲区或起始地址相同的原地缩放，拒绝部分重叠的切片 */
    const uint64_t bytes = elems * sizeof(float);
    const uintptr_t in_addr = (uintptr_t)in->data;
    const uintptr_t out_addr = (uintptr_t)out->data;
    if (in_addr != out_addr) {
        const uintptr_t dist = (in_addr < out_addr) ? (out_addr - in_addr) : (in_addr - out_addr);
        if (dist < bytes) {
            return -7;
        }
    }

    const scale_params_t *p = (const scale_params_t *)args->params;
    scale_work_t work = {
        .in = (const float *)in->data,
        .out = (float *)out->data,
        .factor = p->factor,
    };
    args->services->parallelFor(elems, p->chunks, scale_range, &work);
    return 0;
}

static const axclCpuKernelApi k_apis[] = {
    {
        .structSize = sizeof(axclCpuKernelApi),
        .abiVersion = AXCL_CPU_KERNEL_ABI_VERSION,
        .name = "tensor_scale",
        .version = "1.0.0",
        .inputCount = 1,
        .outputCount = 1,
        .run = scale_run,
    },
};

AXCL_CPU_KERNEL_API int32_t axclCpuKernelGetApiV1(const axclCpuKernelApi **apis, uint32_t *count) {
    if (!apis || !count) {
        return -1;
    }
    *apis = k_apis;
    *count = (uint32_t)(sizeof(k_apis) / sizeof(k_apis[0]));
    return 0;
}
```

更多参考（含 `vector_add` 与确定性分段归约 `reduce_sum` 实现），可查阅 SDK 源码中的 `device/cpu_kernels/sample/sample_kernel.c`。

## 6. 交叉编译与验证

### 6.1. 编译自定义 Kernel 动态库

CPU Kernel 运行在设备的 **ARM64 Linux（aarch64 glibc）** 环境中。即使 Host 是 x86_64 机器，也必须使用 ARM64 Linux 交叉工具链编译 `.so`（建议使用与设备固件匹配的 GNU 交叉工具链，例如 [用户态编译](../build/usr.md#build-ax8860) 中使用的 `arm-gnu-toolchain-13.3.rel1`，避免因目标 glibc / libstdc++ 版本过高导致设备上 `dlopen` 失败）。

**命令行单文件编译示例**（将 `CROSS_CC` 替换为本地 ARM64 Linux 交叉编译器路径）：

```bash
CROSS_CC=/usr/local/arm-gnu-toolchain-13.3.rel1-x86_64-aarch64-none-linux-gnu/bin/aarch64-none-linux-gnu-gcc

${CROSS_CC} -O2 -shared -fPIC -fvisibility=hidden \
    -I/usr/local/axhelix/include \
    my_scale_kernel.c -o libmy_scale_kernel.so
```

编译完成后，建议在 Host 上快速检查三项：

```bash
# 1. 确认目标架构为 ARM aarch64
file libmy_scale_kernel.so

# 2. 确认唯一入口符号 axclCpuKernelGetApiV1 已导出（显示为 T）
nm -D --defined-only libmy_scale_kernel.so | grep axclCpuKernelGetApiV1

# 3. 确认未意外引入设备上不存在的第三方动态库依赖
readelf -d libmy_scale_kernel.so | grep NEEDED
```

若使用 CMake 管理自定义 kernel 工程，可参考以下最小 `CMakeLists.txt`（通过 `-DCMAKE_TOOLCHAIN_FILE=...` 指定 ARM64 工具链）：

```cmake
cmake_minimum_required(VERSION 3.16)
project(my_cpu_kernel LANGUAGES C)

add_library(my_scale_kernel SHARED my_scale_kernel.c)
target_include_directories(my_scale_kernel PRIVATE /usr/local/axhelix/include)
target_compile_options(my_scale_kernel PRIVATE -O2 -Wall -Wextra -fvisibility=hidden)
set_target_properties(my_scale_kernel PROPERTIES
    C_STANDARD 11
    C_VISIBILITY_PRESET hidden
)
```

### 6.2. 跨架构数值一致性建议

如果业务需要让设备侧 ARM64 kernel 的输出与 Host x86_64 参考实现**逐位 / 逐 float 对齐**（例如回归比对测试），建议注意以下三点工程细节：

- **关闭 FMA 融合**：GCC 在 aarch64 上默认会将 `a * b + c` 融合成单次舍入的 FMA 指令，而 x86_64 默认不融合，会导致末位舍入差异。需要逐 float 一致时请添加编译选项 `-ffp-contract=off`。
- **排序使用全序比较器**：例如贪心 NMS 排序时，如果仅比较 `score`，同分候选框的相对顺序会因 `std::sort` 实现（设备侧 `libstdc++` 与其他平台标准库）不同而变化，进而留下不同的框。建议在同分时依次比较 `class_id` 和坐标形成严格全序。
- **正确过滤 `NaN`**：阈值判断建议写成 `!(score >= threshold)` 而不是 `score < threshold`，避免 `NaN` 绕过过滤进入排序阶段破坏严格弱序。

### 6.3. 使用官方示例验证环境

AXCL 提供了开箱即用的示例程序 `axcl_sample_cpu_kernel`（位于 `/usr/local/axhelix/bin/` 或 SDK 编译产物 `bin/` 下），可用于快速验证内置库与自定义 `.so` 的上传执行链路：

```bash
# 1. 在 0 号设备上运行固件自带的示例 kernel（/opt/lib/libaxcl_sample_cpu_kernel.so）
axcl_sample_cpu_kernel -d 0

# 2. 上传并运行 Host 本地编译的兼容 kernel 库
axcl_sample_cpu_kernel -d 0 -k ./libaxcl_sample_cpu_kernel.so
```

## 7. 错误码与常见问题排查

CPU Kernel 属于 `AXCL_CPU_KERNEL` 子模块（子模块 ID `0x5C`，见 [宏定义](../c/reference/macro.md#AXCL_CPU_KERNEL)），可通过 [axclrtGetErrorString](../c/other_api.md#axclrtGetErrorString) 获取可读描述，完整定义见 [错误码](../c/reference/error.md)。

### 7.1. 常用错误码速查

| 错误码 | 常见触发原因 | 建议处理方式 |
|---|---|---|
| [AXCL_ERR_CPU_KERNEL_NOT_FOUND](../c/reference/error.md#AXCL_ERR_CPU_KERNEL_NOT_FOUND) | Host 文件不存在/不可读；设备 `/opt/lib/` 下无对应内置库；模块中不存在指定名称的 kernel；或异步 Launch 到达设备前模块已被卸载（同步 Stream 时报 `0x80315C20`） | 检查 `path` 是否含 `'/'`（区分内置库与上传文件）；核对 kernel 名称拼写与 `axclCpuKernelGetApiV1` 声明是否一致；确保所有相关 Stream 同步后再卸载模块 |
| [AXCL_ERR_CPU_KERNEL_INVALID_MODULE](../c/reference/error.md#AXCL_ERR_CPU_KERNEL_INVALID_MODULE) | `.so` 无法被设备 `dlopen`（如架构不匹配、缺少依赖库）；未导出 `axclCpuKernelGetApiV1`；ABI 主版本号不匹配；kernel 列表非法（超 64 个、重名、名称/版本超长、`run` 为空） | 用 `file` 和 `nm -D` 检查架构与导出符号，并查看设备日志获取具体失败原因 |
| [AXCL_ERR_CPU_KERNEL_ILLEGAL_PARAM](../c/reference/error.md#AXCL_ERR_CPU_KERNEL_ILLEGAL_PARAM) | `stream` 为 `NULL` 或不属于该模块所在 Device；输入/输出张量个数与声明不符；`devPtr` 为 IPC 导入的设备内存地址（无 Device VA）或不属于 `stream` 所在 Device；`dimCount > 8`、`paramsSize > 16384` 或句柄无效 | 逐项核对 Stream 归属、张量个数、维度、参数大小以及设备内存来源 |
| [AXCL_ERR_CPU_KERNEL_BUSY](../c/reference/error.md#AXCL_ERR_CPU_KERNEL_BUSY) | 释放最后一个模块引用时，设备上仍有未完成的该模块执行任务 | 对所有使用该模块的 Stream 执行 [axclrtSynchronizeStream](../c/stream_api.md#axclrtSynchronizeStream) 后重试卸载 |
| [AXCL_ERR_CPU_KERNEL_EXECUTE](../c/reference/error.md#AXCL_ERR_CPU_KERNEL_EXECUTE) | kernel 的 `run()` 函数返回了非 `0` 值，或 cached 张量的 cache 维护失败 | 在同步 Stream 时捕获该错误（Device 上报值为 `0x80315C22`，请比对低 16 位 `(err & 0xFFFF) == (AXCL_ERR_CPU_KERNEL_EXECUTE & 0xFFFF)`），并通过设备日志检索 `kernel '<name>'` 查看原始返回值或 cache 维护错误 |

### 7.2. 高频问题排查

1. **自定义 `.so` 编译无报错，但加载时返回 `AXCL_ERR_CPU_KERNEL_INVALID_MODULE`**
   - 检查 `file libxxx.so` 是否为 `ARM aarch64`（误用 Host x86_64 编译器是常见原因）；
   - 检查 `nm -D --defined-only libxxx.so` 是否导出 `axclCpuKernelGetApiV1`（启用 `-fvisibility=hidden` 时需加 `AXCL_CPU_KERNEL_API`）；
   - 检查 `.so` 是否依赖了设备上不存在的第三方动态库或更高版本的 `GLIBC` / `GLIBCXX` 符号。
2. **同步 Stream 时报告 `AXCL_ERR_CPU_KERNEL_EXECUTE`（`0x80315C22`），如何定位 `run()` 内部具体原因？**
   - Device 侧异步错误在位 `[23:16]` 携带 `AXCL_ID_DEVICE`，Host 侧请通过 `(err & 0xFFFF) == (AXCL_ERR_CPU_KERNEL_EXECUTE & 0xFFFF)` 识别。框架会将 `run()` 返回的原始非 `0` 整数值记录到设备侧 Worker 日志（格式含 `kernel '<name>' v<ver> returned <code>`）。可使用 [axcl-smi](../tools/smi.md)（`axcl-smi collect-log -d <id>`）或 [日志收集工具](../tools/collect_logs.md)（`axcl-collect-logs`）导出设备日志并检索关键词 `cpu_kernel`。
3. **计算结果偶尔错乱或读到旧数据**
   - 若将单块 [axclrtMallocCached](../c/memory_api.md#axclrtMallocCached) 缓冲区切分为多个张量，确认各切片的偏移与 `size` 按 64 字节 cache line 对齐且完整覆盖算子实际读写字节范围；若使用外部注册内存（[axclrtMemMapDevAddr](../c/memory_api.md#axclrtMemMapDevAddr)），确认已按 [3.2. Cache 一致性维护](#cpu-kernel-cache) 由外部内存持有方完成同步；
   - 核对 Host 与 Device 两侧自定义 `params` 结构体对齐和字段偏移完全一致；
   - 排查多 Stream 并发调用同一个 kernel 时，kernel 内部是否存在未隔离的静态/全局可变状态。

## 8. 相关文档

- [CPU Kernel API](../c/cpu_kernel_api.md)：Host 侧公共接口的完整定义与参数说明；
- [结构体与类型定义](../c/reference/struct.md)：`axclrtCpuKernelTensor`、`axclrtCpuKernelArgs`、`axclrtCpuKernelInfo`、`axclYolov5Params` 等结构定义；
- [宏定义](../c/reference/macro.md)：CPU Kernel 上限宏与内置 YOLO 库宏定义；
- [错误码](../c/reference/error.md)：`AXCL_ERR_CPU_KERNEL_*` 全部错误码与十六进制值；
- [编程模型](programming.md)：Stream、Event 与异步任务错误报告机制；
- [内存管理](memory.md)：Device 内存分配、cached 内存与外部内存互操作；
- [axcl-smi](../tools/smi.md) 与 [日志收集](../tools/collect_logs.md)：查看设备状态与导出设备侧日志；
- [用户态编译](../build/usr.md)：ARM64 GNU 交叉工具链安装与环境准备参考。
