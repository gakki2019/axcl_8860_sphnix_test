# System

## Index

- [axclFinalize](#axclFinalize): Deinitialize the AXCL runtime.
- [axclInit](#axclInit): Initialize the AXCL runtime.

<br>

## API

<a id="axclFinalize"></a>

### axclFinalize

Deinitialize the AXCL runtime.

#### Function

```c
AXCL_EXPORT axclError axclFinalize(void);
```

#### Parameters

N/A

#### Returns

- `AXCL_SUCC`: The runtime reference was released, or no reference was held.
- `others`: Failure.

#### Note

- [axclFinalize](#axclFinalize) must be called explicitly before process exit. Every successful call to [axclInit](#axclInit) increments the internal reference count and must have a matching call to [axclFinalize](#axclFinalize). A failed [axclInit](#axclInit) does not require a matching call.
- Do not call this function during C++ static or global object destruction, where AXCL runtime dependencies may already have been destroyed.
- Serialize this call with [axclrtMallocHost](memory_api.md#axclrtMallocHost) and [axclrtFreeHost](memory_api.md#axclrtFreeHost) calls in the process.
- Returns [AXCL_ERR_RT_UNSUPPORT](reference/error.md#AXCL_ERR_RT_UNSUPPORT) if called from inside the device state callback registered with [axclrtRegDeviceStateCallback](device_api.md#axclrtRegDeviceStateCallback).
- Releasing the last reference fails if user-created Contexts or Streams remain, including those still held by CCL communicators that have not been finalized. On failure, the reference is kept; fix the cause, such as destroying the remaining objects, and call this function again.

#### Remark

- [axclInit](#axclInit)

<br>

<a id="axclInit"></a>

### axclInit

Initialize the AXCL runtime.

#### Function

```c
AXCL_EXPORT axclError axclInit(const char *json);
```

#### Parameters

| Name | Direction | Description |
|---|---|---|
| json | in | JSON configuration file path or JSON content string. A value whose first non-whitespace character is `{` or `[` is parsed as JSON content; any other value must be the path of an existing regular file. NULL or an empty string uses the default configuration. |

#### Returns

- `AXCL_SUCC`: The runtime was initialized, or its reference count was incremented.
- `others`: Failure.

#### Example

```c
 axclInit("");
 // Call other AXCL APIs.
 axclFinalize();
```

#### Note

- This function must be called before using other AXCL APIs.
- The runtime lifecycle is reference-counted: each successful [axclInit](#axclInit) increments the reference count and [axclFinalize](#axclFinalize) decrements it. Resources are released only when the count reaches zero.
- A failed [axclInit](#axclInit) does not acquire a reference and must not be paired with [axclFinalize](#axclFinalize).
- A process may call [axclInit](#axclInit) multiple times, but each successful call must be paired with [axclFinalize](#axclFinalize)(). For example:

  ```c
      axclInit("") -> axclFinalize() -> axclInit("") -> axclFinalize()
      axclInit("") -> axclInit("") -> axclFinalize() -> axclFinalize()
  ```
- [axclInit](#axclInit) and [axclFinalize](#axclFinalize) are thread-safe. Initialization and cleanup in the main thread are recommended.
- Returns [AXCL_ERR_RT_UNSUPPORT](reference/error.md#AXCL_ERR_RT_UNSUPPORT) if called from inside the device state callback registered with [axclrtRegDeviceStateCallback](device_api.md#axclrtRegDeviceStateCallback).
- The reference count must be zero before process exit; otherwise, a joinable runtime thread may cause abnormal process termination during static object destruction.
- Configuration is loaded only while the reference count is zero. A successful call changes the count from zero to one; later calls do not reload configuration until the count returns to zero:

  ```c
      axclInit("config1.json") // Loads config1.json
      axclInit("config2.json") // Does not load config2.json
      axclFinalize()
      axclFinalize()
      axclInit("config3.json") // Loads config3.json
      axclFinalize()
  ```
- An invalid JSON string or an unreadable configuration path makes this function fail. Runtime initialization is not attempted, and the reference count remains zero.

#### JSON

- `dma buf size`: DMA buffer size in bytes for the device connection, given as a number or a numeric string. The default is 4194304. Values smaller than 1048576 are ignored and the default is used.

  ```json
   {
    "dma buf size": 4194304
   }
  ```
