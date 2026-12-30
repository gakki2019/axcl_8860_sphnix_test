# AXSHMEM

## Index

- [axShmemAbort](#axShmemAbort): Close admission and quarantine the PE without waiting for the other ranks.
- [axShmemAlign](#axShmemAlign): Collective symmetric memory allocation with explicit power-of-two alignment.
- [axShmemBarrierAll](#axShmemBarrierAll): Wait on the Host for prior local RMA and for all PEs to reach the same hardware barrier.
- [axShmemBarrierAllOnStream](#axShmemBarrierAllOnStream): Enqueue PE-wide completion of prior RMA and the world hardware barrier.
- [axShmemCalloc](#axShmemCalloc): Collective zero-initialized symmetric memory allocation.
- [axShmemFence](#axShmemFence): Order prior operations from this PE that target the specified PE.
- [axShmemFenceOnStream](#axShmemFenceOnStream): Enqueue the stream-ordered form of [axShmemFence](#axShmemFence).
- [axShmemFinalize](#axShmemFinalize): Collectively drain SHMEM operations, unmap the peers, and destroy the symmetric heaps.
- [axShmemFree](#axShmemFree): Collective symmetric memory deallocation.
- [axShmemGet](#axShmemGet): Copy a target PE's symmetric data into local device memory.
- [axShmemGet2D](#axShmemGet2D): Copy a target PE's symmetric rectangle into strided local device memory.
- [axShmemGet2DOnStream](#axShmemGet2DOnStream): Enqueue the stream-ordered form of [axShmemGet2D](#axShmemGet2D).
- [axShmemGetAsyncError](#axShmemGetAsyncError): Read and consume the pending asynchronous error for the current PE.
- [axShmemGetDevice](#axShmemGetDevice): Query the logical device ID bound to the current PE.
- [axShmemGetErrorString](#axShmemGetErrorString): Return a human-readable description string for an AXSHMEM (or any AXCL) error code.
- [axShmemGetHeapInfo](#axShmemGetHeapInfo): Query a usage snapshot of the domain's symmetric memory heap and signal heap.
- [axShmemGetOnStream](#axShmemGetOnStream): Enqueue the stream-ordered form of [axShmemGet](#axShmemGet).
- [axShmemGetPartnerPe](#axShmemGetPartnerPe): Query a single-hop C2C neighbor PE in the PREV or NEXT direction.
- [axShmemGetUniqueId](#axShmemGetUniqueId): Generate a 128-byte bootstrap UniqueId on PE 0 for out-of-band distribution.
- [axShmemGetVersion](#axShmemGetVersion): Return the AXSHMEM runtime library build version.
- [axShmemInitWithAttr](#axShmemInitWithAttr): Collectively create and connect one PE using the caller's bound device and Context.
- [axShmemMalloc](#axShmemMalloc): Collective symmetric memory allocation from the domain's symmetric DDR heap.
- [axShmemMyPe](#axShmemMyPe): Query the current PE rank.
- [axShmemNPes](#axShmemNPes): Query the total number of PEs in the domain.
- [axShmemPeAccessible](#axShmemPeAccessible): Query whether `pe` is reachable over C2C (single-hop or hardware multi-hop) and mapped.
- [axShmemPeerAlive](#axShmemPeerAlive): Query whether target `pe` is alive according to Host control-plane liveness checks.
- [axShmemPtr](#axShmemPtr): Translate a symmetric `devPtr` for target `pe` into C2C window physical address metadata.
- [axShmemPut](#axShmemPut): Copy local device data into a target PE's symmetric allocation.
- [axShmemPut2D](#axShmemPut2D): Copy a strided device rectangle into a target PE's symmetric allocation.
- [axShmemPut2DOnStream](#axShmemPut2DOnStream): Enqueue the stream-ordered form of [axShmemPut2D](#axShmemPut2D).
- [axShmemPutBatch](#axShmemPutBatch): Execute a batch of one-sided Put or PutSignal operations.
- [axShmemPutBatchOnStream](#axShmemPutBatchOnStream): Enqueue the stream-ordered form of [axShmemPutBatch](#axShmemPutBatch).
- [axShmemPutOnStream](#axShmemPutOnStream): Enqueue the stream-ordered form of [axShmemPut](#axShmemPut).
- [axShmemPutSignal](#axShmemPutSignal): Copy local data and update a signal on the target PE.
- [axShmemPutSignalOnStream](#axShmemPutSignalOnStream): Enqueue the stream-ordered form of [axShmemPutSignal](#axShmemPutSignal).
- [axShmemQueryDeviceCaps](#axShmemQueryDeviceCaps): Query per-device SHMEM hardware capabilities before creating a symmetric heap.
- [axShmemQuiet](#axShmemQuiet): Wait on the Host for all prior RMA and signal updates issued by this PE across its streams.
- [axShmemQuietOnStream](#axShmemQuietOnStream): Enqueue completion of prior SHMEM work on the specified stream.
- [axShmemSetAttrUniqueIdArgs](#axShmemSetAttrUniqueIdArgs): Initialize an attribute structure with a rank, world size, and UniqueId.
- [axShmemSignalAlloc](#axShmemSignalAlloc): Collective allocation of a contiguous group of 16-bit NeuLink hardware signal slots.
- [axShmemSignalClearLocal](#axShmemSignalClearLocal): Host control-plane reset (to 0) of local hardware signal slots.
- [axShmemSignalFree](#axShmemSignalFree): Collective deallocation of a hardware signal group.
- [axShmemSignalInitLocal](#axShmemSignalInitLocal): Host control-plane write of local hardware signal slots (initialization / diagnostics).
- [axShmemSignalPtr](#axShmemSignalPtr): Translate a symmetric hardware signal slot for target `pe` into C2C window PA and slot metadata.
- [axShmemSignalReadLocal](#axShmemSignalReadLocal): Host control-plane read-back of local hardware signal slots (diagnostics).
- [axShmemSignalUpdate](#axShmemSignalUpdate): Update a hardware signal on the target PE.
- [axShmemSignalUpdateOnStream](#axShmemSignalUpdateOnStream): Enqueue the stream-ordered form of [axShmemSignalUpdate](#axShmemSignalUpdate).
- [axShmemSignalWait](#axShmemSignalWait): Wait for a local hardware signal to reach a threshold.
- [axShmemSignalWaitBatch](#axShmemSignalWaitBatch): Wait for a batch of local hardware signal conditions.
- [axShmemSignalWaitBatchOnStream](#axShmemSignalWaitBatchOnStream): Enqueue the stream-ordered form of [axShmemSignalWaitBatch](#axShmemSignalWaitBatch).
- [axShmemSignalWaitOnStream](#axShmemSignalWaitOnStream): Enqueue the stream-ordered form of [axShmemSignalWait](#axShmemSignalWait).
- [axShmemSignalWaitTimeout](#axShmemSignalWaitTimeout): Wait for a local hardware signal with a device-side deadline.
- [axShmemSignalWaitTimeoutOnStream](#axShmemSignalWaitTimeoutOnStream): Enqueue the stream-ordered form of [axShmemSignalWaitTimeout](#axShmemSignalWaitTimeout).

<br>

## API

<a id="axShmemAbort"></a>

### axShmemAbort

Close admission and quarantine the PE without waiting for the other ranks.

Resources are retained for device recovery. The domain cannot accept further work.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemAbort(void);
```

#### Parameters

N/A

#### Returns

N/A

<br>

<a id="axShmemAlign"></a>

### axShmemAlign

Collective symmetric memory allocation with explicit power-of-two alignment.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemAlign(void **symPtr, size_t alignment, size_t size);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| symPtr | out | Receives a Device memory base address (`devPtr`). Set to NULL on failure. |
| alignment | in | Power-of-two alignment in bytes, from 32 through 2^31 inclusive. Applies to both the returned Device memory address and the device physical address. |
| size | in | Allocation size in bytes. A zero size succeeds with a NULL output. |

#### Returns

- `AXCL_SUCC`: The aligned symmetric memory block was allocated.
- `others`: Failure.

#### Note

Collective across all PEs with matching `alignment` and `size`. For a nonzero allocation, one common heap offset must align every PE's Device memory base address (`devPtr`) and device PA. Runtime uses first-fit Device memory address placement, so earlier Runtime allocations can affect support for alignments above 128 bytes. If the base addresses have incompatible residues, all PEs return [AXCL_ERR_SHMEM_UNSUPPORT](reference/error.md#AXCL_ERR_SHMEM_UNSUPPORT) with a NULL output before allocating a block. The domain remains usable. See [axShmemMalloc](#axShmemMalloc).

<br>

<a id="axShmemBarrierAll"></a>

### axShmemBarrierAll

Wait on the Host for prior local RMA and for all PEs to reach the same hardware barrier.

Requires the hardware signal heap.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemBarrierAll(void);
```

#### Parameters

N/A

#### Returns

N/A

<br>

<a id="axShmemBarrierAllOnStream"></a>

### axShmemBarrierAllOnStream

Enqueue PE-wide completion of prior RMA and the world hardware barrier.

Every PE must participate in the same barrier round. Requires the hardware signal heap.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemBarrierAllOnStream(axclrtStream stream);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| stream | in | Stream from the initialization Context. NULL selects its default stream. |

#### Returns

N/A

<br>

<a id="axShmemCalloc"></a>

### axShmemCalloc

Collective zero-initialized symmetric memory allocation.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemCalloc(void **symPtr, size_t count, size_t elemSize);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| symPtr | out | Receives a Device memory base address (`devPtr`) aligned to 128 bytes. Set to NULL on failure. |
| count | in | Number of elements. |
| elemSize | in | Size of each element in bytes. |

#### Returns

- `AXCL_SUCC`: The symmetric memory block was allocated and zero-initialized.
- `others`: Failure.

#### Note

All PEs must pass the same `count` and `elemSize`. A zero factor yields a successful NULL output. Multiplication overflow returns [AXCL_ERR_SHMEM_OUT_OF_BOUNDS](reference/error.md#AXCL_ERR_SHMEM_OUT_OF_BOUNDS). The collective completes after every rank has zeroed its allocation. See [axShmemMalloc](#axShmemMalloc).

<br>

<a id="axShmemFence"></a>

### axShmemFence

Order prior operations from this PE that target the specified PE.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemFence(int32_t pe);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| pe | in | Target PE rank in `[0, nPes - 1]`. |

#### Returns

- `AXCL_SUCC`: The operation completed.
- `others`: Submission or Worker execution failed.

#### Note

Includes prior producers on other streams that target that PE.

<br>

<a id="axShmemFenceOnStream"></a>

### axShmemFenceOnStream

Enqueue the stream-ordered form of [axShmemFence](#axShmemFence).

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemFenceOnStream(int32_t pe, axclrtStream stream);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| stream | in | Stream from the initialization Context. NULL selects its default stream. |

#### Returns

N/A

<br>

<a id="axShmemFinalize"></a>

### axShmemFinalize

Collectively drain SHMEM operations, unmap the peers, and destroy the symmetric heaps.

Each PE participates once. The library releases any remaining symmetric allocations and signal groups during teardown. If completion or teardown cannot be confirmed, the domain is quarantined and the uncertain resources are retained. The drain deadline is controlled by `AXSHMEM_FINALIZE_TIMEOUT_MS`.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemFinalize(void);
```

#### Parameters

N/A

#### Returns

N/A

<br>

<a id="axShmemFree"></a>

### axShmemFree

Collective symmetric memory deallocation.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemFree(void *symPtr);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| symPtr | in | Base symmetric `devPtr` returned by [axShmemMalloc](#axShmemMalloc), [axShmemCalloc](#axShmemCalloc), or [axShmemAlign](#axShmemAlign). A NULL pointer succeeds without a collective. |

#### Returns

- `AXCL_SUCC`: The symmetric memory block was freed.
- `others`: Failure.

#### Note

The library drains prior SHMEM work and verifies the allocation generation on all PEs before reclaiming storage. All PEs must free the same live generation. Stop submitting operations that use the allocation before entering this collective. The signal heap may be disabled.

<br>

<a id="axShmemGet"></a>

### axShmemGet

Copy a target PE's symmetric data into local device memory.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemGet(void *localDst, const void *remoteSrc, size_t nbytes, int32_t pe);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| localDst | in | Local device `devPtr` (symmetric or ordinary [axclrtMalloc](memory_api.md#axclrtMalloc) / [axclrtMallocCached](memory_api.md#axclrtMallocCached) buffer). |
| remoteSrc | in | This PE's symmetric `devPtr` identifying the source offset on `pe`. |
| nbytes | in | Number of bytes to transfer. |
| pe | in | Target PE rank in `[0, nPes - 1]` (may equal `myPe`). |

#### Returns

- `AXCL_SUCC`: The operation completed.
- `others`: Submission or Worker execution failed.

#### Note

The destination is ready on success.

<br>

<a id="axShmemGet2D"></a>

### axShmemGet2D

Copy a target PE's symmetric rectangle into strided local device memory.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemGet2D(void *localDst, size_t dstPitch, const void *remoteSrc, size_t srcPitch, size_t widthBytes, size_t height, int32_t pe);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| localDst | in | Local device `devPtr` for the destination origin. |
| dstPitch | in | Destination row stride in bytes (`>= widthBytes`). |
| remoteSrc | in | This PE's symmetric `devPtr` for the remote source origin. |
| srcPitch | in | Source row stride in bytes (`>= widthBytes`). |
| widthBytes | in | Valid bytes transferred per row. A zero-area transfer validates supplied endpoints and submits no task. |
| height | in | Number of rows (`0` returns immediately as a no-op). |
| pe | in | Target PE rank in `[0, nPes - 1]`. |

#### Returns

- `AXCL_SUCC`: The operation completed.
- `others`: Submission or Worker execution failed.

#### Note

The destination is ready on success. The complete strided spans must fit their allocations.

<br>

<a id="axShmemGet2DOnStream"></a>

### axShmemGet2DOnStream

Enqueue the stream-ordered form of [axShmemGet2D](#axShmemGet2D).

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemGet2DOnStream(void *localDst, size_t dstPitch, const void *remoteSrc, size_t srcPitch, size_t widthBytes, size_t height, int32_t pe, axclrtStream stream);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| stream | in | Stream from the initialization Context. NULL selects its default stream. |

#### Returns

N/A

<br>

<a id="axShmemGetAsyncError"></a>

### axShmemGetAsyncError

Read and consume the pending asynchronous error for the current PE.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemGetAsyncError(axclError *err);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| err | out | Receives [AXCL_SUCC](reference/enum.md#AXCL_SUCC) if no error is pending, or the pending error code (such as [AXCL_ERR_SHMEM_TIMEOUT](reference/error.md#AXCL_ERR_SHMEM_TIMEOUT) or [AXCL_ERR_SHMEM_PEER_DEAD](reference/error.md#AXCL_ERR_SHMEM_PEER_DEAD)). |

#### Returns

- `AXCL_SUCC`: The asynchronous error status was queried (check `*err` for the error).
- `others`: Failure.

#### Note

Mirrors [axCclCommGetAsyncError](axccl_api.md#axCclCommGetAsyncError). Checks Host liveness, process-latched failure, per-PE submission error, and Device Worker sticky execution error in order. For a Runtime error that prevents dispatch to the SHMEM handler, check the originating stream with [axclrtSynchronizeStream](stream_api.md#axclrtSynchronizeStream). An acknowledged blocking execution error is returned directly by the operation. Reading a Worker sticky execution error through this API or a drain closes admission. A Host liveness probe timeout is returned directly and leaves the rendezvous active.

<br>

<a id="axShmemGetDevice"></a>

### axShmemGetDevice

Query the logical device ID bound to the current PE.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemGetDevice(int32_t *deviceId);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| deviceId | out | Receives the logical device ID captured at initialization. |

#### Returns

- `AXCL_SUCC`: The logical device ID was returned.
- `others`: Failure.

<br>

<a id="axShmemGetErrorString"></a>

### axShmemGetErrorString

Return a human-readable description string for an AXSHMEM (or any AXCL) error code.

#### Function

```c
AX_SHMEM_EXPORT const char* axShmemGetErrorString(axclError error);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| error | in | Error code returned by an AXSHMEM or AXCL API (Host or Device encoded). |

#### Returns

- Pointer to a statically allocated null-terminated description string.

#### Note

May be called before [axShmemInitWithAttr](#axShmemInitWithAttr). Non-SHMEM error codes are delegated to [axclrtGetErrorString](other_api.md#axclrtGetErrorString).

<br>

<a id="axShmemGetHeapInfo"></a>

### axShmemGetHeapInfo

Query a usage snapshot of the domain's symmetric memory heap and signal heap.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemGetHeapInfo(axShmemHeapInfo *info);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| info | out | Receives the heap usage snapshot. Must not be NULL. |

#### Note

`memHeapFreeBytes` accounts for requested payloads. The allocator rounds driver blocks to 32 bytes and may reserve extra space for alignment. Fragmentation and the limit of 256 live memory allocations per PE can also prevent an allocation that fits this budget.

#### Returns

- `AXCL_SUCC`: The heap usage snapshot was returned.
- `others`: Failure.

<br>

<a id="axShmemGetOnStream"></a>

### axShmemGetOnStream

Enqueue the stream-ordered form of [axShmemGet](#axShmemGet).

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemGetOnStream(void *localDst, const void *remoteSrc, size_t nbytes, int32_t pe, axclrtStream stream);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| stream | in | Stream from the initialization Context. NULL selects its default stream. |

#### Returns

N/A

<br>

<a id="axShmemGetPartnerPe"></a>

### axShmemGetPartnerPe

Query a single-hop C2C neighbor PE in the PREV or NEXT direction.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemGetPartnerPe(int32_t direction, int32_t *partnerPe);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| direction | in | `0` for PREV, `1` for NEXT. |
| partnerPe | out | Receives the neighbor PE rank, or `-1` if no single-hop neighbor exists. |

#### Returns

- `AXCL_SUCC`: The neighbor query completed.
- `others`: Failure.

<br>

<a id="axShmemGetUniqueId"></a>

### axShmemGetUniqueId

Generate a 128-byte bootstrap UniqueId on PE 0 for out-of-band distribution.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemGetUniqueId(axShmemUniqueId *uniqueId);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| uniqueId | out | Receives the opaque bootstrap blob. Must not be NULL. |

#### Returns

- `AXCL_SUCC`: The UniqueId was generated.
- `others`: Failure.

#### Note

Each call generates a fresh domain identity (group ID, memory heap UID, signal heap UID, epoch, and CRC32). All PEs in one domain must use the exact bytes from the same call.

<br>

<a id="axShmemGetVersion"></a>

### axShmemGetVersion

Return the AXSHMEM runtime library build version.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemGetVersion(int32_t *major, int32_t *minor, int32_t *patch);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| major | out | Optional pointer receiving the major version (skipped if NULL). |
| minor | out | Optional pointer receiving the minor version (skipped if NULL). |
| patch | out | Optional pointer receiving the patch version (skipped if NULL). |

#### Returns

- `AXCL_SUCC`: The version numbers were written to all non-NULL outputs.
- `others`: Failure.

#### Note

May be called before [axShmemInitWithAttr](#axShmemInitWithAttr).

<br>

<a id="axShmemInitWithAttr"></a>

### axShmemInitWithAttr

Collectively create and connect one PE using the caller's bound device and Context.

Every PE must call this function with the same UniqueId. It returns successfully only after every rank has created its heaps and verified its C2C peer mappings. Start a separate process for each rank. A second initialization in the same process returns [AXCL_ERR_SHMEM_INVALID_STATE](reference/error.md#AXCL_ERR_SHMEM_INVALID_STATE) until a clean teardown releases the PE. Keep the initialization Context and device active until [axShmemFinalize](#axShmemFinalize) or [axShmemAbort](#axShmemAbort) returns.

A nonzero `symmetricHeapSize` takes precedence over `AXSHMEM_SYMMETRIC_SIZE` (decimal bytes). The default is 256 MiB. The effective size must be a multiple of 4 KiB and below 4 GiB. A zero signal count selects 64 user slots when the signal heap is enabled.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemInitWithAttr(const axShmemInitAttr *attr);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| attr | in | Attributes initialized by [axShmemSetAttrUniqueIdArgs](#axShmemSetAttrUniqueIdArgs), with optional overrides. |

#### Returns

N/A

<br>

<a id="axShmemMalloc"></a>

### axShmemMalloc

Collective symmetric memory allocation from the domain's symmetric DDR heap.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemMalloc(void **symPtr, size_t size);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| symPtr | out | Receives a Device memory base address (`devPtr`) aligned to 128 bytes. Set to NULL on failure or for a zero-size request. |
| size | in | Allocation size in bytes. |

#### Returns

- `AXCL_SUCC`: The symmetric memory block was allocated.
- `others`: Failure.

#### Note

All PEs must call memory and signal allocation and free operations in the same order with matching parameters. Successful nonzero allocations return after all PEs have completed prior SHMEM work and agreed on the allocation. A zero-size request succeeds locally and sets the output to NULL.

The returned `devPtr` can be passed to AXSHMEM RMA APIs, `axclrtMemcpy`, and `axclrtEngine*`, and supports pointer arithmetic (`(uint8_t *)symPtr + offset`) within the allocation. It must be freed with [axShmemFree](#axShmemFree), not [axclrtFree](memory_api.md#axclrtFree).

<br>

<a id="axShmemMyPe"></a>

### axShmemMyPe

Query the current PE rank.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemMyPe(int32_t *pe);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| pe | out | Receives the current PE rank in `[0, nPes - 1]`. |

#### Returns

- `AXCL_SUCC`: The PE rank was returned.
- `others`: Failure.

<br>

<a id="axShmemNPes"></a>

### axShmemNPes

Query the total number of PEs in the domain.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemNPes(int32_t *nPes);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| nPes | out | Receives the total PE count of the domain. |

#### Returns

- `AXCL_SUCC`: The domain PE count was returned.
- `others`: Failure.

<br>

<a id="axShmemPeAccessible"></a>

### axShmemPeAccessible

Query whether `pe` is reachable over C2C (single-hop or hardware multi-hop) and mapped.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemPeAccessible(int32_t pe, int32_t *accessible);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| pe | in | Target PE rank in `[0, nPes - 1]`. |
| accessible | out | Receives `1` if `pe` is local or C2C-mapped, otherwise `0`. |

#### Returns

- `AXCL_SUCC`: Reachability was queried successfully.
- `others`: Failure.

<br>

<a id="axShmemPeerAlive"></a>

### axShmemPeerAlive

Query whether target `pe` is alive according to Host control-plane liveness checks.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemPeerAlive(int32_t pe, int32_t *alive);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| pe | in | Target PE rank in `[0, nPes - 1]`. |
| alive | out | Receives `1` if alive, or `0` if the domain is not ready, quarantined, failed, or peer liveness failed. |

#### Returns

- `AXCL_SUCC`: Liveness was queried successfully.
- `others`: Failure.

<br>

<a id="axShmemPtr"></a>

### axShmemPtr

Translate a symmetric `devPtr` for target `pe` into C2C window physical address metadata.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemPtr(const void *symPtr, int32_t pe, axShmemPeerAddrInfo *info);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| symPtr | in | Local symmetric `devPtr` (base or interior offset address). |
| pe | in | Target PE rank in `[0, nPes - 1]`. |
| info | out | Receives the peer physical / window address descriptor. Must not be NULL. |

#### Returns

- `AXCL_SUCC`: Address metadata was returned.
- `others`: Failure.

#### Note

These physical addresses are for device-side interop (including compiled NPU mcode). Use `localWindowPa` when `flags & AX_SHMEM_PEER_ADDR_FLAG_DIRECT_ACCESS` is set. When `flags & AX_SHMEM_PEER_ADDR_FLAG_DYNAMIC_WINDOW` is also set, `localWindowPa` refers to a dynamic DDR C2C window alias that remains valid while no concurrent domain or library remaps that hardware window. `remotePa` and `maxAccessSize` remain valid.

<br>

<a id="axShmemPut"></a>

### axShmemPut

Copy local device data into a target PE's symmetric allocation.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemPut(void *remoteDst, const void *localSrc, size_t nbytes, int32_t pe);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| remoteDst | in | This PE's symmetric `devPtr` identifying the destination offset on `pe`. |
| localSrc | in | Local device `devPtr` (symmetric or ordinary [axclrtMalloc](memory_api.md#axclrtMalloc) / [axclrtMallocCached](memory_api.md#axclrtMallocCached) buffer). |
| nbytes | in | Number of bytes to transfer (`0` is allowed as a no-op). |
| pe | in | Target PE rank in `[0, nPes - 1]` (may equal `myPe`). |

#### Returns

- `AXCL_SUCC`: The operation completed.
- `others`: Submission or Worker execution failed.

#### Note

The source may be reused on success.

<br>

<a id="axShmemPut2D"></a>

### axShmemPut2D

Copy a strided device rectangle into a target PE's symmetric allocation.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemPut2D(void *remoteDst, size_t dstPitch, const void *localSrc, size_t srcPitch, size_t widthBytes, size_t height, int32_t pe);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| remoteDst | in | This PE's symmetric `devPtr` for the remote destination origin. |
| dstPitch | in | Destination row stride in bytes (`>= widthBytes`). |
| localSrc | in | Local device `devPtr` for the source origin. |
| srcPitch | in | Source row stride in bytes (`>= widthBytes`). |
| widthBytes | in | Valid bytes transferred per row. A zero-area transfer validates supplied endpoints and submits no task. |
| height | in | Number of rows (`0` returns immediately as a no-op). |
| pe | in | Target PE rank in `[0, nPes - 1]`. |

#### Returns

- `AXCL_SUCC`: The operation completed.
- `others`: Submission or Worker execution failed.

#### Note

The source may be reused on success. The complete strided spans must fit their allocations.

<br>

<a id="axShmemPut2DOnStream"></a>

### axShmemPut2DOnStream

Enqueue the stream-ordered form of [axShmemPut2D](#axShmemPut2D).

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemPut2DOnStream(void *remoteDst, size_t dstPitch, const void *localSrc, size_t srcPitch, size_t widthBytes, size_t height, int32_t pe, axclrtStream stream);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| stream | in | Stream from the initialization Context. NULL selects its default stream. |

#### Returns

N/A

<br>

<a id="axShmemPutBatch"></a>

### axShmemPutBatch

Execute a batch of one-sided Put or PutSignal operations.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemPutBatch(const axShmemPutOp *ops, size_t numOps);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| ops | in | Array of `numOps` Put descriptors. Must not be NULL. |
| numOps | in | Number of entries in `ops` (`1 <= numOps <= 256`). |

#### Returns

- `AXCL_SUCC`: The operation completed.
- `others`: Submission or Worker execution failed.

#### Note

Validation covers the whole batch before submission. A Worker error can follow an earlier successful entry.

<br>

<a id="axShmemPutBatchOnStream"></a>

### axShmemPutBatchOnStream

Enqueue the stream-ordered form of [axShmemPutBatch](#axShmemPutBatch).

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemPutBatchOnStream(const axShmemPutOp *ops, size_t numOps, axclrtStream stream);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| stream | in | Stream from the initialization Context. NULL selects its default stream. |

#### Returns

N/A

<br>

<a id="axShmemPutOnStream"></a>

### axShmemPutOnStream

Enqueue the stream-ordered form of [axShmemPut](#axShmemPut).

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemPutOnStream(void *remoteDst, const void *localSrc, size_t nbytes, int32_t pe, axclrtStream stream);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| stream | in | Stream from the initialization Context. NULL selects its default stream. |

#### Returns

N/A

<br>

<a id="axShmemPutSignal"></a>

### axShmemPutSignal

Copy local data and update a signal on the target PE.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemPutSignal(void *remoteDst, const void *localSrc, size_t nbytes, axShmemSignal signal, uint32_t sigIndex, uint16_t sigValue, axShmemSignalOp sigOp, int32_t pe);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| remoteDst | in | This PE's symmetric `devPtr` identifying the destination offset on `pe` (may be NULL if `nbytes == 0`). |
| localSrc | in | Local device `devPtr` (may be NULL if `nbytes == 0`). |
| nbytes | in | Payload byte length (`0` skips payload and still updates the signal). |
| signal | in | Symmetric hardware signal handle. |
| sigIndex | in | Slot index within `signal`. |
| sigValue | in | 16-bit value to write to the target signal slot. |
| sigOp | in | Signal update operator ([AX_SHMEM_SIGNAL_SET](reference/enum.md#AX_SHMEM_SIGNAL_SET)). |
| pe | in | Target PE rank in `[0, nPes - 1]`. |

#### Returns

- `AXCL_SUCC`: The operation completed.
- `others`: Submission or Worker execution failed.

#### Note

The update follows the payload. A zero-byte request only updates the signal.

<br>

<a id="axShmemPutSignalOnStream"></a>

### axShmemPutSignalOnStream

Enqueue the stream-ordered form of [axShmemPutSignal](#axShmemPutSignal).

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemPutSignalOnStream(void *remoteDst, const void *localSrc, size_t nbytes, axShmemSignal signal, uint32_t sigIndex, uint16_t sigValue, axShmemSignalOp sigOp, int32_t pe, axclrtStream stream);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| stream | in | Stream from the initialization Context. NULL selects its default stream. |

#### Returns

N/A

<br>

<a id="axShmemQueryDeviceCaps"></a>

### axShmemQueryDeviceCaps

Query per-device SHMEM hardware capabilities before creating a symmetric heap.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemQueryDeviceCaps(int32_t deviceId, axShmemDeviceCaps *caps);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| deviceId | in | Logical device ID in `[0, axclrtGetDeviceCount() - 1]`. |
| caps | out | Receives the capability snapshot. `caps->structSize` must be `sizeof(axShmemDeviceCaps)` and `caps->reserved` must be zeroed. |

#### Returns

- `AXCL_SUCC`: The device capabilities were queried successfully.
- `others`: Failure.

#### Note

Requires [axclInit](system_api.md#axclInit) to have completed. If the target device has not been activated yet, this call activates its default Context to query the Device Worker. A previously bound Context is restored. Availability fields are snapshots. UINT32_MAX means the available count could not be determined.

<br>

<a id="axShmemQuiet"></a>

### axShmemQuiet

Wait on the Host for all prior RMA and signal updates issued by this PE across its streams.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemQuiet(void);
```

#### Parameters

N/A

#### Returns

- An error observed during submission, ordered completion, or SHMEM execution. Returns [AXCL_SUCC](reference/enum.md#AXCL_SUCC) when the completion check succeeds.

#### Note

Runtime reports a task skipped before SHMEM execution on its originating stream. A successful Quiet does not supersede an error reported on that stream.

<br>

<a id="axShmemQuietOnStream"></a>

### axShmemQuietOnStream

Enqueue completion of prior SHMEM work on the specified stream.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemQuietOnStream(axclrtStream stream);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| stream | in | Stream from the initialization Context. NULL selects its default stream. |

#### Note

Success indicates submission. For work issued on a different stream, establish an explicit event dependency before this call and check errors on the issuing stream.

#### Returns

N/A

<br>

<a id="axShmemSetAttrUniqueIdArgs"></a>

### axShmemSetAttrUniqueIdArgs

Initialize an attribute structure with a rank, world size, and UniqueId.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemSetAttrUniqueIdArgs(int32_t myPe, int32_t nPes, const axShmemUniqueId *uid, axShmemInitAttr *attr);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| myPe | in | Rank in `[0, nPes - 1]`. |
| nPes | in | Total number of PEs in the domain. The Host accepts values in `[1, 32]`. Initialization requires mutually reachable devices. |
| uid | in | UniqueId generated by PE 0 and distributed to every PE. |
| attr | out | Receives the initialized attributes. Heap size, signal count, flags and reserved fields are set to zero so that initialization uses the defaults. |

#### Returns

N/A

<br>

<a id="axShmemSignalAlloc"></a>

### axShmemSignalAlloc

Collective allocation of a contiguous group of 16-bit NeuLink hardware signal slots.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemSignalAlloc(axShmemSignal *signal, uint32_t slotCount);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| signal | out | Receives the opaque signal group handle. Every successful allocation clears all its slots to zero, including slots reused from an earlier group. Set to NULL on failure. |
| slotCount | in | Number of contiguous 16-bit slots to allocate. Must be greater than 0. |

#### Returns

- `AXCL_SUCC`: The hardware signal group was allocated.
- `others`: Failure.

#### Note

Collective across all PEs in matching order and `slotCount`. Fails with [AXCL_ERR_SHMEM_UNSUPPORT](reference/error.md#AXCL_ERR_SHMEM_UNSUPPORT) if the domain was created with [AX_SHMEM_INIT_FLAG_DISABLE_SIGNALHEAP](reference/enum.md#AX_SHMEM_INIT_FLAG_DISABLE_SIGNALHEAP), or [AXCL_ERR_SHMEM_SIGNAL_EXHAUSTED](reference/error.md#AXCL_ERR_SHMEM_SIGNAL_EXHAUSTED) if insufficient slots remain.

<br>

<a id="axShmemSignalClearLocal"></a>

### axShmemSignalClearLocal

Host control-plane reset (to 0) of local hardware signal slots.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemSignalClearLocal(axShmemSignal signal, uint32_t startIdx, uint32_t count);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| signal | in | Signal group handle belonging to the current PE. |
| startIdx | in | Starting slot index within `signal`. |
| count | in | Number of slots to clear (`<= 64`, `startIdx + count <= slotCount`). |

#### Returns

- `AXCL_SUCC`: The local signal slots were cleared to zero.
- `others`: Failure.

<br>

<a id="axShmemSignalFree"></a>

### axShmemSignalFree

Collective deallocation of a hardware signal group.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemSignalFree(axShmemSignal signal);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| signal | in | Signal group handle returned by [axShmemSignalAlloc](#axShmemSignalAlloc). Must not be NULL. |

#### Returns

- `AXCL_SUCC`: The hardware signal group was freed.
- `others`: Failure.

#### Note

All PEs must free the same generation. The library drains outstanding signal updates and waits before reclaiming the slots. Stop submitting operations that use the group before entering this collective.

<br>

<a id="axShmemSignalInitLocal"></a>

### axShmemSignalInitLocal

Host control-plane write of local hardware signal slots (initialization / diagnostics).

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemSignalInitLocal(axShmemSignal signal, uint32_t startIdx, uint32_t count, const uint16_t *values);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| signal | in | Signal group handle belonging to the current PE. |
| startIdx | in | Starting slot index within `signal`. |
| count | in | Number of slots to write (`<= 64`, `startIdx + count <= slotCount`). |
| values | in | Array of `count` 16-bit values (may be NULL only when `count == 0`). |

#### Returns

- `AXCL_SUCC`: The local signal slots were written.
- `others`: Failure.

<br>

<a id="axShmemSignalPtr"></a>

### axShmemSignalPtr

Translate a symmetric hardware signal slot for target `pe` into C2C window PA and slot metadata.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemSignalPtr(axShmemSignal signal, uint32_t sigIndex, int32_t pe, axShmemSignalAddrInfo *info);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| signal | in | Symmetric hardware signal group handle returned by [axShmemSignalAlloc](#axShmemSignalAlloc). |
| sigIndex | in | Slot index inside `signal` (`0 <= sigIndex < slotCount`). |
| pe | in | Target PE rank in `[0, nPes - 1]` (may equal `myPe`). |
| info | out | Receives the peer signal physical / window address and slot descriptor. Must not be NULL. |

#### Returns

- `AXCL_SUCC`: Signal address metadata was returned.
- `AXCL_ERR_SHMEM_OUT_OF_BOUNDS`: The index is outside this allocation.
- `AXCL_ERR_SHMEM_INVALID_PE`: The target rank is outside the domain.
- `AXCL_ERR_SHMEM_UNSUPPORT`: The signal heap is disabled.
- `others`: Failure.

#### Note

The query is local to the calling process. Use the metadata while the signal group is allocated and the domain is active. Complete the dependent Native or UserWorker work before releasing the signal or finalizing the domain.

- Use `localWindowPa` (when `flags` bit 0 is set) as the target address for remote NeuLink signal writes.
- Use `hwSlot` (when `pe == myPe`) as the local absolute NeuLink hardware signal slot index for signal waits.
- Use `remotePa` as the target chip's native address. Each 16-bit signal occupies a 4-byte hardware slot.

<br>

<a id="axShmemSignalReadLocal"></a>

### axShmemSignalReadLocal

Host control-plane read-back of local hardware signal slots (diagnostics).

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemSignalReadLocal(axShmemSignal signal, uint32_t startIdx, uint32_t count, uint16_t *values);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| signal | in | Signal group handle belonging to the current PE. |
| startIdx | in | Starting slot index within `signal`. |
| count | in | Number of slots to read (`1 <= count <= 64`, `startIdx + count <= slotCount`). |
| values | out | Output buffer receiving `count` 16-bit slot values. Must not be NULL. |

#### Returns

- `AXCL_SUCC`: The local signal slot values were read.
- `others`: Failure.

<br>

<a id="axShmemSignalUpdate"></a>

### axShmemSignalUpdate

Update a hardware signal on the target PE.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemSignalUpdate(axShmemSignal signal, uint32_t sigIndex, uint16_t sigValue, axShmemSignalOp sigOp, int32_t pe);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| signal | in | Symmetric hardware signal handle. |
| sigIndex | in | Slot index within `signal`. |
| sigValue | in | 16-bit value to write. |
| sigOp | in | Signal operator ([AX_SHMEM_SIGNAL_SET](reference/enum.md#AX_SHMEM_SIGNAL_SET)). |
| pe | in | Target PE rank in `[0, nPes - 1]`. |

#### Returns

- `AXCL_SUCC`: The operation completed.
- `others`: Submission or Worker execution failed.

<br>

<a id="axShmemSignalUpdateOnStream"></a>

### axShmemSignalUpdateOnStream

Enqueue the stream-ordered form of [axShmemSignalUpdate](#axShmemSignalUpdate).

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemSignalUpdateOnStream(axShmemSignal signal, uint32_t sigIndex, uint16_t sigValue, axShmemSignalOp sigOp, int32_t pe, axclrtStream stream);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| stream | in | Stream from the initialization Context. NULL selects its default stream. |

#### Returns

N/A

<br>

<a id="axShmemSignalWait"></a>

### axShmemSignalWait

Wait for a local hardware signal to reach a threshold.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemSignalWait(axShmemSignal signal, uint32_t sigIndex, axShmemSignalCmp cmp, uint16_t cmpVal);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| signal | in | Symmetric hardware signal handle. |
| sigIndex | in | Slot index within `signal`. |
| cmp | in | Comparison condition ([AX_SHMEM_CMP_GE](reference/enum.md#AX_SHMEM_CMP_GE)). |
| cmpVal | in | 16-bit threshold value. |

#### Returns

- `AXCL_SUCC`: The operation completed.
- `others`: Submission or Worker execution failed.

#### Note

Use [axShmemSignalWaitTimeout](#axShmemSignalWaitTimeout) for a device-side deadline.

<br>

<a id="axShmemSignalWaitBatch"></a>

### axShmemSignalWaitBatch

Wait for a batch of local hardware signal conditions.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemSignalWaitBatch(axShmemSignal signal, const uint32_t *sigIndices, const axShmemSignalCmp *cmps, const uint16_t *cmpVals, size_t count);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| signal | in | Symmetric hardware signal handle. |
| sigIndices | in | Array of `count` slot indices within `signal`. Must not be NULL. |
| cmps | in | Array of `count` comparison operators ([AX_SHMEM_CMP_GE](reference/enum.md#AX_SHMEM_CMP_GE)). Must not be NULL. |
| cmpVals | in | Array of `count` 16-bit threshold values. Must not be NULL. |
| count | in | Number of waits (`1 <= count <= 64`). |

#### Returns

- `AXCL_SUCC`: The operation completed.
- `others`: Submission or Worker execution failed.

<br>

<a id="axShmemSignalWaitBatchOnStream"></a>

### axShmemSignalWaitBatchOnStream

Enqueue the stream-ordered form of [axShmemSignalWaitBatch](#axShmemSignalWaitBatch).

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemSignalWaitBatchOnStream(axShmemSignal signal, const uint32_t *sigIndices, const axShmemSignalCmp *cmps, const uint16_t *cmpVals, size_t count, axclrtStream stream);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| stream | in | Stream from the initialization Context. NULL selects its default stream. |

#### Returns

N/A

<br>

<a id="axShmemSignalWaitOnStream"></a>

### axShmemSignalWaitOnStream

Enqueue the stream-ordered form of [axShmemSignalWait](#axShmemSignalWait).

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemSignalWaitOnStream(axShmemSignal signal, uint32_t sigIndex, axShmemSignalCmp cmp, uint16_t cmpVal, axclrtStream stream);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| stream | in | Stream from the initialization Context. NULL selects its default stream. |

#### Returns

N/A

<br>

<a id="axShmemSignalWaitTimeout"></a>

### axShmemSignalWaitTimeout

Wait for a local hardware signal with a device-side deadline.

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemSignalWaitTimeout(axShmemSignal signal, uint32_t sigIndex, axShmemSignalCmp cmp, uint16_t cmpVal, uint64_t timeoutUs);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| signal | in | Symmetric hardware signal handle. |
| sigIndex | in | Slot index within `signal`. |
| cmp | in | Comparison condition ([AX_SHMEM_CMP_GE](reference/enum.md#AX_SHMEM_CMP_GE)). |
| cmpVal | in | 16-bit threshold value. |
| timeoutUs | in | Positive waiting budget in microseconds, measured on a monotonic clock after the Worker reaches the wait and validates its arguments. |

#### Returns

- `AXCL_SUCC`: The operation completed.
- `others`: Submission or Worker execution failed.

#### Note

The Worker measures the timeout from when it starts executing the wait and samples the signal once more at expiry.

<br>

<a id="axShmemSignalWaitTimeoutOnStream"></a>

### axShmemSignalWaitTimeoutOnStream

Enqueue the stream-ordered form of [axShmemSignalWaitTimeout](#axShmemSignalWaitTimeout).

#### Function

```c
AX_SHMEM_EXPORT axclError axShmemSignalWaitTimeoutOnStream(axShmemSignal signal, uint32_t sigIndex, axShmemSignalCmp cmp, uint16_t cmpVal, uint64_t timeoutUs, axclrtStream stream);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| stream | in | Stream from the initialization Context. NULL selects its default stream. |

#### Returns

N/A
