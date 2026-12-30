# 枚举

<a id="AXCL_ERROR_E"></a>

## 1. AXCL_ERROR_E

通用错误码。

```c
typedef enum {
    /**
     * @brief The operation completed successfully.
     */
    AXCL_SUCC                   = 0x00,

    /**
     * @brief A generic failure occurred.
     */
    AXCL_FAIL                   = 0x01,
    AXCL_ERR_UNKNOWN            = AXCL_FAIL,  /*!< Alias of @ref AXCL_FAIL for an unspecified error. */

    /**
     * @brief A null pointer was passed.
     */
    AXCL_ERR_NULL_POINTER       = 0x02,

    /**
     * @brief An invalid parameter was passed.
     */
    AXCL_ERR_ILLEGAL_PARAM      = 0x03,

    /**
     * @brief The requested operation is not supported.
     */
    AXCL_ERR_UNSUPPORT          = 0x04,

    /**
     * @brief The operation timed out.
     */
    AXCL_ERR_TIMEOUT            = 0x05,

    /**
     * @brief The module is busy.
     */
    AXCL_ERR_BUSY               = 0x06,

    /**
     * @brief Memory allocation failed.
     */
    AXCL_ERR_NO_MEMORY          = 0x07,

    /**
     * @brief Packet encoding failed.
     */
    AXCL_ERR_ENCODE             = 0x08,

    /**
     * @brief Packet decoding failed.
     */
    AXCL_ERR_DECODE             = 0x09,

    /**
     * @brief An unexpected response was received.
     */
    AXCL_ERR_UNEXPECT_RESPONSE  = 0x0A,

    /**
     * @brief Native operation failed without detailed error information.
     */
    AXCL_ERR_NATIVE_FAILED      = 0x0B,

    AXCL_ERR_MODULE_BASE        = 0x20,  /*!< First identifier reserved for module-specific errors. */
    AXCL_ERR_BUTT               = 0x7F  /*!< Upper boundary of the generic error identifier range. */
} AXCL_ERROR_E;
```

### 1.1. 取值

| 符号 | 值 | 说明 |
|---|---|---|
| <a id="AXCL_SUCC"></a>AXCL_SUCC | 0x00 | 操作成功完成。 |
| <a id="AXCL_FAIL"></a>AXCL_FAIL | 0x01 | 发生通用失败。 |
| <a id="AXCL_ERR_UNKNOWN"></a>AXCL_ERR_UNKNOWN | AXCL_FAIL | [AXCL_FAIL](#AXCL_FAIL) 的别名，表示未指定的错误。 |
| <a id="AXCL_ERR_NULL_POINTER"></a>AXCL_ERR_NULL_POINTER | 0x02 | 传入空指针。 |
| <a id="AXCL_ERR_ILLEGAL_PARAM"></a>AXCL_ERR_ILLEGAL_PARAM | 0x03 | 传入非法参数。 |
| <a id="AXCL_ERR_UNSUPPORT"></a>AXCL_ERR_UNSUPPORT | 0x04 | 请求的操作不支持。 |
| <a id="AXCL_ERR_TIMEOUT"></a>AXCL_ERR_TIMEOUT | 0x05 | 操作超时。 |
| <a id="AXCL_ERR_BUSY"></a>AXCL_ERR_BUSY | 0x06 | 模块忙。 |
| <a id="AXCL_ERR_NO_MEMORY"></a>AXCL_ERR_NO_MEMORY | 0x07 | 内存分配失败。 |
| <a id="AXCL_ERR_ENCODE"></a>AXCL_ERR_ENCODE | 0x08 | 报文编码失败。 |
| <a id="AXCL_ERR_DECODE"></a>AXCL_ERR_DECODE | 0x09 | 报文解码失败。 |
| <a id="AXCL_ERR_UNEXPECT_RESPONSE"></a>AXCL_ERR_UNEXPECT_RESPONSE | 0x0A | 收到非预期响应。 |
| <a id="AXCL_ERR_NATIVE_FAILED"></a>AXCL_ERR_NATIVE_FAILED | 0x0B | Native 操作失败且无详细错误信息。 |
| <a id="AXCL_ERR_MODULE_BASE"></a>AXCL_ERR_MODULE_BASE | 0x20 | 为模块特定错误保留的第一个标识符。 |
| <a id="AXCL_ERR_BUTT"></a>AXCL_ERR_BUTT | 0x7F | 通用错误标识符范围的上边界。 |

<br>

<a id="axCclDataType"></a>

## 2. axCclDataType

集合通信数据类型。覆盖范围以各框架实际使用的类型为准。

```c
typedef enum axCclDataType {
    AX_CCL_DT_INT8       = 0,
    AX_CCL_DT_UINT8      = 1,
    AX_CCL_DT_INT16      = 2,
    AX_CCL_DT_UINT16     = 3,
    AX_CCL_DT_INT32      = 4,
    AX_CCL_DT_UINT32     = 5,
    AX_CCL_DT_INT64      = 6,
    AX_CCL_DT_UINT64     = 7,
    AX_CCL_DT_FP16       = 8,
    AX_CCL_DT_FP32       = 9,
    AX_CCL_DT_FP64       = 10,
    AX_CCL_DT_BF16       = 11,
    AX_CCL_DT_FP8_E4M3   = 12,
    AX_CCL_DT_FP8_E5M2   = 13,
    AX_CCL_DT_BUTT
} axCclDataType;
```

### 2.1. 取值

| 符号 | 值 | 说明 |
|---|---|---|
| <a id="AX_CCL_DT_INT8"></a>AX_CCL_DT_INT8 | 0 | - |
| <a id="AX_CCL_DT_UINT8"></a>AX_CCL_DT_UINT8 | 1 | - |
| <a id="AX_CCL_DT_INT16"></a>AX_CCL_DT_INT16 | 2 | - |
| <a id="AX_CCL_DT_UINT16"></a>AX_CCL_DT_UINT16 | 3 | - |
| <a id="AX_CCL_DT_INT32"></a>AX_CCL_DT_INT32 | 4 | - |
| <a id="AX_CCL_DT_UINT32"></a>AX_CCL_DT_UINT32 | 5 | - |
| <a id="AX_CCL_DT_INT64"></a>AX_CCL_DT_INT64 | 6 | - |
| <a id="AX_CCL_DT_UINT64"></a>AX_CCL_DT_UINT64 | 7 | - |
| <a id="AX_CCL_DT_FP16"></a>AX_CCL_DT_FP16 | 8 | - |
| <a id="AX_CCL_DT_FP32"></a>AX_CCL_DT_FP32 | 9 | - |
| <a id="AX_CCL_DT_FP64"></a>AX_CCL_DT_FP64 | 10 | - |
| <a id="AX_CCL_DT_BF16"></a>AX_CCL_DT_BF16 | 11 | - |
| <a id="AX_CCL_DT_FP8_E4M3"></a>AX_CCL_DT_FP8_E4M3 | 12 | - |
| <a id="AX_CCL_DT_FP8_E5M2"></a>AX_CCL_DT_FP8_E5M2 | 13 | - |
| <a id="AX_CCL_DT_BUTT"></a>AX_CCL_DT_BUTT | - | - |

<br>

<a id="axCclRedOp"></a>

## 3. axCclRedOp

内置归约算子。

```c
typedef enum axCclRedOp {
    AX_CCL_OP_SUM  = 0,
    AX_CCL_OP_PROD = 1,
    AX_CCL_OP_MIN  = 2,
    AX_CCL_OP_MAX  = 3,
    AX_CCL_OP_AVG  = 4,
    AX_CCL_OP_BUTT,
    /* Largest legal custom handle. Built-in numbers and BUTT remain unchanged. */
    AX_CCL_OP_MAX_CUSTOM = 0x7fffffff
} axCclRedOp;
```

### 3.1. 取值

| 符号 | 值 | 说明 |
|---|---|---|
| <a id="AX_CCL_OP_SUM"></a>AX_CCL_OP_SUM | 0 | - |
| <a id="AX_CCL_OP_PROD"></a>AX_CCL_OP_PROD | 1 | - |
| <a id="AX_CCL_OP_MIN"></a>AX_CCL_OP_MIN | 2 | - |
| <a id="AX_CCL_OP_MAX"></a>AX_CCL_OP_MAX | 3 | - |
| <a id="AX_CCL_OP_AVG"></a>AX_CCL_OP_AVG | 4 | - |
| <a id="AX_CCL_OP_BUTT"></a>AX_CCL_OP_BUTT | - | - |
| <a id="AX_CCL_OP_MAX_CUSTOM"></a>AX_CCL_OP_MAX_CUSTOM | 0x7fffffff | - |

<br>

<a id="axCclScalarResidence"></a>

## 4. axCclScalarResidence

归约预乘标量所在的位置，用于 [axCclRedOpCreatePreMulSum](../axccl_api.md#axCclRedOpCreatePreMulSum)。

```c
typedef enum axCclScalarResidence {
    AX_CCL_RES_HOST   = 0,  /*!< Scalar points to Host-accessible memory. */
    AX_CCL_RES_DEVICE = 1,  /*!< Scalar points to Device memory. */
} axCclScalarResidence;
```

### 4.1. 取值

| 符号 | 值 | 说明 |
|---|---|---|
| <a id="AX_CCL_RES_HOST"></a>AX_CCL_RES_HOST | 0 | 标量指向 Host 可访问的内存。 |
| <a id="AX_CCL_RES_DEVICE"></a>AX_CCL_RES_DEVICE | 1 | 标量指向 Device 内存。 |

<br>

<a id="axclrtDevAttr"></a>

## 5. axclrtDevAttr

[axclrtGetDeviceInfo](../device_api.md#axclrtGetDeviceInfo) 使用的 Device 属性类型。

```c
typedef enum axclrtDevAttr {
    AXCL_DEVICE_ATTR_PHYSICAL_DEVICE_ID = 0,  /*!< Physical device ID mapped from the virtual device ID. */
    AXCL_DEVICE_ATTR_TYPE,                    /*!< Device transport type: 0 local, 1 PCIe, or 2 USB. */
    AXCL_DEVICE_ATTR_UID,                     /*!< Device unique identifier; requires an active device. */
    AXCL_DEVICE_ATTR_PCIE_DOMAIN,             /*!< PCIe domain number. */
    AXCL_DEVICE_ATTR_PCIE_BUS,                /*!< PCIe bus number. */
    AXCL_DEVICE_ATTR_PCIE_DEV,                /*!< PCIe device number. */
    AXCL_DEVICE_ATTR_PCIE_FUNC,               /*!< PCIe function number. */
    AXCL_DEVICE_ATTR_PCIE_VENDOR_ID,          /*!< PCIe Vendor ID. */
    AXCL_DEVICE_ATTR_PCIE_DEVICE_ID,          /*!< PCIe Device ID. */
    AXCL_DEVICE_ATTR_PCIE_SUB_VENDOR_ID,      /*!< PCIe Subsystem Vendor ID. */
    AXCL_DEVICE_ATTR_PCIE_SUB_DEVICE_ID,      /*!< PCIe Subsystem Device ID. */
    AXCL_DEVICE_ATTR_PCIE_MAX_SPEED,          /*!< PCIe maximum link speed in MT/s (e.g. 32000 for 32.0 GT/s). */
    AXCL_DEVICE_ATTR_PCIE_MAX_WIDTH,          /*!< PCIe maximum link width (e.g. 8 for x8). */
    AXCL_DEVICE_ATTR_PCIE_CUR_SPEED,          /*!< PCIe current link speed in MT/s (e.g. 8000 for 8.0 GT/s). */
    AXCL_DEVICE_ATTR_PCIE_CUR_WIDTH,          /*!< PCIe current link width (e.g. 4 for x4). */
    AXCL_DEVICE_ATTR_CARD_ID,                 /*!< Physical card ID reported by the driver (chips connected over C2C share one card);
                                                   @ref AXCL_INVALID_CARD_ID if unknown. */
    AXCL_DEVICE_ATTR_C2C_CHIP_ID,             /*!< C2C chip ID of the device on its card; @ref AXCL_INVALID_C2C_CHIP_ID if unknown. */
    AXCL_DEVICE_ATTR_BUTT                     /*!< Upper boundary of valid device attributes. */
} axclrtDevAttr;
```

### 5.1. 取值

| 符号 | 值 | 说明 |
|---|---|---|
| <a id="AXCL_DEVICE_ATTR_PHYSICAL_DEVICE_ID"></a>AXCL_DEVICE_ATTR_PHYSICAL_DEVICE_ID | 0 | 虚拟 Device ID 映射到的物理 Device ID。 |
| <a id="AXCL_DEVICE_ATTR_TYPE"></a>AXCL_DEVICE_ATTR_TYPE | - | Device 传输类型：0 表示本地，1 表示 PCIe，2 表示 USB。 |
| <a id="AXCL_DEVICE_ATTR_UID"></a>AXCL_DEVICE_ATTR_UID | - | Device 唯一标识符；要求 Device 已激活。 |
| <a id="AXCL_DEVICE_ATTR_PCIE_DOMAIN"></a>AXCL_DEVICE_ATTR_PCIE_DOMAIN | - | PCIe domain 编号。 |
| <a id="AXCL_DEVICE_ATTR_PCIE_BUS"></a>AXCL_DEVICE_ATTR_PCIE_BUS | - | PCIe bus 编号。 |
| <a id="AXCL_DEVICE_ATTR_PCIE_DEV"></a>AXCL_DEVICE_ATTR_PCIE_DEV | - | PCIe device 编号。 |
| <a id="AXCL_DEVICE_ATTR_PCIE_FUNC"></a>AXCL_DEVICE_ATTR_PCIE_FUNC | - | PCIe function 编号。 |
| <a id="AXCL_DEVICE_ATTR_PCIE_VENDOR_ID"></a>AXCL_DEVICE_ATTR_PCIE_VENDOR_ID | - | PCIe Vendor ID。 |
| <a id="AXCL_DEVICE_ATTR_PCIE_DEVICE_ID"></a>AXCL_DEVICE_ATTR_PCIE_DEVICE_ID | - | PCIe Device ID。 |
| <a id="AXCL_DEVICE_ATTR_PCIE_SUB_VENDOR_ID"></a>AXCL_DEVICE_ATTR_PCIE_SUB_VENDOR_ID | - | PCIe Subsystem Vendor ID。 |
| <a id="AXCL_DEVICE_ATTR_PCIE_SUB_DEVICE_ID"></a>AXCL_DEVICE_ATTR_PCIE_SUB_DEVICE_ID | - | PCIe Subsystem Device ID。 |
| <a id="AXCL_DEVICE_ATTR_PCIE_MAX_SPEED"></a>AXCL_DEVICE_ATTR_PCIE_MAX_SPEED | - | PCIe 最大链路速率，单位为 MT/s（例如 32000 表示 32.0 GT/s）。 |
| <a id="AXCL_DEVICE_ATTR_PCIE_MAX_WIDTH"></a>AXCL_DEVICE_ATTR_PCIE_MAX_WIDTH | - | PCIe 最大链路宽度（例如 8 表示 x8）。 |
| <a id="AXCL_DEVICE_ATTR_PCIE_CUR_SPEED"></a>AXCL_DEVICE_ATTR_PCIE_CUR_SPEED | - | PCIe 当前链路速率，单位为 MT/s（例如 8000 表示 8.0 GT/s）。 |
| <a id="AXCL_DEVICE_ATTR_PCIE_CUR_WIDTH"></a>AXCL_DEVICE_ATTR_PCIE_CUR_WIDTH | - | PCIe 当前链路宽度（例如 4 表示 x4）。 |
| <a id="AXCL_DEVICE_ATTR_CARD_ID"></a>AXCL_DEVICE_ATTR_CARD_ID | - | 驱动上报的物理卡 ID（经 C2C 互联的芯片属于同一张卡）；未知时为 [AXCL_INVALID_CARD_ID](macro.md#AXCL_INVALID_CARD_ID)。 |
| <a id="AXCL_DEVICE_ATTR_C2C_CHIP_ID"></a>AXCL_DEVICE_ATTR_C2C_CHIP_ID | - | Device 在所属卡上的 C2C 芯片 ID；未知时为 [AXCL_INVALID_C2C_CHIP_ID](macro.md#AXCL_INVALID_C2C_CHIP_ID)。 |
| <a id="AXCL_DEVICE_ATTR_BUTT"></a>AXCL_DEVICE_ATTR_BUTT | - | 有效 Device 属性的上边界。 |

<br>

<a id="axclrtDeviceState"></a>

## 6. axclrtDeviceState

[axclrtRegDeviceStateCallback](../device_api.md#axclrtRegDeviceStateCallback) 使用的 Device 状态。

```c
typedef enum axclrtDeviceState {
    AXCL_RT_DEVICE_STATE_ONLINE = 0,   /*!< The device is online; currently not reported by the callback. */
    AXCL_RT_DEVICE_STATE_OFFLINE = 1,  /*!< The device, or the worker process serving this process on it, has become unavailable. */
    AXCL_RT_DEVICE_STATE_BUTT          /*!< Upper boundary of valid device states. */
} axclrtDeviceState;
```

### 6.1. 取值

| 符号 | 值 | 说明 |
|---|---|---|
| <a id="AXCL_RT_DEVICE_STATE_ONLINE"></a>AXCL_RT_DEVICE_STATE_ONLINE | 0 | Device 在线；当前回调不会报告此状态。 |
| <a id="AXCL_RT_DEVICE_STATE_OFFLINE"></a>AXCL_RT_DEVICE_STATE_OFFLINE | 1 | Device 或在该 Device 上为本进程服务的 worker 进程已不可用。 |
| <a id="AXCL_RT_DEVICE_STATE_BUTT"></a>AXCL_RT_DEVICE_STATE_BUTT | - | 有效 Device 状态的上边界。 |

<br>

<a id="axclrtDeviceStatus"></a>

## 7. axclrtDeviceStatus

[axclrtQueryDeviceStatus](../device_api.md#axclrtQueryDeviceStatus) 使用的 Device 可用状态。

```c
typedef enum axclrtDeviceStatus {
    AXCL_RT_DEVICE_STATUS_ABNORMAL = 0,  /*!< The device is visible and exists, but is not active or is offline. */
    AXCL_RT_DEVICE_STATUS_NORMAL = 1,    /*!< The device is visible, exists, is active, and is not offline. */
} axclrtDeviceStatus;
```

### 7.1. 取值

| 符号 | 值 | 说明 |
|---|---|---|
| <a id="AXCL_RT_DEVICE_STATUS_ABNORMAL"></a>AXCL_RT_DEVICE_STATUS_ABNORMAL | 0 | Device 可见且存在，但未激活或已离线。 |
| <a id="AXCL_RT_DEVICE_STATUS_NORMAL"></a>AXCL_RT_DEVICE_STATUS_NORMAL | 1 | Device 可见、存在、已激活且未离线。 |

<br>

<a id="axclrtEngineDataLayout"></a>

## 8. axclrtEngineDataLayout

Tensor 布局定义。

```c
typedef enum axclrtEngineDataLayout {
    AXCL_DATA_LAYOUT_NONE = 0,  /*!< Unspecified tensor layout. */
    AXCL_DATA_LAYOUT_NHWC = 1,  /*!< Batch, height, width, channel layout. */
    AXCL_DATA_LAYOUT_NCHW = 2,  /*!< Batch, channel, height, width layout. */
} axclrtEngineDataLayout;
```

### 8.1. 取值

| 符号 | 值 | 说明 |
|---|---|---|
| <a id="AXCL_DATA_LAYOUT_NONE"></a>AXCL_DATA_LAYOUT_NONE | 0 | 未指定 Tensor 布局。 |
| <a id="AXCL_DATA_LAYOUT_NHWC"></a>AXCL_DATA_LAYOUT_NHWC | 1 | Batch、height、width、channel 布局。 |
| <a id="AXCL_DATA_LAYOUT_NCHW"></a>AXCL_DATA_LAYOUT_NCHW | 2 | Batch、channel、height、width 布局。 |

<br>

<a id="axclrtEngineModelKind"></a>

## 9. axclrtEngineModelKind

模型 NPU core 数量分类。

```c
typedef enum axclrtEngineModelKind {
    AXCL_MODEL_TYPE_1CORE = 0,  /*!< Model compiled for one NPU core. */
    AXCL_MODEL_TYPE_2CORE = 1,  /*!< Model compiled for two NPU cores. */
    AXCL_MODEL_TYPE_3CORE = 2,  /*!< Model compiled for three NPU cores. Unsupported on AX8860. */
} axclrtEngineModelKind;
```

### 9.1. 取值

| 符号 | 值 | 说明 |
|---|---|---|
| <a id="AXCL_MODEL_TYPE_1CORE"></a>AXCL_MODEL_TYPE_1CORE | 0 | 为一个 NPU core 编译的模型。 |
| <a id="AXCL_MODEL_TYPE_2CORE"></a>AXCL_MODEL_TYPE_2CORE | 1 | 为两个 NPU core 编译的模型。 |
| <a id="AXCL_MODEL_TYPE_3CORE"></a>AXCL_MODEL_TYPE_3CORE | 2 | 为三个 NPU core 编译的模型。AX8860 不支持。 |

<br>

<a id="axclrtEngineVNpuKind"></a>

## 10. axclrtEngineVNpuKind

VNPU 调度模式。

```c
typedef enum axclrtEngineVNpuKind {
    AXCL_VNPU_DISABLE = 0,     /*!< Disable VNPU mode. */
    AXCL_VNPU_ENABLE = 1,      /*!< Enable VNPU mode. */
    AXCL_VNPU_BIG_LITTLE = 2,  /*!< Select the big-little VNPU mode. Unsupported on AX8860. */
    AXCL_VNPU_LITTLE_BIG = 3,  /*!< Select the little-big VNPU mode. Unsupported on AX8860. */
} axclrtEngineVNpuKind;
```

### 10.1. 取值

| 符号 | 值 | 说明 |
|---|---|---|
| <a id="AXCL_VNPU_DISABLE"></a>AXCL_VNPU_DISABLE | 0 | 禁用 VNPU 模式。 |
| <a id="AXCL_VNPU_ENABLE"></a>AXCL_VNPU_ENABLE | 1 | 启用 VNPU 模式。 |
| <a id="AXCL_VNPU_BIG_LITTLE"></a>AXCL_VNPU_BIG_LITTLE | 2 | 选择 big-little VNPU 模式。AX8860 不支持。 |
| <a id="AXCL_VNPU_LITTLE_BIG"></a>AXCL_VNPU_LITTLE_BIG | 3 | 选择 little-big VNPU 模式。AX8860 不支持。 |

<br>

<a id="axclrtEventStatus"></a>

## 11. axclrtEventStatus

Event 状态枚举。

```c
typedef enum axclrtEventStatus {
    AXCL_EVENT_STATUS_COMPLETE  = 0,       /*!< All tasks captured by the event have completed */
    AXCL_EVENT_STATUS_NOT_READY = 1,       /*!< At least one task captured by the event has not completed */
    AXCL_EVENT_STATUS_RESERVED  = 0xFFFF,  /*!< Reserved; set when the query call itself fails */
} axclrtEventStatus;
```

### 11.1. 取值

| 符号 | 值 | 说明 |
|---|---|---|
| <a id="AXCL_EVENT_STATUS_COMPLETE"></a>AXCL_EVENT_STATUS_COMPLETE | 0 | Event 捕获的所有 Task 均已完成。 |
| <a id="AXCL_EVENT_STATUS_NOT_READY"></a>AXCL_EVENT_STATUS_NOT_READY | 1 | Event 捕获的 Task 中至少有一个尚未完成。 |
| <a id="AXCL_EVENT_STATUS_RESERVED"></a>AXCL_EVENT_STATUS_RESERVED | 0xFFFF | 保留值；查询调用本身失败时设置。 |

<br>

<a id="axclrtFileTransferPolicy"></a>

## 12. axclrtFileTransferPolicy

文件传输操作。

```c
typedef enum axclrtFileTransferPolicy {
    FILE_TRANSFER_FROM_HOST_TO_DEVICE = 0,    /*!< Copy a Host file to the Device. */
    FILE_TRANSFER_FROM_DEVICE_TO_HOST = 1,    /*!< Copy a Device file to the Host. */
    FILE_TRANSFER_FROM_DEVICE_TO_DEVICE = 2,  /*!< Copy a file within the Device. */
    FILE_TRANSFER_REMOVE_DEVICE_FILE = 3,     /*!< Remove a Device file. */
} axclrtFileTransferPolicy;
```

### 12.1. 取值

| 符号 | 值 | 说明 |
|---|---|---|
| <a id="FILE_TRANSFER_FROM_HOST_TO_DEVICE"></a>FILE_TRANSFER_FROM_HOST_TO_DEVICE | 0 | 将 Host 文件复制到 Device。 |
| <a id="FILE_TRANSFER_FROM_DEVICE_TO_HOST"></a>FILE_TRANSFER_FROM_DEVICE_TO_HOST | 1 | 将 Device 文件复制到 Host。 |
| <a id="FILE_TRANSFER_FROM_DEVICE_TO_DEVICE"></a>FILE_TRANSFER_FROM_DEVICE_TO_DEVICE | 2 | 在 Device 内复制文件。 |
| <a id="FILE_TRANSFER_REMOVE_DEVICE_FILE"></a>FILE_TRANSFER_REMOVE_DEVICE_FILE | 3 | 删除 Device 文件。 |

<br>

<a id="axclrtLogTarget"></a>

## 13. axclrtLogTarget

[axclrtSetLogLevel](../other_api.md#axclrtSetLogLevel) 和 [axclrtGetLogLevel](../other_api.md#axclrtGetLogLevel) 的日志级别目标。

```c
typedef enum {
    AXCL_LOG_TARGET_HOST_RUNTIME_FILE = 0,    /*!< Host runtime file logger (asynchronous). */
    AXCL_LOG_TARGET_HOST_RUNTIME_CONSOLE,     /*!< Host runtime console logger (synchronous). */
    AXCL_LOG_TARGET_DEVICE_WORKER_FILE,       /*!< Device worker file logger of the current thread's active Device.
                                                   Requires an active Device on the current thread; call
                                                   @ref axclrtSetDevice or @ref axclrtCreateContext first. */
    AXCL_LOG_TARGET_DEVICE_WORKER_CONSOLE,    /*!< Device worker console logger of the current thread's active Device.
                                                   Requires an active Device on the current thread; call
                                                   @ref axclrtSetDevice or @ref axclrtCreateContext first. */
    AXCL_LOG_TARGET_BUTT,                     /*!< Invalid target; boundary value only. */
} axclrtLogTarget;
```

### 13.1. 取值

| 符号 | 值 | 说明 |
|---|---|---|
| <a id="AXCL_LOG_TARGET_HOST_RUNTIME_FILE"></a>AXCL_LOG_TARGET_HOST_RUNTIME_FILE | 0 | Host 运行时文件日志（异步）。 |
| <a id="AXCL_LOG_TARGET_HOST_RUNTIME_CONSOLE"></a>AXCL_LOG_TARGET_HOST_RUNTIME_CONSOLE | - | Host 运行时控制台日志（同步）。 |
| <a id="AXCL_LOG_TARGET_DEVICE_WORKER_FILE"></a>AXCL_LOG_TARGET_DEVICE_WORKER_FILE | - | 当前线程已激活 Device 的 device worker 文件日志。需要当前线程已激活 Device；请先调用 [axclrtSetDevice](../device_api.md#axclrtSetDevice) 或 [axclrtCreateContext](../context_api.md#axclrtCreateContext)。 |
| <a id="AXCL_LOG_TARGET_DEVICE_WORKER_CONSOLE"></a>AXCL_LOG_TARGET_DEVICE_WORKER_CONSOLE | - | 当前线程已激活 Device 的 device worker 控制台日志。需要当前线程已激活 Device；请先调用 [axclrtSetDevice](../device_api.md#axclrtSetDevice) 或 [axclrtCreateContext](../context_api.md#axclrtCreateContext)。 |
| <a id="AXCL_LOG_TARGET_BUTT"></a>AXCL_LOG_TARGET_BUTT | - | 无效目标，仅作为边界值。 |

<br>

<a id="axclrtMemAttr"></a>

## 14. axclrtMemAttr

[axclrtGetMemInfo](../memory_api.md#axclrtGetMemInfo) 使用的内存信息类型。

```c
typedef enum axclrtMemAttr {
    AXCL_DDR_CMM = 0,  /*!< Device contiguous memory manager pools. */
    AXCL_DDR_SYS = 1,  /*!< Device system memory reported by MemFree and MemTotal. */
} axclrtMemAttr;
```

### 14.1. 取值

| 符号 | 值 | 说明 |
|---|---|---|
| <a id="AXCL_DDR_CMM"></a>AXCL_DDR_CMM | 0 | Device 连续内存管理器内存池。 |
| <a id="AXCL_DDR_SYS"></a>AXCL_DDR_SYS | 1 | 由 MemFree 和 MemTotal 报告的 Device 系统内存。 |

<br>

<a id="axclrtMemLocationType"></a>

## 15. axclrtMemLocationType

[axclrtPointerGetAttributes](../memory_api.md#axclrtPointerGetAttributes) 使用的内存位置类型。

```c
typedef enum axclrtMemLocationType {
    AXCL_MEM_LOCATION_TYPE_UNREGISTERED = 0,  /*!< Pointer is not tracked by the AXCL runtime. */
    AXCL_MEM_LOCATION_TYPE_HOST = 1,          /*!< Pointer refers to host memory. */
    AXCL_MEM_LOCATION_TYPE_DEVICE = 2,        /*!< Pointer refers to device memory. */
} axclrtMemLocationType;
```

### 15.1. 取值

| 符号 | 值 | 说明 |
|---|---|---|
| <a id="AXCL_MEM_LOCATION_TYPE_UNREGISTERED"></a>AXCL_MEM_LOCATION_TYPE_UNREGISTERED | 0 | 指针未被 AXCL Runtime 跟踪。 |
| <a id="AXCL_MEM_LOCATION_TYPE_HOST"></a>AXCL_MEM_LOCATION_TYPE_HOST | 1 | 指针指向 Host 内存。 |
| <a id="AXCL_MEM_LOCATION_TYPE_DEVICE"></a>AXCL_MEM_LOCATION_TYPE_DEVICE | 2 | 指针指向 Device 内存。 |

<br>

<a id="axclrtMemMallocPolicy"></a>

## 16. axclrtMemMallocPolicy

内存分配策略枚举。

```c
typedef enum axclrtMemMallocPolicy {
    AXCL_MEM_MALLOC_HUGE_FIRST      = 0,  /*!< 128-byte aligned; currently the same as the other page policies */
    AXCL_MEM_MALLOC_HUGE_ONLY       = 1,  /*!< 128-byte aligned; currently the same as the other page policies */
    AXCL_MEM_MALLOC_NORMAL_ONLY     = 2   /*!< 128-byte aligned; currently the same as the other page policies */
} axclrtMemMallocPolicy;
```

### 16.1. 取值

| 符号 | 值 | 说明 |
|---|---|---|
| <a id="AXCL_MEM_MALLOC_HUGE_FIRST"></a>AXCL_MEM_MALLOC_HUGE_FIRST | 0 | 按 128 字节对齐；当前与其他页类型策略相同。 |
| <a id="AXCL_MEM_MALLOC_HUGE_ONLY"></a>AXCL_MEM_MALLOC_HUGE_ONLY | 1 | 按 128 字节对齐；当前与其他页类型策略相同。 |
| <a id="AXCL_MEM_MALLOC_NORMAL_ONLY"></a>AXCL_MEM_MALLOC_NORMAL_ONLY | 2 | 按 128 字节对齐；当前与其他页类型策略相同。 |

<br>

<a id="axclrtMemcpyKind"></a>

## 17. axclrtMemcpyKind

Memcpy 类型枚举。

```c
typedef enum axclrtMemcpyKind {
    AXCL_MEMCPY_HOST_TO_HOST         = 0,   /*!< Host virtual memory to host virtual memory */
    AXCL_MEMCPY_HOST_TO_DEVICE       = 1,   /*!< Host virtual memory to device memory */
    AXCL_MEMCPY_DEVICE_TO_HOST       = 2,   /*!< Device memory to host virtual memory */
    AXCL_MEMCPY_DEVICE_TO_DEVICE     = 3    /*!< Device memory to device memory */
} axclrtMemcpyKind;
```

### 17.1. 取值

| 符号 | 值 | 说明 |
|---|---|---|
| <a id="AXCL_MEMCPY_HOST_TO_HOST"></a>AXCL_MEMCPY_HOST_TO_HOST | 0 | Host 虚拟内存到 Host 虚拟内存。 |
| <a id="AXCL_MEMCPY_HOST_TO_DEVICE"></a>AXCL_MEMCPY_HOST_TO_DEVICE | 1 | Host 虚拟内存到 Device 内存。 |
| <a id="AXCL_MEMCPY_DEVICE_TO_HOST"></a>AXCL_MEMCPY_DEVICE_TO_HOST | 2 | Device 内存到 Host 虚拟内存。 |
| <a id="AXCL_MEMCPY_DEVICE_TO_DEVICE"></a>AXCL_MEMCPY_DEVICE_TO_DEVICE | 3 | Device 内存到 Device 内存。 |

<br>

<a id="axclrtPointerAttributeFlag"></a>

## 18. axclrtPointerAttributeFlag

[axclrtPointerGetAttributes](../memory_api.md#axclrtPointerGetAttributes) 使用的指针属性标志。

```c
typedef enum axclrtPointerAttributeFlag {
    AXCL_POINTER_ATTRIBUTE_FLAG_NONE = 0,      /*!< No additional pointer attributes. */
    AXCL_POINTER_ATTRIBUTE_FLAG_CACHED = 1,    /*!< Device memory is mapped as cached memory. */
} axclrtPointerAttributeFlag;
```

### 18.1. 取值

| 符号 | 值 | 说明 |
|---|---|---|
| <a id="AXCL_POINTER_ATTRIBUTE_FLAG_NONE"></a>AXCL_POINTER_ATTRIBUTE_FLAG_NONE | 0 | 无附加指针属性。 |
| <a id="AXCL_POINTER_ATTRIBUTE_FLAG_CACHED"></a>AXCL_POINTER_ATTRIBUTE_FLAG_CACHED | 1 | Device 内存映射为 cached 内存。 |

<br>

<a id="axclrtStreamStatus"></a>

## 19. axclrtStreamStatus

Stream 状态枚举。

```c
typedef enum axclrtStreamStatus {
    AXCL_STREAM_STATUS_COMPLETE  = 0,       /*!< All tasks on the stream have completed */
    AXCL_STREAM_STATUS_NOT_READY = 1,       /*!< At least one task on the stream has not completed */
    AXCL_STREAM_STATUS_RESERVED  = 0xFFFF,  /*!< Reserved; set when the query call itself fails */
} axclrtStreamStatus;
```

### 19.1. 取值

| 符号 | 值 | 说明 |
|---|---|---|
| <a id="AXCL_STREAM_STATUS_COMPLETE"></a>AXCL_STREAM_STATUS_COMPLETE | 0 | Stream 上的所有 Task 均已完成。 |
| <a id="AXCL_STREAM_STATUS_NOT_READY"></a>AXCL_STREAM_STATUS_NOT_READY | 1 | Stream 上至少有一个 Task 尚未完成。 |
| <a id="AXCL_STREAM_STATUS_RESERVED"></a>AXCL_STREAM_STATUS_RESERVED | 0xFFFF | 保留值；查询调用本身失败时设置。 |

<br>

<a id="axShmemInitFlag"></a>

## 20. axShmemInitFlag

[axShmemInitAttr](struct.md#axShmemInitAttr) 中 `flags` 字段的特性标志。

```c
typedef enum axShmemInitFlag {
    AX_SHMEM_INIT_FLAG_NONE = 0,                      /**< Default behavior: create both memory and signal heaps. */
    AX_SHMEM_INIT_FLAG_DISABLE_SIGNALHEAP = (1u << 0), /**< Skip the hardware signal heap. Large RMA uses one DMA lane because dual-lane completion requires reserved signal slots. */
} axShmemInitFlag;
```

### 20.1. 取值

| 符号 | 值 | 说明 |
|---|---|---|
| <a id="AX_SHMEM_INIT_FLAG_NONE"></a>AX_SHMEM_INIT_FLAG_NONE | 0 | 默认行为：同时创建对称内存堆与硬件信号堆。 |
| <a id="AX_SHMEM_INIT_FLAG_DISABLE_SIGNALHEAP"></a>AX_SHMEM_INIT_FLAG_DISABLE_SIGNALHEAP | (1u << 0) | 跳过为本域创建对称硬件信号堆，大块 RMA 使用单个 DMA 通道。 |

<br>

<a id="axShmemSignalCmp"></a>

## 21. axShmemSignalCmp

硬件信号等待比较条件。

```c
typedef enum axShmemSignalCmp {
    AX_SHMEM_CMP_GE = 0,     /**< Block the stream until local `sig[idx] >= cmpVal`. */
} axShmemSignalCmp;
```

### 21.1. 取值

| 符号 | 值 | 说明 |
|---|---|---|
| <a id="AX_SHMEM_CMP_GE"></a>AX_SHMEM_CMP_GE | 0 | 阻塞 Stream 直到本地 `sig[idx] >= cmpVal`。 |

<br>

<a id="axShmemSignalOp"></a>

## 22. axShmemSignalOp

硬件信号更新算子。

```c
typedef enum axShmemSignalOp {
    AX_SHMEM_SIGNAL_SET = 0, /**< Write 16-bit `sigValue` to target `sig[idx]`. */
} axShmemSignalOp;
```

### 22.1. 取值

| 符号 | 值 | 说明 |
|---|---|---|
| <a id="AX_SHMEM_SIGNAL_SET"></a>AX_SHMEM_SIGNAL_SET | 0 | 向目标 `sig[idx]` 写入 16 位 `sigValue`。 |

<br>

<a id="axclrtEngineStreamAccessMode"></a>

## 23. axclrtEngineStreamAccessMode

Engine Stream IO 缓冲区的访问方向。

```c
typedef enum axclrtEngineStreamAccessMode {
    AXCL_ENGINE_STREAM_ACCESS_READ       = 1, /*!< Read-only input. */
    AXCL_ENGINE_STREAM_ACCESS_WRITE      = 2, /*!< Write-only output. */
    AXCL_ENGINE_STREAM_ACCESS_READ_WRITE = 3, /*!< In-place read and write. */
} axclrtEngineStreamAccessMode;
```

### 23.1. 取值

| 符号 | 值 | 说明 |
|---|---|---|
| <a id="AXCL_ENGINE_STREAM_ACCESS_READ"></a>AXCL_ENGINE_STREAM_ACCESS_READ | 1 | 只读输入。 |
| <a id="AXCL_ENGINE_STREAM_ACCESS_WRITE"></a>AXCL_ENGINE_STREAM_ACCESS_WRITE | 2 | 只写输出。 |
| <a id="AXCL_ENGINE_STREAM_ACCESS_READ_WRITE"></a>AXCL_ENGINE_STREAM_ACCESS_READ_WRITE | 3 | 原地读写。 |

<br>

<a id="axclrtEngineStreamMemType"></a>

## 24. axclrtEngineStreamMemType

Engine Stream IO 缓冲区的内存类型。

```c
typedef enum axclrtEngineStreamMemType {
    AXCL_ENGINE_STREAM_MEM_AUTO            = 0, /*!< Resolve CACHED/UNCACHED automatically from the Device memory address on Host. */
    AXCL_ENGINE_STREAM_MEM_HOST            = 1, /*!< Host virtual-only memory (CPU backend only). */
    AXCL_ENGINE_STREAM_MEM_SHARED_UNCACHED = 2, /*!< Shared uncached memory with both VA and PA. */
    AXCL_ENGINE_STREAM_MEM_SHARED_CACHED   = 3, /*!< Shared cached memory with both VA and PA. */
    AXCL_ENGINE_STREAM_MEM_DEVICE_ONLY     = 4, /*!< Device-only memory (reserved; unsupported on NPU admission). */
} axclrtEngineStreamMemType;
```

### 24.1. 取值

| 符号 | 值 | 说明 |
|---|---|---|
| <a id="AXCL_ENGINE_STREAM_MEM_AUTO"></a>AXCL_ENGINE_STREAM_MEM_AUTO | 0 | 在 Host 侧根据设备内存地址自动解析 CACHED/UNCACHED。 |
| <a id="AXCL_ENGINE_STREAM_MEM_HOST"></a>AXCL_ENGINE_STREAM_MEM_HOST | 1 | 仅 Host 虚拟内存（仅限 CPU 后端）。 |
| <a id="AXCL_ENGINE_STREAM_MEM_SHARED_UNCACHED"></a>AXCL_ENGINE_STREAM_MEM_SHARED_UNCACHED | 2 | 同时具有 VA 和 PA 的共享非缓存内存。 |
| <a id="AXCL_ENGINE_STREAM_MEM_SHARED_CACHED"></a>AXCL_ENGINE_STREAM_MEM_SHARED_CACHED | 3 | 同时具有 VA 和 PA 的共享缓存内存。 |
| <a id="AXCL_ENGINE_STREAM_MEM_DEVICE_ONLY"></a>AXCL_ENGINE_STREAM_MEM_DEVICE_ONLY | 4 | 仅 Device 内存（保留；NPU 准入不支持）。 |

<br>
