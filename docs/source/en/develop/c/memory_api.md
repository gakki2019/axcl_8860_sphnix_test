# Memory

## Index

- [axclrtFree](#axclrtFree): Free Device memory.
- [axclrtFreeHost](#axclrtFreeHost): Free Host virtual memory allocated by [axclrtMallocHost](#axclrtMallocHost).
- [axclrtGetMemInfo](#axclrtGetMemInfo): Get a snapshot of memory capacity on the device associated with the calling thread's current Context.
- [axclrtIpcMemClose](#axclrtIpcMemClose): Close an inter-process shared memory key.
- [axclrtIpcMemGetExportKey](#axclrtIpcMemGetExportKey): Export device memory for cross-process sharing and obtain an IPC key.
- [axclrtIpcMemImportByKey](#axclrtIpcMemImportByKey): Import shared device memory using an IPC key.
- [axclrtIpcMemSetImportPid](#axclrtIpcMemSetImportPid): Set the target Host TGID whitelist for an exported IPC key.
- [axclrtMalloc](#axclrtMalloc): Allocate `size` bytes of non-cached, physically contiguous linear memory on the device associated with the calling thread's current Context.
- [axclrtMallocCached](#axclrtMallocCached): Allocate `size` bytes of cached, physically contiguous linear memory on the device associated with the calling thread's current Context.
- [axclrtMallocHost](#axclrtMallocHost): Allocate Host virtual memory.
- [axclrtMemFlush](#axclrtMemFlush): Write cached data for a Device memory range back to DDR.
- [axclrtMemGetAddressRange](#axclrtMemGetAddressRange): Get the base address and size of an allocation or external registration managed by AXCL runtime.
- [axclrtMemGetDevAddr](#axclrtMemGetDevAddr): Export underlying device physical and virtual addresses from a Device memory address.
- [axclrtMemInvalidate](#axclrtMemInvalidate): Invalidate cached data for a Device memory range.
- [axclrtMemMapDevAddr](#axclrtMemMapDevAddr): Register external device memory (e.g. from Native modules) as a Device memory address.
- [axclrtMemUnmapDevAddr](#axclrtMemUnmapDevAddr): Unregister an external device memory registered via [axclrtMemMapDevAddr](#axclrtMemMapDevAddr).
- [axclrtMemcmp](#axclrtMemcmp): Synchronously determine whether two Device memory ranges contain identical bytes.
- [axclrtMemcmpAsync](#axclrtMemcmpAsync): Asynchronously submit a comparison of two Device memory ranges to a specified Stream.
- [axclrtMemcpy](#axclrtMemcpy): Synchronously copy bytes between Host or Device memory.
- [axclrtMemcpy2d](#axclrtMemcpy2d): Synchronously copy a 2D rectangle between Host and Device memory.
- [axclrtMemcpy2dAsync](#axclrtMemcpy2dAsync): Asynchronously submit a 2D rectangle copy between Host and Device memory to a specified Stream.
- [axclrtMemcpyAsync](#axclrtMemcpyAsync): Asynchronously submit a Host or Device memory copy to a specified Stream.
- [axclrtMemcpyBatch](#axclrtMemcpyBatch): Copy many independent memory segments between Host and Device in one call.
- [axclrtMemcpyBatchAsync](#axclrtMemcpyBatchAsync): Asynchronously submit a batch of independent memory copies to a specified Stream.
- [axclrtMemset](#axclrtMemset): Synchronously set bytes in Device memory to a value.
- [axclrtMemsetAsync](#axclrtMemsetAsync): Asynchronously submit a Device memory set operation to a specified Stream.
- [axclrtPointerGetAttributes](#axclrtPointerGetAttributes): Get memory allocation attributes.

<br>

## API

<a id="axclrtFree"></a>

### axclrtFree

Free Device memory.

#### Function

```c
AXCL_EXPORT axclError axclrtFree(void *devPtr);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| devPtr | in | Device memory base address returned by [axclrtMalloc](#axclrtMalloc) or [axclrtMallocCached](#axclrtMallocCached), or imported via [axclrtIpcMemImportByKey](#axclrtIpcMemImportByKey). |

#### Returns

- `AXCL_SUCC`: Device memory was freed successfully.
- `others`: Failure.

#### Note

- This function can free Device memory allocated by [axclrtMalloc](#axclrtMalloc) or [axclrtMallocCached](#axclrtMallocCached), as well as local Device memory address mappings imported via [axclrtIpcMemImportByKey](#axclrtIpcMemImportByKey). Must pass the base address; interior offset addresses are rejected.
- For imported memory ([axclrtIpcMemImportByKey](#axclrtIpcMemImportByKey)), this function releases the local Device memory address mapping without deallocating the underlying device physical memory allocated by the producer process.
- Before freeing locally allocated memory, this function removes its exported IPC key and producer reference, if any. The old key cannot be imported again, including after the physical address is reused. Consumer IPC references and imported Device memory addresses are not revoked; consumers must still close their references and free their local Device memory addresses.
- The producer must wait for all consumers to finish using the memory. Automatic key revocation does not synchronize consumers or make their existing Device memory addresses safe after the physical memory is freed.
- Explicit producer [axclrtIpcMemClose](#axclrtIpcMemClose) before this call remains supported. Closing an automatically revoked key fails unless the caller still holds an import reference. If remote memory release fails after revocation, the export remains removed. If revocation fails, this function does not release the physical memory.
- Requires a matching Runtime driver with IPC export revocation support for locally allocated memory.
- After this function succeeds, `devPtr` is invalid and must not be used again.

#### Remark

- [axclrtMalloc](#axclrtMalloc)
- [axclrtMallocCached](#axclrtMallocCached)
- [axclrtIpcMemImportByKey](#axclrtIpcMemImportByKey)

<br>

<a id="axclrtFreeHost"></a>

### axclrtFreeHost

Free Host virtual memory allocated by [axclrtMallocHost](#axclrtMallocHost).

#### Function

```c
AXCL_EXPORT axclError axclrtFreeHost(void *hostPtr);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| hostPtr | in | Base Host virtual address returned by [axclrtMallocHost](#axclrtMallocHost). Must not be NULL. |

#### Returns

- `AXCL_SUCC`: Host memory was freed successfully.
- `others`: Failure.

#### Note

- This function can free only Host virtual memory allocated by [axclrtMallocHost](#axclrtMallocHost). Interior offset addresses, Device memory addresses, and memory that has already been freed are rejected.
- No current Context is required. The memory need not be freed under the device used to allocate it.
- At least one usable active device is required. For a non-NULL pointer, this is checked before allocation validity; if no such device is available, the call fails and the allocation remains valid.
- The application must complete all asynchronous operations using `hostPtr` before calling this function.
- Serialize this call with operations that close a device and with [axclFinalize](system_api.md#axclFinalize).
- After this function succeeds, `hostPtr` is invalid and must not be used again.

#### Remark

- [axclrtMallocHost](#axclrtMallocHost)

<br>

<a id="axclrtGetMemInfo"></a>

### axclrtGetMemInfo

Get a snapshot of memory capacity on the device associated with the calling thread's current Context.

#### Function

```c
AXCL_EXPORT axclError axclrtGetMemInfo(axclrtMemAttr attr, size_t *free, size_t *total);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| attr | in | Memory pool to query. |
| free | out | Optional pointer that receives the number of free bytes. |
| total | out | Optional pointer that receives the total number of bytes. |

#### Returns

- `AXCL_SUCC`: The requested memory information was returned successfully.
- `others`: Failure.

#### Note

- At least one of `free` and `total` must be non-NULL.
- [AXCL_DDR_CMM](reference/enum.md#AXCL_DDR_CMM) returns the sum of the free bytes and the sum of the total bytes across all CMM pools on the device.
- [AXCL_DDR_SYS](reference/enum.md#AXCL_DDR_SYS) returns the device system memory's MemFree and MemTotal values in bytes.

<br>

<a id="axclrtIpcMemClose"></a>

### axclrtIpcMemClose

Close an inter-process shared memory key.

#### Function

```c
AXCL_EXPORT axclError axclrtIpcMemClose(const char *key);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| key | in | Null-terminated IPC key string. Must not be NULL. |

#### Returns

- `AXCL_SUCC`: The IPC reference held by the calling process for `key` was released successfully.
- `others`: Failure.

#### Note

- Both the producer process (which called [axclrtIpcMemGetExportKey](#axclrtIpcMemGetExportKey)) and consumer processes (which called [axclrtIpcMemImportByKey](#axclrtIpcMemImportByKey)) should invoke this function to release their IPC references before freeing their base addresses. Producer [axclrtFree](#axclrtFree) also removes its export reference if it has not been closed. Consumers must still call this function for every import reference.
- Fails if the calling process holds no IPC reference for `key`.
- Each call releases one IPC reference. A process that imported `key` several times must call this function once per import. If the process also exported `key`, its import references are released before its export reference.
- After the producer process closes `key`, new imports of `key` fail.
- For a given key, all consumer processes should invoke [axclrtIpcMemClose](#axclrtIpcMemClose) before the producer process invokes [axclrtIpcMemClose](#axclrtIpcMemClose).
- This function releases the IPC reference in the driver, but does not release the local Device memory address mapping. Use [axclrtFree](#axclrtFree) to release the base address.

#### Remark

- [axclrtIpcMemGetExportKey](#axclrtIpcMemGetExportKey)
- [axclrtIpcMemImportByKey](#axclrtIpcMemImportByKey)
- [axclrtFree](#axclrtFree)

<br>

<a id="axclrtIpcMemGetExportKey"></a>

### axclrtIpcMemGetExportKey

Export device memory for cross-process sharing and obtain an IPC key.

#### Function

```c
AXCL_EXPORT axclError axclrtIpcMemGetExportKey(void *devPtr, char *key, size_t len, uint32_t flags);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| devPtr | in | Device memory base address to export. Must not be NULL. |
| key | out | Buffer to receive the null-terminated IPC key string. Must not be NULL. |
| len | in | Length of `key` in bytes, must be exactly [AXCL_IPC_KEY_MAX_LEN](reference/macro.md#AXCL_IPC_KEY_MAX_LEN). |
| flags | in | Export flags. Must be either [AXCL_IPC_EXPORT_FLAG_DEFAULT](reference/macro.md#AXCL_IPC_EXPORT_FLAG_DEFAULT) or [AXCL_IPC_EXPORT_FLAG_DISABLE_PID_VALIDATION](reference/macro.md#AXCL_IPC_EXPORT_FLAG_DISABLE_PID_VALIDATION). |

#### Returns

- `AXCL_SUCC`: The device memory was exported and its IPC key was written to `key`.
- `others`: Failure.

#### Note

- `devPtr` must be the base address of an allocation created by [axclrtMalloc](#axclrtMalloc) or [axclrtMallocCached](#axclrtMallocCached) in the calling process.
- Interior offset addresses, memory imported via [axclrtIpcMemImportByKey](#axclrtIpcMemImportByKey), and external memory registered via [axclrtMemMapDevAddr](#axclrtMemMapDevAddr) cannot be exported.
- An allocation can have only one exported key at a time. Exporting it again fails until this process closes the existing key with [axclrtIpcMemClose](#axclrtIpcMemClose).

#### Remark

- [axclrtIpcMemSetImportPid](#axclrtIpcMemSetImportPid)
- [axclrtIpcMemImportByKey](#axclrtIpcMemImportByKey)
- [axclrtIpcMemClose](#axclrtIpcMemClose)

<br>

<a id="axclrtIpcMemImportByKey"></a>

### axclrtIpcMemImportByKey

Import shared device memory using an IPC key.

#### Function

```c
AXCL_EXPORT axclError axclrtIpcMemImportByKey(void **devPtr, const char *key);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| devPtr | out | Receives the imported Device memory base address in the caller's address space. Must not be NULL. |
| key | in | Null-terminated IPC key string returned by [axclrtIpcMemGetExportKey](#axclrtIpcMemGetExportKey). Must not be NULL. |

#### Returns

- `AXCL_SUCC`: The shared device memory was imported and its base address was written to `devPtr`.
- `others`: Failure.

#### Note

- Each successful call creates a new local base address for the shared device memory and takes one IPC reference to `key`. Importing the same key again in a process returns a distinct base address.
- The device that owns the shared memory must be active in the calling process.
- Fails if `key` is not a currently exported key, or if the key was exported with [AXCL_IPC_EXPORT_FLAG_DEFAULT](reference/macro.md#AXCL_IPC_EXPORT_FLAG_DEFAULT) and the calling process is not in its whitelist.
- For each successful import, callers must release the IPC reference via [axclrtIpcMemClose](#axclrtIpcMemClose) and the local base address via [axclrtFree](#axclrtFree). Do not pass imported Device memory addresses to [axclrtMemUnmapDevAddr](#axclrtMemUnmapDevAddr).
- An imported Device memory address has no Native Device VA; [axclrtMemGetDevAddr](#axclrtMemGetDevAddr) reports device_va as 0 for it.
- Lifetime constraint: The producer process's allocation lifecycle must strictly encompass the consumer's usage duration. Closing the key or releasing consumer Device memory addresses does not coordinate physical memory retention; freeing the memory prematurely in the producer results in undefined behavior (dangling hardware access).

#### Remark

- [axclrtIpcMemGetExportKey](#axclrtIpcMemGetExportKey)
- [axclrtIpcMemClose](#axclrtIpcMemClose)
- [axclrtFree](#axclrtFree)

<br>

<a id="axclrtIpcMemSetImportPid"></a>

### axclrtIpcMemSetImportPid

Set the target Host TGID whitelist for an exported IPC key.

#### Function

```c
AXCL_EXPORT axclError axclrtIpcMemSetImportPid(const char *key, const int32_t *tgid_list, uint32_t num);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| key | in | Null-terminated IPC key string returned by [axclrtIpcMemGetExportKey](#axclrtIpcMemGetExportKey). Must not be NULL. |
| tgid_list | in | Array of target process Host TGIDs (bare TGIDs). Must not be NULL. |
| num | in | Number of target Host TGIDs in `tgid_list` (1 <= num <= [AXCL_IPC_MAX_TARGETS](reference/macro.md#AXCL_IPC_MAX_TARGETS)). |

#### Returns

- `AXCL_SUCC`: The import whitelist for `key` was set successfully.
- `others`: Failure.

#### Note

- In containerized environments (such as Docker or Kubernetes), `tgid_list` must contain bare Host TGIDs obtained via [axclrtDeviceGetBareTgid](device_api.md#axclrtDeviceGetBareTgid) rather than container-local PIDs returned by getpid().
- Only the process that exported `key` can set its whitelist. Each call replaces the previous whitelist.
- A listed TGID is accepted only for a process that was already running when the TGID was added to the whitelist. Set the whitelist after the consumer process has started.
- When exported with [AXCL_IPC_EXPORT_FLAG_DEFAULT](reference/macro.md#AXCL_IPC_EXPORT_FLAG_DEFAULT), `num` must be at least 1. To allow open access without whitelist restrictions, export with [AXCL_IPC_EXPORT_FLAG_DISABLE_PID_VALIDATION](reference/macro.md#AXCL_IPC_EXPORT_FLAG_DISABLE_PID_VALIDATION) instead of configuring a whitelist. Setting a whitelist for a key exported with [AXCL_IPC_EXPORT_FLAG_DISABLE_PID_VALIDATION](reference/macro.md#AXCL_IPC_EXPORT_FLAG_DISABLE_PID_VALIDATION) fails.

#### Remark

- [axclrtIpcMemGetExportKey](#axclrtIpcMemGetExportKey)
- [axclrtDeviceGetBareTgid](device_api.md#axclrtDeviceGetBareTgid)
- [axclrtIpcMemImportByKey](#axclrtIpcMemImportByKey)

<br>

<a id="axclrtMalloc"></a>

### axclrtMalloc

Allocate `size` bytes of non-cached, physically contiguous linear memory on the device associated with the calling thread's current Context.

Memory allocated by this function is non-cached, so no user cache maintenance is required between the Device CPU and NPU/DMA. It returns the same kind of Device memory address as [axclrtMallocCached](#axclrtMallocCached); the only difference is that this function allocates non-cached memory, whereas [axclrtMallocCached](#axclrtMallocCached) allocates cached memory that requires cache coherency maintenance when needed.

#### Function

```c
AXCL_EXPORT axclError axclrtMalloc(void **devPtr, size_t size, axclrtMemMallocPolicy policy);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| devPtr | out | Receives the base address of the allocated Device memory on success. |
| size | in | Number of bytes to allocate. It must be at least 1 and must not exceed the Device CMM single-allocation limit. |
| policy | in | Device memory allocation policy. |

#### Returns

- `AXCL_SUCC`: Device memory was allocated successfully.
- `others`: Failure.

#### Note

- `devPtr` is a Device memory address managed by the AXCL runtime for AXCL APIs. Byte-offset arithmetic within the allocation (such as `(uint8_t *)devPtr + offset`) is supported.
- `devPtr` must not be dereferenced on the Host, and it is neither a Device physical address (Device PA) nor a Device virtual address (Device VA). Do not pass it directly to Native SDK APIs; use [axclrtMemGetDevAddr](#axclrtMemGetDevAddr) to obtain the underlying Device PA/VA.
- [axclrtFree](#axclrtFree) and [axclrtIpcMemGetExportKey](#axclrtIpcMemGetExportKey) require the exact base address returned by this function; interior offset addresses are rejected.
- Frequent allocation and deallocation can reduce performance. Preallocate memory or manage allocations in the application when possible.

#### Example

```c
 axclrtMalloc(&devMem, size, AXCL_MEM_MALLOC_HUGE_FIRST);
 axclrtMemcpy(devMem, hostMem, size, AXCL_MEMCPY_HOST_TO_DEVICE);
 axclrtFree(devMem);
```

#### Remark

- [axclrtFree](#axclrtFree)
- [axclrtMallocCached](#axclrtMallocCached)

<br>

<a id="axclrtMallocCached"></a>

### axclrtMallocCached

Allocate `size` bytes of cached, physically contiguous linear memory on the device associated with the calling thread's current Context.

Memory allocated by this function is cached. When sharing data between the Device CPU and hardware engines such as NPU or DMA, the caller must maintain cache coherency as required using [axclrtMemFlush](#axclrtMemFlush) and [axclrtMemInvalidate](#axclrtMemInvalidate).

This function returns the same kind of Device memory address as [axclrtMalloc](#axclrtMalloc) with the same addressing rules. Memory allocated by this function carries [AXCL_POINTER_ATTRIBUTE_FLAG_CACHED](reference/enum.md#AXCL_POINTER_ATTRIBUTE_FLAG_CACHED) (queryable via [axclrtPointerGetAttributes](#axclrtPointerGetAttributes)), whereas [axclrtMalloc](#axclrtMalloc) allocates non-cached memory.

#### Function

```c
AXCL_EXPORT axclError axclrtMallocCached(void **devPtr, size_t size, axclrtMemMallocPolicy policy);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| devPtr | out | Receives the base address of the allocated cached Device memory on success. |
| size | in | Number of bytes to allocate. It must be at least 1 and must not exceed the Device CMM single-allocation limit. |
| policy | in | Device memory allocation policy. |

#### Returns

- `AXCL_SUCC`: Device memory was allocated successfully.
- `others`: Failure.

#### Note

- `devPtr` is a Device memory address managed by the AXCL runtime for AXCL APIs. Byte-offset arithmetic within the allocation (such as `(uint8_t *)devPtr + offset`) is supported.
- `devPtr` must not be dereferenced on the Host, and it is neither a Device physical address (Device PA) nor a Device virtual address (Device VA). Do not pass it directly to Native SDK APIs; use [axclrtMemGetDevAddr](#axclrtMemGetDevAddr) to obtain the underlying Device PA/VA.
- Use [axclrtMemFlush](#axclrtMemFlush) and [axclrtMemInvalidate](#axclrtMemInvalidate) to maintain cache coherency when required.
- [axclrtFree](#axclrtFree) and [axclrtIpcMemGetExportKey](#axclrtIpcMemGetExportKey) require the exact base address returned by this function; interior offset addresses are rejected.

#### Remark

- [axclrtMalloc](#axclrtMalloc)
- [axclrtFree](#axclrtFree)
- [axclrtMemFlush](#axclrtMemFlush)
- [axclrtMemInvalidate](#axclrtMemInvalidate)

<br>

<a id="axclrtMallocHost"></a>

### axclrtMallocHost

Allocate Host virtual memory.

#### Function

```c
AXCL_EXPORT axclError axclrtMallocHost(void **hostPtr, size_t size);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| hostPtr | out | Receives a Host-accessible virtual address on success. Must not be NULL. |
| size | in | Number of bytes to allocate. Must be greater than 0. |

#### Returns

- `AXCL_SUCC`: Host memory was allocated successfully.
- `others`: Failure.

#### Note

- For copy directions that use Host virtual addresses, the AXCL memory copy APIs also support memory allocated by the C library `malloc`. Using this function to allocate Host memory is recommended.
- Memory allocated by this function must be freed with [axclrtFreeHost](#axclrtFreeHost), not the C library `free`. Memory allocated by the C library `malloc` must be freed with the C library `free`.
- The allocation belongs to the process DMA session and is usable with any device opened in the process. It stays valid until it is freed or the last opened device in the process is reset.
- No current Context is required, but at least one usable active device must provide the DMA session.
- Serialize this call with operations that close a device and with [axclFinalize](system_api.md#axclFinalize).

#### Remark

- [axclrtFreeHost](#axclrtFreeHost)

<br>

<a id="axclrtMemFlush"></a>

### axclrtMemFlush

Write cached data for a Device memory range back to DDR.

#### Function

```c
AXCL_EXPORT axclError axclrtMemFlush(void *devPtr, size_t size);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| devPtr | in | Starting Device memory address of the range to flush (base or interior offset). |
| size | in | Number of bytes to flush. It must be at least 1 and the range must lie within one allocated Device memory block. |

#### Returns

- `AXCL_SUCC`: The cache range was flushed successfully.
- `others`: Failure.

#### Note

- This function is intended for memory returned by [axclrtMallocCached](#axclrtMallocCached).
- The calling thread must set a Context for the device that owns the memory as its current Context.

#### Remark

- [axclrtMallocCached](#axclrtMallocCached)
- [axclrtMemInvalidate](#axclrtMemInvalidate)

<br>

<a id="axclrtMemGetAddressRange"></a>

### axclrtMemGetAddressRange

Get the base address and size of an allocation or external registration managed by AXCL runtime.

#### Function

```c
AXCL_EXPORT axclError axclrtMemGetAddressRange(void *ptr, void **base, size_t *size);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| ptr | in | Base or interior offset address of a Device memory allocation or registration. Must not be NULL. |
| base | out | Receives its base address. Must not be NULL. |
| size | out | Receives its total allocated or registered size in bytes. Must not be NULL. |

#### Returns

- `AXCL_SUCC`: The base address and size were returned successfully.
- `others`: Failure.

#### Note

- Accepts both base addresses and interior offset addresses, returning the same base address and total size.
- Only Device memory addresses managed by the AXCL runtime are accepted. Fails if `ptr` is not within a live Device allocation or registration, including Host memory allocated by [axclrtMallocHost](#axclrtMallocHost).
- For external memory registered by [axclrtMemMapDevAddr](#axclrtMemMapDevAddr), returns that registration's base address and size, even if it describes only a subrange of a Native allocation. Does not recover the original Native allocation base.

<br>

<a id="axclrtMemGetDevAddr"></a>

### axclrtMemGetDevAddr

Export underlying device physical and virtual addresses from a Device memory address.

#### Function

```c
AXCL_EXPORT axclError axclrtMemGetDevAddr(const void *devPtr, uint64_t access_size, axclrtDevMemDesc *desc);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| devPtr | in | Valid Device memory address (base or interior offset) managed by the AXCL runtime. Must not be NULL. |
| access_size | in | Expected byte span to access. If 0, remaining slice length is exported. Must not exceed the number of bytes from `devPtr` to the end of its allocation or registration. |
| desc | out | Receives physical/virtual address descriptor. Must not be NULL. |

#### Returns

- `AXCL_SUCC`: The device addresses were returned successfully.
- `others`: Failure.

#### Note

- An interior pointer advances both the Device PA and a nonzero Device VA by its offset within its allocation or registration. A missing Device VA remains 0. Returned addresses already include this offset; do not apply it again.
- Preserve the returned Device VA when a Native API requires it. The caller must ensure that the Native API executes in the device address space where that VA is valid and that the underlying memory remains alive.

<br>

<a id="axclrtMemInvalidate"></a>

### axclrtMemInvalidate

Invalidate cached data for a Device memory range.

#### Function

```c
AXCL_EXPORT axclError axclrtMemInvalidate(void *devPtr, size_t size);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| devPtr | in | Starting Device memory address of the range to invalidate (base or interior offset). |
| size | in | Number of bytes to process. It must be at least 1 and the range must lie within one allocated Device memory block. |

#### Returns

- `AXCL_SUCC`: The cache range was invalidated successfully.
- `others`: Failure.

#### Note

- This function is intended for memory returned by [axclrtMallocCached](#axclrtMallocCached).
- The calling thread must set a Context for the device that owns the memory as its current Context.

#### Remark

- [axclrtMallocCached](#axclrtMallocCached)
- [axclrtMemFlush](#axclrtMemFlush)

<br>

<a id="axclrtMemMapDevAddr"></a>

### axclrtMemMapDevAddr

Register external device memory (e.g. from Native modules) as a Device memory address.

#### Function

```c
AXCL_EXPORT axclError axclrtMemMapDevAddr(const axclrtDevMemDesc *desc, void **devPtr);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| desc | in | Descriptor describing the interval's Device PA, optional Native Device VA, size, and device ID. Must not be NULL. desc->size and desc->device_pa must be nonzero, desc->flags must be 0, and desc->device_id must identify a device that is active in the calling process. |
| devPtr | out | Receives the base address of this registration, whose offset 0 corresponds to desc->device_pa. Pass this exact value to [axclrtMemUnmapDevAddr](#axclrtMemUnmapDevAddr). Must not be NULL. |

#### Returns

- `AXCL_SUCC`: The external device memory was registered successfully.
- `others`: Failure.

#### Note

- Registers exactly the supplied interval and preserves its PA and VA. The interval may start at a Native allocation base or an interior byte. No original allocation base lookup or range expansion is performed.
- device_pa must be a Device PA, such as one returned by a Native API or [axclrtMemGetDevAddr](#axclrtMemGetDevAddr). A Device memory address returned by AXCL passed as device_pa is rejected. device_va is not checked because it is a device-side address.
- This operation creates a Device memory address only; it neither creates a Native VA mapping nor takes ownership. A Native API's output VA must be preserved when available, and may be 0 when that API provides no VA.
- The caller must ensure that nonzero PA and VA identify the same byte on the specified device, that the entire interval is backed by valid memory, and that the VA is valid in the consuming Native execution context. Runtime range checks validate the descriptor's numeric bounds, not its Native backing or address correspondence.
- Keep the Native memory and any Native VA mapping alive until all operations using this Device memory address have completed and this registration is removed. Retain the original Native allocation/mapping handles for Native release.
- Overlapping registrations are allowed. The caller must coordinate all users and retain the backing memory until every registration and Native user has finished; no automatic lifetime tracking is provided.

<br>

<a id="axclrtMemUnmapDevAddr"></a>

### axclrtMemUnmapDevAddr

Unregister an external device memory registered via [axclrtMemMapDevAddr](#axclrtMemMapDevAddr).

#### Function

```c
AXCL_EXPORT axclError axclrtMemUnmapDevAddr(void *devPtr);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| devPtr | in | Exact base address returned by [axclrtMemMapDevAddr](#axclrtMemMapDevAddr). Must not be NULL. |

#### Returns

- `AXCL_SUCC`: The external device memory was unregistered successfully.
- `others`: Failure.

#### Note

- Pass the exact base address returned by [axclrtMemMapDevAddr](#axclrtMemMapDevAddr), including for a registered subrange. Interior offset addresses and Device memory addresses not created by [axclrtMemMapDevAddr](#axclrtMemMapDevAddr), such as those returned by [axclrtMalloc](#axclrtMalloc), are rejected.
- Fails if the same Device memory address is concurrently being released by another thread.
- Removes only this registration. Does not free Native memory, unmap a Native VA, or remove other registrations. The caller must first complete operations using this Device memory address, then release Native resources through their matching Native APIs with the original handles after all users of those resources have finished.
- A device reset removes all registrations on that device. Discard Device memory addresses obtained before the reset and do not pass them to this function; a later registration may receive a Device memory address with the same value.

<br>

<a id="axclrtMemcmp"></a>

### axclrtMemcmp

Synchronously determine whether two Device memory ranges contain identical bytes.

#### Function

```c
AXCL_EXPORT axclError axclrtMemcmp(const void *devPtr1, const void *devPtr2, size_t count);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| devPtr1 | in | Starting Device memory address of the first range (base or interior offset). |
| devPtr2 | in | Starting Device memory address of the second range (base or interior offset). |
| count | in | Number of bytes to compare. It must be at least 1 and each range must lie within one allocated Device memory block. |

#### Returns

- `AXCL_SUCC`: The compared bytes are equal.
- `others`: Failure.

#### Note

- This function does not return a three-way comparison result. A non-success return is also used when the bytes differ, so it cannot distinguish different contents from an execution failure.
- The calling thread must set a Context for the device that owns both ranges as its current Context.

#### Remark

- [axclrtMemcmpAsync](#axclrtMemcmpAsync)

<br>

<a id="axclrtMemcmpAsync"></a>

### axclrtMemcmpAsync

Asynchronously submit a comparison of two Device memory ranges to a specified Stream.

#### Function

```c
AXCL_EXPORT axclError axclrtMemcmpAsync(const void *devPtr1, const void *devPtr2, size_t count, axclrtStream stream);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| devPtr1 | in | Starting Device memory address of the first range (base or interior offset). |
| devPtr2 | in | Starting Device memory address of the second range (base or interior offset). |
| count | in | Number of bytes to compare. It must be at least 1 and each range must lie within one allocated Device memory block. |
| stream | in | Stream that receives the comparison operation. |

#### Returns

- `AXCL_SUCC`: The comparison was submitted successfully.
- `others`: Failure.

#### Note

- This function returns after submitting the comparison to the specified Stream. A successful return does not mean that the comparison has completed.
- A successful return means the request was sent to the Device, not that the Device has accepted it. Errors raised when the Device accepts or executes the comparison are reported by the next [axclrtSynchronizeStream](stream_api.md#axclrtSynchronizeStream) on `stream`.
- This asynchronous API does not return whether the two ranges are equal. Use synchronous [axclrtMemcmp](#axclrtMemcmp) when the comparison result is required.
- Both ranges must belong to the device associated with `stream` and remain valid until the operation completes.

#### Remark

- [axclrtMemcmp](#axclrtMemcmp)
- [axclrtSynchronizeStream](stream_api.md#axclrtSynchronizeStream)

<br>

<a id="axclrtMemcpy"></a>

### axclrtMemcpy

Synchronously copy bytes between Host or Device memory.

#### Function

```c
AXCL_EXPORT axclError axclrtMemcpy(void *dstPtr, const void *srcPtr, size_t count, axclrtMemcpyKind kind);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| dstPtr | in | Destination address interpreted according to `kind`, Host virtual address on the Host side, or Device memory address (base or interior offset) on the Device side. |
| srcPtr | in | Source address interpreted according to `kind`, Host virtual address on the Host side, or Device memory address (base or interior offset) on the Device side. |
| count | in | Number of bytes to copy. Must be greater than 0. |
| kind | in | Copy direction and address types. |

#### Returns

- `AXCL_SUCC`: The copy completed successfully.
- `others`: Failure.

#### Note

- This is a synchronous function and returns after the copy completes.
- This function supports all [axclrtMemcpyKind](reference/enum.md#axclrtMemcpyKind) values, including Device-to-Device copies within the same device and between different devices.
- The calling thread must have a current Context, and the source and destination ranges must remain valid until this function returns. All Device memory must belong to the device associated with that Context, except for a Device-to-Device copy between different devices: the current device must then own either the source or the destination, and peer access to the other device must have been enabled with [axclrtDeviceEnablePeerAccess](device_api.md#axclrtDeviceEnablePeerAccess).
- A Device-to-Device copy between different devices is supported only when both devices are on the same card. A copy between devices on different cards fails, even if peer access has been enabled.
- A large copy between the Device and Host memory not allocated by [axclrtMallocHost](#axclrtMallocHost) is transferred in parts, so that only a bounded amount of Host memory is pinned at a time. Pass the full length in one call. If the copy fails, the content of the destination range is unspecified.

#### Example

The following pseudocode copies data from the Host to a Device and back to the Host.

```c
 axclrtMemcpy(devMem, hostSrc, size, AXCL_MEMCPY_HOST_TO_DEVICE);
 axclrtMemcpy(hostDst, devMem, size, AXCL_MEMCPY_DEVICE_TO_HOST);
```

For a complete synchronous copy flow, see [Synchronous Copy](../arch/memory.md#memory-synchronous-copy). For an inter-device copy, see [Inter-Device Copy](../arch/memory.md#memory-inter-device-copy).

#### Remark

- [axclrtMemcpyAsync](#axclrtMemcpyAsync)
- [axclrtMalloc](#axclrtMalloc)
- [axclrtMallocHost](#axclrtMallocHost)

<br>

<a id="axclrtMemcpy2d"></a>

### axclrtMemcpy2d

Synchronously copy a 2D rectangle between Host and Device memory.

Copies `height` rows of `width` bytes: row y goes from `srcPtr` + y * `spitch` to `dstPtr` + y * `dpitch`. Bytes between the end of a row and the start of the next (padding) are neither read nor written by the copy.

#### Function

```c
AXCL_EXPORT axclError axclrtMemcpy2d(void *dstPtr, size_t dpitch, const void *srcPtr, size_t spitch, size_t width, size_t height, axclrtMemcpyKind kind);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| dstPtr | out | Destination address of the first row, interpreted according to `kind`, Host virtual address on the Host side, or Device memory address (base or interior offset) on the Device side. |
| dpitch | in | Bytes between the starts of consecutive destination rows. Must be at least `width`. |
| srcPtr | in | Source address of the first row, interpreted according to `kind`, Host virtual address on the Host side, or Device memory address (base or interior offset) on the Device side. |
| spitch | in | Bytes between the starts of consecutive source rows. Must be at least `width`. |
| width | in | Bytes copied per row. Must be greater than 0. |
| height | in | Number of rows. Must be greater than 0 and not exceed UINT32_MAX. |
| kind | in | Only [AXCL_MEMCPY_HOST_TO_DEVICE](reference/enum.md#AXCL_MEMCPY_HOST_TO_DEVICE) and [AXCL_MEMCPY_DEVICE_TO_HOST](reference/enum.md#AXCL_MEMCPY_DEVICE_TO_HOST) are supported. |

#### Returns

- `AXCL_SUCC`: The copy completed successfully.
- `others`: Failure.

#### Note

- This is a synchronous function and returns after the copy completes.
- [AXCL_MEMCPY_HOST_TO_HOST](reference/enum.md#AXCL_MEMCPY_HOST_TO_HOST) and [AXCL_MEMCPY_DEVICE_TO_DEVICE](reference/enum.md#AXCL_MEMCPY_DEVICE_TO_DEVICE) are not supported and return AXCL_ERR_RT_UNSUPPORT.
- The span of each side is (`height` - 1) * pitch + `width` bytes. The whole Device span must lie inside one Device memory block on the device of the current Context, for example one allocation from [axclrtMalloc](#axclrtMalloc) or [axclrtMallocCached](#axclrtMallocCached).
- The whole Host span, padding included, must be mapped, and writable for a Device-to-Host copy.
- Until the copy completes, the CPU must not read or write any part of the Host span, padding included.
- On devices that are not DMA coherent, which includes every AX8860 local device, a Device-to-Host copy into plain Host memory (for example from malloc) returns AXCL_ERR_COMM_UNSUPPORT, unless both pitches equal `width` or `height` is 1. Use memory from [axclrtMallocHost](#axclrtMallocHost) instead; it works on every device.
- Many short rows are slower than one contiguous copy of the same size. Merge contiguous rows where possible.
- `width` and `height` have no fixed upper bound other than the UINT32_MAX limit on `height`.

#### Example

The following pseudocode omits error handling. It copies 256 rows of 1000 bytes from Host rows 1024 bytes apart to Device rows 2048 bytes apart, and back to the Host.

```c
 const size_t width = 1000;
 const size_t height = 256;
 const size_t hostPitch = 1024;
 const size_t devPitch = 2048;
 void *hostSrc = NULL;
 void *hostDst = NULL;
 void *devMem = NULL;

 // Allocate Host and Device memory; each side holds height rows at its own pitch.
 axclrtMallocHost(&hostSrc, hostPitch * height);
 axclrtMallocHost(&hostDst, hostPitch * height);
 axclrtMalloc(&devMem, devPitch * height, AXCL_MEM_MALLOC_HUGE_FIRST);

 // Host -> Device: the first width bytes of each row are copied; the padding is not.
 axclrtMemcpy2d(devMem, devPitch, hostSrc, hostPitch, width, height, AXCL_MEMCPY_HOST_TO_DEVICE);

 // Device -> Host.
 axclrtMemcpy2d(hostDst, hostPitch, devMem, devPitch, width, height, AXCL_MEMCPY_DEVICE_TO_HOST);

 axclrtFree(devMem);
 axclrtFreeHost(hostDst);
 axclrtFreeHost(hostSrc);
```

#### Remark

- [axclrtMemcpy2dAsync](#axclrtMemcpy2dAsync)
- [axclrtMemcpy](#axclrtMemcpy)
- [axclrtMallocHost](#axclrtMallocHost)

<br>

<a id="axclrtMemcpy2dAsync"></a>

### axclrtMemcpy2dAsync

Asynchronously submit a 2D rectangle copy between Host and Device memory to a specified Stream.

Same rectangle, parameters and constraints as [axclrtMemcpy2d](#axclrtMemcpy2d), executed in submission order on `stream`.

#### Function

```c
AXCL_EXPORT axclError axclrtMemcpy2dAsync(void *dstPtr, size_t dpitch, const void *srcPtr, size_t spitch, size_t width, size_t height, axclrtMemcpyKind kind, axclrtStream stream);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| dstPtr | out | Destination address of the first row, interpreted according to `kind`, Host virtual address on the Host side, or Device memory address (base or interior offset) on the Device side. |
| dpitch | in | Bytes between the starts of consecutive destination rows. Must be at least `width`. |
| srcPtr | in | Source address of the first row, interpreted according to `kind`, Host virtual address on the Host side, or Device memory address (base or interior offset) on the Device side. |
| spitch | in | Bytes between the starts of consecutive source rows. Must be at least `width`. |
| width | in | Bytes copied per row. Must be greater than 0. |
| height | in | Number of rows. Must be greater than 0 and not exceed UINT32_MAX. |
| kind | in | Only [AXCL_MEMCPY_HOST_TO_DEVICE](reference/enum.md#AXCL_MEMCPY_HOST_TO_DEVICE) and [AXCL_MEMCPY_DEVICE_TO_HOST](reference/enum.md#AXCL_MEMCPY_DEVICE_TO_HOST) are supported. |
| stream | in | Stream that receives the copy operation. Must not be NULL. |

#### Returns

- `AXCL_SUCC`: The copy was submitted successfully.
- `others`: Failure.

#### Note

- This is an asynchronous function. A successful return means only that the copy was submitted, not that it completed. Errors raised while the copy executes are reported by the next [axclrtSynchronizeStream](stream_api.md#axclrtSynchronizeStream) on `stream`. For example, where [axclrtMemcpy2d](#axclrtMemcpy2d) returns AXCL_ERR_COMM_UNSUPPORT, this function still submits the copy successfully, and the synchronization returns AXCL_ERR_COMM_UNSUPPORT.
- Supported kinds and memory requirements are the same as for [axclrtMemcpy2d](#axclrtMemcpy2d), except that the Device range must belong to the device associated with `stream`.
- This function returns after submission even when the Host memory is plain memory from malloc. Both memory ranges must stay valid, and the CPU must not access the Host span, padding included, until `stream` is synchronized.
- Copies run in submission order with other tasks on `stream`.

#### Example

The following pseudocode omits error handling. It submits the copies of the [axclrtMemcpy2d](#axclrtMemcpy2d) example to a Stream and waits for both to complete.

```c
 const size_t width = 1000;
 const size_t height = 256;
 const size_t hostPitch = 1024;
 const size_t devPitch = 2048;
 void *hostSrc = NULL;
 void *hostDst = NULL;
 void *devMem = NULL;
 axclrtStream stream = NULL;

 axclrtCreateStream(&stream);
 axclrtMallocHost(&hostSrc, hostPitch * height);
 axclrtMallocHost(&hostDst, hostPitch * height);
 axclrtMalloc(&devMem, devPitch * height, AXCL_MEM_MALLOC_HUGE_FIRST);

 // Both copies run in order on the Stream.
 axclrtMemcpy2dAsync(devMem, devPitch, hostSrc, hostPitch, width, height, AXCL_MEMCPY_HOST_TO_DEVICE, stream);
 axclrtMemcpy2dAsync(hostDst, hostPitch, devMem, devPitch, width, height, AXCL_MEMCPY_DEVICE_TO_HOST, stream);

 // Do not access hostSrc or hostDst, padding included, until the synchronization returns.
 axclrtSynchronizeStream(stream);

 axclrtFree(devMem);
 axclrtFreeHost(hostDst);
 axclrtFreeHost(hostSrc);
 axclrtDestroyStream(stream);
```

#### Remark

- [axclrtMemcpy2d](#axclrtMemcpy2d)
- [axclrtSynchronizeStream](stream_api.md#axclrtSynchronizeStream)

<br>

<a id="axclrtMemcpyAsync"></a>

### axclrtMemcpyAsync

Asynchronously submit a Host or Device memory copy to a specified Stream.

#### Function

```c
AXCL_EXPORT axclError axclrtMemcpyAsync(void *dstPtr, const void *srcPtr, size_t count, axclrtMemcpyKind kind, axclrtStream stream);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| dstPtr | in | Destination address interpreted according to `kind`, Host virtual address on the Host side, or Device memory address (base or interior offset) on the Device side. |
| srcPtr | in | Source address interpreted according to `kind`, Host virtual address on the Host side, or Device memory address (base or interior offset) on the Device side. |
| count | in | Number of bytes to copy. Must be greater than 0. |
| kind | in | Copy direction and address types. [AXCL_MEMCPY_DEVICE_TO_DEVICE](reference/enum.md#AXCL_MEMCPY_DEVICE_TO_DEVICE) is supported within the same device and between different devices. |
| stream | in | Stream that receives the copy operation. Must not be NULL. |

#### Returns

- `AXCL_SUCC`: The copy was submitted successfully.
- `others`: Failure.

#### Note

- This is an asynchronous function. A successful return means only that the copy was submitted, not that it completed. Synchronize `stream` before using the destination or releasing either memory range, for example by calling [axclrtSynchronizeStream](stream_api.md#axclrtSynchronizeStream).
- A successful return means the request was sent to the Device, not that the Device has accepted it. Errors raised when the Device accepts or executes the copy are reported by the next [axclrtSynchronizeStream](stream_api.md#axclrtSynchronizeStream) on `stream`.
- This function supports Host-to-Host, Host-to-Device, Device-to-Host, and Device-to-Device copies, both within the same device and between different devices.
- Copies run in submission order with other tasks on `stream`, including Host-to-Host copies.
- Any Device memory must belong to the device associated with `stream`, except for a Device-to-Device copy between different devices: the device associated with `stream` must then own either the source or the destination, and peer access from that device to the other device must have been enabled with [axclrtDeviceEnablePeerAccess](device_api.md#axclrtDeviceEnablePeerAccess). All source and destination ranges must remain valid until the copy completes.
- A Device-to-Device copy between different devices is supported only when both devices are on the same card. A copy between devices on different cards fails, even if peer access has been enabled.
- A large copy between the Device and Host memory not allocated by [axclrtMallocHost](#axclrtMallocHost) is transferred in parts, so that only a bounded amount of Host memory is pinned at a time. Pass the full length in one call. If the copy fails, the content of the destination range is unspecified.

#### Example

For a complete H2D asynchronous copy, asynchronous inference, D2H asynchronous copy, and Stream synchronization flow, see [Asynchronous Copy](../arch/memory.md#memory-asynchronous-copy).

#### Remark

- [axclrtMemcpy](#axclrtMemcpy)
- [axclrtSynchronizeStream](stream_api.md#axclrtSynchronizeStream)

<br>

<a id="axclrtMemcpyBatch"></a>

### axclrtMemcpyBatch

Copy many independent memory segments between Host and Device in one call.

Segment `i` copies `sizes`[i] bytes from `srcs`[i] to `dsts`[i]. `dsts`, `srcs` and `sizes` are three parallel arrays of `numBatches` entries. Where a segment's memory lives is declared by `attrs`, where entry `k` applies to segments `attrsIndexes`[k] through `attrsIndexes`[k+1] - 1, and the last entry applies through `numBatches` - 1. For example, with `numBatches` = 8, `attrsIndexes` = {0, 3} and `numAttrs` = 2, `attrs`[0] applies to segments 0-2 and `attrs`[1] to segments 3-7.

#### Function

```c
AXCL_EXPORT axclError axclrtMemcpyBatch(void **dsts, void **srcs, size_t *sizes, size_t numBatches, axclrtMemcpyBatchAttr *attrs, size_t *attrsIndexes, size_t numAttrs);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| dsts | out | Array of `numBatches` destination addresses, interpreted per segment according to `attrs` (Host virtual address on the Host side, or Device memory address (base or interior offset) on the Device side). |
| srcs | in | Array of `numBatches` source addresses, interpreted per segment according to `attrs` (Host virtual address on the Host side, or Device memory address (base or interior offset) on the Device side). |
| sizes | in | Array of `numBatches` byte counts. A count of 0 skips that segment entirely. |
| numBatches | in | Number of segments. Must be between 1 and 256. |
| attrs | in | Array of `numAttrs` location declarations. |
| attrsIndexes | in | Array of `numAttrs` segment indexes into the unmodified arrays above. `attrsIndexes`[0] must be 0, the values must increase strictly, and the last must be below `numBatches`. |
| numAttrs | in | Number of entries in `attrs` and `attrsIndexes`. Must be between 1 and `numBatches`. |

#### Returns

- `AXCL_SUCC`: Every segment was copied successfully.
- `AXCL_ERR_RT_UNSUPPORT`: A segment copies Host to Host or Device to Device.
- `others`: Failure.

#### Note

- The whole batch must move in one direction, Host to Device or Device to Host, and the Device side of every segment must belong to the device of the calling thread's current Context. A declared location must match what the pointer really is: [AXCL_MEM_LOCATION_TYPE_HOST](reference/enum.md#AXCL_MEM_LOCATION_TYPE_HOST) for memory from [axclrtMallocHost](#axclrtMallocHost), [AXCL_MEM_LOCATION_TYPE_UNREGISTERED](reference/enum.md#AXCL_MEM_LOCATION_TYPE_UNREGISTERED) for ordinary memory such as malloc, and [AXCL_MEM_LOCATION_TYPE_DEVICE](reference/enum.md#AXCL_MEM_LOCATION_TYPE_DEVICE) for memory from [axclrtMalloc](#axclrtMalloc) or [axclrtMallocCached](#axclrtMallocCached). The three are not interchangeable. `id` is only meaningful for a Device location, where it is the virtual device ID.
- Host to Host and Device to Device are not supported in this release.
- Segments are independent and may execute concurrently in any order. No two destination ranges may overlap, and no destination range may overlap any source range; the result is undefined if they do. The runtime does not check this, because checking every pair would cost O(n^2).
- Each Device range must lie entirely within one allocation from [axclrtMalloc](#axclrtMalloc) or [axclrtMallocCached](#axclrtMallocCached).
- Once `sizes` is known to be non-NULL and `numBatches` to be in range, a `sizes` whose every entry is 0 returns AXCL_SUCC without inspecting any other argument.
- `dsts`, `srcs`, `sizes`, `attrs` and `attrsIndexes` may be released as soon as this function returns.
- When several arguments are wrong, the error code reported is for the first problem found, and the index of the offending segment is not reported.

#### Warning

- On failure, the content of both the source and the destination memory is undefined. A batch can stop partway: an unreported number of leading segments may already have run while the rest never started. Retry or abandon the batch as a whole, and do not assume that any prefix took effect. This also applies to AXCL_ERR_COMM_TIMEOUT, which here does NOT mean that nothing was transferred.

#### Remark

- [axclrtMemcpyBatchAsync](#axclrtMemcpyBatchAsync)
- [axclrtMemcpy](#axclrtMemcpy)
- [axclrtPointerGetAttributes](#axclrtPointerGetAttributes)

<br>

<a id="axclrtMemcpyBatchAsync"></a>

### axclrtMemcpyBatchAsync

Asynchronously submit a batch of independent memory copies to a specified Stream.

Same segments, parameters and constraints as [axclrtMemcpyBatch](#axclrtMemcpyBatch), executed in submission order on `stream`.

#### Function

```c
AXCL_EXPORT axclError axclrtMemcpyBatchAsync(void **dsts, void **srcs, size_t *sizes, size_t numBatches, axclrtMemcpyBatchAttr *attrs, size_t *attrsIndexes, size_t numAttrs, axclrtStream stream);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| dsts | out | Array of `numBatches` destination addresses, interpreted per segment according to `attrs` (Host virtual address on the Host side, or Device memory address (base or interior offset) on the Device side). |
| srcs | in | Array of `numBatches` source addresses, interpreted per segment according to `attrs` (Host virtual address on the Host side, or Device memory address (base or interior offset) on the Device side). |
| sizes | in | Array of `numBatches` byte counts. A count of 0 skips that segment entirely. |
| numBatches | in | Number of segments. Must be between 1 and 256. |
| attrs | in | Array of `numAttrs` location declarations. |
| attrsIndexes | in | Array of `numAttrs` segment indexes into the unmodified arrays above. |
| numAttrs | in | Number of entries in `attrs` and `attrsIndexes`. Must be between 1 and `numBatches`. |
| stream | in | Stream that receives the batch. Must not be NULL unless every entry of `sizes` is 0. |

#### Returns

- `AXCL_SUCC`: The batch was submitted successfully.
- `AXCL_ERR_RT_UNSUPPORT`: A segment copies Host to Host or Device to Device.
- `others`: Failure.

#### Note

- This is an asynchronous function. A successful return means only that the batch was submitted, not that it completed. Errors raised while it executes are reported by the next [axclrtSynchronizeStream](stream_api.md#axclrtSynchronizeStream) on `stream`.
- The Device side of every segment must belong to the device associated with `stream`, not to the calling thread's current Context.
- Once `sizes` is known to be non-NULL and `numBatches` to be in range, a `sizes` whose every entry is 0 returns AXCL_SUCC without inspecting any other argument, `stream` included, so a NULL `stream` is accepted in that case alone.
- The five argument arrays may be released as soon as this function returns, but both memory ranges of every segment must stay valid, and the CPU must not access the Host side, until `stream` is synchronized.
- Batches run in submission order with other tasks on `stream`.

#### Warning

- The partial-execution warning of [axclrtMemcpyBatch](#axclrtMemcpyBatch) applies to the error reported by the synchronization.
- A FAILED return does not mean the batch was not submitted: the request may already have reached the Device, and the copy may still run. Both memory ranges of every segment must stay valid, and the CPU must leave the Host side alone, until `stream` is synchronized exactly as after a successful return.

#### Remark

- [axclrtMemcpyBatch](#axclrtMemcpyBatch)
- [axclrtSynchronizeStream](stream_api.md#axclrtSynchronizeStream)

<br>

<a id="axclrtMemset"></a>

### axclrtMemset

Synchronously set bytes in Device memory to a value.

#### Function

```c
AXCL_EXPORT axclError axclrtMemset(void *devPtr, uint8_t value, size_t count);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| devPtr | in | Starting Device memory address to write (base or interior offset). |
| value | in | Byte value to write. |
| count | in | Number of bytes to set. It must be at least 1 and the range must lie within one allocated Device memory block. |

#### Returns

- `AXCL_SUCC`: The Device memory was set successfully.
- `others`: Failure.

#### Note

- This function supports Device memory only and returns after the operation completes.
- The calling thread must set a Context for the device that owns the memory as its current Context.

#### Remark

- [axclrtMemsetAsync](#axclrtMemsetAsync)

<br>

<a id="axclrtMemsetAsync"></a>

### axclrtMemsetAsync

Asynchronously submit a Device memory set operation to a specified Stream.

#### Function

```c
AXCL_EXPORT axclError axclrtMemsetAsync(void *devPtr, uint8_t value, size_t count, axclrtStream stream);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| devPtr | in | Starting Device memory address to write (base or interior offset). |
| value | in | Byte value to write. |
| count | in | Number of bytes to set. It must be at least 1 and the range must lie within one allocated Device memory block. |
| stream | in | Stream that receives the operation. |

#### Returns

- `AXCL_SUCC`: The operation was submitted successfully.
- `others`: Failure.

#### Note

- This is an asynchronous function. A successful return does not mean that the memory has already been updated. Synchronize `stream` before reading or freeing the memory.
- A successful return means the request was sent to the Device, not that the Device has accepted it. Errors raised when the Device accepts or executes the operation are reported by the next [axclrtSynchronizeStream](stream_api.md#axclrtSynchronizeStream) on `stream`.
- `devPtr` must belong to the device associated with `stream` and must remain valid until the operation completes.

#### Remark

- [axclrtMemset](#axclrtMemset)
- [axclrtSynchronizeStream](stream_api.md#axclrtSynchronizeStream)

<br>

<a id="axclrtPointerGetAttributes"></a>

### axclrtPointerGetAttributes

Get memory allocation attributes.

#### Function

```c
AXCL_EXPORT axclError axclrtPointerGetAttributes(const void *ptr, axclrtPtrAttributes *attributes);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| ptr | in | Address to query (Host virtual address, or base or interior address of Device memory). Must not be NULL. |
| attributes | out | Receives the pointer attributes. Must not be NULL. |

#### Returns

- `AXCL_SUCC`: The attributes were returned successfully.
- `others`: Failure.

#### Note

- The runtime tracks allocations created in the current process by [axclrtMalloc](#axclrtMalloc), [axclrtMallocCached](#axclrtMallocCached), and [axclrtMallocHost](#axclrtMallocHost), as well as Device memory addresses created by [axclrtMemMapDevAddr](#axclrtMemMapDevAddr) and [axclrtIpcMemImportByKey](#axclrtIpcMemImportByKey).
- For a tracked allocation, this function returns whether the memory is located on the Host or a Device. The location ID is the virtual device ID of the device that owns the Device memory, or -1 for Host memory. Memory allocated by [axclrtMallocCached](#axclrtMallocCached), or imported via [axclrtIpcMemImportByKey](#axclrtIpcMemImportByKey) from such memory, also has the [AXCL_POINTER_ATTRIBUTE_FLAG_CACHED](reference/enum.md#AXCL_POINTER_ATTRIBUTE_FLAG_CACHED) flag.
- If `ptr` is not within a tracked allocation, this function still returns [AXCL_SUCC](reference/enum.md#AXCL_SUCC) with location type [AXCL_MEM_LOCATION_TYPE_UNREGISTERED](reference/enum.md#AXCL_MEM_LOCATION_TYPE_UNREGISTERED), location ID -1, and flags set to 0.
