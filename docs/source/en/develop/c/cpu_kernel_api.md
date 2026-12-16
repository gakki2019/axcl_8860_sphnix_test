# CPU Kernel

## Index

- [axclrtCpuKernelGet](#axclrtCpuKernelGet): Look up one kernel of a loaded module by name.
- [axclrtCpuKernelGetInfo](#axclrtCpuKernelGetInfo): Query the name, version and tensor counts a kernel declares.
- [axclrtCpuKernelLoadModule](#axclrtCpuKernelLoadModule): Load a CPU kernel library onto the Device of the current Context.
- [axclrtCpuKernelUnloadModule](#axclrtCpuKernelUnloadModule): Release one reference to a loaded CPU kernel library.
- [axclrtLaunchCpuKernelAsync](#axclrtLaunchCpuKernelAsync): Enqueue one kernel launch on a Stream.

<br>

## API

<a id="axclrtCpuKernelGet"></a>

### axclrtCpuKernelGet

Look up one kernel of a loaded module by name.

#### Function

```c
AXCL_EXPORT axclError axclrtCpuKernelGet(axclrtCpuKernelModule module, const char *name, axclrtCpuKernel *kernel);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| module | in | Module handle from [axclrtCpuKernelLoadModule](#axclrtCpuKernelLoadModule). |
| name | in | Kernel name reported by the module. |
| kernel | out | Receives the kernel handle, owned by the module. |

#### Returns

- `AXCL_SUCC`: The kernel is found.
- `OtherValues`: Failure.

<br>

<a id="axclrtCpuKernelGetInfo"></a>

### axclrtCpuKernelGetInfo

Query the name, version and tensor counts a kernel declares.

#### Function

```c
AXCL_EXPORT axclError axclrtCpuKernelGetInfo(axclrtCpuKernel kernel, axclrtCpuKernelInfo *info);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| kernel | in | Kernel handle from [axclrtCpuKernelGet](#axclrtCpuKernelGet). |
| info | out | Receives the kernel information. |

#### Returns

- `AXCL_SUCC`: The information is returned.
- `OtherValues`: Failure.

<br>

<a id="axclrtCpuKernelLoadModule"></a>

### axclrtCpuKernelLoadModule

Load a CPU kernel library onto the Device of the current Context.

#### Function

```c
AXCL_EXPORT axclError axclrtCpuKernelLoadModule(const char *path, axclrtCpuKernelModule *module);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| path | in | A path containing '/' names a Host file: it is uploaded to the Device and loaded from there. A name without '/' names a library pre-installed in the Device's `/opt/lib`. |
| module | out | Receives the module handle. |

#### Returns

- `AXCL_SUCC`: The library is loaded and its kernels are reported by [axclrtCpuKernelGetInfo](#axclrtCpuKernelGetInfo).
- `OtherValues`: Failure.

#### Note

Loading the same Host file (same content) or the same built-in name again on one Device returns the same handle and increments its reference count, so every successful call needs one [axclrtCpuKernelUnloadModule](#axclrtCpuKernelUnloadModule).

A module belongs to the Device, not to a Context: handles may be used on any Context or Stream of that Device, and destroying one Context does not unload it.

<br>

<a id="axclrtCpuKernelUnloadModule"></a>

### axclrtCpuKernelUnloadModule

Release one reference to a loaded CPU kernel library.

#### Function

```c
AXCL_EXPORT axclError axclrtCpuKernelUnloadModule(axclrtCpuKernelModule module);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| module | in | Module handle from [axclrtCpuKernelLoadModule](#axclrtCpuKernelLoadModule). |

#### Returns

- `AXCL_SUCC`: The reference is released. The module and all its kernel handles become invalid once the last reference is released.
- `AXCL_ERR_CPU_KERNEL_BUSY`: The last reference cannot be released because the Device still holds launches that have not finished. The reference is kept. Synchronize the Streams and retry.
- `OtherValues`: Failure.

#### Note

Do not call this concurrently with a launch of the same module.

<br>

<a id="axclrtLaunchCpuKernelAsync"></a>

### axclrtLaunchCpuKernelAsync

Enqueue one kernel launch on a Stream.

#### Function

```c
AXCL_EXPORT axclError axclrtLaunchCpuKernelAsync(axclrtCpuKernel kernel, const axclrtCpuKernelArgs *args, axclrtStream stream);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| kernel | in | Kernel handle from [axclrtCpuKernelGet](#axclrtCpuKernelGet). |
| args | in | Launch arguments. The tensor descriptions and the parameter block are copied by this call. |
| stream | in | Target Stream. Must not be NULL, and must belong to the Device the module was loaded on. |

#### Returns

- `AXCL_SUCC`: The launch was accepted locally and sent to the Device. It runs after the tasks already on `stream`.
- `OtherValues`: The launch was rejected before it was sent, by argument validation or by `stream`.

#### Note

The return value does not cover the Device. The call is one-way: the Device sends no acknowledgement. A failure there is reported by the next [axclrtSynchronizeStream](stream_api.md#axclrtSynchronizeStream) on `stream`, like any other asynchronous task. That covers the module being unloaded before the launch arrived, a Stream that could not accept it, and the kernel itself. Check that return value before using the kernel's outputs.

For tensors allocated by [axclrtMallocCached](memory_api.md#axclrtMallocCached), the Device automatically invalidates input caches before running the kernel and flushes output caches after a successful run, ordered on `stream`. If multiple tensors are sub-sliced from one [axclrtMallocCached](memory_api.md#axclrtMallocCached) allocation, align slice offsets and sizes to 64-byte cache lines so independent regions do not share a cache line. Non-cached tensors from [axclrtMalloc](memory_api.md#axclrtMalloc) incur no cache maintenance. External memory registered via [axclrtMemMapDevAddr](memory_api.md#axclrtMemMapDevAddr) carries no cache attribute, so its coherency remains the caller's responsibility.
