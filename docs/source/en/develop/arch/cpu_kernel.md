# CPU Kernel

CPU Kernel provides device-side CPU compute for AXCL applications: you build pure-C ABI compute logic into a shared library (`.so`) for the Device architecture (ARM64 Linux), load it onto the Device, and launch it asynchronously on an `axclrtStream`. Computation runs in place on the Device CPU so large intermediate tensors never have to cross back to the Host.

In a typical object-detection pipeline, NPU output feature maps stay in Device memory while a CPU Kernel performs decoding and NMS right after inference on the same Stream, returning only compact detection boxes to the Host (for example, reducing per-frame YOLOv5s D2H transfer from several megabytes to a few hundred bytes).

This guide is written for application developers who invoke built-in kernels or author custom CPU Kernels. It covers the execution model, Host-side workflow, runtime constraints, the built-in `yolov5_decode` kernel, custom kernel authoring and cross-compilation, and troubleshooting. For complete Host API signatures and parameter definitions, see [CPU Kernel API](../c/cpu_kernel_api.md).

Before reading this guide, review [System Architecture](system.md), [Core Concepts](concept.md), [Memory Management](memory.md), and [Programming Model](programming.md) to understand the Host-Device model, Device / Context / Stream relationships, Device memory and cache semantics, and asynchronous submission.

## 1. Core Objects and Execution Model

### 1.1. Core Objects

| Object / Concept | Side | Description | Related API / Definition |
|---|---|---|---|
| Module handle (`axclrtCpuKernelModule`) | Host | Refers to a `.so` kernel library loaded on a Device; one library may export 1 to 64 kernels | [axclrtCpuKernelLoadModule](../c/cpu_kernel_api.md#axclrtCpuKernelLoadModule), [axclrtCpuKernelUnloadModule](../c/cpu_kernel_api.md#axclrtCpuKernelUnloadModule) |
| Kernel handle (`axclrtCpuKernel`) | Host | Refers to a named kernel inside a loaded module; owned by that module | [axclrtCpuKernelGet](../c/cpu_kernel_api.md#axclrtCpuKernelGet), [axclrtCpuKernelGetInfo](../c/cpu_kernel_api.md#axclrtCpuKernelGetInfo) |
| Tensor descriptor (`axclrtCpuKernelTensor`) | Host → Device | Describes an input or output tensor's Device memory address, byte size, data type, and logical shape | [axclrtCpuKernelTensor](../c/reference/struct.md#axclrtCpuKernelTensor) |
| Parameter block (`params`) | Host → Device | Plain-data structure defined by the kernel author, copied by byte at launch and forwarded to the Device | [axclrtCpuKernelArgs](../c/reference/struct.md#axclrtCpuKernelArgs) |
| Runtime services (`axclCpuKernelServices`) | Device | Framework service table passed to `run()`, currently providing multi-core `parallelFor` | `axcl_cpu_kernel.h` |

### 1.2. Module Ownership and Deduplication

- **Owned by the Device, not a Context**: Once loaded via [axclrtCpuKernelLoadModule](../c/cpu_kernel_api.md#axclrtCpuKernelLoadModule) onto the Device of the current thread's Context, the module handle and its kernel handles can be used on any Context or Stream of that Device. Destroying the Context does not unload the module.
- **Deduplication and reference counting**: Loading the same built-in library name or a Host file with identical content (matching SHA-256) again on the same Device returns the same handle and increments its reference count. Every successful [axclrtCpuKernelLoadModule](../c/cpu_kernel_api.md#axclrtCpuKernelLoadModule) call must be paired with one [axclrtCpuKernelUnloadModule](../c/cpu_kernel_api.md#axclrtCpuKernelUnloadModule).
- **Content-based reload**: Host uploads deduplicate by SHA-256 content digest rather than file path. If you rebuild and overwrite the `.so` at the same path during development, loading it again uploads and loads the new binary instead of silently reusing the old one.

### 1.3. Execution Model and Thread Scheduling

In a typical inference + post-processing pipeline, a CPU Kernel launch chains onto the same Stream as other asynchronous tasks:

```text
Host submissions (all asynchronous; return means sent, not completed):
  axclrtMemcpyAsync (H2D input image)
    -> axclrtEngineExecuteAsync (NPU inference; outputs stay in Device memory)
    -> axclrtLaunchCpuKernelAsync (in-place post-processing on Device CPU)
    -> axclrtMemcpyAsync (D2H compact post-processing results only)
    -> axclrtSynchronizeStream (wait for completion and collect any async error)
```

On the Device side:

- **Ordered within a Stream, concurrent across Streams**: Tasks on the same Stream execute in submission order on that Stream's consumer thread. Different Streams may invoke the same kernel concurrently.
- **Shared thread pool**: Each Device worker maintains a shared thread pool with maximum parallelism `min(online Device CPUs, 8)`. When a kernel splits work via `services->parallelFor`, the calling Stream thread participates in execution and helper threads run with `SCHED_OTHER`, the same policy as the Stream consumer threads. The pool is shared across concurrent Streams and is not exclusively reserved per Stream.

## 2. Host-Side Workflow

Host APIs are declared in `axcl_rt_cpu_kernel.h`, which is included automatically when you `#include "axcl.h"`. Include `axcl_cpu_kernel_yolo.h` explicitly only when calling the built-in YOLO decode kernel.

### 2.1. Loading Built-In vs. Host-Uploaded Libraries

[axclrtCpuKernelLoadModule](../c/cpu_kernel_api.md#axclrtCpuKernelLoadModule) distinguishes built-in libraries from Host files by whether `path` contains `'/'`:

| `path` form | Examples | Behavior |
|---|---|---|
| Bare name (no `'/'`) | `"libaxcl_cpu_kernel_yolo.so"` | Loads a pre-installed library from `/opt/lib/` on the Device |
| Relative or absolute path (contains `'/'`) | `"./libmy_kernel.so"`, `"/opt/app/libmy_kernel.so"` | Uploads the Host file to a temporary directory on the Device, loads it, and immediately unlinks the temporary file so nothing is left behind on the Device |

### 2.2. Standard Lifecycle Example

The standard lifecycle is: **initialize and select Device → create Stream → load module and look up kernel → allocate Device buffers and fill arguments → launch asynchronously → synchronize Stream → copy results back → unload module and clean up**.

The snippet below shows a minimal Host call flow (using the sample `vector_add` kernel; for a complete runnable sample, see `host/sample/cpu_kernel/main.cpp` in the SDK):

```c
#include <stdint.h>
#include <stdio.h>
#include "axcl.h"

/* Must match the Device kernel's parameter layout */
typedef struct {
    float scale;
    uint32_t chunks;
} my_kernel_params;

int run_example(int32_t device_id) {
    axclInit("");
    axclrtSetDevice(device_id);

    axclrtStream stream = NULL;
    axclrtCreateStream(&stream);

    /* 1. Load library (bare name -> Device /opt/lib; path with '/' -> upload from Host) */
    axclrtCpuKernelModule module = NULL;
    axclError ret = axclrtCpuKernelLoadModule("libaxcl_sample_cpu_kernel.so", &module);
    if (ret != AXCL_SUCC) {
        fprintf(stderr, "load failed: %s\n", axclrtGetErrorString(ret));
        axclrtDestroyStream(stream);
        axclrtResetDevice(device_id);
        axclFinalize();
        return -1;
    }

    /* 2. Look up kernel handle and optionally inspect metadata */
    axclrtCpuKernel kernel = NULL;
    axclrtCpuKernelInfo info = {0};
    axclrtCpuKernelGet(module, "vector_add", &kernel);
    axclrtCpuKernelGetInfo(kernel, &info);
    printf("kernel=%s v%s, inputs=%u, outputs=%u\n",
           info.name, info.version, info.inputCount, info.outputCount);

    /* 3. Allocate and populate Device memory (inputs a, b and output out) */
    const uint32_t elems = 4096;
    const size_t bytes = elems * sizeof(float);
    void *dev_a = NULL, *dev_b = NULL, *dev_out = NULL;
    axclrtMalloc(&dev_a, bytes, AXCL_MEM_MALLOC_HUGE_FIRST);
    axclrtMalloc(&dev_b, bytes, AXCL_MEM_MALLOC_HUGE_FIRST);
    axclrtMalloc(&dev_out, bytes, AXCL_MEM_MALLOC_HUGE_FIRST);
    /* Copy input data to dev_a and dev_b with axclrtMemcpy (omitted for brevity) */

    /* 4. Build tensor descriptors and parameter block, then enqueue on the Stream */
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

    /* Launch only indicates that the request has been submitted; descriptors and params in args are copied before returning */
    ret = axclrtLaunchCpuKernelAsync(kernel, &args, stream);
    if (ret == AXCL_SUCC) {
        /* 5. Synchronize the Stream; failures inside the kernel are reported here */
        ret = axclrtSynchronizeStream(stream);
    }

    /* Copy dev_out back to Host here */

    /* 6. Unload only after all Streams using this module have been synchronized */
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

### 2.3. Building and Linking Host Applications

On a Host installed according to the [Linux Installation Guide](../../basic/install/linux.md) (default prefix `/usr/local/axhelix`), the CPU Kernel Host APIs are built into `libaxcl_rt.so`; no extra library is required:

- **CMake**:

  ```cmake
  find_package(axcl REQUIRED)
  add_executable(my_app main.cpp)
  target_link_libraries(my_app PRIVATE axcl::rt)
  ```

- **pkg-config / CLI**:

  ```bash
  g++ -O2 main.cpp $(pkg-config --cflags --libs axcl_rt) -o my_app
  ```

## 3. Calling Conventions and Runtime Constraints

Pay attention to the following runtime contracts when integrating CPU Kernels into production applications.

### 3.1. Device Memory Requirements

Because a CPU Kernel dereferences `tensor.data` directly on the Device CPU, every `devPtr` in [axclrtCpuKernelTensor](../c/reference/struct.md#axclrtCpuKernelTensor) must resolve to **usable Device memory with a valid Device virtual address (VA)** on the target Device:

- **Supported**: Buffers allocated by [axclrtMalloc](../c/memory_api.md#axclrtMalloc) or [axclrtMallocCached](../c/memory_api.md#axclrtMallocCached), and external Device buffers registered with [axclrtMemMapDevAddr](../c/memory_api.md#axclrtMemMapDevAddr) that carry a valid Device VA.
- **Not supported**: Device memory addresses imported across processes via [axclrtIpcMemImportByKey](../c/memory_api.md#axclrtIpcMemImportByKey). IPC-imported addresses carry a physical address (PA) with Device VA `0` and are rejected by [axclrtLaunchCpuKernelAsync](../c/cpu_kernel_api.md#axclrtLaunchCpuKernelAsync) with [AXCL_ERR_CPU_KERNEL_ILLEGAL_PARAM](../c/reference/error.md#AXCL_ERR_CPU_KERNEL_ILLEGAL_PARAM).
- `devPtr` and `stream` must belong to the same Device, and `tensor.size` must be nonzero.

<a id="cpu-kernel-cache"></a>

### 3.2. Cache Maintenance

[axclrtLaunchCpuKernelAsync](../c/cpu_kernel_api.md#axclrtLaunchCpuKernelAsync) automatically maintains cache coherency on the target `stream` according to each tensor's allocation attributes:

- **Non-cached memory ([axclrtMalloc](../c/memory_api.md#axclrtMalloc))**: Device CPU and NPU/DMA access physical memory directly; no cache operation is performed and non-cached paths pay zero overhead (recommended for compact output buffers).
- **Cached memory ([axclrtMallocCached](../c/memory_api.md#axclrtMallocCached))**:
  - Input tensors: Before invoking the kernel's `run()` on `stream`, the Device automatically invalidates each cached input tensor so the Device CPU reads the latest data written by preceding NPU or DMA tasks.
  - Output tensors: After a successful `run()`, the Device automatically flushes each cached output tensor on `stream`, so subsequent D2H DMA copies or hardware consumers require no Host-side [axclrtMemFlush](../c/memory_api.md#axclrtMemFlush).
  - Sub-slice alignment: When slicing a single `axclrtMallocCached` allocation into multiple tensors, align slice offsets and sizes to 64-byte cache lines so concurrently accessed regions do not share a cache line.
- **Externally mapped memory ([axclrtMemMapDevAddr](../c/memory_api.md#axclrtMemMapDevAddr))**: Externally registered Device memory addresses carry no cache attribute flag, so coherency remains the responsibility of the external memory owner.

See [Memory Management](memory.md) for full Device memory and cache rules.

### 3.3. Asynchronous Execution and Error Reporting

- `stream` must not be `NULL` and must belong to the Device where the module was loaded.
- [axclrtLaunchCpuKernelAsync](../c/cpu_kernel_api.md#axclrtLaunchCpuKernelAsync) is one-way: the Device sends no acknowledgement, so the return value covers only the Host side. Validation errors (such as tensor count mismatches or invalid Device memory addresses) fail immediately without sending anything. Once the request is sent, Device-side failures are reported on the next [axclrtSynchronizeStream](../c/stream_api.md#axclrtSynchronizeStream) on that Stream with `AXCL_ID_DEVICE` (`0x31` in bits `[23:16]`): [AXCL_ERR_CPU_KERNEL_NOT_FOUND](../c/reference/error.md#AXCL_ERR_CPU_KERNEL_NOT_FOUND) (`0x80315C20`) if the module was unloaded before the launch arrived, [AXCL_ERR_WORKER_ENQUEUE](../c/reference/error.md#AXCL_ERR_WORKER_ENQUEUE) (`0x80315670`) if the Stream queue is full, and [AXCL_ERR_CPU_KERNEL_EXECUTE](../c/reference/error.md#AXCL_ERR_CPU_KERNEL_EXECUTE) (`0x80315C22`) if the kernel's `run()` returns nonzero (or cached tensor cache maintenance fails). Compare the low 16 bits on the Host as documented in `axclrtSynchronizeStream`, for example `(err & 0xFFFF) == (AXCL_ERR_CPU_KERNEL_EXECUTE & 0xFFFF)`.
- As with other asynchronous AXCL tasks, subsequent queued tasks on the failed Stream are skipped until the Stream is synchronized and the error is retrieved.

### 3.4. Unload Timing and Concurrency Rules

- Releasing the **last** reference to a module while launches of that module are still queued or running on the Device returns [AXCL_ERR_CPU_KERNEL_BUSY](../c/reference/error.md#AXCL_ERR_CPU_KERNEL_BUSY). The reference is kept; synchronize the relevant Streams and call [axclrtCpuKernelUnloadModule](../c/cpu_kernel_api.md#axclrtCpuKernelUnloadModule) again.
- Once the last reference is released, the module handle and all kernel handles obtained from it become invalid immediately.
- Do not call the final unload concurrently with launches of the same module across threads.

### 3.5. Limits

Public limits are defined in [Macros](../c/reference/macro.md):

| Item | Macro / Rule | Limit |
|---|---|---|
| Maximum dimensions per tensor | [AXCL_CPU_KERNEL_MAX_DIM_CNT](../c/reference/macro.md#AXCL_CPU_KERNEL_MAX_DIM_CNT) | `8` |
| Maximum input / output tensors per launch | [AXCL_CPU_KERNEL_MAX_TENSOR_CNT](../c/reference/macro.md#AXCL_CPU_KERNEL_MAX_TENSOR_CNT) | `32` each |
| Maximum parameter block size per launch | [AXCL_CPU_KERNEL_MAX_PARAMS_SIZE](../c/reference/macro.md#AXCL_CPU_KERNEL_MAX_PARAMS_SIZE) | `16384` B (16 KiB) |
| Kernel name buffer length (including NUL) | [AXCL_CPU_KERNEL_NAME_LEN](../c/reference/macro.md#AXCL_CPU_KERNEL_NAME_LEN) | `64` B (name `< 64` bytes) |
| Kernel version buffer length (including NUL) | [AXCL_CPU_KERNEL_VERSION_LEN](../c/reference/macro.md#AXCL_CPU_KERNEL_VERSION_LEN) | `32` B (version `< 32` bytes) |
| Maximum kernels exported per `.so` module | Device loader check | `64` |

## 4. Built-In Kernel: YOLOv5 / YOLOv7 Post-Processing (`yolov5_decode`)

AXCL firmware pre-installs an anchor-based YOLOv5 / YOLOv7 post-processing library in `/opt/lib/` on the Device. Include `axcl_cpu_kernel_yolo.h` to use it directly without building a kernel library:

- **Built-in library name**: [AXCL_CPU_KERNEL_YOLO_LIB](../c/reference/macro.md#AXCL_CPU_KERNEL_YOLO_LIB) (`"libaxcl_cpu_kernel_yolo.so"`)
- **Kernel name**: [AXCL_CPU_KERNEL_YOLOV5_DECODE](../c/reference/macro.md#AXCL_CPU_KERNEL_YOLOV5_DECODE) (`"yolov5_decode"`)

### 4.1. Tensor Layout Contract

`yolov5_decode` expects **3 input tensors** and **2 output tensors**, with [AXCL_YOLOV5_ANCHORS_PER_CELL](../c/reference/macro.md#AXCL_YOLOV5_ANCHORS_PER_CELL) (`3`) anchors per cell and per-class NMS:

| Direction | Index | Meaning | Data Type | Logical Shape (`dims`) | Notes |
|---|---|---|---|---|---|
| Input | `0` | stride-8 head | `AX_ENGINE_DT_FLOAT32` | `{1, H/8, W/8, 3*(C+5)}` | NHWC layout; `H = modelHeight`, `W = modelWidth`, `C = numClasses` |
| Input | `1` | stride-16 head | `AX_ENGINE_DT_FLOAT32` | `{1, H/16, W/16, 3*(C+5)}` | NHWC layout; heads must be passed in stride 8, 16, 32 order |
| Input | `2` | stride-32 head | `AX_ENGINE_DT_FLOAT32` | `{1, H/32, W/32, 3*(C+5)}` | NHWC layout; `H` and `W` must be divisible by 32 |
| Output | `0` | `dets` (detections) | `AX_ENGINE_DT_FLOAT32` | `{capacity, 6}` | Each row is `cx, cy, w, h, score, class` with coordinates normalized by model input size; `capacity >= maxDet` |
| Output | `1` | `count` (valid count) | `AX_ENGINE_DT_SINT32` | `{1}` | Number of detections written after NMS, in `[0, maxDet]` |

### 4.2. Parameter Block (`axclYolov5Params`)

Fields of [axclYolov5Params](../c/reference/struct.md#axclYolov5Params):

| Field | Type | Description and Requirements |
|---|---|---|
| `modelWidth`, `modelHeight` | `int32_t` | Model input width and height in pixels; positive and divisible by 32 |
| `numClasses` | `uint32_t` | Number of classes, in `[1, 4096]` |
| `anchors[3][6]` | `float` | Anchors for stride 8, 16, 32 heads; each row ordered as `w0, h0, w1, h1, w2, h2` |
| `confThreshold` | `float` | Score threshold, pre-clamped by the caller to `[0.001f, 0.999f]` |
| `nmsThreshold` | `float` | IoU threshold for per-class NMS |
| `maxDet` | `uint32_t` | Maximum detections kept after NMS; must be `> 0` and `<= capacity` of output `0` |
| `parallelChunks` | `uint32_t` | Requested decode chunks; `0` uses the framework default |

### 4.3. Chaining After Engine Inference

The example below feeds the three NPU output buffers of [axclrtEngineExecuteAsync](../c/engine_api.md#axclrtEngineExecuteAsync) directly into `yolov5_decode` on the same Stream and copies only `dets` and `count` back to the Host:

```c
#include "axcl.h"
#include "axcl_cpu_kernel_yolo.h"

/* Assume model loading, stream creation, and NPU output buffers head_dev[0..2] are ready */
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
/* dev_dets and dev_count must be separate buffers: the kernel writes the count after the detections, so a
   single buffer serving as both would leave the integer on top of the first box. */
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

/* 1. Run device-side post-processing right after NPU inference on the same Stream.
      Both calls only report whether the request was submitted; a launch rejected here never runs, so there is
      nothing to copy back and the error is returned at once. */
if ((ret = axclrtEngineExecuteAsync(model_id, ctx_id, group, io, stream)) != AXCL_SUCC) {
    goto out;
}
if ((ret = axclrtLaunchCpuKernelAsync(yolo_kernel, &args, stream)) != AXCL_SUCC) {
    goto out;
}

/* 2. Copy only compact count and dets back to the Host and synchronize */
if ((ret = axclrtMemcpyAsync(host_count, dev_count, count_bytes, AXCL_MEMCPY_DEVICE_TO_HOST, stream)) != AXCL_SUCC) {
    goto out;
}
if ((ret = axclrtMemcpyAsync(host_dets, dev_dets, dets_bytes, AXCL_MEMCPY_DEVICE_TO_HOST, stream)) != AXCL_SUCC) {
    goto out;
}

/* 3. A failure inside the kernel surfaces here, not at the launch above. Read host_count and host_dets only
      once this has succeeded: until then the Device may not have written them. */
ret = axclrtSynchronizeStream(stream);

out:
    /* ret != AXCL_SUCC: the detections are not valid, do not consume them. */
```

```{note}
Even when NPU outputs are allocated with `axclrtMallocCached`, the framework automatically invalidates their caches on `stream` before running `yolov5_decode`, so `axclrtEngineExecuteAsync` and `axclrtLaunchCpuKernelAsync` can be queued back to back without an intermediate synchronize or `axclrtMemInvalidate`. See [3.2. Cache Maintenance](#cpu-kernel-cache).
```

## 5. Developing Custom CPU Kernels

When your workload requires custom post-processing, feature aggregation, or filtering not covered by built-in kernels, you can build your own `.so` library and load it directly from the Host.

### 5.1. Device-Side Pure-C ABI

A custom kernel library includes only one public header, `axcl_cpu_kernel.h` (installed under `/usr/local/axhelix/include/`), and **must not link against any AXCL runtime library**. Its key ABI elements are:

- **Single exported entry point**:

  ```c
  AXCL_CPU_KERNEL_API int32_t axclCpuKernelGetApiV1(const axclCpuKernelApi **apis, uint32_t *count);
  ```

  After `dlopen`, the Device loader looks up only `axclCpuKernelGetApiV1` (`AXCL_CPU_KERNEL_ENTRY`). The entry returns a static array of `axclCpuKernelApi` via `*apis`, its length via `*count`, and `0` on success.

  The header declares the entry inside its C-linkage block, so C and C++ use the same definition: a C++ source that includes `axcl_cpu_kernel.h` before defining the entry keeps the declared C linkage and exports the unmangled `axclCpuKernelGetApiV1`.

- **`AXCL_CPU_KERNEL_API` visibility marker**:

  ```{important}
  When building with `-fvisibility=hidden` (recommended to prevent symbol collisions), **you must mark `axclCpuKernelGetApiV1` with `AXCL_CPU_KERNEL_API`**. Without it, compilation, linking, and even `dlopen` succeed, and loading fails only at runtime with [AXCL_ERR_CPU_KERNEL_INVALID_MODULE](../c/reference/error.md#AXCL_ERR_CPU_KERNEL_INVALID_MODULE) because the entry symbol is absent from the dynamic symbol table.
  ```

- **ABI version and `structSize` self-description**:
  - Set each `axclCpuKernelApi::structSize` to `sizeof(axclCpuKernelApi)` and `abiVersion` to `AXCL_CPU_KERNEL_ABI_VERSION` (currently `1.0`).
  - The loader rejects a library whose ABI major version does not match. Future minor versions only append members at the end of the structs that carry their own `structSize` and are passed by pointer, namely `axclCpuKernelArgs` and `axclCpuKernelServices`; checking `args->structSize` and `args->services->structSize` in `run()` ensures forward/backward compatibility.
  - The structs that travel as arrays keep a fixed size for the whole major version, because each side walks them with a stride of its own: the kernel walks `axclCpuTensor` over `args->inputs` / `args->outputs`, and the loader walks `axclCpuKernelApi` over the table the library returns. `axclCpuKernelApi::structSize` must therefore equal `sizeof(axclCpuKernelApi)` exactly — an entry of any other size is rejected rather than read at the wrong offset. Extending either struct takes a new entry point, not a new minor.

- **`axclCpuKernelArgs` and `axclCpuTensor`**:

  ```c
  typedef struct axclCpuTensor {
      uint32_t dataType;                          /* AX_ENGINE_DATA_TYPE_T value */
      uint32_t dimCount;                          /* Number of valid dims entries */
      uint32_t dims[AXCL_CPU_KERNEL_MAX_DIM_CNT]; /* Shape in logical order */
      uint64_t size;                              /* Accessible byte length from data */
      void *data;                                 /* Device CPU pointer, valid only during run() */
  } axclCpuTensor;

  typedef struct axclCpuKernelArgs {
      uint32_t structSize;
      uint32_t inputCount;
      const axclCpuTensor *inputs;
      uint32_t outputCount;
      axclCpuTensor *outputs;
      const void *params;                         /* Copy of Host parameter block */
      uint32_t paramsSize;
      const axclCpuKernelServices *services;      /* Never NULL */
  } axclCpuKernelArgs;
  ```

  Because Host (e.g., x86_64) and Device (ARM64) may have different CPU architectures, **define custom `params` structs using fixed-width scalar types (`int32_t`, `uint32_t`, `float`, etc.) without `long`, `size_t`, or pointer fields**, and pin `sizeof` and `offsetof` on both sides with `static_assert` (or `_Static_assert`).

### 5.2. Multi-Core Parallelism with `services->parallelFor`

The framework passes a parallel scheduling primitive in `args->services`:

```c
typedef void (*axclCpuKernelRangeFn)(void *arg, uint64_t begin, uint64_t end);

typedef struct axclCpuKernelServices {
    uint32_t structSize;
    uint32_t cpuCount;  /* Maximum parallelism including calling thread; not reserved per Stream */
    void (*parallelFor)(uint64_t total, uint32_t chunks,
                        axclCpuKernelRangeFn body, void *arg);
} axclCpuKernelServices;
```

Key usage rules:

- **Partitioning**: Splits `[0, total)` into at most `min(chunks, cpuCount)` ranges across the worker thread pool. With `chunks == 0` the framework chooses: up to `cpuCount` ranges while one Stream is calling, fewer while several Streams are calling, down to running the whole range on the calling thread. Pass a non-zero `chunks` when a fixed split is required.
- **Synchronous completion**: `parallelFor` returns only after every range has finished running and never throws.
- **Index semantics**: `begin` and `end` are **work-item indices**, not thread IDs.
- **Avoid nested parallelism**: Calling `parallelFor` from inside a range body executes the entire inner range serially on the calling thread to prevent thread-pool deadlock. Nesting is safe but yields no parallelism—parallelize at one level only.
- **Deterministic reductions**: For reductions (such as summing an array), give each range its own partial slot and combine the partials in fixed range order after `parallelFor` returns so results stay deterministic for a given split and avoid atomic contention.

### 5.3. Five Rules for `run()`

`axcl_cpu_kernel.h` requires every `run()` implementation to obey five strict rules:

1. **Compute only**: Only read `inputs[i].data`, write `outputs[i].data`, and call `services->parallelFor` when useful. Do not call AXCL APIs, do not perform cache maintenance, and never retain a `data` pointer past the return of `run()`.
2. **Validate inputs and outputs yourself**: The framework validates only tensor counts against the kernel declaration and that addresses are valid Device memory. Your kernel must verify `structSize`, `dataType`, `dimCount`, `dims`, `size`, and `paramsSize`, returning a nonzero diagnostic code on mismatch (logged on the Device).
3. **Be reentrant (thread-safe)**: Different Streams may execute the same kernel simultaneously. Hold temporary buffers per call (on the stack or allocated per invocation); never share mutable global or static state across calls.
4. **Do not block**: `run()` executes on the Stream's consumer thread. Do not perform file/network I/O, `sleep`, or long lock waits.
5. **Never let exceptions escape**: If writing a kernel in C++, **never allow an exception to escape `run()` or a `parallelFor` callback**. The framework does not catch exceptions, so an escaping exception terminates the Device worker. Catch inside the callback/function, record the failure via `arg`, and return a nonzero status from `run()`.

### 5.4. Minimal Complete Example (Pure C)

The standalone file `my_scale_kernel.c` below implements an element-wise tensor scaling kernel with zero external dependencies:

```c
#include <stdint.h>
#include <stddef.h>
#include "axcl_cpu_kernel.h"

#define AX_DT_FLOAT32 3 /* Matches AX_ENGINE_DT_FLOAT32 in ax_engine_type.h */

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

    /* The budget first, then multiply the dims out against it: dims come from the caller, and an unchecked
       product of them wraps. */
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

    /* Allow disjoint buffers and exact in-place scaling (in_addr == out_addr); reject partial overlap. */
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

For additional examples—including `vector_add` and deterministic per-range `reduce_sum`—see `device/cpu_kernels/sample/sample_kernel.c` in the SDK source tree.

## 6. Cross-Compilation and Verification

### 6.1. Building a Custom Kernel Library

CPU Kernels run on the Device's **ARM64 Linux (aarch64 glibc)** environment. Even on an x86_64 Host, compile the `.so` with an ARM64 Linux cross toolchain matching the Device firmware (for example `arm-gnu-toolchain-13.3.rel1`, as described in [Userspace Build](../build/usr.md#build-ax8860)) so the resulting library does not require newer `GLIBC` / `GLIBCXX` symbol versions than the Device provides.

**Single-file command-line build** (replace `CROSS_CC` with the path to your ARM64 Linux cross compiler):

```bash
CROSS_CC=/usr/local/arm-gnu-toolchain-13.3.rel1-x86_64-aarch64-none-linux-gnu/bin/aarch64-none-linux-gnu-gcc

${CROSS_CC} -O2 -shared -fPIC -fvisibility=hidden \
    -I/usr/local/axhelix/include \
    my_scale_kernel.c -o libmy_scale_kernel.so
```

Verify the binary on the Host before deploying:

```bash
# 1. Confirm target architecture is ARM aarch64
file libmy_scale_kernel.so

# 2. Confirm the entry symbol axclCpuKernelGetApiV1 is exported (shown as T)
nm -D --defined-only libmy_scale_kernel.so | grep axclCpuKernelGetApiV1

# 3. Confirm no unexpected third-party shared libraries are required on the Device
readelf -d libmy_scale_kernel.so | grep NEEDED
```

**Minimal CMake project** (configure with `-DCMAKE_TOOLCHAIN_FILE=...` pointing to your ARM64 toolchain):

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

### 6.2. Cross-Architecture Numerical Determinism Tips

If you compare Device ARM64 kernel outputs float-for-float against an x86_64 Host reference implementation, consider these three practices:

- **Disable FP contraction**: GCC on aarch64 contracts `a * b + c` into a single-rounding FMA instruction by default, which can differ in the last bit from x86_64. Add `-ffp-contract=off` when exact float parity is required.
- **Use a total-order comparator for sorting**: In greedy NMS, sorting by `score` alone leaves ties in standard-library-dependent order, which can change which box survives. Break ties deterministically by `class_id` and box coordinates.
- **Reject `NaN` in threshold filters**: Write `!(score >= threshold)` rather than `score < threshold` so `NaN` scores are rejected instead of entering `std::sort` and violating strict weak ordering.

### 6.3. Verifying with the Built-In Sample

AXCL ships `axcl_sample_cpu_kernel` (under `/usr/local/axhelix/bin/` or the SDK output `bin/` directory) to verify both built-in loading and Host upload execution:

```bash
# 1. Run the firmware's pre-installed sample kernel (/opt/lib/libaxcl_sample_cpu_kernel.so) on device 0
axcl_sample_cpu_kernel -d 0

# 2. Upload and run a Host-side compatible kernel library
axcl_sample_cpu_kernel -d 0 -k ./libaxcl_sample_cpu_kernel.so
```

## 7. Error Codes and Troubleshooting

CPU Kernel uses the `AXCL_CPU_KERNEL` submodule ID (`0x5C`, see [Macros](../c/reference/macro.md#AXCL_CPU_KERNEL)). Pass any returned error to [axclrtGetErrorString](../c/other_api.md#axclrtGetErrorString) for a human-readable message; see [Error Codes](../c/reference/error.md) for the complete table.

### 7.1. Common Error Codes

| Error Code | Typical Cause | Recommended Action |
|---|---|---|
| [AXCL_ERR_CPU_KERNEL_NOT_FOUND](../c/reference/error.md#AXCL_ERR_CPU_KERNEL_NOT_FOUND) | Host file missing or unreadable; built-in library missing in Device `/opt/lib/`; kernel name not exported by module; or module was unloaded before an async launch arrived on the Device (reported as `0x80315C20` at Stream synchronization) | Check whether `path` includes `'/'` (built-in vs. upload); verify kernel name spelling against `axclCpuKernelGetApiV1`; synchronize all relevant Streams before unloading the module |
| [AXCL_ERR_CPU_KERNEL_INVALID_MODULE](../c/reference/error.md#AXCL_ERR_CPU_KERNEL_INVALID_MODULE) | `dlopen` failed on Device (wrong architecture or missing runtime dependency); `axclCpuKernelGetApiV1` not exported; ABI major mismatch; malformed kernel table (> 64 kernels, duplicate name, oversized name/version, or NULL `run`) | Check `file` and `nm -D` on the `.so`, and inspect the Device log for the exact loader message |
| [AXCL_ERR_CPU_KERNEL_ILLEGAL_PARAM](../c/reference/error.md#AXCL_ERR_CPU_KERNEL_ILLEGAL_PARAM) | `stream` is `NULL` or on another Device; tensor counts do not match declaration; `devPtr` is an IPC-imported Device memory address (no Device VA) or does not belong to `stream`'s Device; `dimCount > 8`, `paramsSize > 16384`, or invalid handle | Verify Stream ownership, tensor counts, shapes, `paramsSize`, and memory provenance |
| [AXCL_ERR_CPU_KERNEL_BUSY](../c/reference/error.md#AXCL_ERR_CPU_KERNEL_BUSY) | Final unload attempted while launches of the module are still in flight on the Device | Synchronize all Streams using the module with [axclrtSynchronizeStream](../c/stream_api.md#axclrtSynchronizeStream) and retry unload |
| [AXCL_ERR_CPU_KERNEL_EXECUTE](../c/reference/error.md#AXCL_ERR_CPU_KERNEL_EXECUTE) | Kernel's `run()` returned a nonzero status, or cache maintenance failed on a cached tensor | Catch during Stream synchronization (compare low 16 bits `(err & 0xFFFF) == (AXCL_ERR_CPU_KERNEL_EXECUTE & 0xFFFF)`, since the Device reports `0x80315C22`) and check the Device log for `kernel '<name>'` to see the raw return value or cache maintenance error |

### 7.2. Frequent Issues

1. **Custom `.so` builds cleanly, but loading fails with `AXCL_ERR_CPU_KERNEL_INVALID_MODULE`**
   - Verify `file libxxx.so` reports `ARM aarch64` (compiling with the Host x86_64 compiler is a common mistake).
   - Verify `nm -D --defined-only libxxx.so` lists `axclCpuKernelGetApiV1` (ensure `AXCL_CPU_KERNEL_API` is present when `-fvisibility=hidden` is enabled).
   - Check that the library does not depend on third-party `.so` files missing on the Device or newer `GLIBC` / `GLIBCXX` versions.
2. **`axclrtSynchronizeStream` reports `AXCL_ERR_CPU_KERNEL_EXECUTE` (`0x80315C22`)—how do I find the exact cause inside `run()`?**
   - Match the error on the Host via `(err & 0xFFFF) == (AXCL_ERR_CPU_KERNEL_EXECUTE & 0xFFFF)` (Device-side asynchronous errors carry `AXCL_ID_DEVICE` in bits `[23:16]`). The Device worker logs the raw nonzero value returned by `run()` (including `kernel '<name>' v<ver> returned <code>`). Collect Device logs with [axcl-smi](../tools/smi.md) (`axcl-smi collect-log -d <id>`) or [Log Collection](../tools/collect_logs.md) (`axcl-collect-logs`) and search for `cpu_kernel`.
3. **Intermittent wrong outputs or stale data**
   - For sub-slices of a single [axclrtMallocCached](../c/memory_api.md#axclrtMallocCached) allocation, verify slice offsets and `size` values are aligned to 64-byte cache lines and cover the exact bytes accessed by the kernel; for externally mapped buffers ([axclrtMemMapDevAddr](../c/memory_api.md#axclrtMemMapDevAddr)), confirm external cache coherency is maintained per [3.2. Cache Maintenance](#cpu-kernel-cache).
   - Verify `params` struct size and member offsets match identically between Host and Device.
   - Check that the kernel holds no shared mutable static/global state across concurrent Streams.

## 8. Related Documentation

- [CPU Kernel API](../c/cpu_kernel_api.md): Full Host-side API reference;
- [Structs & Typedefs](../c/reference/struct.md): `axclrtCpuKernelTensor`, `axclrtCpuKernelArgs`, `axclrtCpuKernelInfo`, and `axclYolov5Params`;
- [Macros](../c/reference/macro.md): CPU Kernel limit macros and built-in YOLO library constants;
- [Error Codes](../c/reference/error.md): Full list and hexadecimal codes of `AXCL_ERR_CPU_KERNEL_*`;
- [Programming Model](programming.md): Stream, Event, and asynchronous error-reporting semantics;
- [Memory Management](memory.md): Device memory allocation, cached memory, and external memory interoperability;
- [axcl-smi](../tools/smi.md) and [Log Collection](../tools/collect_logs.md): Device inspection and log collection tools;
- [Userspace Build](../build/usr.md): Reference for ARM64 GNU cross-toolchain installation.
