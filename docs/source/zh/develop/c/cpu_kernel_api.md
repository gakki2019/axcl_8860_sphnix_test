# CPU Kernel

## 1. 目录

- [axclrtCpuKernelGet](#axclrtCpuKernelGet)：按名称查找已加载模块中的一个 kernel。
- [axclrtCpuKernelGetInfo](#axclrtCpuKernelGetInfo)：查询 kernel 声明的名称、版本和张量个数。
- [axclrtCpuKernelLoadModule](#axclrtCpuKernelLoadModule)：将 CPU kernel 库加载到当前 Context 所属的 Device 上。
- [axclrtCpuKernelUnloadModule](#axclrtCpuKernelUnloadModule)：释放已加载 CPU kernel 库的一个引用。
- [axclrtLaunchCpuKernelAsync](#axclrtLaunchCpuKernelAsync)：在 Stream 上提交一次 kernel 执行。

<br>

## 2. API

<a id="axclrtCpuKernelGet"></a>

### 2.1. axclrtCpuKernelGet

按名称查找已加载模块中的一个 kernel。

#### 2.1.1. 函数

```c
AXCL_EXPORT axclError axclrtCpuKernelGet(axclrtCpuKernelModule module, const char *name, axclrtCpuKernel *kernel);
```

#### 2.1.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| module | in | [axclrtCpuKernelLoadModule](#axclrtCpuKernelLoadModule) 返回的模块句柄。 |
| name | in | 模块上报的 kernel 名称。 |
| kernel | out | 返回 kernel 句柄，由模块持有。 |

#### 2.1.3. 返回值

- `AXCL_SUCC`：找到该 kernel。
- 其他错误：失败。

<br>

<a id="axclrtCpuKernelGetInfo"></a>

### 2.2. axclrtCpuKernelGetInfo

查询 kernel 声明的名称、版本和张量个数。

#### 2.2.1. 函数

```c
AXCL_EXPORT axclError axclrtCpuKernelGetInfo(axclrtCpuKernel kernel, axclrtCpuKernelInfo *info);
```

#### 2.2.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| kernel | in | [axclrtCpuKernelGet](#axclrtCpuKernelGet) 返回的 kernel 句柄。 |
| info | out | 返回 kernel 信息。 |

#### 2.2.3. 返回值

- `AXCL_SUCC`：成功返回信息。
- 其他错误：失败。

<br>

<a id="axclrtCpuKernelLoadModule"></a>

### 2.3. axclrtCpuKernelLoadModule

将 CPU kernel 库加载到当前 Context 所属的 Device 上。

#### 2.3.1. 函数

```c
AXCL_EXPORT axclError axclrtCpuKernelLoadModule(const char *path, axclrtCpuKernelModule *module);
```

#### 2.3.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| path | in | 含 '/' 的路径表示 Host 文件：先上传到 Device，再从 Device 加载。不含 '/' 的名称表示 Device 的 `/opt/lib` 中预装的库。 |
| module | out | 返回模块句柄。 |

#### 2.3.3. 返回值

- `AXCL_SUCC`：库已加载，其 kernel 可由 [axclrtCpuKernelGetInfo](#axclrtCpuKernelGetInfo) 查询。
- 其他错误：失败。

#### 2.3.4. 说明

- 在同一个 Device 上再次加载同一个 Host 文件（内容相同）或同一个内置库名，返回同一个句柄并增加其引用计数，因此每次调用成功都需要对应一次 [axclrtCpuKernelUnloadModule](#axclrtCpuKernelUnloadModule)。
- 模块属于 Device 而不属于 Context：句柄可在该 Device 的任意 Context 或 Stream 上使用，销毁某个 Context 不会卸载模块。

<br>

<a id="axclrtCpuKernelUnloadModule"></a>

### 2.4. axclrtCpuKernelUnloadModule

释放已加载 CPU kernel 库的一个引用。

#### 2.4.1. 函数

```c
AXCL_EXPORT axclError axclrtCpuKernelUnloadModule(axclrtCpuKernelModule module);
```

#### 2.4.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| module | in | [axclrtCpuKernelLoadModule](#axclrtCpuKernelLoadModule) 返回的模块句柄。 |

#### 2.4.3. 返回值

- `AXCL_SUCC`：引用已释放。最后一个引用释放后，该模块及其全部 kernel 句柄失效。
- `AXCL_ERR_CPU_KERNEL_BUSY`：Device 上仍有未完成的执行，最后一个引用无法释放，引用被保留。请同步相关 Stream 后重试。
- 其他错误：失败。

#### 2.4.4. 说明

- 不要与同一模块的 kernel 执行并发调用本接口。

<br>

<a id="axclrtLaunchCpuKernelAsync"></a>

### 2.5. axclrtLaunchCpuKernelAsync

在 Stream 上入队一次 kernel 执行。

#### 2.5.1. 函数

```c
AXCL_EXPORT axclError axclrtLaunchCpuKernelAsync(axclrtCpuKernel kernel, const axclrtCpuKernelArgs *args, axclrtStream stream);
```

#### 2.5.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| kernel | in | [axclrtCpuKernelGet](#axclrtCpuKernelGet) 返回的 kernel 句柄。 |
| args | in | 执行参数。本接口会复制其中的张量描述和参数块。 |
| stream | in | 目标 Stream。不能为 NULL，且必须属于加载该模块的 Device。 |

#### 2.5.3. 返回值

- `AXCL_SUCC`：执行已在本地通过校验并发往 Device，将在 `stream` 上已有任务之后运行。
- 其他错误：请求在发出前即被拒绝，原因是参数校验未通过或 `stream` 无法接受。

#### 2.5.4. 说明

- 返回值不覆盖 Device 侧。本接口是单向调用：Device 不回应答。Device 侧的失败与其他异步任务一样，由 `stream` 上的下一次 [axclrtSynchronizeStream](stream_api.md#axclrtSynchronizeStream) 报告，涵盖 Launch 到达前模块已被卸载、Stream 无法接受该任务，以及 kernel 自身失败三种情况。使用 kernel 的输出前请先检查该返回值。
- 对于由 [axclrtMallocCached](memory_api.md#axclrtMallocCached) 分配的张量，Device 会在 `stream` 上按顺序于 kernel 执行前自动对输入张量执行 cache invalidate，并于执行成功后自动对输出张量执行 cache flush；若将单块 [axclrtMallocCached](memory_api.md#axclrtMallocCached) 缓冲区切分为多个张量切片，请将切片偏移与长度按 64 字节 cache line 对齐，避免不同读写区域共享同一条 cache line。由 [axclrtMalloc](memory_api.md#axclrtMalloc) 分配的非 cached 张量无额外 cache 维护开销；经 [axclrtMemMapDevAddr](memory_api.md#axclrtMemMapDevAddr) 注册的外部内存不带缓存属性，其一致性仍由调用方负责。
