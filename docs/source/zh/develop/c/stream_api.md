# 流

## 1. 目录

- [axclrtCreateStream](#axclrtCreateStream)：创建 Stream。
- [axclrtDestroyStream](#axclrtDestroyStream)：销毁由 [axclrtCreateStream](#axclrtCreateStream) 创建的 Stream。
- [axclrtDestroyStreamForce](#axclrtDestroyStreamForce)：直接销毁 Stream，不等待已提交的任务完成。
- [axclrtStreamQuery](#axclrtStreamQuery)：查询指定 Stream 中是否有未完成的任务。
- [axclrtSynchronizeStream](#axclrtSynchronizeStream)：阻塞等待本次调用前已提交到 Stream 的所有任务完成。
- [axclrtSynchronizeStreamWithTimeout](#axclrtSynchronizeStreamWithTimeout)：在指定超时时间内，阻塞等待本次调用前已提交到 Stream 的所有任务完成。

<br>

## 2. API

<a id="axclrtCreateStream"></a>

### 2.1. axclrtCreateStream

创建 Stream。

#### 2.1.1. 函数

```c
AXCL_EXPORT axclError axclrtCreateStream(axclrtStream *stream);
```

#### 2.1.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| stream | out | 成功时返回创建的 Stream 句柄。不能为 NULL。 |

#### 2.1.3. 返回值

- `AXCL_SUCC`：成功创建 Stream。
- 其他错误：失败。

#### 2.1.4. 说明

- Stream 创建在调用线程的当前 Context 中。调用线程没有当前 Context 时，本函数失败。
- 同一 Stream 中的任务按照提交顺序执行，不同 Stream 之间默认不保证任务的执行先后顺序。
- 如需在不同 Stream 之间进行同步，请使用 [Event 语义](../arch/concept.md#EVENT)。
- 调用 [axclrtDestroyContext](context_api.md#axclrtDestroyContext) 前，必须先销毁该 Context 中所有显式创建的 Stream。

#### 2.1.5. 参考

- [Stream 语义](../arch/concept.md#STREAM)
- [axclrtDestroyStream](#axclrtDestroyStream)

<br>

<a id="axclrtDestroyStream"></a>

### 2.2. axclrtDestroyStream

销毁由 [axclrtCreateStream](#axclrtCreateStream) 创建的 Stream。

如果其中有未完成的任务，本函数会阻塞，待任务完成后再将其销毁。

#### 2.2.1. 函数

```c
AXCL_EXPORT axclError axclrtDestroyStream(axclrtStream stream);
```

#### 2.2.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| stream | in | [axclrtCreateStream](#axclrtCreateStream) 返回的 Stream 句柄。 |

#### 2.2.3. 返回值

- `AXCL_SUCC`：成功同步并销毁 Stream。
- 其他错误：失败。

#### 2.2.4. 说明

- 本函数只能销毁由 [axclrtCreateStream](#axclrtCreateStream) 显式创建的 Stream，不能销毁默认 Stream，运行时会在销毁其所属 Context 时一并销毁默认 Stream。
- 本函数在销毁 Stream 前，会阻塞等待此前提交到该 Stream 的任务全部完成。
- 如果该 Stream 持有尚未返回的异步任务错误（参见 [axclrtSynchronizeStream](#axclrtSynchronizeStream)），本函数返回该错误，且不销毁 Stream。错误返回后即被清除，再次调用本函数即可销毁该 Stream。
- 如果设备已离线，本函数不等待即释放 Stream，因为其未完成的任务已被中止。
- 如果等待任务期间设备离线，本函数返回 [AXCL_ERR_RT_DEVICE_OFFLINE](reference/error.md#AXCL_ERR_RT_DEVICE_OFFLINE)。此时 Stream 仍已释放，无需再次调用本函数。
- 设备端销毁 Stream 失败时，本函数返回设备端错误码。

#### 2.2.5. 参考

- [axclrtDestroyStreamForce](#axclrtDestroyStreamForce)
- [axclrtSynchronizeStream](#axclrtSynchronizeStream)
- [axclrtDestroyContext](context_api.md#axclrtDestroyContext)

<br>

<a id="axclrtDestroyStreamForce"></a>

### 2.3. axclrtDestroyStreamForce

直接销毁 Stream，不等待已提交的任务完成。

#### 2.3.1. 函数

```c
AXCL_EXPORT axclError axclrtDestroyStreamForce(axclrtStream stream);
```

#### 2.3.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| stream | in | [axclrtCreateStream](#axclrtCreateStream) 返回的 Stream 句柄。 |

#### 2.3.3. 返回值

- `AXCL_SUCC`：成功销毁 Stream。
- 其他错误：失败。

#### 2.3.4. 说明

- 与 [axclrtDestroyStream](#axclrtDestroyStream) 不同，本函数不会等待已提交的任务完成。
- 尚未完成的任务可能被丢弃，本函数也不会返回已保存的异步任务错误。
- 设备端销毁 Stream 失败时，本函数返回设备端错误码。

#### 2.3.5. 参考

- [axclrtDestroyStream](#axclrtDestroyStream)

<br>

<a id="axclrtStreamQuery"></a>

### 2.4. axclrtStreamQuery

查询指定 Stream 中是否有未完成的任务。

#### 2.4.1. 函数

```c
AXCL_EXPORT axclError axclrtStreamQuery(axclrtStream stream, axclrtStreamStatus *status);
```

#### 2.4.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| stream | in | [axclrtCreateStream](#axclrtCreateStream) 返回的 Stream 句柄。 |
| status | out | 成功时返回 Stream 的任务完成状态。不能为 NULL。 |

#### 2.4.3. 返回值

- `AXCL_SUCC`：成功返回 Stream 的任务完成状态。
- 其他错误：失败。

#### 2.4.4. 说明

- 本函数不阻塞。[AXCL_STREAM_STATUS_COMPLETE](reference/enum.md#AXCL_STREAM_STATUS_COMPLETE) 表示提交到该 Stream 的所有任务均已完成；[AXCL_STREAM_STATUS_NOT_READY](reference/enum.md#AXCL_STREAM_STATUS_NOT_READY) 表示至少有一个任务尚未完成。
- 本函数不报告异步任务错误；如需获取这些错误，请使用 [axclrtSynchronizeStream](#axclrtSynchronizeStream)。

<br>

<a id="axclrtSynchronizeStream"></a>

### 2.5. axclrtSynchronizeStream

阻塞等待本次调用前已提交到 Stream 的所有任务完成。

#### 2.5.1. 函数

```c
AXCL_EXPORT axclError axclrtSynchronizeStream(axclrtStream stream);
```

#### 2.5.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| stream | in | [axclrtCreateStream](#axclrtCreateStream) 返回的 Stream 句柄。 |

#### 2.5.3. 返回值

- `AXCL_SUCC`：Stream 中此前提交的所有任务均成功完成。
- 其他错误：失败。

#### 2.5.4. 说明

- 提交到 Stream 的异步任务（如 [axclrtEngineExecuteAsync](engine_api.md#axclrtEngineExecuteAsync)）出错时，错误由本接口返回，而不是由提交接口返回。其中包括 Stream 任务队列已满、任务被 Device 拒绝的情况。只返回第一个此类错误，返回后即清除。
- 记录到此类错误后，Stream 中尚未开始执行的任务都会被跳过，直到本接口返回该错误。
- Device 侧产生的 AXCL 错误码 bit[23:16] 为 [AXCL_ID_DEVICE](reference/macro.md#AXCL_ID_DEVICE)，而不是 [AXCL_ID_HOST](reference/macro.md#AXCL_ID_HOST)，因此与 Host 应用中展开的同名错误码宏不相等。判断错误类型时请比较 bit[15:0]。

#### 2.5.5. 参考

- [axclrtSynchronizeStreamWithTimeout](#axclrtSynchronizeStreamWithTimeout)

<br>

<a id="axclrtSynchronizeStreamWithTimeout"></a>

### 2.6. axclrtSynchronizeStreamWithTimeout

在指定超时时间内，阻塞等待本次调用前已提交到 Stream 的所有任务完成。

#### 2.6.1. 函数

```c
AXCL_EXPORT axclError axclrtSynchronizeStreamWithTimeout(axclrtStream stream, int32_t timeout);
```

#### 2.6.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| stream | in | [axclrtCreateStream](#axclrtCreateStream) 返回的 Stream 句柄。 |
| timeout | in | 超时时间，单位为毫秒。负数（如 `-1`）表示无限期等待。 |

#### 2.6.3. 返回值

- `AXCL_SUCC`：Stream 中此前提交的所有任务均在超时时间内成功完成。
- 其他错误：失败。

#### 2.6.4. 说明

- 等待超时不会取消已提交的任务。
- 异步任务错误的上报方式与 [axclrtSynchronizeStream](#axclrtSynchronizeStream) 相同。

#### 2.6.5. 参考

- [axclrtSynchronizeStream](#axclrtSynchronizeStream)
