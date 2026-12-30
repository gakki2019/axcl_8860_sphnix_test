# Engine

## 1. 目录

- [axclrtEngineCreateContext](#axclrtEngineCreateContext)：为已加载的模型创建独立的 Engine 执行 Context。
- [axclrtEngineCreateIO](#axclrtEngineCreateIO)：根据模型 IO 元数据创建 Host 侧 IO 绑定对象。
- [axclrtEngineDestroyIO](#axclrtEngineDestroyIO)：销毁由 [axclrtEngineCreateIO](#axclrtEngineCreateIO) 创建的 IO 绑定对象。
- [axclrtEngineDestroyIOInfo](#axclrtEngineDestroyIOInfo)：销毁由 [axclrtEngineGetIOInfo](#axclrtEngineGetIOInfo) 创建的 IO 元数据对象。
- [axclrtEngineDestroyIOInfoV2](#axclrtEngineDestroyIOInfoV2)：释放 axclrtEngineGetIOInfoV2 返回的元数据，包括其中所有嵌套数组和名称。
- [axclrtEngineExecute](#axclrtEngineExecute)：在当前 Runtime Context 的默认 Stream 上同步执行模型推理。
- [axclrtEngineExecuteAsync](#axclrtEngineExecuteAsync)：向 Stream 提交模型推理任务。
- [axclrtEngineExecuteAsyncV2](#axclrtEngineExecuteAsyncV2)：向 Stream 提交模型推理任务，并在 Native 异步引擎上运行。
- [axclrtEngineExecuteV2](#axclrtEngineExecuteV2)：提交完整的 IO 绑定，并在默认 Stream 上同步执行。
- [axclrtEngineFinalize](#axclrtEngineFinalize)：已废弃的兼容性空实现；Engine 由设备侧 Worker 自动反初始化。
- [axclrtEngineGetAffinity](#axclrtEngineGetAffinity)：获取已加载模型的 NPU 核亲和性掩码。
- [axclrtEngineGetContextAffinity](#axclrtEngineGetContextAffinity)：获取指定 Engine Context 的亲和性；当前版本不支持此操作。
- [axclrtEngineGetIOInfo](#axclrtEngineGetIOInfo)：创建描述已加载模型输入和输出的 Host 侧 IO 元数据对象。
- [axclrtEngineGetIOInfoV2](#axclrtEngineGetIOInfoV2)：使用现有 Native 结构体获取默认 group 的完整 Tensor 元数据。
- [axclrtEngineGetInputBufferByIndex](#axclrtEngineGetInputBufferByIndex)：获取指定输入索引保存的缓冲区绑定。
- [axclrtEngineGetInputBufferByName](#axclrtEngineGetInputBufferByName)：获取指定输入张量名称保存的缓冲区绑定。
- [axclrtEngineGetInputDataLayout](#axclrtEngineGetInputDataLayout)：获取输入张量的数据布局。
- [axclrtEngineGetInputDataType](#axclrtEngineGetInputDataType)：获取输入张量的数据类型。
- [axclrtEngineGetInputDims](#axclrtEngineGetInputDims)：获取指定 shape group 中输入张量的维度。
- [axclrtEngineGetInputIndexByName](#axclrtEngineGetInputIndexByName)：根据名称查找输入张量索引。
- [axclrtEngineGetInputNameByIndex](#axclrtEngineGetInputNameByIndex)：根据索引获取输入张量名称。
- [axclrtEngineGetInputSizeByIndex](#axclrtEngineGetInputSizeByIndex)：获取指定 shape group 中模型输入所需的缓冲区大小。
- [axclrtEngineGetModelCompilerVersion](#axclrtEngineGetModelCompilerVersion)：获取已加载模型中记录的编译工具链版本。
- [axclrtEngineGetModelType](#axclrtEngineGetModelType)：获取模型文件的 NPU 核数分类。
- [axclrtEngineGetModelTypeFromMem](#axclrtEngineGetModelTypeFromMem)：获取 Device 内存中模型数据的 NPU 核数分类。
- [axclrtEngineGetModelTypeFromModelId](#axclrtEngineGetModelTypeFromModelId)：获取已加载模型的 NPU 核数分类。
- [axclrtEngineGetNumInputs](#axclrtEngineGetNumInputs)：获取 IO 元数据对象中的模型输入数量。
- [axclrtEngineGetNumOutputs](#axclrtEngineGetNumOutputs)：获取 IO 元数据对象中的模型输出数量。
- [axclrtEngineGetOutputBufferByIndex](#axclrtEngineGetOutputBufferByIndex)：获取指定输出索引保存的缓冲区绑定。
- [axclrtEngineGetOutputBufferByName](#axclrtEngineGetOutputBufferByName)：获取指定输出张量名称保存的缓冲区绑定。
- [axclrtEngineGetOutputDataLayout](#axclrtEngineGetOutputDataLayout)：获取输出张量的数据布局。
- [axclrtEngineGetOutputDataType](#axclrtEngineGetOutputDataType)：获取输出张量的数据类型。
- [axclrtEngineGetOutputDims](#axclrtEngineGetOutputDims)：获取指定 shape group 中输出张量的维度。
- [axclrtEngineGetOutputIndexByName](#axclrtEngineGetOutputIndexByName)：根据名称查找输出张量索引。
- [axclrtEngineGetOutputNameByIndex](#axclrtEngineGetOutputNameByIndex)：根据索引获取输出张量名称。
- [axclrtEngineGetOutputSizeByIndex](#axclrtEngineGetOutputSizeByIndex)：获取指定 shape group 中模型输出所需的缓冲区大小。
- [axclrtEngineGetShapeGroupsCount](#axclrtEngineGetShapeGroupsCount)：获取 IO 元数据对象中的 shape group 数量。
- [axclrtEngineGetUsage](#axclrtEngineGetUsage)：获取模型文件的 Engine 内存用量。
- [axclrtEngineGetUsageFromMem](#axclrtEngineGetUsageFromMem)：获取 Device 内存中模型数据的 Engine 内存用量。
- [axclrtEngineGetUsageFromModelId](#axclrtEngineGetUsageFromModelId)：获取已加载模型的 Engine 内存用量。
- [axclrtEngineGetVNpuKind](#axclrtEngineGetVNpuKind)：获取当前 Context 所属设备上 Engine 的 VNPU 模式。
- [axclrtEngineInit](#axclrtEngineInit)：已废弃的兼容性空实现；Engine 由设备侧 Worker 自动初始化。
- [axclrtEngineLoadFromFile](#axclrtEngineLoadFromFile)：从 Host 文件向当前设备的 Engine 加载离线模型。
- [axclrtEngineLoadFromMem](#axclrtEngineLoadFromMem)：从 Device 内存向当前设备的 Engine 加载离线模型。
- [axclrtEngineLoadFromHostMem](#axclrtEngineLoadFromHostMem)：从 Host 内存向当前设备的 Engine 加载离线模型。
- [axclrtEngineRunAsync](#axclrtEngineRunAsync)：在有序 Runtime Stream 上异步提交模型推理，无需 Engine Context。
- [axclrtEngineSetAffinity](#axclrtEngineSetAffinity)：设置已加载模型的 NPU 核亲和性掩码。
- [axclrtEngineSetContextAffinity](#axclrtEngineSetContextAffinity)：设置指定 Engine Context 的亲和性；当前版本不支持此操作。
- [axclrtEngineSetDynamicBatchSize](#axclrtEngineSetDynamicBatchSize)：在 IO 绑定对象中保存后续推理使用的动态 batch 大小。
- [axclrtEngineSetInputBufferByIndex](#axclrtEngineSetInputBufferByIndex)：根据索引为输入绑定 Device 缓冲区。
- [axclrtEngineSetInputBufferByName](#axclrtEngineSetInputBufferByName)：根据张量名称为输入绑定 Device 缓冲区。
- [axclrtEngineSetOutputBufferByIndex](#axclrtEngineSetOutputBufferByIndex)：根据索引为输出绑定 Device 缓冲区。
- [axclrtEngineSetOutputBufferByName](#axclrtEngineSetOutputBufferByName)：根据张量名称为输出绑定 Device 缓冲区。
- [axclrtEngineUnload](#axclrtEngineUnload)：从当前设备的 Engine 中卸载模型。

<br>

## 2. API

<a id="axclrtEngineCreateContext"></a>

### 2.1. axclrtEngineCreateContext

为已加载的模型创建独立的 Engine 执行 Context。

#### 2.1.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineCreateContext(uint64_t modelId, uint64_t *contextId);
```

#### 2.1.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| modelId | in | 已加载的模型 ID。 |
| contextId | out | 成功时返回非零的 Engine Context ID。不能为 NULL。 |

#### 2.1.3. 返回值

- `AXCL_SUCC`：成功创建 Engine Context。
- 其他错误：失败。

#### 2.1.4. 说明

一个模型可以创建多个 Engine Context，每个 Engine Context 具有独立的执行状态。Engine Context 没有单独的销毁接口；通过 [axclrtEngineUnload](#axclrtEngineUnload) 卸载模型后，其 Engine Context ID 失效。本接口中的 Engine Context 与 [axclrtCreateContext](context_api.md#axclrtCreateContext) 创建的 Runtime Context 是两种不同的对象。失败时，`contextId` 指向的输出值保持不变；请求发出后发生的失败不能确认 Device 是否已创建 Context。

#### 2.1.5. 参考

- [axclrtEngineLoadFromFile](#axclrtEngineLoadFromFile)
- [axclrtEngineLoadFromMem](#axclrtEngineLoadFromMem)

<br>

<a id="axclrtEngineCreateIO"></a>

### 2.2. axclrtEngineCreateIO

根据模型 IO 元数据创建 Host 侧 IO 绑定对象。

#### 2.2.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineCreateIO(axclrtEngineIOInfo ioInfo, axclrtEngineIO *io);
```

#### 2.2.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| ioInfo | in | 有效的 IO 元数据句柄。 |
| io | out | 成功时返回创建的 IO 绑定句柄。不能为 NULL。 |

#### 2.2.3. 返回值

- `AXCL_SUCC`：成功创建 IO 绑定对象。
- 其他错误：失败。

#### 2.2.4. 说明

新对象为每个输入和输出创建一个未绑定条目，缓冲区地址和大小均初始化为 0，动态 batch 大小也初始化为 0。对象会复制张量名称和数量，因此本函数成功后可以销毁 `ioInfo`。不再使用返回的 IO 对象时，通过 [axclrtEngineDestroyIO](#axclrtEngineDestroyIO) 销毁。

<br>

<a id="axclrtEngineDestroyIO"></a>

### 2.3. axclrtEngineDestroyIO

销毁由 [axclrtEngineCreateIO](#axclrtEngineCreateIO) 创建的 IO 绑定对象。

#### 2.3.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineDestroyIO(axclrtEngineIO io);
```

#### 2.3.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| io | in | 待销毁的 IO 绑定句柄。不能为 NULL。 |

#### 2.3.3. 返回值

- `AXCL_SUCC`：成功销毁 IO 绑定对象。
- 其他错误：失败。

#### 2.3.4. 说明

本函数不会释放对象中记录的 Device 缓冲区，这些缓冲区仍由调用者管理。本函数成功后，`io` 失效。

<br>

<a id="axclrtEngineDestroyIOInfo"></a>

### 2.4. axclrtEngineDestroyIOInfo

销毁由 [axclrtEngineGetIOInfo](#axclrtEngineGetIOInfo) 创建的 IO 元数据对象。

#### 2.4.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineDestroyIOInfo(axclrtEngineIOInfo ioInfo);
```

#### 2.4.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| ioInfo | in | 待销毁的 IO 元数据句柄。不能为 NULL。 |

#### 2.4.3. 返回值

- `AXCL_SUCC`：成功销毁 IO 元数据对象。
- 其他错误：失败。

#### 2.4.4. 说明

本函数成功后，`ioInfo` 以及通过该对象获取的所有名称指针均失效。

<br>

<a id="axclrtEngineDestroyIOInfoV2"></a>

### 2.5. axclrtEngineDestroyIOInfoV2

释放 axclrtEngineGetIOInfoV2 返回的元数据，包括其中所有嵌套数组和名称。

#### 2.5.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineDestroyIOInfoV2(AX_ENGINE_IO_INFO_T *ioInfo);
```

#### 2.5.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| ioInfo | in | 由 axclrtEngineGetIOInfoV2 返回的元数据。不能为 NULL。 |

#### 2.5.3. 返回值

- 成功时返回 AXCL_SUCC，否则返回错误码。

#### 2.5.4. 说明

只能释放一次。不得传入调用者自有的对象或 Native AX_ENGINE_GetIOInfo 的结果。本调用不释放 Tensor 缓冲区。不再有描述引用其存储时，即可释放元数据。

<br>

<a id="axclrtEngineExecute"></a>

### 2.6. axclrtEngineExecute

在当前 Runtime Context 的默认 Stream 上同步执行模型推理。

#### 2.6.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineExecute(uint64_t modelId, uint64_t contextId, uint32_t group, axclrtEngineIO io);
```

#### 2.6.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| modelId | in | 已加载的模型 ID。 |
| contextId | in | 为 modelId 创建的 Engine Context ID。 |
| group | in | Shape group 索引，从 0 开始。当前未使用。 |
| io | in | 包含全部必需 Device 缓冲区的 IO 绑定对象。不能为 NULL。 |

#### 2.6.3. 返回值

- `AXCL_SUCC`：推理执行成功并已完成。
- 其他错误：失败。

#### 2.6.4. 说明

- 调用者必须为全部输入和输出绑定满足大小要求的有效缓冲区，并确保模型、Engine Context、IO 对象和 Device 缓冲区在本函数返回前始终有效。`io` 中的每个输入和输出都必须绑定到与默认 Stream 位于同一设备的 Device 内存，否则本函数失败，且不会发送请求。
- Device 端产生的错误按原值返回，可用 [axclrtGetErrorString](other_api.md#axclrtGetErrorString) 解析。其他等待 Device 响应的同步 Engine 接口也按同样方式返回 Device 错误；异步 Engine 接口的 Device 执行错误通过 Stream 同步返回，具体行为见相应接口说明。
- 通过 [axclrtMemMapDevAddr](memory_api.md#axclrtMemMapDevAddr) 登记的缓冲区，在通过 Host 对物理地址、登记范围和设备归属的检查后，可以绑定为输入或输出。登记和底层内存必须保持有效，直到函数返回。迁移到 [axclrtEngineExecuteV2](#axclrtEngineExecuteV2) 或 [axclrtEngineExecuteAsyncV2](#axclrtEngineExecuteAsyncV2) 时，请使用 Runtime 分配或通过 IPC 导入的缓冲区。由于外部登记的缓冲区缓存属性未知，两个 V2 接口都会在 Host 侧拒绝这类外部登记。

<br>

<a id="axclrtEngineExecuteAsync"></a>

### 2.7. axclrtEngineExecuteAsync

向 Stream 提交模型推理任务。

#### 2.7.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineExecuteAsync(uint64_t modelId, uint64_t contextId, uint32_t group, axclrtEngineIO io, axclrtStream stream);
```

#### 2.7.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| modelId | in | 已加载的模型 ID。 |
| contextId | in | 为 modelId 创建的 Engine Context ID。 |
| group | in | Shape group 索引，从 0 开始。当前未使用。 |
| io | in | 包含全部必需 Device 缓冲区的 IO 绑定对象。不能为 NULL。 |
| stream | in | 接收推理任务的 Stream。传入 NULL 时使用当前 Runtime Context 的默认 Stream。 |

#### 2.7.3. 返回值

- `AXCL_SUCC`：成功提交推理任务。
- 其他错误：失败。

#### 2.7.4. 说明

- 成功返回仅表示请求已发送到 Device，不表示推理已经完成，也不表示 Device 已接受该请求。在 Stream 完成前，必须确保模型、Engine Context 和所有已绑定的 Device 缓冲区始终有效。
- `io` 中的缓冲区绑定和 batch 大小在提交请求时即被记录，因此本函数返回后可以修改或销毁 `io`，不会影响已提交的请求。
- `io` 中的每个输入和输出都必须绑定到与 `stream` 位于同一设备的 Device 内存，否则本函数失败，且不会发送请求。
- Device 侧检测到的错误（包括 Stream 任务队列已满导致请求被拒绝）由该 Stream 的下一次 [axclrtSynchronizeStream](stream_api.md#axclrtSynchronizeStream) 或 [axclrtSynchronizeStreamWithTimeout](stream_api.md#axclrtSynchronizeStreamWithTimeout) 返回。该 Stream 中尚未开始执行的任务（Event 的记录点和等待点除外）会被跳过，直到该次同步返回此错误。
- 例外：如果 Device 无法为该请求获取其 Context 或 Stream（例如资源不足），请求会被丢弃而不执行，后续同步也不会报告错误。

#### 2.7.5. 参考

- [axclrtEngineExecute](#axclrtEngineExecute)
- [axclrtSynchronizeStream](stream_api.md#axclrtSynchronizeStream)

<br>

<a id="axclrtEngineExecuteAsyncV2"></a>

### 2.8. axclrtEngineExecuteAsyncV2

向 Stream 提交模型推理任务，并在 Native 异步引擎上运行。

与 [axclrtEngineExecuteAsync](#axclrtEngineExecuteAsync) 不同，推理不占住 Stream：Native 引擎接受任务后，Stream 上后续的 ExecuteAsyncV2 在推理运行期间继续提交，其他命令则在 Device 上等待它结束。

#### 2.8.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineExecuteAsyncV2(uint64_t modelId, uint64_t contextId, uint32_t group, const AX_ENGINE_IO_T *io, axclrtStream stream);
```

#### 2.8.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| modelId | in | 已加载的模型 ID。 |
| contextId | in | 为 `modelId` 创建的 Engine Context ID。 |
| group | in | Shape group 索引。必须为 0：只支持默认 shape group。 |
| io | in | 调用者持有、包含设备内存地址的完整 IO 描述。不能为 NULL。 |
| stream | in | 接收推理请求的 Stream。传入 NULL 时使用当前 Runtime Context 的默认 Stream。 |

#### 2.8.3. 返回值

- `AXCL_SUCC`：推理请求已成功提交。
- 其他错误：失败。

#### 2.8.4. 说明

- 不支持包含多个 shape group 的模型；Native 引擎会拒绝此类模型，该错误由 `stream` 上的下一次 [axclrtSynchronizeStream](stream_api.md#axclrtSynchronizeStream) 返回。
- `stream` 上的后续命令在 Device 上排在本次推理之后。除 ExecuteAsyncV2 和 [axclrtRecordEvent](event_api.md#axclrtRecordEvent) 外的命令（例如用 [axclrtMemcpyAsync](memory_api.md#axclrtMemcpyAsync) 拷贝输出），要等 `stream` 上此前提交的推理全部结束后才开始，二者之间无需 Event 或 Host 同步。`stream` 上连续的 ExecuteAsyncV2 仍可同时在途。
- Host 调用本身不等待。读取该拷贝写入的 Host 内存前，仍需等待拷贝完成，例如等待在拷贝之后记录的 Event，或调用 [axclrtSynchronizeStream](stream_api.md#axclrtSynchronizeStream)。在其他 Stream 上读取输出的命令，仍需通过 [axclrtStreamWaitEvent](event_api.md#axclrtStreamWaitEvent) 等待在本调用之后于 `stream` 上记录的 Event。
- 本调用之后在 `stream` 上记录的 Event 只有在本次推理结束后才完成，[axclrtSynchronizeStream](stream_api.md#axclrtSynchronizeStream) 也只有在其结束后才返回。Event 完成不表示推理成功；推理错误（包括 Native 引擎的拒绝）由 `stream` 上的下一次 [axclrtSynchronizeStream](stream_api.md#axclrtSynchronizeStream) 或 [axclrtSynchronizeStreamWithTimeout](stream_api.md#axclrtSynchronizeStreamWithTimeout) 返回。
- 例外：如果 Device 无法为该请求获取其 Context 或 Stream（例如资源不足），请求会被丢弃而不执行，后续同步也不会报告错误。
- 同一 Stream 和同一 Engine Context 上的推理依次执行。在多个 Stream 上同时使用同一个 Engine Context 时，需要应用通过 Event 确定它们的先后顺序。
- 在推理结束前，模型、Engine Context 和所有已绑定的 Device 缓冲区必须保持有效。等待超时不会取消推理。
- IO 字段约定与 axclrtEngineExecuteV2 相同。设备内存地址绑定在 Host 上一次性解析，包括设备和范围检查。调用者仍负责所有缓冲区的生命周期。
- AX_ENGINE_IO_T 不携带 cache 属性。Runtime 从输出设备内存地址获取 cached 标志，Worker 据此选择 Native SHARED_CACHED 或 SHARED_UNCACHED。Native 校验输出地址和内存支持情况；没有 Device VA 的输出会被拒绝。Native 错误在同步时报告。RT 拥有的内存通过 RT 释放。
- 需要配套的 Host Runtime 和支持聚合 IO 与输出 cache 属性的 Worker。
- 本聚合入口将 ExecuteAsyncV2 原先的 axclrtEngineIO 参数替换为 AX_ENGINE_IO_T；早期 V2 入口的调用者必须重建并迁移其 IO 描述。
- IO 描述在返回前已序列化，返回后可以复用或释放；Tensor 缓冲区必须保持有效。
- 传入 stream=NULL 时，使用 axclrtSynchronizeDevice 等待；axclrtSynchronizeStream 不接受 NULL。

#### 2.8.5. 参考

- [axclrtEngineExecuteAsync](#axclrtEngineExecuteAsync)
- [axclrtRecordEvent](event_api.md#axclrtRecordEvent)
- [axclrtStreamWaitEvent](event_api.md#axclrtStreamWaitEvent)
- [axclrtSynchronizeStream](stream_api.md#axclrtSynchronizeStream)

<br>

<a id="axclrtEngineExecuteV2"></a>

### 2.9. axclrtEngineExecuteV2

提交完整的 IO 绑定，并在默认 Stream 上同步执行。

#### 2.9.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineExecuteV2(uint64_t modelId, uint64_t contextId, uint32_t group, const AX_ENGINE_IO_T *io);
```

#### 2.9.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| modelId | in | 已加载的模型 ID。 |
| contextId | in | 为该模型创建的 Engine Context ID。 |
| group | in | Shape group 索引。当前被忽略，与 axclrtEngineExecute 相同。 |
| io | in | 调用者持有的描述，按模型顺序包含全部输入和输出。 |

#### 2.9.3. 返回值

- 推理完成时返回 AXCL_SUCC，否则返回错误码。

#### 2.9.4. 说明

不需要调用 CreateIO 或 SetBuffer。描述数组和 Device 缓冲区在返回前必须保持有效。缓冲区必须属于默认 Stream 所在的设备。本调用不分配、不复制 Tensor 数据，也不接管调用者的任何内存。每个缓冲区必须使用 phyAddr=0，并在 pVirAddr 中填写非空的设备内存地址（`devPtr`）。Host 根据该设备内存地址解析地址、范围和设备归属。非零 phyAddr 和无效设备内存地址会被拒绝。支持 RT 分配和 IPC 导入的内存；通过 axclrtMemMapDevAddr 注册的设备内存地址不受支持，因为其 cache 属性未知。没有 Device VA 的设备内存地址需要模型 / Engine 支持仅物理地址的 IO。当前不支持自定义 pStride/nStrideSize 和 pIoSetting，必须为 NULL/0。nSize 为正的 uint64 字节容量，包含所有 batch 的实际分配空间。请保留基地址用于内存释放和缓冲区生命周期管理。设备内存地址和 Device VA 都不能在 Host 上解引用。RT 模型 / Context 句柄保持不变。该描述符约定仅适用于 RT V2：不要把这些描述符直接传给 Native Engine。

<br>

<a id="axclrtEngineFinalize"></a>

### 2.10. axclrtEngineFinalize

已废弃的兼容性空实现；Engine 由设备侧 Worker 自动反初始化。

#### 2.10.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineFinalize(void);
```

#### 2.10.2. 参数

不适用

#### 2.10.3. 返回值

- `AXCL_SUCC`：始终返回。

#### 2.10.4. 说明

- 已废弃（Deprecated）：仅为保持源码与二进制兼容性保留，新代码无需调用本函数。
- 设备侧 Worker 自动管理 Engine 生命周期，并在 Worker 退出时自动反初始化 Engine。
- 本函数不向 Device 发送请求，不卸载模型，也不销毁 Host 侧 IO 元数据对象或 IO 绑定对象。调用者在释放设备前仍需通过 [axclrtEngineUnload](#axclrtEngineUnload) 卸载模型，并通过对应的销毁接口释放 Host 侧 IO 对象和显式 Stream。

<br>

<a id="axclrtEngineGetAffinity"></a>

### 2.11. axclrtEngineGetAffinity

获取已加载模型的 NPU 核亲和性掩码。

#### 2.11.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineGetAffinity(uint64_t modelId, axclrtEngineSet *set);
```

#### 2.11.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| modelId | in | 已加载的模型 ID。 |
| set | out | 成功时返回亲和性掩码。不能为 NULL。 |

#### 2.11.3. 返回值

- `AXCL_SUCC`：成功获取亲和性掩码。
- 其他错误：失败。

#### 2.11.4. 参考

- [axclrtEngineSetAffinity](#axclrtEngineSetAffinity)
- [axclrtEngineCreateContext](#axclrtEngineCreateContext)

<br>

<a id="axclrtEngineGetContextAffinity"></a>

### 2.12. axclrtEngineGetContextAffinity

获取指定 Engine Context 的亲和性；当前版本不支持此操作。

#### 2.12.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineGetContextAffinity(uint64_t modelId, uint64_t contextId, axclrtEngineSet *set);
```

#### 2.12.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| modelId | in | 已加载的模型 ID。 |
| contextId | in | Engine Context ID。 |
| set | out | 用于返回亲和性掩码；当前操作不受支持，因此不会返回有效值。不能为 NULL。 |

#### 2.12.3. 返回值

- 其他错误：当前操作不受支持，或参数无效。

#### 2.12.4. 参考

- [axclrtEngineGetAffinity](#axclrtEngineGetAffinity)
- [axclrtEngineCreateContext](#axclrtEngineCreateContext)

<br>

<a id="axclrtEngineGetIOInfo"></a>

### 2.13. axclrtEngineGetIOInfo

创建描述已加载模型输入和输出的 Host 侧 IO 元数据对象。

#### 2.13.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineGetIOInfo(uint64_t modelId, axclrtEngineIOInfo *ioInfo);
```

#### 2.13.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| modelId | in | 已加载的模型 ID。 |
| ioInfo | out | 成功时返回创建的 IO 元数据句柄。不能为 NULL。 |

#### 2.13.3. 返回值

- `AXCL_SUCC`：成功创建 IO 元数据对象。
- 其他错误：失败。

#### 2.13.4. 说明

失败时，`ioInfo` 指向的输出值保持不变。不再使用返回的句柄时，通过 [axclrtEngineDestroyIOInfo](#axclrtEngineDestroyIOInfo) 销毁。通过该对象获取的张量名称指针仅在句柄销毁前有效。Worker 会拒绝无法编码的张量元数据，例如维度超过 8 的 shape。

#### 2.13.5. 参考

- [axclrtEngineDestroyIOInfo](#axclrtEngineDestroyIOInfo)
- [axclrtEngineCreateIO](#axclrtEngineCreateIO)

<br>

<a id="axclrtEngineGetIOInfoV2"></a>

### 2.14. axclrtEngineGetIOInfoV2

使用现有 Native 结构体获取默认 group 的完整 Tensor 元数据。

#### 2.14.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineGetIOInfoV2(uint64_t modelId, AX_ENGINE_IO_INFO_T **ioInfo);
```

#### 2.14.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| modelId | in | 已加载的模型 ID。 |
| ioInfo | out | 接收 Runtime 拥有的只读元数据；失败时为 NULL。 |

#### 2.14.3. 返回值

- `AXCL_SUCC`：成功返回元数据。
- 其他错误：失败。

#### 2.14.4. 说明

使用 axclrtEngineDestroyIOInfoV2 释放。所有嵌套数组和名称在释放前保持有效。该对象独立于旧的 axclrtEngineIOInfo 句柄和 Native AX_ENGINE_GetIOInfo 的分配。使用 Native 枚举值。shape 和 stride 数组均有 nShapeSize 个元素；pStride 可以为 NULL。使用独立的 GET_INFOV2 协议，需要支持该协议的 Worker。不会自动回退到 GET_INFO；旧的元数据描述保持不变。结果包含 pInputs/nInputSize、pOutputs/nOutputSize、nMaxBatchSize 和 bDynamicBatchSize。Tensor 字段包含 pName、pShape/nShapeSize、pStride、eDataType、eLayout、eMemoryType 和 nSize。可选的 pExtraMeta 携带颜色信息，不存在时为 NULL。当前编码最多支持 8 维 shape/stride。保留字段和未传输的量化字段为零。不得修改或单独释放嵌套字段，也不得用旧的销毁接口释放该对象。

<br>

<a id="axclrtEngineGetInputBufferByIndex"></a>

### 2.15. axclrtEngineGetInputBufferByIndex

获取指定输入索引保存的缓冲区绑定。

#### 2.15.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineGetInputBufferByIndex(axclrtEngineIO io, uint32_t index, void **dataBuffer, uint64_t *size);
```

#### 2.15.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| io | in | 有效的 IO 绑定句柄。 |
| index | in | 输入索引，从 0 开始。必须小于输入数量。 |
| dataBuffer | out | 成功时返回已保存的设备内存地址。不能为 NULL。 |
| size | out | 成功时返回已保存的缓冲区大小，单位为字节。不能为 NULL。 |

#### 2.15.3. 返回值

- `AXCL_SUCC`：成功获取已保存的缓冲区绑定。
- 其他错误：失败。

#### 2.15.4. 说明

新创建的 IO 对象在相应条目完成绑定前，返回的缓冲区为 NULL、大小为 0。

<br>

<a id="axclrtEngineGetInputBufferByName"></a>

### 2.16. axclrtEngineGetInputBufferByName

获取指定输入张量名称保存的缓冲区绑定。

#### 2.16.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineGetInputBufferByName(axclrtEngineIO io, const char *name, void **dataBuffer, uint64_t *size);
```

#### 2.16.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| io | in | 有效的 IO 绑定句柄。 |
| name | in | 输入张量名称。不能为 NULL，且必须与 `io` 中的某个输入匹配。 |
| dataBuffer | out | 成功时返回已保存的设备内存地址。不能为 NULL。 |
| size | out | 成功时返回已保存的缓冲区大小，单位为字节。不能为 NULL。 |

#### 2.16.3. 返回值

- `AXCL_SUCC`：成功获取已保存的缓冲区绑定。
- 其他错误：失败。

<br>

<a id="axclrtEngineGetInputDataLayout"></a>

### 2.17. axclrtEngineGetInputDataLayout

获取输入张量的数据布局。

#### 2.17.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineGetInputDataLayout(axclrtEngineIOInfo ioInfo, uint32_t index, axclrtEngineDataLayout *layout);
```

#### 2.17.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| ioInfo | in | 有效的 IO 元数据句柄。 |
| index | in | 输入索引，从 0 开始。必须小于输入数量。 |
| layout | out | 成功时返回输入张量的数据布局。不能为 NULL。 |

#### 2.17.3. 返回值

- `AXCL_SUCC`：成功获取数据布局。
- 其他错误：失败。

<br>

<a id="axclrtEngineGetInputDataType"></a>

### 2.18. axclrtEngineGetInputDataType

获取输入张量的数据类型。

#### 2.18.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineGetInputDataType(axclrtEngineIOInfo ioInfo, uint32_t index, AX_ENGINE_DATA_TYPE_T *type);
```

#### 2.18.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| ioInfo | in | 有效的 IO 元数据句柄。 |
| index | in | 输入索引，从 0 开始。必须小于输入数量。 |
| type | out | 成功时返回输入张量的数据类型。不能为 NULL。 |

#### 2.18.3. 返回值

- `AXCL_SUCC`：成功获取数据类型。
- 其他错误：失败。

<br>

<a id="axclrtEngineGetInputDims"></a>

### 2.19. axclrtEngineGetInputDims

获取指定 shape group 中输入张量的维度。

#### 2.19.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineGetInputDims(axclrtEngineIOInfo ioInfo, uint32_t group, uint32_t index, axclrtEngineIODims *dims);
```

#### 2.19.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| ioInfo | in | 有效的 IO 元数据句柄。 |
| group | in | Shape group 索引，从 0 开始。必须小于所选张量的 shape group 数量。 |
| index | in | 输入索引，从 0 开始。必须小于输入数量。 |
| dims | out | 调用者提供的结构体，用于返回张量维度。不能为 NULL。 |

#### 2.19.3. 返回值

- `AXCL_SUCC`：成功获取张量维度。
- 其他错误：失败。

#### 2.19.4. 说明

`dims` 使用调用者提供的结构体，不会分配内存，因此无需调用释放接口。

<br>

<a id="axclrtEngineGetInputIndexByName"></a>

### 2.20. axclrtEngineGetInputIndexByName

根据名称查找输入张量索引。

#### 2.20.1. 函数

```c
AXCL_EXPORT int32_t axclrtEngineGetInputIndexByName(axclrtEngineIOInfo ioInfo, const char *name);
```

#### 2.20.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| ioInfo | in | 有效的 IO 元数据句柄。 |
| name | in | 输入张量名称。不能为 NULL。 |

#### 2.20.3. 返回值

- 成功时返回非负的输入索引；失败时（包括没有与 `name` 匹配的输入）返回负的 Engine 错误值。[axclrtGetLastError](other_api.md#axclrtGetLastError) 也会报告该错误。

<br>

<a id="axclrtEngineGetInputNameByIndex"></a>

### 2.21. axclrtEngineGetInputNameByIndex

根据索引获取输入张量名称。

#### 2.21.1. 函数

```c
AXCL_EXPORT const char* axclrtEngineGetInputNameByIndex(axclrtEngineIOInfo ioInfo, uint32_t index);
```

#### 2.21.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| ioInfo | in | 有效的 IO 元数据句柄。 |
| index | in | 输入索引，从 0 开始。必须小于输入数量。 |

#### 2.21.3. 返回值

- 成功时返回张量名称，失败时返回 NULL。返回的指针由 `ioInfo` 管理，在调用 [axclrtEngineDestroyIOInfo](#axclrtEngineDestroyIOInfo) 前有效。

#### 2.21.4. 参考

- [axclrtEngineGetInputIndexByName](#axclrtEngineGetInputIndexByName)
- [axclrtEngineGetNumInputs](#axclrtEngineGetNumInputs)

<br>

<a id="axclrtEngineGetInputSizeByIndex"></a>

### 2.22. axclrtEngineGetInputSizeByIndex

获取指定 shape group 中模型输入所需的缓冲区大小。

#### 2.22.1. 函数

```c
AXCL_EXPORT uint64_t axclrtEngineGetInputSizeByIndex(axclrtEngineIOInfo ioInfo, uint32_t group, uint32_t index);
```

#### 2.22.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| ioInfo | in | 有效的 IO 元数据句柄。 |
| group | in | Shape group 索引，从 0 开始。必须小于所选张量的 shape group 数量。 |
| index | in | 输入索引，从 0 开始。必须小于输入数量。 |

#### 2.22.3. 返回值

- 成功时返回所需大小，单位为字节。失败时返回 0。返回 0 后可立即调用 [axclrtGetLastError](other_api.md#axclrtGetLastError) 区分有效结果和失败。

<br>

<a id="axclrtEngineGetModelCompilerVersion"></a>

### 2.23. axclrtEngineGetModelCompilerVersion

获取已加载模型中记录的编译工具链版本。

#### 2.23.1. 函数

```c
AXCL_EXPORT const char* axclrtEngineGetModelCompilerVersion(uint64_t modelId);
```

#### 2.23.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| modelId | in | 已加载的模型 ID。 |

#### 2.23.3. 返回值

- 成功时返回线程局部的、以空字符结尾的版本字符串；失败时返回 NULL。同一线程后续调用本接口可能覆盖该字符串，调用者不得释放返回的指针。

#### 2.23.4. 说明

失败时可调用 [axclrtGetLastError](other_api.md#axclrtGetLastError) 获取错误码。

<br>

<a id="axclrtEngineGetModelType"></a>

### 2.24. axclrtEngineGetModelType

获取模型文件的 NPU 核数分类。

#### 2.24.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineGetModelType(const char *modelPath, axclrtEngineModelKind *modelType);
```

#### 2.24.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| modelPath | in | Host 上已存在且可读取的普通模型文件路径。不能为 NULL。 |
| modelType | out | 成功时返回模型类型。不能为 NULL。 |

#### 2.24.3. 返回值

- `AXCL_SUCC`：成功获取模型类型。
- 其他错误：失败。

#### 2.24.4. 说明

本函数会临时加载模型，并在返回前卸载该模型。

<br>

<a id="axclrtEngineGetModelTypeFromMem"></a>

### 2.25. axclrtEngineGetModelTypeFromMem

获取 Device 内存中模型数据的 NPU 核数分类。

#### 2.25.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineGetModelTypeFromMem(const void *model, uint64_t modelSize, axclrtEngineModelKind *modelType);
```

#### 2.25.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| model | in | 保存模型数据的设备内存地址。不能为 NULL。 |
| modelSize | in | 模型数据大小，单位为字节，必须大于 0。 |
| modelType | out | 成功时返回模型类型。不能为 NULL。 |

#### 2.25.3. 返回值

- `AXCL_SUCC`：成功获取模型类型。
- 其他错误：失败。

#### 2.25.4. 说明

本函数会临时加载并卸载模型。`model` 仍由调用者管理，必须属于当前设备，并在本函数返回前始终有效。

<br>

<a id="axclrtEngineGetModelTypeFromModelId"></a>

### 2.26. axclrtEngineGetModelTypeFromModelId

获取已加载模型的 NPU 核数分类。

#### 2.26.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineGetModelTypeFromModelId(uint64_t modelId, axclrtEngineModelKind *modelType);
```

#### 2.26.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| modelId | in | 已加载的模型 ID。 |
| modelType | out | 成功时返回模型类型。不能为 NULL。 |

#### 2.26.3. 返回值

- `AXCL_SUCC`：成功获取模型类型。
- 其他错误：失败。

<br>

<a id="axclrtEngineGetNumInputs"></a>

### 2.27. axclrtEngineGetNumInputs

获取 IO 元数据对象中的模型输入数量。

#### 2.27.1. 函数

```c
AXCL_EXPORT uint32_t axclrtEngineGetNumInputs(axclrtEngineIOInfo ioInfo);
```

#### 2.27.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| ioInfo | in | 有效的 IO 元数据句柄。 |

#### 2.27.3. 返回值

- 成功时返回输入数量，失败时返回 0。返回 0 后可立即调用 [axclrtGetLastError](other_api.md#axclrtGetLastError) 区分有效结果和失败。

<br>

<a id="axclrtEngineGetNumOutputs"></a>

### 2.28. axclrtEngineGetNumOutputs

获取 IO 元数据对象中的模型输出数量。

#### 2.28.1. 函数

```c
AXCL_EXPORT uint32_t axclrtEngineGetNumOutputs(axclrtEngineIOInfo ioInfo);
```

#### 2.28.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| ioInfo | in | 有效的 IO 元数据句柄。 |

#### 2.28.3. 返回值

- 成功时返回输出数量，失败时返回 0。返回 0 后可立即调用 [axclrtGetLastError](other_api.md#axclrtGetLastError) 区分有效结果和失败。

<br>

<a id="axclrtEngineGetOutputBufferByIndex"></a>

### 2.29. axclrtEngineGetOutputBufferByIndex

获取指定输出索引保存的缓冲区绑定。

#### 2.29.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineGetOutputBufferByIndex(axclrtEngineIO io, uint32_t index, void **dataBuffer, uint64_t *size);
```

#### 2.29.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| io | in | 有效的 IO 绑定句柄。 |
| index | in | 输出索引，从 0 开始。必须小于输出数量。 |
| dataBuffer | out | 成功时返回已保存的设备内存地址。不能为 NULL。 |
| size | out | 成功时返回已保存的缓冲区大小，单位为字节。不能为 NULL。 |

#### 2.29.3. 返回值

- `AXCL_SUCC`：成功获取已保存的缓冲区绑定。
- 其他错误：失败。

#### 2.29.4. 说明

新创建的 IO 对象在相应条目完成绑定前，返回的缓冲区为 NULL、大小为 0。

<br>

<a id="axclrtEngineGetOutputBufferByName"></a>

### 2.30. axclrtEngineGetOutputBufferByName

获取指定输出张量名称保存的缓冲区绑定。

#### 2.30.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineGetOutputBufferByName(axclrtEngineIO io, const char *name, void **dataBuffer, uint64_t *size);
```

#### 2.30.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| io | in | 有效的 IO 绑定句柄。 |
| name | in | 输出张量名称。不能为 NULL，且必须与 `io` 中的某个输出匹配。 |
| dataBuffer | out | 成功时返回已保存的设备内存地址。不能为 NULL。 |
| size | out | 成功时返回已保存的缓冲区大小，单位为字节。不能为 NULL。 |

#### 2.30.3. 返回值

- `AXCL_SUCC`：成功获取已保存的缓冲区绑定。
- 其他错误：失败。

<br>

<a id="axclrtEngineGetOutputDataLayout"></a>

### 2.31. axclrtEngineGetOutputDataLayout

获取输出张量的数据布局。

#### 2.31.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineGetOutputDataLayout(axclrtEngineIOInfo ioInfo, uint32_t index, axclrtEngineDataLayout *layout);
```

#### 2.31.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| ioInfo | in | 有效的 IO 元数据句柄。 |
| index | in | 输出索引，从 0 开始。必须小于输出数量。 |
| layout | out | 成功时返回输出张量的数据布局。不能为 NULL。 |

#### 2.31.3. 返回值

- `AXCL_SUCC`：成功获取数据布局。
- 其他错误：失败。

<br>

<a id="axclrtEngineGetOutputDataType"></a>

### 2.32. axclrtEngineGetOutputDataType

获取输出张量的数据类型。

#### 2.32.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineGetOutputDataType(axclrtEngineIOInfo ioInfo, uint32_t index, AX_ENGINE_DATA_TYPE_T *type);
```

#### 2.32.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| ioInfo | in | 有效的 IO 元数据句柄。 |
| index | in | 输出索引，从 0 开始。必须小于输出数量。 |
| type | out | 成功时返回输出张量的数据类型。不能为 NULL。 |

#### 2.32.3. 返回值

- `AXCL_SUCC`：成功获取数据类型。
- 其他错误：失败。

<br>

<a id="axclrtEngineGetOutputDims"></a>

### 2.33. axclrtEngineGetOutputDims

获取指定 shape group 中输出张量的维度。

#### 2.33.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineGetOutputDims(axclrtEngineIOInfo ioInfo, uint32_t group, uint32_t index, axclrtEngineIODims *dims);
```

#### 2.33.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| ioInfo | in | 有效的 IO 元数据句柄。 |
| group | in | Shape group 索引，从 0 开始。必须小于所选张量的 shape group 数量。 |
| index | in | 输出索引，从 0 开始。必须小于输出数量。 |
| dims | out | 调用者提供的结构体，用于返回张量维度。不能为 NULL。 |

#### 2.33.3. 返回值

- `AXCL_SUCC`：成功获取张量维度。
- 其他错误：失败。

#### 2.33.4. 说明

`dims` 使用调用者提供的结构体，不会分配内存，因此无需调用释放接口。

<br>

<a id="axclrtEngineGetOutputIndexByName"></a>

### 2.34. axclrtEngineGetOutputIndexByName

根据名称查找输出张量索引。

#### 2.34.1. 函数

```c
AXCL_EXPORT int32_t axclrtEngineGetOutputIndexByName(axclrtEngineIOInfo ioInfo, const char *name);
```

#### 2.34.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| ioInfo | in | 有效的 IO 元数据句柄。 |
| name | in | 输出张量名称。不能为 NULL。 |

#### 2.34.3. 返回值

- 成功时返回非负的输出索引；失败时（包括没有与 `name` 匹配的输出）返回负的 Engine 错误值。[axclrtGetLastError](other_api.md#axclrtGetLastError) 也会报告该错误。

<br>

<a id="axclrtEngineGetOutputNameByIndex"></a>

### 2.35. axclrtEngineGetOutputNameByIndex

根据索引获取输出张量名称。

#### 2.35.1. 函数

```c
AXCL_EXPORT const char* axclrtEngineGetOutputNameByIndex(axclrtEngineIOInfo ioInfo, uint32_t index);
```

#### 2.35.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| ioInfo | in | 有效的 IO 元数据句柄。 |
| index | in | 输出索引，从 0 开始。必须小于输出数量。 |

#### 2.35.3. 返回值

- 成功时返回张量名称，失败时返回 NULL。返回的指针由 `ioInfo` 管理，在调用 [axclrtEngineDestroyIOInfo](#axclrtEngineDestroyIOInfo) 前有效。

#### 2.35.4. 参考

- [axclrtEngineGetOutputIndexByName](#axclrtEngineGetOutputIndexByName)
- [axclrtEngineGetNumOutputs](#axclrtEngineGetNumOutputs)

<br>

<a id="axclrtEngineGetOutputSizeByIndex"></a>

### 2.36. axclrtEngineGetOutputSizeByIndex

获取指定 shape group 中模型输出所需的缓冲区大小。

#### 2.36.1. 函数

```c
AXCL_EXPORT uint64_t axclrtEngineGetOutputSizeByIndex(axclrtEngineIOInfo ioInfo, uint32_t group, uint32_t index);
```

#### 2.36.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| ioInfo | in | 有效的 IO 元数据句柄。 |
| group | in | Shape group 索引，从 0 开始。必须小于所选张量的 shape group 数量。 |
| index | in | 输出索引，从 0 开始。必须小于输出数量。 |

#### 2.36.3. 返回值

- 成功时返回所需大小，单位为字节。失败时返回 0。返回 0 后可立即调用 [axclrtGetLastError](other_api.md#axclrtGetLastError) 区分有效结果和失败。

<br>

<a id="axclrtEngineGetShapeGroupsCount"></a>

### 2.37. axclrtEngineGetShapeGroupsCount

获取 IO 元数据对象中的 shape group 数量。

#### 2.37.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineGetShapeGroupsCount(axclrtEngineIOInfo ioInfo, int32_t *count);
```

#### 2.37.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| ioInfo | in | 有效的 IO 元数据句柄。 |
| count | out | 成功时返回 shape group 数量；模型没有输入时返回 0。不能为 NULL。 |

#### 2.37.3. 返回值

- `AXCL_SUCC`：成功获取数量。
- 其他错误：失败。

#### 2.37.4. 参考

- [axclrtEngineGetIOInfo](#axclrtEngineGetIOInfo)
- [axclrtEngineGetInputSizeByIndex](#axclrtEngineGetInputSizeByIndex)
- [axclrtEngineGetOutputSizeByIndex](#axclrtEngineGetOutputSizeByIndex)

<br>

<a id="axclrtEngineGetUsage"></a>

### 2.38. axclrtEngineGetUsage

获取模型文件的 Engine 内存用量。

#### 2.38.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineGetUsage(const char *modelPath, int64_t *sysSize, int64_t *cmmSize);
```

#### 2.38.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| modelPath | in | Host 上已存在且可读取的普通模型文件路径。不能为 NULL。 |
| sysSize | out | 成功时返回系统内存用量，单位为字节；当前实现返回 0。不能为 NULL。 |
| cmmSize | out | 成功时返回 CMM 内存用量，单位为字节。不能为 NULL。 |

#### 2.38.3. 返回值

- `AXCL_SUCC`：成功获取内存用量。
- 其他错误：失败。

#### 2.38.4. 说明

本函数会临时加载模型，并在返回前卸载该模型。

<br>

<a id="axclrtEngineGetUsageFromMem"></a>

### 2.39. axclrtEngineGetUsageFromMem

获取 Device 内存中模型数据的 Engine 内存用量。

#### 2.39.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineGetUsageFromMem(const void *model, uint64_t modelSize, int64_t *sysSize, int64_t *cmmSize);
```

#### 2.39.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| model | in | 保存模型数据的设备内存地址。不能为 NULL。 |
| modelSize | in | 模型数据大小，单位为字节，必须大于 0。 |
| sysSize | out | 成功时返回系统内存用量，单位为字节；当前实现返回 0。不能为 NULL。 |
| cmmSize | out | 成功时返回 CMM 内存用量，单位为字节。不能为 NULL。 |

#### 2.39.3. 返回值

- `AXCL_SUCC`：成功获取内存用量。
- 其他错误：失败。

#### 2.39.4. 说明

本函数会临时加载并卸载模型。`model` 仍由调用者管理，必须属于当前设备，并在本函数返回前始终有效。

<br>

<a id="axclrtEngineGetUsageFromModelId"></a>

### 2.40. axclrtEngineGetUsageFromModelId

获取已加载模型的 Engine 内存用量。

#### 2.40.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineGetUsageFromModelId(uint64_t modelId, int64_t *sysSize, int64_t *cmmSize);
```

#### 2.40.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| modelId | in | 已加载的模型 ID。 |
| sysSize | out | 成功时返回系统内存用量，单位为字节；当前实现返回 0。不能为 NULL。 |
| cmmSize | out | 成功时返回 CMM 内存用量，单位为字节。不能为 NULL。 |

#### 2.40.3. 返回值

- `AXCL_SUCC`：成功获取内存用量。
- 其他错误：失败。

<br>

<a id="axclrtEngineGetVNpuKind"></a>

### 2.41. axclrtEngineGetVNpuKind

获取当前 Context 所属设备上 Engine 的 VNPU 模式。

#### 2.41.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineGetVNpuKind(axclrtEngineVNpuKind *npuKind);
```

#### 2.41.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| npuKind | out | 成功时返回 Engine 初始化时使用的 VNPU 模式。不能为 NULL。 |

#### 2.41.3. 返回值

- `AXCL_SUCC`：成功获取 VNPU 模式。
- 其他错误：失败。

#### 2.41.4. 说明

设备激活时，设备侧 Worker 会自动以 [AXCL_VNPU_DISABLE](reference/enum.md#AXCL_VNPU_DISABLE) 初始化 Engine。

<br>

<a id="axclrtEngineInit"></a>

### 2.42. axclrtEngineInit

已废弃的兼容性空实现；Engine 由设备侧 Worker 自动初始化。

#### 2.42.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineInit(axclrtEngineVNpuKind npuKind);
```

#### 2.42.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| npuKind | in | 忽略。 |

#### 2.42.3. 返回值

- `AXCL_SUCC`：始终返回。

#### 2.42.4. 说明

- 已废弃（Deprecated）：仅为保持源码与二进制兼容性保留，新代码无需调用本函数。
- 设备侧 Worker 在激活时自动以 [AXCL_VNPU_DISABLE](reference/enum.md#AXCL_VNPU_DISABLE) 初始化 Engine，并在 Worker 退出时自动反初始化。
- 本函数不向 Device 发送请求，并忽略 `npuKind`。
- 需要配套在启动阶段初始化 Engine 的 AX8860 Device Worker。

<br>

<a id="axclrtEngineLoadFromFile"></a>

### 2.43. axclrtEngineLoadFromFile

从 Host 文件向当前设备的 Engine 加载离线模型。

#### 2.43.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineLoadFromFile(const char *modelPath, uint64_t *modelId);
```

#### 2.43.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| modelPath | in | Host 上已存在且可读取的普通模型文件路径。不能为 NULL。 |
| modelId | out | 成功时返回供后续 Engine 接口使用的模型 ID。不能为 NULL。 |

#### 2.43.3. 返回值

- `AXCL_SUCC`：成功加载模型。
- 其他错误：失败。

#### 2.43.4. 说明

本函数读取模型文件，临时分配 Device 内存，将模型复制到设备并完成加载，然后在返回前释放临时内存。不再使用返回的模型 ID 时，通过 [axclrtEngineUnload](#axclrtEngineUnload) 卸载模型。

<br>

<a id="axclrtEngineLoadFromMem"></a>

### 2.44. axclrtEngineLoadFromMem

从 Device 内存向当前设备的 Engine 加载离线模型。

#### 2.44.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineLoadFromMem(const void *model, uint64_t modelSize, uint64_t *modelId);
```

#### 2.44.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| model | in | 保存模型数据的设备内存地址。不能为 NULL。 |
| modelSize | in | 模型数据大小，单位为字节，必须大于 0。 |
| modelId | out | 成功时返回供后续 Engine 接口使用的模型 ID。不能为 NULL。 |

#### 2.44.3. 返回值

- `AXCL_SUCC`：成功加载模型。
- 其他错误：失败。

#### 2.44.4. 说明

`model` 必须属于当前设备，并在本函数返回前始终有效。该内存仍由调用者管理，模型加载成功后即可释放。不再使用返回的模型 ID 时，通过 [axclrtEngineUnload](#axclrtEngineUnload) 卸载模型。

<br>

<a id="axclrtEngineSetAffinity"></a>

### 2.45. axclrtEngineSetAffinity

设置已加载模型的 NPU 核亲和性掩码。

#### 2.45.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineSetAffinity(uint64_t modelId, axclrtEngineSet set);
```

#### 2.45.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| modelId | in | 已加载的模型 ID。 |
| set | in | 使用 bit 0～7 的非零亲和性掩码，有效值为 0x1～0xFF。该掩码替换原有的亲和性设置。设备还可能根据芯片模式或模型类型施加额外限制。 |

#### 2.45.3. 返回值

- `AXCL_SUCC`：成功设置亲和性掩码。
- 其他错误：失败。

#### 2.45.4. 说明

请求发出后发生的失败不能确认 Device 上的亲和性是否已改变。

#### 2.45.5. 参考

- [axclrtEngineGetAffinity](#axclrtEngineGetAffinity)
- [axclrtEngineCreateContext](#axclrtEngineCreateContext)

<br>

<a id="axclrtEngineSetContextAffinity"></a>

### 2.46. axclrtEngineSetContextAffinity

设置指定 Engine Context 的亲和性；当前版本不支持此操作。

#### 2.46.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineSetContextAffinity(uint64_t modelId, uint64_t contextId, axclrtEngineSet set);
```

#### 2.46.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| modelId | in | 已加载的模型 ID。 |
| contextId | in | Engine Context ID。 |
| set | in | 非零亲和性掩码，有效值为 0x1～0x7。 |

#### 2.46.3. 返回值

- 其他错误：当前操作不受支持，或参数无效。

#### 2.46.4. 参考

- [axclrtEngineSetAffinity](#axclrtEngineSetAffinity)
- [axclrtEngineCreateContext](#axclrtEngineCreateContext)

<br>

<a id="axclrtEngineSetDynamicBatchSize"></a>

### 2.47. axclrtEngineSetDynamicBatchSize

在 IO 绑定对象中保存后续推理使用的动态 batch 大小。

#### 2.47.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineSetDynamicBatchSize(axclrtEngineIO io, uint32_t batchSize);
```

#### 2.47.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| io | in | 有效的 IO 绑定句柄。 |
| batchSize | in | 待保存的 batch 大小。 |

#### 2.47.3. 返回值

- `AXCL_SUCC`：成功保存 batch 大小。
- 其他错误：失败。

#### 2.47.4. 说明

本函数仅在 `io` 中保存该值，不会根据模型进行校验。后续每次使用 `io` 执行推理时，都会将保存的值发送到 Device。

<br>

<a id="axclrtEngineSetInputBufferByIndex"></a>

### 2.48. axclrtEngineSetInputBufferByIndex

根据索引为输入绑定 Device 缓冲区。

#### 2.48.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineSetInputBufferByIndex(axclrtEngineIO io, uint32_t index, const void *dataBuffer, uint64_t size);
```

#### 2.48.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| io | in | 有效的 IO 绑定句柄。 |
| index | in | 输入索引，从 0 开始。必须小于输入数量。 |
| dataBuffer | in | 待绑定的设备内存地址。不能为 NULL。 |
| size | in | 绑定的缓冲区大小，单位为字节，必须大于 0。 |

#### 2.48.3. 返回值

- `AXCL_SUCC`：成功保存缓冲区绑定。
- 其他错误：失败。

#### 2.48.4. 说明

本函数仅保存缓冲区地址和大小，不复制缓冲区，也不取得缓冲区所有权。调用者必须使用所选 shape group 要求的大小，并确保缓冲区在推理执行完成前始终有效。

<br>

<a id="axclrtEngineSetInputBufferByName"></a>

### 2.49. axclrtEngineSetInputBufferByName

根据张量名称为输入绑定 Device 缓冲区。

#### 2.49.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineSetInputBufferByName(axclrtEngineIO io, const char *name, const void *dataBuffer, uint64_t size);
```

#### 2.49.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| io | in | 有效的 IO 绑定句柄。 |
| name | in | 输入张量名称。不能为 NULL，且必须与 `io` 中的某个输入匹配。 |
| dataBuffer | in | 待绑定的设备内存地址。不能为 NULL。 |
| size | in | 绑定的缓冲区大小，单位为字节，必须大于 0。 |

#### 2.49.3. 返回值

- `AXCL_SUCC`：成功保存缓冲区绑定。
- 其他错误：失败。

#### 2.49.4. 说明

本函数仅保存缓冲区地址和大小，不复制缓冲区，也不取得缓冲区所有权。调用者必须确保缓冲区在推理执行完成前始终有效，并使用所选 shape group 要求的大小。

<br>

<a id="axclrtEngineSetOutputBufferByIndex"></a>

### 2.50. axclrtEngineSetOutputBufferByIndex

根据索引为输出绑定 Device 缓冲区。

#### 2.50.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineSetOutputBufferByIndex(axclrtEngineIO io, uint32_t index, const void *dataBuffer, uint64_t size);
```

#### 2.50.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| io | in | 有效的 IO 绑定句柄。 |
| index | in | 输出索引，从 0 开始。必须小于输出数量。 |
| dataBuffer | in | 待绑定的设备内存地址。不能为 NULL。 |
| size | in | 绑定的缓冲区大小，单位为字节，必须大于 0。 |

#### 2.50.3. 返回值

- `AXCL_SUCC`：成功保存缓冲区绑定。
- 其他错误：失败。

#### 2.50.4. 说明

本函数仅保存缓冲区地址和大小，不复制缓冲区，也不取得缓冲区所有权。调用者必须使用所选 shape group 要求的大小，并确保缓冲区在推理执行完成前始终有效。

<br>

<a id="axclrtEngineSetOutputBufferByName"></a>

### 2.51. axclrtEngineSetOutputBufferByName

根据张量名称为输出绑定 Device 缓冲区。

#### 2.51.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineSetOutputBufferByName(axclrtEngineIO io, const char *name, const void *dataBuffer, uint64_t size);
```

#### 2.51.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| io | in | 有效的 IO 绑定句柄。 |
| name | in | 输出张量名称。不能为 NULL，且必须与 `io` 中的某个输出匹配。 |
| dataBuffer | in | 待绑定的设备内存地址。不能为 NULL。 |
| size | in | 绑定的缓冲区大小，单位为字节，必须大于 0。 |

#### 2.51.3. 返回值

- `AXCL_SUCC`：成功保存缓冲区绑定。
- 其他错误：失败。

#### 2.51.4. 说明

本函数仅保存缓冲区地址和大小，不复制缓冲区，也不取得缓冲区所有权。调用者必须确保缓冲区在推理执行完成前始终有效，并使用所选 shape group 要求的大小。

<br>

<a id="axclrtEngineUnload"></a>

### 2.52. axclrtEngineUnload

从当前设备的 Engine 中卸载模型。

#### 2.52.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineUnload(uint64_t modelId);
```

#### 2.52.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| modelId | in | 模型加载接口返回的模型 ID。 |

#### 2.52.3. 返回值

- `AXCL_SUCC`：成功卸载模型。
- 其他错误：失败。

#### 2.52.4. 说明

调用本函数前，必须确保没有同步或异步推理仍在使用该模型或由该模型创建的 Engine Context。本函数成功后，`modelId` 以及为该模型创建的所有 Engine Context ID 均失效，不得再使用。

对于 [axclrtEngineLoadFromHostMem](#axclrtEngineLoadFromHostMem) 加载的模型，Worker 在销毁模型后释放 Device 模型内存。如果释放内存失败，本函数返回错误，但已销毁的 `modelId` 和 Engine Context ID 仍然失效。请求发出后发生的失败不能确认 Device 是否已卸载模型。

<br>

<a id="axclrtEngineLoadFromHostMem"></a>

### 2.53. axclrtEngineLoadFromHostMem

从 Host 内存向当前设备的 Engine 加载离线模型，无需先将模型拷贝到调用者自行申请的 Device 内存。

#### 2.53.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineLoadFromHostMem(const void *model, uint64_t modelSize, uint64_t *modelId);
```

#### 2.53.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| model | in | `malloc` 或 `axclrtMallocHost` 分配的 Host 内存中的模型数据。不能为 NULL。 |
| modelSize | in | 模型数据字节数，范围为 `[1, UINT32_MAX]`。 |
| modelId | out | 成功时返回模型 ID。不能为 NULL。 |

#### 2.53.3. 返回值

- `AXCL_SUCC`：成功加载模型。
- 其他错误：失败。

#### 2.53.4. 说明

本函数为同步接口。Host 缓冲区在函数返回前必须保持有效且不被修改，返回后即可释放。加载返回前，不要销毁当前 Runtime Context、关闭其设备或调用 `axclFinalize`。

Worker 在 [axclrtEngineUnload](#axclrtEngineUnload) 中成功销毁模型句柄后才释放 Device 模型缓冲区。Engine V3 无法原地复用权重时仍可能拷贝。要求配套的 Host Runtime 和支持 Engine V3 的 AX8860 Device Worker。

如果当前默认 Stream 正在等待某个 Runtime API 回调返回，不要在该回调中调用本接口。

<br>

<a id="axclrtEngineRunAsync"></a>

### 2.54. axclrtEngineRunAsync

在有序 Runtime Stream 上异步提交模型推理，无需 Engine Context。

#### 2.54.1. 函数

```c
AXCL_EXPORT axclError axclrtEngineRunAsync(uint64_t modelId, const AX_ENGINE_IO_T *io, const axclrtEngineStreamRunOptions *options, axclrtStream stream);
```

#### 2.54.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| modelId | in | 已加载的模型 ID。 |
| io | in | 调用者持有的完整 IO 描述，包含设备内存地址（phyAddr=0）。不能为 NULL。 |
| options | in | 可选的单次提交属性与 shape group 选项；传 NULL 使用默认值（group 0、输入 READ、输出 WRITE、内存属性由设备内存地址自动解析）。 |
| stream | in | 由 [axclrtCreateStream](stream_api.md#axclrtCreateStream) 创建的显式 Runtime Stream，与 Worker 管理的 Native Engine Stream 一一绑定，用于协调顺序、同步和 Event。不能为 NULL。 |

#### 2.54.3. 返回值

- `AXCL_SUCC`：推理请求已异步提交。
- 其他错误：本地参数或设备内存地址校验失败。

#### 2.54.4. 说明

- 不要在同一个 `stream` 上混用 [axclrtEngineRunAsync](#axclrtEngineRunAsync) 与旧的基于 Context 的调用（[axclrtEngineExecuteAsyncV2](#axclrtEngineExecuteAsyncV2)）。
- 在销毁对应 Context 或释放设备前，必须通过 [axclrtDestroyStream](stream_api.md#axclrtDestroyStream) 销毁所有使用过 [axclrtEngineRunAsync](#axclrtEngineRunAsync) 的 `stream`。
- Worker 会在某个 `stream` 首次调用 [axclrtEngineRunAsync](#axclrtEngineRunAsync) 时延迟创建并绑定底层 Native Engine Stream，旧接口与仅内存操作的 Stream 不受影响。
- 描述符（`io` 与 `options`）在函数返回后即可复用；Device 内存分配块与 `modelId` 必须在使用它们的所有 Stream 完成同步前保持有效（生命周期契约与 [axclrtEngineExecuteAsyncV2](#axclrtEngineExecuteAsyncV2) 相同）。

#### 2.54.5. 参考

- [axclrtCreateStream](stream_api.md#axclrtCreateStream)
- [axclrtSynchronizeStream](stream_api.md#axclrtSynchronizeStream)
- [axclrtDestroyStream](stream_api.md#axclrtDestroyStream)
