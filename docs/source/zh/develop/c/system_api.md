# 系统

## 1. 目录

- [axclFinalize](#axclFinalize)：去初始化 AXCL 运行时。
- [axclInit](#axclInit)：初始化 AXCL 运行时。

<br>

## 2. API

<a id="axclFinalize"></a>

### 2.1. axclFinalize

去初始化 AXCL 运行时。

#### 2.1.1. 函数

```c
AXCL_EXPORT axclError axclFinalize();
```

#### 2.1.2. 参数

不适用

#### 2.1.3. 返回值

- `AXCL_SUCC`：已释放运行时引用，或当前未持有引用。
- 其他错误：失败。

#### 2.1.4. 说明

- 必须在进程退出前显式调用 [axclFinalize](#axclFinalize)。每次成功调用 [axclInit](#axclInit) 都会增加内部引用计数，因此必须有一次对应的 [axclFinalize](#axclFinalize) 调用。失败的 [axclInit](#axclInit) 不需要配对调用。
- 不要在 C++ 静态或全局对象析构期间调用本接口，此时 AXCL 运行时依赖项可能已经被销毁。
- 本调用须与进程中的 [axclrtMallocHost](memory_api.md#axclrtMallocHost) 和 [axclrtFreeHost](memory_api.md#axclrtFreeHost) 调用串行执行。
- 在通过 [axclrtRegDeviceStateCallback](device_api.md#axclrtRegDeviceStateCallback) 注册的设备状态回调函数内调用时返回 [AXCL_ERR_RT_UNSUPPORT](reference/error.md#AXCL_ERR_RT_UNSUPPORT)。
- 如果仍有用户创建的 Context 或 Stream 未销毁（包括尚未终结的 CCL communicator 所持有的），释放最后一个引用会失败。失败时引用保持不变；排除失败原因（例如销毁剩余对象）后，再次调用本接口。

#### 2.1.5. 参考

- [axclInit](#axclInit)

<br>

<a id="axclInit"></a>

### 2.2. axclInit

初始化 AXCL 运行时。

#### 2.2.1. 函数

```c
AXCL_EXPORT axclError axclInit(const char *json);
```

#### 2.2.2. 参数

| 名称 | 方向 | 说明 |
|---|---|---|
| json | in | JSON 配置文件路径或 JSON 内容字符串。第一个非空白字符为 `{` 或 `[` 的值按 JSON 内容解析；其他值必须是已存在的普通文件路径。NULL 或空字符串表示使用默认配置。 |

#### 2.2.3. 返回值

- `AXCL_SUCC`：运行时已初始化，或其引用计数已加 1。
- 其他错误：失败。

#### 2.2.4. 示例

```c
 axclInit("");
 // Call other AXCL APIs.
 axclFinalize();
```

#### 2.2.5. 说明

- 使用其他 AXCL API 之前必须先调用本接口。
- 运行时通过引用计数管理生命周期：每次成功调用 [axclInit](#axclInit) 都会使引用计数加 1，[axclFinalize](#axclFinalize) 使引用计数减 1。只有引用计数降到 0 时才会释放资源。
- 失败的 [axclInit](#axclInit) 不会获取引用，不得与 [axclFinalize](#axclFinalize) 配对。
- 一个进程可以多次调用 [axclInit](#axclInit)，但每次成功调用都必须与 [axclFinalize](#axclFinalize)() 配对。例如：

  ```c
      axclInit("") -> axclFinalize() -> axclInit("") -> axclFinalize()
      axclInit("") -> axclInit("") -> axclFinalize() -> axclFinalize()
  ```
- [axclInit](#axclInit) 和 [axclFinalize](#axclFinalize) 是线程安全的，建议在主线程中完成初始化和清理。
- 在通过 [axclrtRegDeviceStateCallback](device_api.md#axclrtRegDeviceStateCallback) 注册的设备状态回调函数内调用时返回 [AXCL_ERR_RT_UNSUPPORT](reference/error.md#AXCL_ERR_RT_UNSUPPORT)。
- 进程退出前引用计数必须为 0，否则可连接的运行时线程可能在静态对象析构期间导致进程异常终止。
- 仅在引用计数为 0 时加载配置。调用成功后引用计数从 0 变为 1；在引用计数重新降到 0 之前，后续调用不会重新加载配置：

  ```c
      axclInit("config1.json") // 加载 config1.json
      axclInit("config2.json") // 不加载 config2.json
      axclFinalize()
      axclFinalize()
      axclInit("config3.json") // 加载 config3.json
      axclFinalize()
  ```
- JSON 字符串无效或配置文件路径不可读会导致本函数失败，不会尝试初始化运行时，引用计数保持为 0。

#### 2.2.6. JSON

- `dma buf size`：设备连接的 DMA 缓冲区大小（字节），可以是数字或数字字符串。默认值为 4194304。小于 1048576 的值会被忽略，此时使用默认值。

  ```json
   {
    "dma buf size": 4194304
   }
  ```
