# 宏

<a id="AXCLRT_ENGINE_MAX_DIM_CNT"></a>

## 1. AXCLRT_ENGINE_MAX_DIM_CNT

[axclrtEngineIODims](struct.md#axclrtEngineIODims) 中维度数组的容量。

```c
#define AXCLRT_ENGINE_MAX_DIM_CNT 32
```

<br>

<a id="AXCL_CCL"></a>

## 2. AXCL_CCL

集合通信子模块 ID。

```c
#define AXCL_CCL (0x5B)
```

<br>

<a id="AXCL_COMM"></a>

## 3. AXCL_COMM

通信子模块 ID。

```c
#define AXCL_COMM (0x50)
```

<br>

<a id="AXCL_CPU_KERNEL"></a>

## 4. AXCL_CPU_KERNEL

CPU kernel 子模块 ID。

```c
#define AXCL_CPU_KERNEL (0x5C)
```

<br>

<a id="AXCL_CPU_KERNEL_MAX_DIM_CNT"></a>

## 5. AXCL_CPU_KERNEL_MAX_DIM_CNT

CPU kernel 张量的最大维度数。

```c
#define AXCL_CPU_KERNEL_MAX_DIM_CNT 8
```

<br>

<a id="AXCL_CPU_KERNEL_MAX_PARAMS_SIZE"></a>

## 6. AXCL_CPU_KERNEL_MAX_PARAMS_SIZE

单次执行的参数块最大字节数。

```c
#define AXCL_CPU_KERNEL_MAX_PARAMS_SIZE 16384
```

<br>

<a id="AXCL_CPU_KERNEL_MAX_TENSOR_CNT"></a>

## 7. AXCL_CPU_KERNEL_MAX_TENSOR_CNT

单次执行的输入或输出张量的最大个数。

```c
#define AXCL_CPU_KERNEL_MAX_TENSOR_CNT 32
```

<br>

<a id="AXCL_CPU_KERNEL_NAME_LEN"></a>

## 8. AXCL_CPU_KERNEL_NAME_LEN

kernel 名称缓冲区的字节数，含结尾的 NUL。

```c
#define AXCL_CPU_KERNEL_NAME_LEN 64
```

<br>

<a id="AXCL_CPU_KERNEL_VERSION_LEN"></a>

## 9. AXCL_CPU_KERNEL_VERSION_LEN

kernel 版本缓冲区的字节数，含结尾的 NUL。

```c
#define AXCL_CPU_KERNEL_VERSION_LEN 32
```

<br>

<a id="AXCL_CPU_KERNEL_YOLOV5_DECODE"></a>

## 10. AXCL_CPU_KERNEL_YOLOV5_DECODE

[AXCL_CPU_KERNEL_YOLO_LIB](#AXCL_CPU_KERNEL_YOLO_LIB) 中基于 anchor 的 YOLOv5 / YOLOv7 解码 kernel 的名称。

```c
#define AXCL_CPU_KERNEL_YOLOV5_DECODE "yolov5_decode"
```

<br>

<a id="AXCL_CPU_KERNEL_YOLO_LIB"></a>

## 11. AXCL_CPU_KERNEL_YOLO_LIB

内置 YOLO kernel 库的名称，安装在 Device 的 /opt/lib 中。

```c
#define AXCL_CPU_KERNEL_YOLO_LIB "libaxcl_cpu_kernel_yolo.so"
```

<br>

<a id="AXCL_CTRL"></a>

## 12. AXCL_CTRL

控制子模块 ID。

```c
#define AXCL_CTRL (0x57)
```

<br>

<a id="AXCL_DAEMON"></a>

## 13. AXCL_DAEMON

daemon 子模块 ID。

```c
#define AXCL_DAEMON (0x55)
```

<br>

<a id="AXCL_DEF_CCL_ERR"></a>

## 14. AXCL_DEF_CCL_ERR

组合 AXCL_CCL 子模块错误码。

```c
#define AXCL_DEF_CCL_ERR(errid) AXCL_DEF_ERR(AXCL_CCL, (errid))
```

<br>

<a id="AXCL_DEF_COMM_ERR"></a>

## 15. AXCL_DEF_COMM_ERR

组合 AXCL_COMM 子模块错误码。

```c
#define AXCL_DEF_COMM_ERR(errid) AXCL_DEF_ERR(AXCL_COMM, (errid))
```

<br>

<a id="AXCL_DEF_CPU_KERNEL_ERR"></a>

## 16. AXCL_DEF_CPU_KERNEL_ERR

构造 AXCL_CPU_KERNEL 子模块错误码。

```c
#define AXCL_DEF_CPU_KERNEL_ERR(errid) AXCL_DEF_ERR(AXCL_CPU_KERNEL, (errid))
```

<br>

<a id="AXCL_DEF_CTRL_ERR"></a>

## 17. AXCL_DEF_CTRL_ERR

组合 AXCL_CTRL 子模块错误码。

```c
#define AXCL_DEF_CTRL_ERR(errid) AXCL_DEF_ERR(AXCL_CTRL, (errid))
```

<br>

<a id="AXCL_DEF_DAEMON_ERR"></a>

## 18. AXCL_DEF_DAEMON_ERR

组合 AXCL_DAEMON 子模块错误码。

```c
#define AXCL_DEF_DAEMON_ERR(errid) AXCL_DEF_ERR(AXCL_DAEMON, (errid))
```

<br>

<a id="AXCL_DEF_ENGINE_ERR"></a>

## 19. AXCL_DEF_ENGINE_ERR

组合 AXCL_ENGINE 子模块错误码。

```c
#define AXCL_DEF_ENGINE_ERR(errid) AXCL_DEF_ERR(AXCL_ENGINE, (errid))
```

<br>

<a id="AXCL_DEF_ERR"></a>

## 20. AXCL_DEF_ERR

组合错误码。

```text
-------------------------------------------------------------------------|
|1|      FIXED     |    AX_ID_AXCL   |  SUB_MODULE_ID  |     ERR_ID      |
|------------------------------------------------------------------------|
|1|<--- 7bits  --->|<---- 8bits ---->|<---- 8bits ---->|<---- 8bits ---->|
```

第 31 位置 1，FIXED 位为 0。[AX_ID_AXCL](#AX_ID_AXCL) 在 Host 构建中为 [AXCL_ID_HOST](#AXCL_ID_HOST)，在 Device 构建中为 [AXCL_ID_DEVICE](#AXCL_ID_DEVICE)，因此同一错误在 Device 侧产生时，仅 [23:16] 位不同。

```c
#define AXCL_DEF_ERR(sub, errid) ((axclError)((0x80000000L) | ((AX_ID_AXCL) << 16 ) | ((sub) << 8) | (errid)))
```

<br>

<a id="AXCL_DEF_FILE_TRANSFER_ERR"></a>

## 21. AXCL_DEF_FILE_TRANSFER_ERR

组合 AXCL_FILE_TRANSFER 子模块错误码。

```c
#define AXCL_DEF_FILE_TRANSFER_ERR(errid) AXCL_DEF_ERR(AXCL_FILE_TRANSFER, (errid))
```

<br>

<a id="AXCL_DEF_NATIVE_ERR"></a>

## 22. AXCL_DEF_NATIVE_ERR

组合 AXCL_NATIVE 子模块错误码。

```c
#define AXCL_DEF_NATIVE_ERR(errid) AXCL_DEF_ERR(AXCL_NATIVE, (errid))
```

<br>

<a id="AXCL_DEF_PROTOCOL_ERR"></a>

## 23. AXCL_DEF_PROTOCOL_ERR

组合 AXCL_PROTOCOL 子模块错误码。

```c
#define AXCL_DEF_PROTOCOL_ERR(errid) AXCL_DEF_ERR(AXCL_PROTOCOL, (errid))
```

<br>

<a id="AXCL_DEF_RT_ERR"></a>

## 24. AXCL_DEF_RT_ERR

组合 AXCL_RUNTIME 子模块错误码。

```c
#define AXCL_DEF_RT_ERR(errid) AXCL_DEF_ERR(AXCL_RUNTIME, (errid))
```

<br>

<a id="AXCL_DEF_USRWORK_ERR"></a>

## 25. AXCL_DEF_USRWORK_ERR

组合 AXCL_USRWORK 子模块错误码。

```c
#define AXCL_DEF_USRWORK_ERR(errid) AXCL_DEF_ERR(AXCL_USRWORK, (errid))
```

<br>

<a id="AXCL_DEF_WORKER_ERR"></a>

## 26. AXCL_DEF_WORKER_ERR

组合 AXCL_WORKER 子模块错误码。

```c
#define AXCL_DEF_WORKER_ERR(errid) AXCL_DEF_ERR(AXCL_WORKER, (errid))
```

<br>

<a id="AXCL_ENGINE"></a>

## 27. AXCL_ENGINE

Engine 子模块 ID。

```c
#define AXCL_ENGINE (0x58)
```

<br>

<a id="AXCL_EVENT_DEFAULT"></a>

## 28. AXCL_EVENT_DEFAULT

默认 Event 创建标志。

```c
#define AXCL_EVENT_DEFAULT 0x0
```

<br>

<a id="AXCL_EVENT_DISABLE_TIMING"></a>

## 29. AXCL_EVENT_DISABLE_TIMING

禁用 Event timing 标志。

```c
#define AXCL_EVENT_DISABLE_TIMING 0x2
```

<br>

<a id="AXCL_EXPORT"></a>

## 30. AXCL_EXPORT

```c
#define AXCL_EXPORT
```

<br>

<a id="AXCL_FILE_TRANSFER"></a>

## 31. AXCL_FILE_TRANSFER

文件传输子模块 ID。

```c
#define AXCL_FILE_TRANSFER (0x59)
```

<br>

<a id="AXCL_ID_DEVICE"></a>

## 32. AXCL_ID_DEVICE

AXCL Device ID。

```c
#define AXCL_ID_DEVICE (0x31)
```

<br>

<a id="AXCL_ID_HOST"></a>

## 33. AXCL_ID_HOST

AXCL Host ID。

```c
#define AXCL_ID_HOST (0x30)
```

<br>

<a id="AXCL_INVALID_C2C_CHIP_ID"></a>

## 34. AXCL_INVALID_C2C_CHIP_ID

[AXCL_DEVICE_ATTR_C2C_CHIP_ID](enum.md#AXCL_DEVICE_ATTR_C2C_CHIP_ID) 在 C2C 芯片 ID 未知时的取值。

```c
#define AXCL_INVALID_C2C_CHIP_ID 0xFFFFFFFFU
```

<br>

<a id="AXCL_INVALID_CARD_ID"></a>

## 35. AXCL_INVALID_CARD_ID

[AXCL_DEVICE_ATTR_CARD_ID](enum.md#AXCL_DEVICE_ATTR_CARD_ID) 在卡未知时的取值。

```c
#define AXCL_INVALID_CARD_ID 0xFFFFFFFFU
```

<br>

<a id="AXCL_IPC_EXPORT_FLAG_DEFAULT"></a>

## 36. AXCL_IPC_EXPORT_FLAG_DEFAULT

```c
#define AXCL_IPC_EXPORT_FLAG_DEFAULT 0x0u
```

<br>

<a id="AXCL_IPC_EXPORT_FLAG_DISABLE_PID_VALIDATION"></a>

## 37. AXCL_IPC_EXPORT_FLAG_DISABLE_PID_VALIDATION

```c
#define AXCL_IPC_EXPORT_FLAG_DISABLE_PID_VALIDATION 0x1u
```

<br>

<a id="AXCL_IPC_KEY_MAX_LEN"></a>

## 38. AXCL_IPC_KEY_MAX_LEN

```c
#define AXCL_IPC_KEY_MAX_LEN 65
```

<br>

<a id="AXCL_IPC_MAX_TARGETS"></a>

## 39. AXCL_IPC_MAX_TARGETS

```c
#define AXCL_IPC_MAX_TARGETS 64
```

<br>

<a id="AXCL_LITE"></a>

## 40. AXCL_LITE

Lite 子模块 ID。

```c
#define AXCL_LITE (0x53)
```

<br>

<a id="AXCL_NATIVE"></a>

## 41. AXCL_NATIVE

Native 子模块 ID。

```c
#define AXCL_NATIVE (0x54)
```

<br>

<a id="AXCL_PROTOCOL"></a>

## 42. AXCL_PROTOCOL

Protocol 子模块 ID。

```c
#define AXCL_PROTOCOL (0x51)
```

<br>

<a id="AXCL_RUNTIME"></a>

## 43. AXCL_RUNTIME

Runtime 子模块 ID。

```c
#define AXCL_RUNTIME (0x52)
```

<br>

<a id="AXCL_USRWORK"></a>

## 44. AXCL_USRWORK

userworker 子模块 ID。

```c
#define AXCL_USRWORK (0x5A)
```

<br>

<a id="AXCL_WORKER"></a>

## 45. AXCL_WORKER

worker 子模块 ID。

```c
#define AXCL_WORKER (0x56)
```

<br>

<a id="AXCL_YOLOV5_ANCHORS_PER_CELL"></a>

## 46. AXCL_YOLOV5_ANCHORS_PER_CELL

YOLOv5 解码 kernel 要求的每个格点的 anchor 个数。

```c
#define AXCL_YOLOV5_ANCHORS_PER_CELL 3
```

<br>

<a id="AXCL_YOLOV5_HEAD_CNT"></a>

## 47. AXCL_YOLOV5_HEAD_CNT

YOLOv5 解码 kernel 要求的 head 个数，对应 stride 8、16 和 32。

```c
#define AXCL_YOLOV5_HEAD_CNT 3
```

<br>

<a id="AX_CCL_EXPORT"></a>

## 48. AX_CCL_EXPORT

```c
#define AX_CCL_EXPORT
```

<br>

<a id="AX_CCL_IN_PLACE"></a>

## 49. AX_CCL_IN_PLACE

请求原地操作的哨兵值。

可作为 [axCclAllReduce](../axccl_api.md#axCclAllReduce)、[axCclReduce](../axccl_api.md#axCclReduce)、[axCclBroadcast](../axccl_api.md#axCclBroadcast)、[axCclAllGather](../axccl_api.md#axCclAllGather)、[axCclReduceScatter](../axccl_api.md#axCclReduceScatter)、[axCclGather](../axccl_api.md#axCclGather)（仅限 root）、[axCclAllToAll](../axccl_api.md#axCclAllToAll) 或 [axCclAllToAllV](../axccl_api.md#axCclAllToAllV) 的 `sendbuff` 传入；此时从 `recvbuff` 读取输入（AllGather/Gather 从 `recvbuff` 中本 rank 对应的片段读取）。对于 [axCclScatter](../axccl_api.md#axCclScatter)，只有 root 可以将其作为 `recvbuff` 传入。其他用法（包括 [axCclSend](../axccl_api.md#axCclSend) / [axCclRecv](../axccl_api.md#axCclRecv)）均会被拒绝。

```c
#define AX_CCL_IN_PLACE ((const void *)(-1L))
```

<br>

<a id="AX_CCL_ROOT_INFO_BYTES"></a>

## 50. AX_CCL_ROOT_INFO_BYTES

建链 root info 字节块的大小（字节）。这是稳定的传输格式常量：它属于公开 ABI，并在各 rank 之间交换，因此修改它属于不兼容变更（如需扩大，须新增带版本号的结构体）。

```c
#define AX_CCL_ROOT_INFO_BYTES 128
```

<br>

<a id="AX_ID_AXCL"></a>

## 51. AX_ID_AXCL

AXCL 模块 ID。

```c
#define AX_ID_AXCL (0x30)
```

<br>

<a id="INVALID_AXCL_CONTEXT"></a>

## 52. INVALID_AXCL_CONTEXT

无效的 Runtime Context 句柄。

```c
#define INVALID_AXCL_CONTEXT ((axclrtContext)0)
```

<br>

<a id="INVALID_AXCL_EVENT"></a>

## 53. INVALID_AXCL_EVENT

无效的 Runtime Event 句柄。

```c
#define INVALID_AXCL_EVENT ((axclrtEvent )0)
```

<br>

<a id="INVALID_AXCL_STREAM"></a>

## 54. INVALID_AXCL_STREAM

无效的 Runtime Stream 句柄。

```c
#define INVALID_AXCL_STREAM ((axclrtStream )0)
```

<br>

<a id="NO_TIMEOUT"></a>

## 55. NO_TIMEOUT

用于无限等待的超时值。

```c
#define NO_TIMEOUT (-1)
```

<br>

<a id="AXCL_EVENT_IPC"></a>

## 43. AXCL_EVENT_IPC

同一 Device 上的跨进程 Event，自动禁用计时。

```c
#define AXCL_EVENT_IPC 0x4
```

<br>

<a id="AXCL_DEF_SHMEM_ERR"></a>

## 56. AXCL_DEF_SHMEM_ERR

组合 AXCL_SHMEM 子模块错误码。

```c
#define AXCL_DEF_SHMEM_ERR(errid) AXCL_DEF_ERR(AXCL_SHMEM, (errid))
```

<br>

<a id="AXCL_SHMEM"></a>

## 57. AXCL_SHMEM

SHMEM 子模块 ID。

```c
#define AXCL_SHMEM (0x5D)
```

<br>

<a id="AX_SHMEM_EXPORT"></a>

## 58. AX_SHMEM_EXPORT

```c
#define AX_SHMEM_EXPORT
```

<br>

<a id="AX_SHMEM_UNIQUE_ID_BYTES"></a>

## 59. AX_SHMEM_UNIQUE_ID_BYTES

建链 UniqueId 字节块的大小（字节）。稳定的公开 ABI 常量，在各 PE 间带外交换。

```c
#define AX_SHMEM_UNIQUE_ID_BYTES 128
```

<br>

<a id="AX_SHMEM_DEVICE_ERROR"></a>

## 60. AX_SHMEM_DEVICE_ERROR

取得某个 `AXCL_ERR_SHMEM_*` 错误的 Device 来源编码。Runtime 流同步报告设备执行错误时保留来源，SHMEM 的阻塞接口及异步错误查询返回 Host 来源编码。

```c
axclError rc = axclrtSynchronizeStream(stream);
if (rc == AX_SHMEM_DEVICE_ERROR(AXCL_ERR_SHMEM_TIMEOUT)) {
    /* 这条流收到了 Worker 信号等待的超时错误。 */
}
```

<br>

<a id="AXCL_ENGINE_STREAM_VERSION"></a>

## 61. AXCL_ENGINE_STREAM_VERSION

```c
#define AXCL_ENGINE_STREAM_VERSION (1U)
```
