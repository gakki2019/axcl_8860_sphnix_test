# Event

## Index

- [axclrtCreateEvent](#axclrtCreateEvent): Create an Event with timing enabled on the device associated with the current Context.
- [axclrtCreateEventWithFlags](#axclrtCreateEventWithFlags): Create an Event on the device associated with the current Context according to the specified flags.
- [axclrtDestroyEvent](#axclrtDestroyEvent): Destroy an Event created by [axclrtCreateEvent](#axclrtCreateEvent) or [axclrtCreateEventWithFlags](#axclrtCreateEventWithFlags).
- [axclrtEventElapsedTime](#axclrtEventElapsedTime): Calculate the elapsed device time between the latest records of two Events.
- [axclrtEventQuery](#axclrtEventQuery): Query the completion status of tasks captured by an Event without blocking the Host thread.
- [axclrtIpcGetEventHandle](#axclrtIpcGetEventHandle): Export an IPC Event credential for another process on the same device.
- [axclrtIpcOpenEventHandle](#axclrtIpcOpenEventHandle): Import an IPC Event on the same device as the exporter.
- [axclrtRecordEvent](#axclrtRecordEvent): Asynchronously submit an Event record point to the specified Stream.
- [axclrtStreamWaitEvent](#axclrtStreamWaitEvent): Asynchronously submit an Event wait point to the specified Stream so that the Stream continues only after the Event is signaled.
- [axclrtStreamWaitEventWithTimeout](#axclrtStreamWaitEventWithTimeout): Asynchronously submit an Event wait point with a timeout to the specified Stream.
- [axclrtSynchronizeEvent](#axclrtSynchronizeEvent): Block the current Host thread until an Event is signaled.
- [axclrtSynchronizeEventWithTimeout](#axclrtSynchronizeEventWithTimeout): Block the current Host thread until an Event is signaled or the timeout expires.

<br>

## API

<a id="axclrtCreateEvent"></a>

### axclrtCreateEvent

Create an Event with timing enabled on the device associated with the current Context.

#### Function

```c
AXCL_EXPORT axclError axclrtCreateEvent(axclrtEvent *event);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| event | out | Receives the created Event handle on success. Must not be NULL. |

#### Returns

- `AXCL_SUCC`: The Event was created successfully.
- `others`: Failure.

#### Note

- Events can be used to measure the elapsed time between two record points and to synchronize tasks in different Streams. See [Event semantics](../arch/concept.md#EVENT).
- This function is equivalent to using [AXCL_EVENT_DEFAULT](reference/macro.md#AXCL_EVENT_DEFAULT) to call [axclrtCreateEventWithFlags](#axclrtCreateEventWithFlags). The created Event supports timing.
- The calling thread must have a current Context, and its device must be active. The Event belongs to that device rather than to a particular Context or Stream.
- When the Event is no longer needed, destroy it with [axclrtDestroyEvent](#axclrtDestroyEvent) before releasing its owning device.
- A process can hold at most 1024 Events that have not been destroyed on one device, counted across all Contexts of that device. Beyond that this function fails; destroying an Event frees its place at once.
- Creation is submitted asynchronously in FIFO order over the device control channel without waiting for a Worker round-trip acknowledgement when supported by the Device Worker; subsequent operations on the returned handle are strictly ordered after creation.

#### Remark

- [Event semantics](../arch/concept.md#EVENT)
- [axclrtCreateEventWithFlags](#axclrtCreateEventWithFlags)
- [axclrtDestroyEvent](#axclrtDestroyEvent)

<br>

<a id="axclrtCreateEventWithFlags"></a>

### axclrtCreateEventWithFlags

Create an Event on the device associated with the current Context according to the specified flags.

#### Function

```c
AXCL_EXPORT axclError axclrtCreateEventWithFlags(axclrtEvent *event, uint32_t flags);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| event | out | Receives the created Event handle on success. Must not be NULL. |
| flags | in | Must be [AXCL_EVENT_DEFAULT](reference/macro.md#AXCL_EVENT_DEFAULT), [AXCL_EVENT_DISABLE_TIMING](reference/macro.md#AXCL_EVENT_DISABLE_TIMING), or [AXCL_EVENT_IPC](reference/macro.md#AXCL_EVENT_IPC). |

#### Returns

- `AXCL_SUCC`: The Event was created successfully.
- `others`: Failure.

#### Note

- [AXCL_EVENT_DEFAULT](reference/macro.md#AXCL_EVENT_DEFAULT) records timestamps for [axclrtEventElapsedTime](#axclrtEventElapsedTime).
- [AXCL_EVENT_DISABLE_TIMING](reference/macro.md#AXCL_EVENT_DISABLE_TIMING) does not record timestamps. An Event created with this flag cannot be used for elapsed-time measurement.
- The calling thread must have a current Context, and its device must be active. The Event belongs to that device.
- When the Event is no longer needed, destroy it with [axclrtDestroyEvent](#axclrtDestroyEvent) before releasing its owning device.
- A process can hold at most 1024 Events that have not been destroyed on one device, counted across all Contexts of that device. Beyond that this function fails; destroying an Event frees its place at once.
- For ordinary Events ([AXCL_EVENT_DEFAULT](reference/macro.md#AXCL_EVENT_DEFAULT) and [AXCL_EVENT_DISABLE_TIMING](reference/macro.md#AXCL_EVENT_DISABLE_TIMING)), creation is submitted asynchronously in FIFO order over the device control channel without waiting for a Worker round-trip acknowledgement when supported by the Device Worker; subsequent operations on the returned handle are strictly ordered after creation. [AXCL_EVENT_IPC](reference/macro.md#AXCL_EVENT_IPC) creation remains synchronous.
- [AXCL_EVENT_IPC](reference/macro.md#AXCL_EVENT_IPC) enables cross-process Event sharing on the same device and disables timing. [axclrtRecordEvent](#axclrtRecordEvent) and [axclrtStreamWaitEvent](#axclrtStreamWaitEvent) / [axclrtStreamWaitEventWithTimeout](#axclrtStreamWaitEventWithTimeout) wait for Worker enqueue acceptance so rejections are reported directly; Query, Sync, and Destroy keep ordinary Event ordering and completion semantics. Each imported Event counts toward that process's 1024-Event limit and must be destroyed separately.
- All processes on one device together hold at most 4096 IPC Events (multiple imports of the same Event count as one) and 65536 active IPC records (unfinished records plus each IPC Event's latest record).
- Creating or importing an IPC Event fails with [AXCL_ERR_RT_CREATE_EVENT](reference/error.md#AXCL_ERR_RT_CREATE_EVENT) when the process already holds 1024 Events, with [AXCL_ERR_RT_BUSY](reference/error.md#AXCL_ERR_RT_BUSY) when Device resources are temporarily insufficient (retry after destroying Events no longer needed or after submitted work finishes), and with [AXCL_ERR_RT_NO_MEMORY](reference/error.md#AXCL_ERR_RT_NO_MEMORY) when the Device is out of memory. Only creating takes one of the 4096 IPC Events: once all are in use, creating fails with [AXCL_ERR_RT_BUSY](reference/error.md#AXCL_ERR_RT_BUSY), while importing an existing Event is not affected.

#### Remark

- [axclrtCreateEvent](#axclrtCreateEvent)
- [axclrtDestroyEvent](#axclrtDestroyEvent)
- [axclrtEventElapsedTime](#axclrtEventElapsedTime)

<br>

<a id="axclrtDestroyEvent"></a>

### axclrtDestroyEvent

Destroy an Event created by [axclrtCreateEvent](#axclrtCreateEvent) or [axclrtCreateEventWithFlags](#axclrtCreateEventWithFlags).

#### Function

```c
AXCL_EXPORT axclError axclrtDestroyEvent(axclrtEvent event);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| event | in | Event handle to destroy. |

#### Returns

- `AXCL_SUCC`: The Event was destroyed successfully.
- `others`: Failure.

#### Note

- This function destroys an Event created by [axclrtCreateEvent](#axclrtCreateEvent) or [axclrtCreateEventWithFlags](#axclrtCreateEventWithFlags).
- This function does not wait for tasks. It may be called while a record of the Event is still pending: record points and wait points already submitted complete as usual, and a Host synchronization already waiting on the Event returns when that record ends. Resources are released after they finish.
- Calling this function concurrently with another function on the same Event is undefined behavior.
- After this function succeeds, `event` is invalid and must not be used again. Until the device is released (or the 32-bit Event ID partition wraps), later calls with it fail, except [axclrtRecordEvent](#axclrtRecordEvent) on an ordinary Event, which returns success while the Device rejects the record point as described there (on an IPC Event, [axclrtRecordEvent](#axclrtRecordEvent) fails synchronously). Once [axclrtResetDevice](device_api.md#axclrtResetDevice) releases the device, every earlier Event handle of that device is invalid and must not be used.

<br>

<a id="axclrtEventElapsedTime"></a>

### axclrtEventElapsedTime

Calculate the elapsed device time between the latest records of two Events.

#### Function

```c
AXCL_EXPORT axclError axclrtEventElapsedTime(float *ms, axclrtEvent startEvent, axclrtEvent endEvent);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| ms | out | Receives the elapsed time in milliseconds. Must not be NULL. |
| startEvent | in | Event marking the start point. |
| endEvent | in | Event marking the end point. |

#### Returns

- `AXCL_SUCC`: The elapsed time was returned successfully.
- `others`: Failure.

#### Note

- Use this function together with Event record and synchronization functions, for example:

  ```c
     axclrtCreateEvent(&startEvent);
     axclrtCreateEvent(&endEvent);
     axclrtRecordEvent(startEvent, stream);
     // Submit the tasks whose elapsed time is to be measured.
     axclrtRecordEvent(endEvent, stream);
     axclrtSynchronizeEvent(endEvent);
     axclrtEventElapsedTime(&ms, startEvent, endEvent);
  ```
- Both Events must have timing enabled and belong to the same device; otherwise this function fails. Their latest record points must have executed, but may be in different Streams of that device.
- If either Event has never been recorded, or its latest record ended without executing, this function fails.
- This function does not wait for record points to complete. If the latest record point of either Event has not completed, this function returns [AXCL_ERR_RT_EVENT_NOT_READY](reference/error.md#AXCL_ERR_RT_EVENT_NOT_READY); synchronize the Events, for example with [axclrtSynchronizeEvent](#axclrtSynchronizeEvent), and call this function again.
- The result is the timestamp of the latest `endEvent` record minus the timestamp of the latest `startEvent` record, in milliseconds. It is negative when `endEvent` completed first.

#### Remark

- [axclrtCreateEvent](#axclrtCreateEvent)
- [axclrtCreateEventWithFlags](#axclrtCreateEventWithFlags)
- [axclrtRecordEvent](#axclrtRecordEvent)
- [axclrtSynchronizeEvent](#axclrtSynchronizeEvent)

<br>

<a id="axclrtEventQuery"></a>

### axclrtEventQuery

Query the completion status of tasks captured by an Event without blocking the Host thread.

#### Function

```c
AXCL_EXPORT axclError axclrtEventQuery(axclrtEvent event, axclrtEventStatus *status);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| event | in | Event handle to query. Must not be NULL. |
| status | out | Receives the Event completion status on success. Must not be NULL. |

#### Returns

- `AXCL_SUCC`: The status was queried successfully.
- `others`: Failure.

#### Note

- This is a non-blocking query API that immediately snapshots the Device execution status.
- The status refers to the Event's latest record. A record submitted before this call from the same thread is always the one queried.
- If the Event has not been recorded yet, or its latest record has completed (or was dropped when its Stream was destroyed after acceptance), it reports [AXCL_EVENT_STATUS_COMPLETE](reference/enum.md#AXCL_EVENT_STATUS_COMPLETE). If an ordinary Event's latest record was rejected before enqueue, this function returns an error instead of [AXCL_EVENT_STATUS_COMPLETE](reference/enum.md#AXCL_EVENT_STATUS_COMPLETE).

#### Remark

- [axclrtRecordEvent](#axclrtRecordEvent)
- [axclrtSynchronizeEvent](#axclrtSynchronizeEvent)

<br>

<a id="axclrtIpcGetEventHandle"></a>

### axclrtIpcGetEventHandle

Export an IPC Event credential for another process on the same device.

#### Function

```c
AXCL_EXPORT axclError axclrtIpcGetEventHandle(axclrtEvent event, axclrtIpcEventHandle *handle);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| event | in | Event created with AXCL_EVENT_IPC, or imported with axclrtIpcOpenEventHandle. |
| handle | out | Receives the opaque credential; must not be NULL. |

#### Returns

- `AXCL_SUCC`: Success; other values indicate failure.

#### Note

Create with AXCL_EVENT_IPC, export once during setup and transfer all 64 credential bytes unchanged through an application-managed file or socket. Keep the Event open until the peer has opened it. For an IPC Event, axclrtRecordEvent waits for the Worker to accept and enqueue the record (without waiting for device work to finish); a successful return guarantees the peer can wait on it, and a rejection is returned directly without polluting the Stream sticky error.

<br>

<a id="axclrtIpcOpenEventHandle"></a>

### axclrtIpcOpenEventHandle

Import an IPC Event on the same device as the exporter.

#### Function

```c
AXCL_EXPORT axclError axclrtIpcOpenEventHandle(axclrtIpcEventHandle handle, axclrtEvent *event);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| handle | in | Complete 64-byte credential received from the exporter, passed by value. There is no NULL-handle form for this parameter. |
| event | out | Receives the importing process's local Event; must not be NULL. |

#### Returns

- `AXCL_SUCC`: Success; other values indicate failure.

#### Note

Initialize AXCL and select the same device in each process. Open each handle once during setup; after the producer publishes a record, submit StreamWaitEvent before the consumer's work, synchronize the Stream, and destroy the local Event when done. An importer may also Record on its imported Event so the creator can wait using its original handle without exporting or opening again; an already submitted wait keeps its old record. Destroying either process's Event does not invalidate an existing peer reference or an accepted wait. Open fails after the last Event reference closes; keep an Event open until every intended importer has opened it. Closing an Event does not cancel queued records. Capacity limits and error codes follow [axclrtCreateEventWithFlags](#axclrtCreateEventWithFlags).

<br>

<a id="axclrtRecordEvent"></a>

### axclrtRecordEvent

Asynchronously submit an Event record point to the specified Stream.

#### Function

```c
AXCL_EXPORT axclError axclrtRecordEvent(axclrtEvent event, axclrtStream stream);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| event | in | Event to record. |
| stream | in | Stream that receives the record point. |

#### Returns

- `AXCL_SUCC`: The record point was submitted successfully.
- `others`: Failure.

#### Note

- `event` and `stream` must belong to the same device; otherwise this function fails.
- This function can be used with [axclrtStreamWaitEvent](#axclrtStreamWaitEvent) to synchronize tasks in different Streams.
- The record point captures the tasks submitted to `stream` before it, and becomes the Event's latest record. [axclrtEventQuery](#axclrtEventQuery), [axclrtSynchronizeEvent](#axclrtSynchronizeEvent) and wait points submitted afterwards refer to this record.
- Recording the Event again replaces its latest record. Wait points and Host synchronizations already submitted keep referring to the record that was latest when they were submitted.
- A successful return does not mean that the record point is complete; it completes when the Stream reaches it.
- For an ordinary Event, a successful return means the request was sent to the Device, not that the Device has accepted the record point. If the Device rejects it, for example because the Stream task queue is full, the record still becomes the latest record in a rejected state so later [axclrtEventQuery](#axclrtEventQuery) and [axclrtSynchronizeEvent](#axclrtSynchronizeEvent) calls return an error directly instead of reporting completion, and a later [axclrtStreamWaitEvent](#axclrtStreamWaitEvent) on an ordinary Event records the rejection as an ordered asynchronous error on the waiting Stream. When the recording Stream exists, the rejection is also recorded under first-error-wins sticky-error rules in Stream submission order and returned by a subsequent [axclrtSynchronizeStream](stream_api.md#axclrtSynchronizeStream) or [axclrtSynchronizeStreamWithTimeout](stream_api.md#axclrtSynchronizeStreamWithTimeout) that reaches its synchronization point; ordinary queued tasks submitted after the rejection are skipped until that synchronization consumes the error, while Event record and wait points still execute. The Device also rejects a record point whose Event has been destroyed.
- For an IPC Event (created with [AXCL_EVENT_IPC](reference/macro.md#AXCL_EVENT_IPC) or imported with [axclrtIpcOpenEventHandle](#axclrtIpcOpenEventHandle)), this function waits for the Device Worker to accept and enqueue the record point (without waiting for Device execution to finish). If the Worker rejects it (for example because the Stream task queue is full, IPC record resources are exhausted, or the Event has been destroyed), this function returns the error directly and does not set a Stream sticky error. A rejection for insufficient memory or the 65536 active-record limit (see [axclrtCreateEventWithFlags](#axclrtCreateEventWithFlags)) returns [AXCL_ERR_RT_NO_MEMORY](reference/error.md#AXCL_ERR_RT_NO_MEMORY) or [AXCL_ERR_RT_BUSY](reference/error.md#AXCL_ERR_RT_BUSY). After a failed IPC Record, abort handoff and do not rely on a prior record without recording again successfully.
- A record point does not carry the Stream's errors; errors are reported by synchronizing the Stream.
- If timing is enabled, the Event stores the timestamp at which its latest record point completed.

#### Remark

- [Event semantics](../arch/concept.md#EVENT)
- [axclrtStreamWaitEvent](#axclrtStreamWaitEvent)
- [axclrtSynchronizeEvent](#axclrtSynchronizeEvent)
- [axclrtEventElapsedTime](#axclrtEventElapsedTime)

<br>

<a id="axclrtStreamWaitEvent"></a>

### axclrtStreamWaitEvent

Asynchronously submit an Event wait point to the specified Stream so that the Stream continues only after the Event is signaled.

#### Function

```c
AXCL_EXPORT axclError axclrtStreamWaitEvent(axclrtStream stream, axclrtEvent event);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| stream | in | Stream that waits for the Event. |
| event | in | Event to wait for. |

#### Returns

- `AXCL_SUCC`: The wait point was submitted successfully.
- `others`: Failure.

#### Note

- `stream` and `event` must belong to the same device; otherwise this function fails.
- The wait point refers to the Event's latest record at the time of submission. A later record of the Event does not change it.
- No wait point is inserted if the Event has never been recorded or if its latest record has already ended. A record that has not ended yet is waited for even if it is on `stream` itself.
- For an ordinary Event, a successful return means the wait request was sent to the Device, not that the Device has accepted the wait point. This function does not block the Host thread waiting for Device enqueue acknowledgement. After the specified Stream reaches an accepted wait point, subsequent tasks cannot continue until the record ends.
- If the Device rejects an ordinary Event wait point (for example because the Event's latest record was rejected before enqueue, the Event has been destroyed, or `stream` task queue is full), the rejection is recorded in Stream submission order under first-error-wins sticky-error rules on `stream:` tasks submitted to `stream` after the rejected wait point are skipped while earlier tasks and earlier synchronizations are unaffected, and the error is returned by a subsequent [axclrtSynchronizeStream](stream_api.md#axclrtSynchronizeStream) or [axclrtSynchronizeStreamWithTimeout](stream_api.md#axclrtSynchronizeStreamWithTimeout) on `stream`. A record point submitted after a rejected wait still executes and does not carry the Stream's errors; callers relying on transitive cross-Stream ordering or reclaiming upstream buffers must synchronize the Stream.
- For an IPC Event (created with [AXCL_EVENT_IPC](reference/macro.md#AXCL_EVENT_IPC) or imported with [axclrtIpcOpenEventHandle](#axclrtIpcOpenEventHandle)), this function waits for the Device Worker to accept and enqueue the wait point (without waiting for the Event to signal) and returns Device rejection errors directly without setting a Stream sticky error.
- A record that was already accepted and then dropped because its Stream was destroyed releases the wait point.
- Multiple Streams can wait on the same Event. See [Event semantics](../arch/concept.md#EVENT).
- Unlike this function, [axclrtSynchronizeEvent](#axclrtSynchronizeEvent) blocks the current Host thread until the Event is signaled.
- For IPC Events, the snapshot is taken when the Device processes the request, not at Host API entry. Concurrent Record and Wait calls from different processes have no fixed ordering unless the application establishes one. Once captured, the wait target is not changed by subsequent records.
- A process can concurrently wait on at least 1024 different unfinished IPC records, counting Stream wait points and Host synchronizations together. Exceeding device tracking capacity fails with [AXCL_ERR_RT_BUSY](reference/error.md#AXCL_ERR_RT_BUSY) without inserting a wait point.

#### Remark

- [axclrtStreamWaitEventWithTimeout](#axclrtStreamWaitEventWithTimeout)
- [axclrtRecordEvent](#axclrtRecordEvent)
- [axclrtSynchronizeEvent](#axclrtSynchronizeEvent)

<br>

<a id="axclrtStreamWaitEventWithTimeout"></a>

### axclrtStreamWaitEventWithTimeout

Asynchronously submit an Event wait point with a timeout to the specified Stream.

#### Function

```c
AXCL_EXPORT axclError axclrtStreamWaitEventWithTimeout(axclrtStream stream, axclrtEvent event, int32_t timeout);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| stream | in | Stream that waits for the Event. |
| event | in | Event to wait for. |
| timeout | in | Timeout in milliseconds. A value of 0 or less, such as -1, waits indefinitely. |

#### Returns

- `AXCL_SUCC`: The wait point was submitted successfully.
- `others`: Failure.

#### Note

- `stream` and `event` must belong to the same device; otherwise this function fails.
- The wait point refers to the Event's latest record at the time of submission, and follows the ordinary vs. IPC submission, rejection-reporting, and concurrent IPC wait limit semantics described in [axclrtStreamWaitEvent](#axclrtStreamWaitEvent).
- A successful return for an ordinary Event means only that the wait request was sent to the Device; this function does not wait for Device execution to finish or for a Worker enqueue acknowledgment (IPC Events still wait for enqueue acknowledgment, and all submissions remain subject to Host send-path backpressure).
- The specified Stream starts waiting for the Event when it reaches an accepted wait point, and subsequent tasks do not execute while it waits. The timeout starts at that point. A wait timeout is recorded as an asynchronous Stream execution error and is returned by a later synchronization of that Stream.
- Multiple Streams can wait on the same Event. See [Event semantics](../arch/concept.md#EVENT).

#### Remark

- [axclrtStreamWaitEvent](#axclrtStreamWaitEvent)

<br>

<a id="axclrtSynchronizeEvent"></a>

### axclrtSynchronizeEvent

Block the current Host thread until an Event is signaled.

#### Function

```c
AXCL_EXPORT axclError axclrtSynchronizeEvent(axclrtEvent event);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| event | in | Event to wait for. |

#### Returns

- `AXCL_SUCC`: The Event was signaled.
- `others`: Failure.

#### Note

- Waits for the Event's latest record at the time of the call. Returns immediately if the Event has never been recorded or that record has already ended, and fails if an ordinary Event's latest record was rejected before enqueue.
- Multiple Host threads may synchronize on the same Event at the same time.
- Unlike this function, [axclrtStreamWaitEvent](#axclrtStreamWaitEvent) does not wait for Device execution to finish; it inserts a wait point into the specified Stream (ordinary Events do not wait for enqueue acknowledgment, whereas IPC Events do).
- For IPC Events, snapshot timing, concurrent Record ordering, and the concurrent wait limit follow [axclrtStreamWaitEvent](#axclrtStreamWaitEvent).

#### Remark

- [axclrtStreamWaitEvent](#axclrtStreamWaitEvent)
- [axclrtSynchronizeEventWithTimeout](#axclrtSynchronizeEventWithTimeout)

<br>

<a id="axclrtSynchronizeEventWithTimeout"></a>

### axclrtSynchronizeEventWithTimeout

Block the current Host thread until an Event is signaled or the timeout expires.

#### Function

```c
AXCL_EXPORT axclError axclrtSynchronizeEventWithTimeout(axclrtEvent event, int32_t timeout);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| event | in | Event to wait for. |
| timeout | in | Timeout in milliseconds. A negative value, such as -1, waits indefinitely. |

#### Returns

- `AXCL_SUCC`: The Event was signaled within the timeout.
- `others`: Failure.

#### Note

- Waits for the Event's latest record at the time of the call, as for [axclrtSynchronizeEvent](#axclrtSynchronizeEvent).
- The timeout counts from the call, including the time to send the request to the Device. A timeout of 0 only queries the status once.
- If the latest record does not end within the timeout, this function fails.
- A timeout does not modify or destroy the Event; the caller may call this function again to keep waiting.
- Multiple Host threads may synchronize on the same Event at the same time.
- Unlike this function, [axclrtStreamWaitEvent](#axclrtStreamWaitEvent) does not wait for Device execution to finish; it inserts a wait point into the specified Stream (ordinary Events do not wait for enqueue acknowledgment, whereas IPC Events do).
- For IPC Events, snapshot timing, concurrent Record ordering, and the concurrent wait limit follow [axclrtStreamWaitEvent](#axclrtStreamWaitEvent).

#### Remark

- [axclrtSynchronizeEvent](#axclrtSynchronizeEvent)
- [axclrtStreamWaitEventWithTimeout](#axclrtStreamWaitEventWithTimeout)
