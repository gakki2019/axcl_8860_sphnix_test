# Memory Management

This document introduces the AXCL memory model in a Host-Device architecture, and the runtime APIs related to memory allocation, data movement, and synchronization boundaries.

In a single-SoC scenario, an application typically works with a local operating system, a local process address space, and local device memory. AXCL targets a Host-Device architecture: applications and AXCL runtime run on the Host side, while the Device side provides AI compute, media processing, and other hardware capabilities. The two sides use different address spaces, and cross-end data access is completed through AXCL runtime APIs.

Compared with a single-SoC scenario, AXCL memory management places more emphasis on the boundary between Host and Device. Host virtual addresses and Device memory addresses have different meanings. `devPtr` is a Device memory address managed by the AXCL runtime for AXCL APIs; it supports byte-offset arithmetic within a single allocation or registration, must not be dereferenced on the Host, and is neither a Device PA nor a Device VA.

AXCL provides both synchronous and asynchronous copy APIs for moving data between Host and Device. When a synchronous copy API returns, the copy has completed. When an asynchronous copy API returns, the copy has only been submitted; confirm that the data is available through the corresponding Stream, Event, or Device synchronization API.

```{image} ../../asserts/memory.svg
:alt: AXCL Host-Device memory boundary
:align: center
```

The figure shows the basic memory access boundary in the AXCL Host-Device architecture:

- Host applications can directly access only Host buffers;
- Device memory cannot be directly dereferenced on the Host, and Host / Device data movement must be completed through AXCL runtime APIs.

## 1. Memory Objects

### 1.1. Device Memory

AXCL provides [axclrtMalloc](../c/memory_api.md#axclrtMalloc) and [axclrtMallocCached](../c/memory_api.md#axclrtMallocCached) to allocate memory on the Device of the calling thread's current Context, and returns the base address of the allocated Device memory to the Host via `devPtr`. Both APIs return the same kind of Device memory address for AXCL runtime APIs; the only difference is whether the memory is cached. `devPtr` is neither a Device physical address (Device PA) nor a Device virtual address (Device VA), and must not be passed directly to NATIVE SDK APIs; see [External Device Memory Interoperability](memory.md#memory-external-device-memory) for conversion.

| Operation | API | Description |
|---|---|---|
| Allocate Device memory | [axclrtMalloc](../c/memory_api.md#axclrtMalloc) | Allocates non-cached, physically contiguous Device memory. No user cache maintenance is required between the Device CPU and NPU/DMA. |
| Allocate cached Device memory | [axclrtMallocCached](../c/memory_api.md#axclrtMallocCached) | Allocates cached, physically contiguous Device memory (with the cached attribute reported by [axclrtPointerGetAttributes](../c/memory_api.md#axclrtPointerGetAttributes)). Use [axclrtMemFlush](../c/memory_api.md#axclrtMemFlush) and [axclrtMemInvalidate](../c/memory_api.md#axclrtMemInvalidate) to maintain cache coherency when required. |
| Free Device memory | [axclrtFree](../c/memory_api.md#axclrtFree) | Frees memory allocated by `axclrtMalloc` / `axclrtMallocCached`, or releases a local Device memory address mapping imported by `axclrtIpcMemImportByKey`. |

```{important}
- `devPtr` is not an accessible address in the Host process and must not be dereferenced on the Host. It is also neither a Device PA nor a Device VA.
- Byte-offset arithmetic within a single allocation or registration (such as `(uint8_t *)devPtr + offset`) is supported for data operations, cache maintenance, inference, and address export.
- [axclrtFree](../c/memory_api.md#axclrtFree), [axclrtIpcMemGetExportKey](../c/memory_api.md#axclrtIpcMemGetExportKey), and [axclrtMemUnmapDevAddr](../c/memory_api.md#axclrtMemUnmapDevAddr) must be given the exact base address returned when the memory was allocated, imported, or registered. An interior offset address is rejected.
- Frequent allocation and release can reduce performance. Preallocate memory where possible.
```

### 1.2. Host Memory

AXCL provides [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost) to allocate memory on the Host side. Host applications can directly read and write this memory.

| Operation | API | Description |
|---|---|---|
| Allocate Host virtual memory | [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost) | Allocates Host memory that is prepared for AXCL data transfer. The Host accesses it like memory from `malloc`. |
| Free Host virtual memory | [axclrtFreeHost](../c/memory_api.md#axclrtFreeHost) | Frees memory allocated by `axclrtMallocHost`. |

```{note}
1. Memory allocated by the standard library `malloc` can be used for Host ↔ Device copies, but [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost) is recommended: `malloc` memory is pinned and unpinned on every transfer, while [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost) memory is already prepared for DMA. Its attributes can be queried through [axclrtPointerGetAttributes](../c/memory_api.md#axclrtPointerGetAttributes).
2. Host memory must be released by the matching free API: memory allocated by [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost) must be released by [axclrtFreeHost](../c/memory_api.md#axclrtFreeHost); memory allocated by the standard library `malloc` must be released by the standard library `free`. Do not mix the two pairs.
3. Memory allocated by [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost) belongs to the process, not to a Device or Context. Allocation and release need no current Context, but at least one usable active Device must exist in the process. The memory can be used with any active Device in the process, and stays valid until it is freed or the last active Device in the process is released.
```

```{important}
- Before calling [axclrtFreeHost](../c/memory_api.md#axclrtFreeHost), make sure all asynchronous operations that use the memory have completed.
- [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost) / [axclrtFreeHost](../c/memory_api.md#axclrtFreeHost) must be serialized with operations that close a device and with [axclFinalize](../c/system_api.md#axclFinalize). Operations that close a device include [axclrtResetDevice](../c/device_api.md#axclrtResetDevice), [axclrtResetDeviceForce](../c/device_api.md#axclrtResetDeviceForce), and [axclrtDestroyContext](../c/context_api.md#axclrtDestroyContext) when it releases the last activation reference of the device.
```

### 1.3. External Device Memory

NATIVE SDK APIs, such as `AX_XXX_YYYY` APIs, describe memory by Device physical address and Device virtual address, which differ from the AXCL Device memory address (`devPtr`). AXCL provides the following APIs to convert the same Device memory between the two, so that NATIVE SDK APIs and AXCL runtime APIs can be used together. Addresses and sizes are passed through [axclrtDevMemDesc](../c/reference/struct.md#axclrtDevMemDesc).

| Operation | API | Description |
|---|---|---|
| Export Device addresses | [axclrtMemGetDevAddr](../c/memory_api.md#axclrtMemGetDevAddr) | Exports the Device physical and virtual addresses from `devPtr` for use by NATIVE SDK APIs. |
| Register external Device memory | [axclrtMemMapDevAddr](../c/memory_api.md#axclrtMemMapDevAddr) | Registers the Device physical and virtual addresses returned by NATIVE SDK APIs as a Device memory address (`devPtr`). |
| Unregister external Device memory | [axclrtMemUnmapDevAddr](../c/memory_api.md#axclrtMemUnmapDevAddr) | Unregisters a Device memory base address (`devPtr`) registered by `axclrtMemMapDevAddr`. |
| Query address range | [axclrtMemGetAddressRange](../c/memory_api.md#axclrtMemGetAddressRange) | Queries the base address and total size of the allocation or registration that `devPtr` belongs to. |

```{important}
- [axclrtMemMapDevAddr](../c/memory_api.md#axclrtMemMapDevAddr) only creates a Device memory address (`devPtr`). It does not create a Device virtual address mapping or take ownership of the external memory. The physical address passed in must be a Device physical address, not a `devPtr`; the caller must ensure that the physical address and the virtual address refer to the same valid memory.
- [axclrtMemUnmapDevAddr](../c/memory_api.md#axclrtMemUnmapDevAddr) only unregisters the Device memory address and does not free the external memory. The external memory must be released through the matching NATIVE SDK API after all operations that use the Device memory address have completed.
- After a device is reset, all Device memory addresses registered on that device become invalid. They must not be used again, and must not be passed to [axclrtMemUnmapDevAddr](../c/memory_api.md#axclrtMemUnmapDevAddr).
```

For a typical call flow, see [External Device Memory Interoperability](memory.md#memory-external-device-memory).

### 1.4. Cross-Process Shared Memory

AXCL provides the following APIs to share the same Device memory among multiple processes. The process that allocates the memory (Producer) exports an IPC Key, and other processes (Consumers) import it by the IPC Key to obtain a Device memory base address (`devPtr`) valid in their own process. Both sides access the same Device memory, and no data copy is required.

| Operation | API | Description |
|---|---|---|
| Export | [axclrtIpcMemGetExportKey](../c/memory_api.md#axclrtIpcMemGetExportKey) | The Producer exports the base address of memory it allocated with `axclrtMalloc` / `axclrtMallocCached` and obtains an IPC Key. An allocation has at most one exported key at a time. Imported Device memory addresses, Device memory addresses registered by `axclrtMemMapDevAddr`, and Device memory addresses from an AXSHMEM symmetric heap cannot be exported. |
| Set import whitelist | [axclrtIpcMemSetImportPid](../c/memory_api.md#axclrtIpcMemSetImportPid) | The Producer sets the processes (Host TGIDs) allowed to import the IPC Key. Each call replaces the previous whitelist. To skip whitelist checks, export with [AXCL_IPC_EXPORT_FLAG_DISABLE_PID_VALIDATION](../c/reference/macro.md#AXCL_IPC_EXPORT_FLAG_DISABLE_PID_VALIDATION) instead. |
| Query Host TGID | [axclrtDeviceGetBareTgid](../c/device_api.md#axclrtDeviceGetBareTgid) | A Consumer queries its own TGID in the initial PID namespace, for the Producer to set the whitelist. |
| Import | [axclrtIpcMemImportByKey](../c/memory_api.md#axclrtIpcMemImportByKey) | A Consumer imports by the IPC Key and obtains a Device memory base address (`devPtr`) in its own process. The Device that owns the memory must be active in the Consumer process. Each import takes one IPC reference and returns a new base address. |
| Close | [axclrtIpcMemClose](../c/memory_api.md#axclrtIpcMemClose) | The Producer and each Consumer release their own IPC references, one call per export or import. After the Producer closes the key, new imports fail. |

```{important}
- The Producer determines the lifetime of the shared memory. It must not free the memory before all Consumers finish using it; otherwise Device access from the Consumers is undefined. Closing the IPC Key or releasing a Device memory address in a Consumer does not extend the lifetime of the Producer's memory.
- For the same IPC Key, all Consumers should call [axclrtIpcMemClose](../c/memory_api.md#axclrtIpcMemClose) before the Producer does.
- Calling [axclrtFree](../c/memory_api.md#axclrtFree) in a Consumer only releases the local Device memory address mapping in that process and does not release the Device physical memory. Each import must be released with both [axclrtIpcMemClose](../c/memory_api.md#axclrtIpcMemClose) and [axclrtFree](../c/memory_api.md#axclrtFree).
- A whitelisted TGID is accepted only for a process that was already running when it was added. Set the whitelist after the Consumer has started.
- In containerized environments such as Docker and Kubernetes, the whitelist must use the Host TGID returned by [axclrtDeviceGetBareTgid](../c/device_api.md#axclrtDeviceGetBareTgid), not the in-container PID returned by `getpid`.
```

For a typical call flow, see [Cross-Process Shared Memory](memory.md#memory-ipc-shared-memory).

## 2. Data Movement

A typical task flow includes four stages: preparing input on the Host, Host-to-Device copy, Device-side task execution, and Device-to-Host copy.

For example, in a CNN detection model, the Host copies the input image to the Device. After the Device completes inference, the detection result is copied back to the Host.

```{image} ../../asserts/memory_cnn_flow.svg
:alt: CNN detection model Host-Device data movement
:align: center
```

### 2.1. Copy Directions

AXCL uses [axclrtMemcpyKind](../c/reference/enum.md#axclrtMemcpyKind) to describe copy directions:

| Copy kind | Direction |
|---|---|
| [AXCL_MEMCPY_HOST_TO_HOST](../c/reference/enum.md#AXCL_MEMCPY_HOST_TO_HOST) | Host virtual memory to Host virtual memory. |
| [AXCL_MEMCPY_HOST_TO_DEVICE](../c/reference/enum.md#AXCL_MEMCPY_HOST_TO_DEVICE) | Host virtual memory to Device memory (`devPtr`). |
| [AXCL_MEMCPY_DEVICE_TO_HOST](../c/reference/enum.md#AXCL_MEMCPY_DEVICE_TO_HOST) | Device memory (`devPtr`) to Host virtual memory. |
| [AXCL_MEMCPY_DEVICE_TO_DEVICE](../c/reference/enum.md#AXCL_MEMCPY_DEVICE_TO_DEVICE) | Device memory to Device memory, on the same Device or between two Devices within the same card with peer access enabled. |

Device memory in a copy must belong to the Device of the current Context (for [axclrtMemcpy](../c/memory_api.md#axclrtMemcpy)) or of the Stream (for [axclrtMemcpyAsync](../c/memory_api.md#axclrtMemcpyAsync)). The exception is a Device-to-Device copy between two Devices; see [Inter-Device Copy](memory.md#memory-inter-device-copy).

<a id="memory-synchronous-copy"></a>

### 2.2. Synchronous Copy

[axclrtMemcpy](../c/memory_api.md#axclrtMemcpy) is a synchronous copy API that supports all copy directions. A successful return means the copy has completed. The calling thread must have a current Context.

The following example shows the core call sequence. [axclInit](../c/system_api.md#axclInit) / [axclFinalize](../c/system_api.md#axclFinalize) and error-code checks are omitted.

```c
void *hostMem = NULL;
void *devMem = NULL;
size_t size = 1024 * 1024;

axclrtSetDevice(0);

axclrtMallocHost(&hostMem, size);
axclrtMalloc(&devMem, size, AXCL_MEM_MALLOC_HUGE_FIRST);

/* After filling hostMem on the Host side, copy it synchronously to the Device. */
axclrtMemcpy(devMem, hostMem, size, AXCL_MEMCPY_HOST_TO_DEVICE);

axclrtFree(devMem);
axclrtFreeHost(hostMem);
axclrtResetDevice(0);
```

<a id="memory-asynchronous-copy"></a>

### 2.3. Asynchronous Copy

[axclrtMemcpyAsync](../c/memory_api.md#axclrtMemcpyAsync) submits a copy to the specified [axclrtStream](../c/reference/struct.md#axclrtStream). The copy runs in submission order with the other Tasks in that Stream, including Host-to-Host copies.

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

/* The H2D copy is submitted to stream. */
axclrtMemcpyAsync(devIn, hostIn, size, AXCL_MEMCPY_HOST_TO_DEVICE, stream);

/* Subsequent inference in the same stream runs after the H2D copy and writes devOut. */
axclrtEngineExecuteAsync(..., stream);

/* The D2H copy runs after the preceding inference writes devOut. */
axclrtMemcpyAsync(hostOut, devOut, size, AXCL_MEMCPY_DEVICE_TO_HOST, stream);

/* Wait for all submitted tasks in stream to complete. */
axclrtSynchronizeStream(stream);

axclrtFree(devOut);
axclrtFree(devIn);
axclrtFreeHost(hostOut);
axclrtFreeHost(hostIn);
axclrtDestroyStream(stream);
axclrtResetDevice(0);
```

```{important}
- When [axclrtMemcpyAsync](../c/memory_api.md#axclrtMemcpyAsync) returns successfully, the copy has only been submitted to the Stream; the data may not have been copied yet. Confirm completion by synchronizing the Stream, waiting for an Event recorded on the Stream after the copy, or synchronizing the Device.
- Errors raised when the Device accepts or executes the copy are returned by the next [axclrtSynchronizeStream](../c/stream_api.md#axclrtSynchronizeStream) on the Stream.
- Keep the source and destination memory valid until the copy completes. Do not read the destination or free either buffer before then.
```

<a id="memory-2d-copy"></a>

### 2.4. 2D Copy

[axclrtMemcpy2d](../c/memory_api.md#axclrtMemcpy2d) and [axclrtMemcpy2dAsync](../c/memory_api.md#axclrtMemcpy2dAsync) copy a 2D rectangle between Host and Device memory: `height` rows of `width` bytes, where the source and destination advance to the next row by `spitch` and `dpitch` respectively. The bytes between rows (padding) are neither read nor written. Use them for row-aligned images or data stored at a fixed stride, so that one call replaces a copy per row.

2D copies support only [AXCL_MEMCPY_HOST_TO_DEVICE](../c/reference/enum.md#AXCL_MEMCPY_HOST_TO_DEVICE) and [AXCL_MEMCPY_DEVICE_TO_HOST](../c/reference/enum.md#AXCL_MEMCPY_DEVICE_TO_HOST). Completion semantics and Device ownership rules of the synchronous and asynchronous functions are the same as for 1D copies.

```c
/* Copy a 1000 x 256 rectangle whose Host rows are 1024 bytes apart to Device rows 2048 bytes apart. */
axclrtMemcpy2d(devMem, 2048, hostMem, 1024, 1000, 256, AXCL_MEMCPY_HOST_TO_DEVICE);
```

```{important}
- Each side spans `(height - 1) * pitch + width` bytes. The Device span must lie in one Device allocation. The Host span, padding included, must be mapped, and writable for a Device-to-Host copy.
- Until the copy completes, the CPU must not read or write any byte of the Host span, padding included.
- On a device that is not DMA coherent, such as an AX8860 local device, the destination of a Device-to-Host 2D copy must come from [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost); plain `malloc` memory returns `AXCL_ERR_COMM_UNSUPPORT`. This does not apply when both pitches equal `width` or there is only one row.
- Many short rows copy noticeably slower than one contiguous copy of the same size.
```

<a id="memory-batch-copy"></a>

### 2.5. Batch Copy

[axclrtMemcpyBatch](../c/memory_api.md#axclrtMemcpyBatch) and [axclrtMemcpyBatchAsync](../c/memory_api.md#axclrtMemcpyBatchAsync) move many unrelated memory segments in one call: segment i copies `sizes[i]` bytes from `srcs[i]` to `dsts[i]`, up to 256 segments per call. When neither side is contiguous and the segments differ in length, for example a set of tensors of unequal size or several ROIs scattered in memory, the fixed row stride of a 2D copy cannot describe them. One batch call then replaces a call per segment and saves one Host-Device round trip per segment.

Where a segment's memory lives is declared by `attrs`, and `attrsIndexes` says which segment each declaration starts at, so consecutive segments can share one declaration:

```c
/* 8 segments: segments 0 - 2 use the declaration in attrs[0], segments 3 - 7 the one in attrs[1]. */
size_t attrsIndexes[2] = {0, 3};
axclrtMemcpyBatch(dsts, srcs, sizes, 8, attrs, attrsIndexes, 2);
```

A declared location must match what the pointer really is, and the three are not interchangeable: memory from [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost) is `AXCL_MEM_LOCATION_TYPE_HOST`, ordinary memory such as `malloc` is `AXCL_MEM_LOCATION_TYPE_UNREGISTERED`, and memory from [axclrtMalloc](../c/memory_api.md#axclrtMalloc) or [axclrtMallocCached](../c/memory_api.md#axclrtMallocCached) is `AXCL_MEM_LOCATION_TYPE_DEVICE`. A declaration that does not match returns `AXCL_ERR_RT_ILLEGAL_PARAM`. Use [axclrtPointerGetAttributes](../c/memory_api.md#axclrtPointerGetAttributes) when the type of a pointer is not known. In a Device declaration, `id` is the logical device ID.

Completion semantics and Device ownership rules of the synchronous and asynchronous functions are the same as for 1D copies: the Device side of [axclrtMemcpyBatch](../c/memory_api.md#axclrtMemcpyBatch) must belong to the device of the current Context, the Device side of [axclrtMemcpyBatchAsync](../c/memory_api.md#axclrtMemcpyBatchAsync) to the device of the Stream, and a batch runs in submission order with the other tasks on that Stream.

The following example copies 64 blocks of 4 KiB from the Host to 64 positions spaced 8 KiB apart in Device memory, and then copies them back to the Host. The gaps between the segments are not written. [axclInit](../c/system_api.md#axclInit) / [axclFinalize](../c/system_api.md#axclFinalize) and error-code checks are omitted.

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

/* Host -> Device: contiguous on the Host, SEG_STRIDE apart on the Device. One declaration covers every segment. */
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

/* Device -> Host: the direction is reversed, so the two location declarations swap. */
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

[axclrtMemcpyBatchAsync](../c/memory_api.md#axclrtMemcpyBatchAsync) submits the same two batches to a Stream, where they run in submission order. The argument arrays can be refilled as soon as each call returns, but `hostSrc`, `hostDst` and `devMem` must stay valid, and the Host memory must not be accessed, until the Stream is synchronized.

```c
axclrtStream stream;

axclrtCreateStream(&stream);

/* Fill attrs, dsts, srcs and sizes for Host -> Device as above, then submit. */
axclrtMemcpyBatchAsync(dsts, srcs, sizes, SEGMENTS, attrs, attrsIndexes, 1, stream);

/* The arrays can be reused right away: refill them for Device -> Host as above, then submit. */
axclrtMemcpyBatchAsync(dsts, srcs, sizes, SEGMENTS, attrs, attrsIndexes, 1, stream);

/* Wait for both batches. Do not access hostSrc or hostDst before this returns. */
axclrtSynchronizeStream(stream);

axclrtDestroyStream(stream);
```

```{important}
- The whole batch must move in one direction, Host-to-Device or Device-to-Host, and the two cannot be mixed in one batch. Host-to-Host and Device-to-Device are not supported in this release and return `AXCL_ERR_RT_UNSUPPORT`.
- Segments are independent and may execute concurrently in any order. No two destination ranges may overlap, and no destination range may overlap any source range; the result is undefined if they do, and the runtime does not check it.
- The Device range of every segment must lie entirely within one Device allocation. A `sizes` entry of 0 skips that segment; once `sizes` is known to be non-NULL and `numBatches` to be in range, a `sizes` whose every entry is 0 returns `AXCL_SUCC` without inspecting any other argument.
- On failure, the content of both the source and the destination memory is undefined. A batch can stop partway: an unreported number of leading segments may already have run while the rest never started. Retry or abandon the batch as a whole, and do not assume that any prefix took effect. Here `AXCL_ERR_COMM_TIMEOUT` also does **not** mean that nothing was transferred.
- If the submission call fails during cleanup after the request was already dispatched, the batch may still execute; to be safe, even when [axclrtMemcpyBatchAsync](../c/memory_api.md#axclrtMemcpyBatchAsync) returns an error, do not free or access the source or destination buffers until `stream` is synchronized.
- The more segments a batch has and the shorter each one is, the slower it is than one contiguous copy of the same size. Merge adjacent segments where possible.
```

<a id="memory-inter-device-copy"></a>

### 2.6. Inter-Device Copy

A Device-to-Device copy between two Devices runs on the current Device (for [axclrtMemcpy](../c/memory_api.md#axclrtMemcpy)) or on the Device of the Stream (for [axclrtMemcpyAsync](../c/memory_api.md#axclrtMemcpyAsync)). That Device must own either the source or the destination, and peer access from it to the other Device must be enabled with [axclrtDeviceEnablePeerAccess](../c/device_api.md#axclrtDeviceEnablePeerAccess). Peer access is one-way, applies to the whole process, and stays enabled until [axclrtDeviceDisablePeerAccess](../c/device_api.md#axclrtDeviceDisablePeerAccess) is called. [axclrtDeviceCanAccessPeer](../c/device_api.md#axclrtDeviceCanAccessPeer) queries the capability and requires the source Device to be active. Direct Device-to-Device copy is supported only between Devices on the same accelerator card; a direct copy between Devices on different cards returns an error and must go through the Host.

The following example copies memory from Device 0 to Device 1. The application activates Device 0, checks whether peer access is supported between the two Devices, and then enables access in both directions. Error handling is omitted.

```c
axclInit(NULL);

/* Activate Device 0 first; the capability query runs on an active Device. */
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

    /* The copy runs on the current Device 1, which owns the destination and has peer access to Device 0. */
    axclrtMemcpy(dev1Mem, dev0Mem, 10, AXCL_MEMCPY_DEVICE_TO_DEVICE);

    axclrtDeviceDisablePeerAccess(0);
    axclrtFree(dev1Mem);
    axclrtResetDevice(1);

    /* Switching back with axclrtSetDevice adds a second reference to Device 0, so reset it twice. */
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

### 2.7. External Device Memory Interoperability

The following examples show the two directions in which memory is passed between AXCL and NATIVE SDK APIs. `AX_XXX_YYYY` represents a NATIVE SDK API. Error-code checks are omitted.

Passing memory allocated by AXCL to a NATIVE SDK API:

```c
void *devMem = NULL;
axclrtDevMemDesc desc = {0};
size_t size = 1024 * 1024;

axclrtSetDevice(0);
axclrtMalloc(&devMem, size, AXCL_MEM_MALLOC_HUGE_FIRST);

/* Export the Device physical and virtual addresses of devMem. An access_size of 0 exports up to the end of the allocation. */
axclrtMemGetDevAddr(devMem, 0, &desc);

/* Pass the Device addresses to the NATIVE SDK API. devMem must remain valid while the API is running. */
AX_XXX_YYYY(..., desc.device_pa, desc.device_va, ...);

axclrtFree(devMem);
axclrtResetDevice(0);
```

Using memory output by a NATIVE SDK API in AXCL:

```c
void *hostMem = NULL;
void *devMem = NULL;
axclrtDevMemDesc desc = {0};
uint64_t phyAddr = 0;
uint64_t virAddr = 0;
size_t size = 1024 * 1024;

axclrtSetDevice(0);
axclrtMallocHost(&hostMem, size);

/* The NATIVE SDK API outputs a block of memory and returns its Device physical address phyAddr and virtual address virAddr. virAddr can be 0. */
AX_XXX_YYYY(..., &phyAddr, &virAddr, ...);

desc.device_id = 0;
desc.device_pa = phyAddr;
desc.device_va = virAddr;
desc.size = size;

/* Register the memory as a Device memory address (devPtr), which can then be passed to AXCL runtime APIs. */
axclrtMemMapDevAddr(&desc, &devMem);
axclrtMemcpy(hostMem, devMem, size, AXCL_MEMCPY_DEVICE_TO_HOST);

/* Unregister the Device memory address first, then release the memory through the NATIVE SDK API. */
axclrtMemUnmapDevAddr(devMem);
AX_XXX_YYYY_Release(...);

axclrtFreeHost(hostMem);
axclrtResetDevice(0);
```

<a id="memory-ipc-shared-memory"></a>

### 2.8. Cross-Process Shared Memory

The following examples show a Producer process allocating memory, and a Consumer process importing and reading it. The way the two processes exchange the TGID and the IPC Key is chosen by the application, and is represented by `send_to_xxx` / `receive_from_xxx` in the examples. Error-code checks are omitted.

Producer process:

```c
void *devMem = NULL;
char key[AXCL_IPC_KEY_MAX_LEN];
int32_t consumerTgid = 0;
size_t size = 1024 * 1024;

axclrtSetDevice(0);
axclrtMalloc(&devMem, size, AXCL_MEM_MALLOC_HUGE_FIRST);

/* Export devMem and obtain the IPC Key. */
axclrtIpcMemGetExportKey(devMem, key, sizeof(key), AXCL_IPC_EXPORT_FLAG_DEFAULT);

/* Get the Host TGID of the Consumer and set it as a process allowed to import the IPC Key. */
receive_from_consumer(&consumerTgid);
axclrtIpcMemSetImportPid(key, &consumerTgid, 1);

/* Send the IPC Key to the Consumer and wait until all Consumers finish using the memory. */
send_to_consumer(key);
wait_for_consumer_done();

axclrtIpcMemClose(key);
axclrtFree(devMem);
axclrtResetDevice(0);
```

Consumer process:

```c
void *hostMem = NULL;
void *devMem = NULL;
char key[AXCL_IPC_KEY_MAX_LEN];
int32_t bareTgid = 0;
size_t size = 1024 * 1024;

axclrtSetDevice(0);
axclrtMallocHost(&hostMem, size);

/* Get the Host TGID of this process and notify the Producer. In containerized environments, this API must be used instead of getpid. */
axclrtDeviceGetBareTgid(&bareTgid);
send_to_producer(bareTgid);

/* After receiving the IPC Key, import it to obtain a Device memory base address (devPtr) valid in this process. */
receive_from_producer(key);
axclrtIpcMemImportByKey(&devMem, key);

axclrtMemcpy(hostMem, devMem, size, AXCL_MEMCPY_DEVICE_TO_HOST);

/* Close the IPC Key first, then release the mapping in this process, and finally notify the Producer. */
axclrtIpcMemClose(key);
axclrtFree(devMem);
notify_producer_done();

axclrtFreeHost(hostMem);
axclrtResetDevice(0);
```

<a id="memory-copy-error-codes"></a>

### 2.9. Copy Error Codes

1D, 2D, and batch copies all transfer data through the underlying DMA driver. The table below summarizes common copy error codes and recommended actions:

| Error Code | Typical Cause | Recommended Action |
|---|---|---|
| `AXCL_ERR_COMM_ILLEGAL_PARAM` | Invalid copy address, length, or geometry parameters (normally rejected during parameter validation) | Check source/destination pointers, `pitch`, `width`, `height`, segment count, and location attributes |
| `AXCL_ERR_COMM_NO_MEMORY` | Insufficient Host or kernel memory for DMA transfer descriptors | Reduce concurrent copy size or check available Host memory and retry |
| `AXCL_ERR_COMM_IO` | Host buffer contains an unmapped page, or a read-only page for a Device-to-Host copy | Verify the Host buffer is allocated, within bounds, and writable for D2H copies |
| `AXCL_ERR_COMM_BUSY` | Transient submission-queue backpressure on 1D/2D copies (normal backpressure, not a hardware fault), or the PCIe channel is in an error/reset state | Retry after a short delay; if persistent, check Device and PCIe link status |
| `AXCL_ERR_COMM_TIMEOUT` | Batch copy timed out after ~5 seconds waiting for queue space (some leading segments may already have run), or the target Device is offline | Check Device online status; retry or abandon the batch as a whole after a timeout |
| `AXCL_ERR_COMM_CANCELED` | The Device was reset, the DMA channel was closing while the copy was in progress, or the underlying DMA transfer was aborted | Ensure all synchronous and asynchronous copies complete before resetting the Device or releasing resources, and check Device and link status |
| `AXCL_ERR_COMM_CLOSED` | The target Device does not exist or has been removed | Check hardware seating, driver loading, and Device status |
| `AXCL_ERR_COMM_UNSUPPORT` | Transfer direction or memory type is not supported (for example, a D2H 2D copy into plain `malloc` memory on a non-DMA-coherent Device) | Use a supported transfer mode or allocate Host memory with [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost) |
| `AXCL_ERR_COMM_FAIL` | Process received a fatal signal during submission, or the DMA channel is closing | Check process signals and teardown order to finish copies before releasing the Device |

```{note}
- A synchronous function returns these codes directly. An asynchronous function validates Host parameters and Device memory addresses and enqueues the task; all transfer errors in the table above are reported by the next [axclrtSynchronizeStream](../c/stream_api.md#axclrtSynchronizeStream) on `stream`.
- When several things are wrong in one call, the first error found is reported, and the index of the offending segment is not reported.
```

## 3. Other Memory Operations

AXCL also provides APIs for setting and comparing Device memory:

| Operation | Synchronous API | Asynchronous API | Description |
|---|---|---|---|
| Set Device memory | [axclrtMemset](../c/memory_api.md#axclrtMemset) | [axclrtMemsetAsync](../c/memory_api.md#axclrtMemsetAsync) | Sets each byte of a Device memory range to a value. Both APIs support Device memory only. |
| Compare Device memory | [axclrtMemcmp](../c/memory_api.md#axclrtMemcmp) | [axclrtMemcmpAsync](../c/memory_api.md#axclrtMemcmpAsync) | Compares two Device memory ranges on the same Device. The synchronous API returns `AXCL_SUCC` only when the contents are identical; a failure can mean either different contents or an execution error. The asynchronous API does not report whether the ranges are equal. |

## 4. Important APIs

| API | Function | Memory object |
|---|---|---|
| [axclrtMalloc](../c/memory_api.md#axclrtMalloc) | Allocates non-cached Device memory. | Device memory |
| [axclrtMallocCached](../c/memory_api.md#axclrtMallocCached) | Allocates cached Device memory. | Device memory |
| [axclrtFree](../c/memory_api.md#axclrtFree) | Frees memory allocated by `axclrtMalloc` / `axclrtMallocCached`, or releases a local Device memory address mapping imported by `axclrtIpcMemImportByKey`. | Device memory |
| [axclrtMemFlush](../c/memory_api.md#axclrtMemFlush) | Writes cached data for a Device memory range back to DDR. | Device memory |
| [axclrtMemInvalidate](../c/memory_api.md#axclrtMemInvalidate) | Invalidates cached data for a Device memory range. | Device memory |
| [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost) | Allocates Host virtual memory prepared for AXCL data transfer. | Host memory |
| [axclrtFreeHost](../c/memory_api.md#axclrtFreeHost) | Frees memory allocated by `axclrtMallocHost`. | Host memory |
| [axclrtMemGetAddressRange](../c/memory_api.md#axclrtMemGetAddressRange) | Queries the base address and total size of the allocation or registration that `devPtr` belongs to. | Device memory |
| [axclrtMemGetDevAddr](../c/memory_api.md#axclrtMemGetDevAddr) | Exports the Device physical and virtual addresses from `devPtr`. | Device memory |
| [axclrtMemMapDevAddr](../c/memory_api.md#axclrtMemMapDevAddr) | Registers external Device memory as a Device memory address (`devPtr`). | Device memory |
| [axclrtMemUnmapDevAddr](../c/memory_api.md#axclrtMemUnmapDevAddr) | Unregisters a Device memory base address registered by `axclrtMemMapDevAddr`. | Device memory |
| [axclrtIpcMemGetExportKey](../c/memory_api.md#axclrtIpcMemGetExportKey) | Exports Device memory and obtains an IPC Key. | Device memory |
| [axclrtIpcMemSetImportPid](../c/memory_api.md#axclrtIpcMemSetImportPid) | Sets the whitelist of processes allowed to import an IPC Key. | Device memory |
| [axclrtIpcMemImportByKey](../c/memory_api.md#axclrtIpcMemImportByKey) | Imports shared Device memory by an IPC Key. | Device memory |
| [axclrtIpcMemClose](../c/memory_api.md#axclrtIpcMemClose) | Closes an IPC Key and releases the IPC reference. | Device memory |
| [axclrtMemcpy](../c/memory_api.md#axclrtMemcpy) | Copies Host / Device data synchronously. | Host memory, Device memory |
| [axclrtMemcpyAsync](../c/memory_api.md#axclrtMemcpyAsync) | Submits an asynchronous copy request to a Stream. | Host memory, Device memory |
| [axclrtMemcpy2d](../c/memory_api.md#axclrtMemcpy2d) | Synchronously copies a 2D rectangle between Host and Device. | Host memory, Device memory |
| [axclrtMemcpy2dAsync](../c/memory_api.md#axclrtMemcpy2dAsync) | Submits an asynchronous 2D rectangle copy request to a Stream. | Host memory, Device memory |
| [axclrtMemcpyBatch](../c/memory_api.md#axclrtMemcpyBatch) | Synchronously copies many independent segments between Host and Device. | Host memory, Device memory |
| [axclrtMemcpyBatchAsync](../c/memory_api.md#axclrtMemcpyBatchAsync) | Submits an asynchronous batch copy request to a Stream. | Host memory, Device memory |
| [axclrtMemset](../c/memory_api.md#axclrtMemset) | Sets Device memory synchronously. | Device memory |
| [axclrtMemsetAsync](../c/memory_api.md#axclrtMemsetAsync) | Submits an asynchronous Device memory set request to a Stream. | Device memory |
| [axclrtMemcmp](../c/memory_api.md#axclrtMemcmp) | Compares two Device memory ranges synchronously. | Device memory |
| [axclrtMemcmpAsync](../c/memory_api.md#axclrtMemcmpAsync) | Submits an asynchronous Device memory comparison request to a Stream. | Device memory |
| [axclrtGetMemInfo](../c/memory_api.md#axclrtGetMemInfo) | Queries a snapshot of the memory capacity of the current Device. | Device memory |
| [axclrtPointerGetAttributes](../c/memory_api.md#axclrtPointerGetAttributes) | Queries the location and flags of memory tracked by AXCL runtime. | Host memory, Device memory |
