# Error Code

## CCL

| Symbol | Host Hex | Host Int32 | Device Hex | Device Int32 | Description |
|---|---|---|---|---|---|
| <a id="AXCL_ERR_CCL_FAIL"></a>AXCL_ERR_CCL_FAIL | 0x80305B20 | -2144314592 | 0x80315B20 | -2144249056 | A generic failure occurred in the CCL module. |
| <a id="AXCL_ERR_CCL_ILLEGAL_PARAM"></a>AXCL_ERR_CCL_ILLEGAL_PARAM | 0x80305B03 | -2144314621 | 0x80315B03 | -2144249085 | An invalid parameter was passed. |
| <a id="AXCL_ERR_CCL_INTERNAL"></a>AXCL_ERR_CCL_INTERNAL | 0x80305B23 | -2144314589 | 0x80315B23 | -2144249053 | An internal CCL error occurred. |
| <a id="AXCL_ERR_CCL_INVALID_COMM"></a>AXCL_ERR_CCL_INVALID_COMM | 0x80305B21 | -2144314591 | 0x80315B21 | -2144249055 | The communicator handle is invalid or uninitialized. |
| <a id="AXCL_ERR_CCL_INVALID_RANK"></a>AXCL_ERR_CCL_INVALID_RANK | 0x80305B22 | -2144314590 | 0x80315B22 | -2144249054 | The rank argument is out of range. |
| <a id="AXCL_ERR_CCL_INVALID_STATE"></a>AXCL_ERR_CCL_INVALID_STATE | 0x80305B24 | -2144314588 | 0x80315B24 | -2144249052 | The CCL object is not in a state that permits this operation. |
| <a id="AXCL_ERR_CCL_NOT_READY"></a>AXCL_ERR_CCL_NOT_READY | 0x80305B26 | -2144314586 | 0x80315B26 | -2144249050 | The communicator has not published its first health sample. Retry the query. |
| <a id="AXCL_ERR_CCL_NO_MEMORY"></a>AXCL_ERR_CCL_NO_MEMORY | 0x80305B07 | -2144314617 | 0x80315B07 | -2144249081 | Memory allocation failed. |
| <a id="AXCL_ERR_CCL_NULL_POINTER"></a>AXCL_ERR_CCL_NULL_POINTER | 0x80305B02 | -2144314622 | 0x80315B02 | -2144249086 | A null pointer was passed. |
| <a id="AXCL_ERR_CCL_QUEUE_FULL"></a>AXCL_ERR_CCL_QUEUE_FULL | 0x80305B25 | -2144314587 | 0x80315B25 | -2144249051 | The local CCL submission queue is full. The operation was not accepted. |
| <a id="AXCL_ERR_CCL_RESOURCES_HELD"></a>AXCL_ERR_CCL_RESOURCES_HELD | 0x80305B28 | -2144314584 | 0x80315B28 | -2144249048 | Failed communicator resources are still held. Cleanup may be retried. |
| <a id="AXCL_ERR_CCL_STATUS_STALE"></a>AXCL_ERR_CCL_STATUS_STALE | 0x80305B27 | -2144314585 | 0x80315B27 | -2144249049 | A health sample is overdue or its refresh failed. Retry the query. |
| <a id="AXCL_ERR_CCL_TIMEOUT"></a>AXCL_ERR_CCL_TIMEOUT | 0x80305B05 | -2144314619 | 0x80315B05 | -2144249083 | The operation timed out. |
| <a id="AXCL_ERR_CCL_UNSUPPORT"></a>AXCL_ERR_CCL_UNSUPPORT | 0x80305B04 | -2144314620 | 0x80315B04 | -2144249084 | The requested operation is not supported. |

<br>

## COMM

| Symbol | Host Hex | Host Int32 | Device Hex | Device Int32 | Description |
|---|---|---|---|---|---|
| <a id="AXCL_ERR_COMM_ALREADY_OPEN"></a>AXCL_ERR_COMM_ALREADY_OPEN | 0x80305022 | -2144317406 | 0x80315022 | -2144251870 | The communication channel is already open. |
| <a id="AXCL_ERR_COMM_BUSY"></a>AXCL_ERR_COMM_BUSY | 0x80305006 | -2144317434 | 0x80315006 | -2144251898 | The module is busy. |
| <a id="AXCL_ERR_COMM_CANCELED"></a>AXCL_ERR_COMM_CANCELED | 0x8030502B | -2144317397 | 0x8031502B | -2144251861 | The operation was canceled. |
| <a id="AXCL_ERR_COMM_CLOSED"></a>AXCL_ERR_COMM_CLOSED | 0x80305024 | -2144317404 | 0x80315024 | -2144251868 | The communication channel was closed. |
| <a id="AXCL_ERR_COMM_FAIL"></a>AXCL_ERR_COMM_FAIL | 0x80305020 | -2144317408 | 0x80315020 | -2144251872 | A generic failure occurred. |
| <a id="AXCL_ERR_COMM_ILLEGAL_PARAM"></a>AXCL_ERR_COMM_ILLEGAL_PARAM | 0x80305003 | -2144317437 | 0x80315003 | -2144251901 | An invalid parameter was passed. |
| <a id="AXCL_ERR_COMM_INIT_FAILED"></a>AXCL_ERR_COMM_INIT_FAILED | 0x80305025 | -2144317403 | 0x80315025 | -2144251867 | Initialize failed. |
| <a id="AXCL_ERR_COMM_INTERRUPTED"></a>AXCL_ERR_COMM_INTERRUPTED | 0x8030502C | -2144317396 | 0x8031502C | -2144251860 | The operation was interrupted. |
| <a id="AXCL_ERR_COMM_INVALID_STATE"></a>AXCL_ERR_COMM_INVALID_STATE | 0x8030502A | -2144317398 | 0x8031502A | -2144251862 | The module is in an invalid state for this operation. |
| <a id="AXCL_ERR_COMM_IO"></a>AXCL_ERR_COMM_IO | 0x80305023 | -2144317405 | 0x80315023 | -2144251869 | An I/O error occurred. |
| <a id="AXCL_ERR_COMM_NOT_FOUND"></a>AXCL_ERR_COMM_NOT_FOUND | 0x80305026 | -2144317402 | 0x80315026 | -2144251866 | The requested resource was not found. |
| <a id="AXCL_ERR_COMM_NOT_OPEN"></a>AXCL_ERR_COMM_NOT_OPEN | 0x80305021 | -2144317407 | 0x80315021 | -2144251871 | The communication channel is not open. |
| <a id="AXCL_ERR_COMM_NO_MEMORY"></a>AXCL_ERR_COMM_NO_MEMORY | 0x80305007 | -2144317433 | 0x80315007 | -2144251897 | Memory allocation failed. |
| <a id="AXCL_ERR_COMM_NULL_POINTER"></a>AXCL_ERR_COMM_NULL_POINTER | 0x80305002 | -2144317438 | 0x80315002 | -2144251902 | A null pointer was passed. |
| <a id="AXCL_ERR_COMM_PROTO_VIOLATION"></a>AXCL_ERR_COMM_PROTO_VIOLATION | 0x80305029 | -2144317399 | 0x80315029 | -2144251863 | A protocol violation was detected. |
| <a id="AXCL_ERR_COMM_SESSION_EXPIRED"></a>AXCL_ERR_COMM_SESSION_EXPIRED | 0x80305028 | -2144317400 | 0x80315028 | -2144251864 | The session has expired. |
| <a id="AXCL_ERR_COMM_STALE_PACKET"></a>AXCL_ERR_COMM_STALE_PACKET | 0x80305027 | -2144317401 | 0x80315027 | -2144251865 | A stale packet was detected. |
| <a id="AXCL_ERR_COMM_TIMEOUT"></a>AXCL_ERR_COMM_TIMEOUT | 0x80305005 | -2144317435 | 0x80315005 | -2144251899 | The operation timed out. |
| <a id="AXCL_ERR_COMM_UNSUPPORT"></a>AXCL_ERR_COMM_UNSUPPORT | 0x80305004 | -2144317436 | 0x80315004 | -2144251900 | The requested operation is not supported. |

<br>

## CPU

| Symbol | Host Hex | Host Int32 | Device Hex | Device Int32 | Description |
|---|---|---|---|---|---|
| <a id="AXCL_ERR_CPU_KERNEL_BUSY"></a>AXCL_ERR_CPU_KERNEL_BUSY | 0x80305C06 | -2144314362 | 0x80315C06 | -2144248826 | The last reference to a CPU kernel module cannot be released while the Device still holds launches that have not finished. |
| <a id="AXCL_ERR_CPU_KERNEL_DECODE"></a>AXCL_ERR_CPU_KERNEL_DECODE | 0x80305C09 | -2144314359 | 0x80315C09 | -2144248823 | A CPU kernel response could not be decoded. |
| <a id="AXCL_ERR_CPU_KERNEL_ENCODE"></a>AXCL_ERR_CPU_KERNEL_ENCODE | 0x80305C08 | -2144314360 | 0x80315C08 | -2144248824 | A CPU kernel request could not be encoded. |
| <a id="AXCL_ERR_CPU_KERNEL_EXECUTE"></a>AXCL_ERR_CPU_KERNEL_EXECUTE | 0x80305C22 | -2144314334 | 0x80315C22 | -2144248798 | The kernel returned a nonzero value. Its original return value is written to the Device log. |
| <a id="AXCL_ERR_CPU_KERNEL_ILLEGAL_PARAM"></a>AXCL_ERR_CPU_KERNEL_ILLEGAL_PARAM | 0x80305C03 | -2144314365 | 0x80315C03 | -2144248829 | An invalid CPU kernel parameter was passed: a bad handle, a count or size over its limit, a Device memory address that does not belong to the current Device, a NULL stream, or a library path outside the upload directory. |
| <a id="AXCL_ERR_CPU_KERNEL_INVALID_MODULE"></a>AXCL_ERR_CPU_KERNEL_INVALID_MODULE | 0x80305C21 | -2144314335 | 0x80315C21 | -2144248799 | The library cannot be used as a CPU kernel module: it could not be opened, it does not export the entry symbol, its ABI major version differs, or its kernel list is invalid. The Device log states which. |
| <a id="AXCL_ERR_CPU_KERNEL_NOT_FOUND"></a>AXCL_ERR_CPU_KERNEL_NOT_FOUND | 0x80305C20 | -2144314336 | 0x80315C20 | -2144248800 | The library file or the kernel name does not exist, or the module a launch names is not loaded on the Device. |
| <a id="AXCL_ERR_CPU_KERNEL_NO_MEMORY"></a>AXCL_ERR_CPU_KERNEL_NO_MEMORY | 0x80305C07 | -2144314361 | 0x80315C07 | -2144248825 | Not enough memory to carry out a CPU kernel operation. |
| <a id="AXCL_ERR_CPU_KERNEL_NULL_POINTER"></a>AXCL_ERR_CPU_KERNEL_NULL_POINTER | 0x80305C02 | -2144314366 | 0x80315C02 | -2144248830 | A null pointer was passed to a CPU kernel API. |
| <a id="AXCL_ERR_CPU_KERNEL_UNEXPECT_RESPONSE"></a>AXCL_ERR_CPU_KERNEL_UNEXPECT_RESPONSE | 0x80305C0A | -2144314358 | 0x80315C0A | -2144248822 | An unexpected CPU kernel response was received. |

<br>

## CTRL

| Symbol | Host Hex | Host Int32 | Device Hex | Device Int32 | Description |
|---|---|---|---|---|---|
| <a id="AXCL_ERR_CTRL_BUSY"></a>AXCL_ERR_CTRL_BUSY | 0x80305706 | -2144315642 | 0x80315706 | -2144250106 | The module is busy. |
| <a id="AXCL_ERR_CTRL_CLOSED"></a>AXCL_ERR_CTRL_CLOSED | 0x80305721 | -2144315615 | 0x80315721 | -2144250079 | The control channel is not connected. |
| <a id="AXCL_ERR_CTRL_FAIL"></a>AXCL_ERR_CTRL_FAIL | 0x80305720 | -2144315616 | 0x80315720 | -2144250080 | A generic failure occurred in the control module. |
| <a id="AXCL_ERR_CTRL_ILLEGAL_PARAM"></a>AXCL_ERR_CTRL_ILLEGAL_PARAM | 0x80305703 | -2144315645 | 0x80315703 | -2144250109 | An invalid parameter was passed. |
| <a id="AXCL_ERR_CTRL_INTERRUPTED"></a>AXCL_ERR_CTRL_INTERRUPTED | 0x80305723 | -2144315613 | 0x80315723 | -2144250077 | The control operation was interrupted. |
| <a id="AXCL_ERR_CTRL_IO"></a>AXCL_ERR_CTRL_IO | 0x80305722 | -2144315614 | 0x80315722 | -2144250078 | An I/O error occurred. |
| <a id="AXCL_ERR_CTRL_NO_DEV"></a>AXCL_ERR_CTRL_NO_DEV | 0x80305724 | -2144315612 | 0x80315724 | -2144250076 | The target device does not exist. |
| <a id="AXCL_ERR_CTRL_NO_MEMORY"></a>AXCL_ERR_CTRL_NO_MEMORY | 0x80305707 | -2144315641 | 0x80315707 | -2144250105 | Memory allocation failed. |
| <a id="AXCL_ERR_CTRL_TIMEOUT"></a>AXCL_ERR_CTRL_TIMEOUT | 0x80305705 | -2144315643 | 0x80315705 | -2144250107 | The operation timed out. |
| <a id="AXCL_ERR_CTRL_UNSUPPORT"></a>AXCL_ERR_CTRL_UNSUPPORT | 0x80305704 | -2144315644 | 0x80315704 | -2144250108 | The requested operation is not supported. |

<br>

## DAEMON

| Symbol | Host Hex | Host Int32 | Device Hex | Device Int32 | Description |
|---|---|---|---|---|---|
| <a id="AXCL_ERR_DAEMON_ALREADY_RUNNING"></a>AXCL_ERR_DAEMON_ALREADY_RUNNING | 0x80305521 | -2144316127 | 0x80315521 | -2144250591 | Another daemon instance is already running. |
| <a id="AXCL_ERR_DAEMON_BUSY"></a>AXCL_ERR_DAEMON_BUSY | 0x80305506 | -2144316154 | 0x80315506 | -2144250618 | The daemon is busy. |
| <a id="AXCL_ERR_DAEMON_ILLEGAL_PARAM"></a>AXCL_ERR_DAEMON_ILLEGAL_PARAM | 0x80305503 | -2144316157 | 0x80315503 | -2144250621 | An invalid parameter was passed. |
| <a id="AXCL_ERR_DAEMON_INIT_CONTROL"></a>AXCL_ERR_DAEMON_INIT_CONTROL | 0x80305520 | -2144316128 | 0x80315520 | -2144250592 | Control interface initialization failed. |
| <a id="AXCL_ERR_DAEMON_KILL_WORKER"></a>AXCL_ERR_DAEMON_KILL_WORKER | 0x80305524 | -2144316124 | 0x80315524 | -2144250588 | Killing the worker process failed. |
| <a id="AXCL_ERR_DAEMON_LAUNCH_WORKER"></a>AXCL_ERR_DAEMON_LAUNCH_WORKER | 0x80305523 | -2144316125 | 0x80315523 | -2144250589 | Worker process launch failed. |
| <a id="AXCL_ERR_DAEMON_NULL_POINTER"></a>AXCL_ERR_DAEMON_NULL_POINTER | 0x80305502 | -2144316158 | 0x80315502 | -2144250622 | A null pointer was passed. |
| <a id="AXCL_ERR_DAEMON_SEND_RESPONSE"></a>AXCL_ERR_DAEMON_SEND_RESPONSE | 0x80305526 | -2144316122 | 0x80315526 | -2144250586 | Sending the response back to the host failed. |
| <a id="AXCL_ERR_DAEMON_SINGLETON"></a>AXCL_ERR_DAEMON_SINGLETON | 0x80305527 | -2144316121 | 0x80315527 | -2144250585 | Another daemon instance is already running. |
| <a id="AXCL_ERR_DAEMON_TIMEOUT"></a>AXCL_ERR_DAEMON_TIMEOUT | 0x80305505 | -2144316155 | 0x80315505 | -2144250619 | The operation timed out. |
| <a id="AXCL_ERR_DAEMON_WORKER_LIMIT"></a>AXCL_ERR_DAEMON_WORKER_LIMIT | 0x80305522 | -2144316126 | 0x80315522 | -2144250590 | The worker limit has been reached. |
| <a id="AXCL_ERR_DAEMON_WORKER_LOST"></a>AXCL_ERR_DAEMON_WORKER_LOST | 0x80305525 | -2144316123 | 0x80315525 | -2144250587 | The worker process exited unexpectedly. |

<br>

## ENGINE

| Symbol | Host Hex | Host Int32 | Device Hex | Device Int32 | Description |
|---|---|---|---|---|---|
| <a id="AXCL_ERR_ENGINE_AXCL_UNSUPPORTED"></a>AXCL_ERR_ENGINE_AXCL_UNSUPPORTED | 0x80305804 | -2144315388 | 0x80315804 | -2144249852 | The engine affinity operation is not supported. |
| <a id="AXCL_ERR_ENGINE_BUSY"></a>AXCL_ERR_ENGINE_BUSY | 0x80305806 | -2144315386 | 0x80315806 | -2144249850 | The engine is busy. |
| <a id="AXCL_ERR_ENGINE_DECODE"></a>AXCL_ERR_ENGINE_DECODE | 0x80305809 | -2144315383 | 0x80315809 | -2144249847 | Failed to decode the engine response packet. |
| <a id="AXCL_ERR_ENGINE_ENCODE"></a>AXCL_ERR_ENGINE_ENCODE | 0x80305808 | -2144315384 | 0x80315808 | -2144249848 | Failed to encode the engine request packet. |
| <a id="AXCL_ERR_ENGINE_EXECUTE_FAIL"></a>AXCL_ERR_ENGINE_EXECUTE_FAIL | 0x80305823 | -2144315357 | 0x80315823 | -2144249821 | The engine request failed. |
| <a id="AXCL_ERR_ENGINE_ILLEGAL_PARAM"></a>AXCL_ERR_ENGINE_ILLEGAL_PARAM | 0x80305803 | -2144315389 | 0x80315803 | -2144249853 | An invalid parameter was passed. |
| <a id="AXCL_ERR_ENGINE_INVALID_INDEX"></a>AXCL_ERR_ENGINE_INVALID_INDEX | 0x80305821 | -2144315359 | 0x80315821 | -2144249823 | The requested index or group is out of range. |
| <a id="AXCL_ERR_ENGINE_LOAD_FAIL"></a>AXCL_ERR_ENGINE_LOAD_FAIL | 0x80305822 | -2144315358 | 0x80315822 | -2144249822 | Model loading failed. |
| <a id="AXCL_ERR_ENGINE_NO_MEMORY"></a>AXCL_ERR_ENGINE_NO_MEMORY | 0x80305807 | -2144315385 | 0x80315807 | -2144249849 | Memory allocation failed. |
| <a id="AXCL_ERR_ENGINE_NULL_POINTER"></a>AXCL_ERR_ENGINE_NULL_POINTER | 0x80305802 | -2144315390 | 0x80315802 | -2144249854 | A null pointer was passed. |
| <a id="AXCL_ERR_ENGINE_TIMEOUT"></a>AXCL_ERR_ENGINE_TIMEOUT | 0x80305805 | -2144315387 | 0x80315805 | -2144249851 | The operation timed out. |
| <a id="AXCL_ERR_ENGINE_UNEXPECT_RESPONSE"></a>AXCL_ERR_ENGINE_UNEXPECT_RESPONSE | 0x8030580A | -2144315382 | 0x8031580A | -2144249846 | The engine returned an unexpected response status. |

<br>

## FILE

| Symbol | Host Hex | Host Int32 | Device Hex | Device Int32 | Description |
|---|---|---|---|---|---|
| <a id="AXCL_ERR_FILE_TRANSFER_DECODE"></a>AXCL_ERR_FILE_TRANSFER_DECODE | 0x80305909 | -2144315127 | 0x80315909 | -2144249591 | A file transfer response could not be decoded. |
| <a id="AXCL_ERR_FILE_TRANSFER_EMPTY_FILE"></a>AXCL_ERR_FILE_TRANSFER_EMPTY_FILE | 0x80305922 | -2144315102 | 0x80315922 | -2144249566 | An empty file cannot be transferred by the single-file API. |
| <a id="AXCL_ERR_FILE_TRANSFER_ENCODE"></a>AXCL_ERR_FILE_TRANSFER_ENCODE | 0x80305908 | -2144315128 | 0x80315908 | -2144249592 | A file transfer request could not be encoded. |
| <a id="AXCL_ERR_FILE_TRANSFER_EXECUTE_FAIL"></a>AXCL_ERR_FILE_TRANSFER_EXECUTE_FAIL | 0x80305920 | -2144315104 | 0x80315920 | -2144249568 | Executing a file transfer operation failed. |
| <a id="AXCL_ERR_FILE_TRANSFER_ILLEGAL_PARAM"></a>AXCL_ERR_FILE_TRANSFER_ILLEGAL_PARAM | 0x80305903 | -2144315133 | 0x80315903 | -2144249597 | An invalid file transfer parameter was passed. |
| <a id="AXCL_ERR_FILE_TRANSFER_INVALID_PATH"></a>AXCL_ERR_FILE_TRANSFER_INVALID_PATH | 0x80305924 | -2144315100 | 0x80315924 | -2144249564 | A file transfer path is invalid. |
| <a id="AXCL_ERR_FILE_TRANSFER_NULL_POINTER"></a>AXCL_ERR_FILE_TRANSFER_NULL_POINTER | 0x80305902 | -2144315134 | 0x80315902 | -2144249598 | A null pointer was passed to a file transfer API. |
| <a id="AXCL_ERR_FILE_TRANSFER_OPEN_FILE"></a>AXCL_ERR_FILE_TRANSFER_OPEN_FILE | 0x80305921 | -2144315103 | 0x80315921 | -2144249567 | Opening a file for transfer failed. |
| <a id="AXCL_ERR_FILE_TRANSFER_TIMEOUT"></a>AXCL_ERR_FILE_TRANSFER_TIMEOUT | 0x80305905 | -2144315131 | 0x80315905 | -2144249595 | A file transfer operation timed out. |
| <a id="AXCL_ERR_FILE_TRANSFER_UNEXPECT_RESPONSE"></a>AXCL_ERR_FILE_TRANSFER_UNEXPECT_RESPONSE | 0x8030590A | -2144315126 | 0x8031590A | -2144249590 | An unexpected file transfer response was received. |

<br>

## PROTOCOL

| Symbol | Host Hex | Host Int32 | Device Hex | Device Int32 | Description |
|---|---|---|---|---|---|
| <a id="AXCL_ERR_PROTOCOL_FAIL"></a>AXCL_ERR_PROTOCOL_FAIL | 0x80305120 | -2144317152 | 0x80315120 | -2144251616 | A generic failure occurred in the protocol module. |
| <a id="AXCL_ERR_PROTOCOL_ILLEGAL_PARAM"></a>AXCL_ERR_PROTOCOL_ILLEGAL_PARAM | 0x80305103 | -2144317181 | 0x80315103 | -2144251645 | An invalid parameter was passed. |
| <a id="AXCL_ERR_PROTOCOL_NULL_POINTER"></a>AXCL_ERR_PROTOCOL_NULL_POINTER | 0x80305102 | -2144317182 | 0x80315102 | -2144251646 | A null pointer was passed. |
| <a id="AXCL_ERR_PROTOCOL_UNSUPPORT"></a>AXCL_ERR_PROTOCOL_UNSUPPORT | 0x80305104 | -2144317180 | 0x80315104 | -2144251644 | The requested operation is not supported. |

<br>

## RT

| Symbol | Host Hex | Host Int32 | Device Hex | Device Int32 | Description |
|---|---|---|---|---|---|
| <a id="AXCL_ERR_RT_BUSY"></a>AXCL_ERR_RT_BUSY | 0x80305206 | -2144316922 | 0x80315206 | -2144251386 | The module is busy. |
| <a id="AXCL_ERR_RT_CONTEXT_NOT_DESTROYED"></a>AXCL_ERR_RT_CONTEXT_NOT_DESTROYED | 0x8030522C | -2144316884 | 0x8031522C | -2144251348 | User-created Contexts on the device must be destroyed before the device is released. |
| <a id="AXCL_ERR_RT_CONTEXT_NOT_EXIST"></a>AXCL_ERR_RT_CONTEXT_NOT_EXIST | 0x80305224 | -2144316892 | 0x80315224 | -2144251356 | The context was not found. |
| <a id="AXCL_ERR_RT_CREATE_CONTEXT"></a>AXCL_ERR_RT_CREATE_CONTEXT | 0x80305225 | -2144316891 | 0x80315225 | -2144251355 | Context creation failed. |
| <a id="AXCL_ERR_RT_CREATE_EVENT"></a>AXCL_ERR_RT_CREATE_EVENT | 0x8030522F | -2144316881 | 0x8031522F | -2144251345 | create event failed |
| <a id="AXCL_ERR_RT_CREATE_STREAM"></a>AXCL_ERR_RT_CREATE_STREAM | 0x80305226 | -2144316890 | 0x80315226 | -2144251354 | Stream creation failed. |
| <a id="AXCL_ERR_RT_DECODE"></a>AXCL_ERR_RT_DECODE | 0x80305209 | -2144316919 | 0x80315209 | -2144251383 | Packet decoding failed. |
| <a id="AXCL_ERR_RT_DEFAULT_CONTEXT_NOT_EXIST"></a>AXCL_ERR_RT_DEFAULT_CONTEXT_NOT_EXIST | 0x80305229 | -2144316887 | 0x80315229 | -2144251351 | The device has no default context. |
| <a id="AXCL_ERR_RT_DESTROY_DEFAULT_CONTEXT"></a>AXCL_ERR_RT_DESTROY_DEFAULT_CONTEXT | 0x80305221 | -2144316895 | 0x80315221 | -2144251359 | The default context cannot be destroyed explicitly. |
| <a id="AXCL_ERR_RT_DESTROY_DEFAULT_STREAM"></a>AXCL_ERR_RT_DESTROY_DEFAULT_STREAM | 0x80305222 | -2144316894 | 0x80315222 | -2144251358 | The default stream cannot be destroyed explicitly. |
| <a id="AXCL_ERR_RT_DEVICE_NOT_ACTIVE"></a>AXCL_ERR_RT_DEVICE_NOT_ACTIVE | 0x80305228 | -2144316888 | 0x80315228 | -2144251352 | The device is not active. |
| <a id="AXCL_ERR_RT_DEVICE_NOT_EXIST"></a>AXCL_ERR_RT_DEVICE_NOT_EXIST | 0x8030522A | -2144316886 | 0x8031522A | -2144251350 | The device was not found. |
| <a id="AXCL_ERR_RT_DEVICE_OFFLINE"></a>AXCL_ERR_RT_DEVICE_OFFLINE | 0x80305234 | -2144316876 | 0x80315234 | -2144251340 | The target device is offline; the operation was aborted. |
| <a id="AXCL_ERR_RT_ENCODE"></a>AXCL_ERR_RT_ENCODE | 0x80305208 | -2144316920 | 0x80315208 | -2144251384 | Packet encoding failed. |
| <a id="AXCL_ERR_RT_EVENT_NOT_EXIST"></a>AXCL_ERR_RT_EVENT_NOT_EXIST | 0x8030522E | -2144316882 | 0x8031522E | -2144251346 | event not exist |
| <a id="AXCL_ERR_RT_EVENT_NOT_READY"></a>AXCL_ERR_RT_EVENT_NOT_READY | 0x80305233 | -2144316877 | 0x80315233 | -2144251341 | event is not ready (start or end event has been recorded but has not completed) |
| <a id="AXCL_ERR_RT_EVENT_NOT_RECORDED"></a>AXCL_ERR_RT_EVENT_NOT_RECORDED | 0x80305232 | -2144316878 | 0x80315232 | -2144251342 | event has not been recorded |
| <a id="AXCL_ERR_RT_EVENT_TIMING_DISABLED"></a>AXCL_ERR_RT_EVENT_TIMING_DISABLED | 0x80305231 | -2144316879 | 0x80315231 | -2144251343 | event timing is disabled |
| <a id="AXCL_ERR_RT_FAIL"></a>AXCL_ERR_RT_FAIL | 0x80305220 | -2144316896 | 0x80315220 | -2144251360 | A generic failure occurred in the runtime module. |
| <a id="AXCL_ERR_RT_GET_PCIE_BDF"></a>AXCL_ERR_RT_GET_PCIE_BDF | 0x80305235 | -2144316875 | 0x80315235 | -2144251339 | Get PCIe BDF failed. |
| <a id="AXCL_ERR_RT_ILLEGAL_PARAM"></a>AXCL_ERR_RT_ILLEGAL_PARAM | 0x80305203 | -2144316925 | 0x80315203 | -2144251389 | An invalid parameter was passed. |
| <a id="AXCL_ERR_RT_INVALID_FLAGS"></a>AXCL_ERR_RT_INVALID_FLAGS | 0x80305230 | -2144316880 | 0x80315230 | -2144251344 | invalid event flags |
| <a id="AXCL_ERR_RT_NO_MEMORY"></a>AXCL_ERR_RT_NO_MEMORY | 0x80305207 | -2144316921 | 0x80315207 | -2144251385 | Memory allocation failed. |
| <a id="AXCL_ERR_RT_NULL_POINTER"></a>AXCL_ERR_RT_NULL_POINTER | 0x80305202 | -2144316926 | 0x80315202 | -2144251390 | A null pointer was passed. |
| <a id="AXCL_ERR_RT_PEER_ACCESS_NOT_ENABLED"></a>AXCL_ERR_RT_PEER_ACCESS_NOT_ENABLED | 0x80305237 | -2144316873 | 0x80315237 | -2144251337 | Peer access not enabled. |
| <a id="AXCL_ERR_RT_SHELL_FAIL"></a>AXCL_ERR_RT_SHELL_FAIL | 0x80305236 | -2144316874 | 0x80315236 | -2144251338 | The device shell command could not be completed successfully. |
| <a id="AXCL_ERR_RT_STREAM_NOT_DESTROYED"></a>AXCL_ERR_RT_STREAM_NOT_DESTROYED | 0x8030522D | -2144316883 | 0x8031522D | -2144251347 | User-created Streams in the Context must be destroyed before the Context is destroyed. |
| <a id="AXCL_ERR_RT_STREAM_NOT_EXIST"></a>AXCL_ERR_RT_STREAM_NOT_EXIST | 0x80305223 | -2144316893 | 0x80315223 | -2144251357 | The stream was not found. |
| <a id="AXCL_ERR_RT_SUBMIT_TASK"></a>AXCL_ERR_RT_SUBMIT_TASK | 0x8030522B | -2144316885 | 0x8031522B | -2144251349 | The task could not be submitted to the stream. |
| <a id="AXCL_ERR_RT_THREAD_NOT_BIND_CONTEXT"></a>AXCL_ERR_RT_THREAD_NOT_BIND_CONTEXT | 0x80305227 | -2144316889 | 0x80315227 | -2144251353 | No context is bound to the current thread. |
| <a id="AXCL_ERR_RT_TIMEOUT"></a>AXCL_ERR_RT_TIMEOUT | 0x80305205 | -2144316923 | 0x80315205 | -2144251387 | The operation timed out. |
| <a id="AXCL_ERR_RT_UNEXPECT_RESPONSE"></a>AXCL_ERR_RT_UNEXPECT_RESPONSE | 0x8030520A | -2144316918 | 0x8031520A | -2144251382 | The runtime received an unexpected response. |
| <a id="AXCL_ERR_RT_UNSUPPORT"></a>AXCL_ERR_RT_UNSUPPORT | 0x80305204 | -2144316924 | 0x80315204 | -2144251388 | The requested operation is not supported. |

<br>

## SHMEM

| Symbol | Host Hex | Host Int32 | Device Hex | Device Int32 | Description |
|---|---|---|---|---|---|
| <a id="AXCL_ERR_SHMEM_BUSY"></a>AXCL_ERR_SHMEM_BUSY | 0x80305D06 | -2144314106 | 0x80315D06 | -2144248570 | A SHMEM resource is busy. |
| <a id="AXCL_ERR_SHMEM_FAIL"></a>AXCL_ERR_SHMEM_FAIL | 0x80305D20 | -2144314080 | 0x80315D20 | -2144248544 | A generic failure occurred in the SHMEM module. |
| <a id="AXCL_ERR_SHMEM_ILLEGAL_PARAM"></a>AXCL_ERR_SHMEM_ILLEGAL_PARAM | 0x80305D03 | -2144314109 | 0x80315D03 | -2144248573 | An invalid parameter was passed. |
| <a id="AXCL_ERR_SHMEM_INTERNAL"></a>AXCL_ERR_SHMEM_INTERNAL | 0x80305D2C | -2144314068 | 0x80315D2C | -2144248532 | An internal SHMEM error occurred. |
| <a id="AXCL_ERR_SHMEM_INVALID_HANDLE"></a>AXCL_ERR_SHMEM_INVALID_HANDLE | 0x80305D21 | -2144314079 | 0x80315D21 | -2144248543 | The shmem handle is invalid or uninitialized. |
| <a id="AXCL_ERR_SHMEM_INVALID_PE"></a>AXCL_ERR_SHMEM_INVALID_PE | 0x80305D22 | -2144314078 | 0x80315D22 | -2144248542 | The PE argument is out of range. |
| <a id="AXCL_ERR_SHMEM_INVALID_STATE"></a>AXCL_ERR_SHMEM_INVALID_STATE | 0x80305D23 | -2144314077 | 0x80315D23 | -2144248541 | The domain is not in a state that permits this operation (failed or quarantined). |
| <a id="AXCL_ERR_SHMEM_NOT_SYMMETRIC"></a>AXCL_ERR_SHMEM_NOT_SYMMETRIC | 0x80305D24 | -2144314076 | 0x80315D24 | -2144248540 | The pointer does not belong to any symmetric allocation. |
| <a id="AXCL_ERR_SHMEM_NO_MEMORY"></a>AXCL_ERR_SHMEM_NO_MEMORY | 0x80305D07 | -2144314105 | 0x80315D07 | -2144248569 | Memory or signal slot allocation failed. |
| <a id="AXCL_ERR_SHMEM_NULL_POINTER"></a>AXCL_ERR_SHMEM_NULL_POINTER | 0x80305D02 | -2144314110 | 0x80315D02 | -2144248574 | A null pointer was passed. |
| <a id="AXCL_ERR_SHMEM_OUT_OF_BOUNDS"></a>AXCL_ERR_SHMEM_OUT_OF_BOUNDS | 0x80305D25 | -2144314075 | 0x80315D25 | -2144248539 | The range exceeds the allocation bounds or the NeuLink address space. |
| <a id="AXCL_ERR_SHMEM_PEER_DEAD"></a>AXCL_ERR_SHMEM_PEER_DEAD | 0x80305D2B | -2144314069 | 0x80315D2B | -2144248533 | The target PE process is dead or quarantined. |
| <a id="AXCL_ERR_SHMEM_PEER_UNREACHABLE"></a>AXCL_ERR_SHMEM_PEER_UNREACHABLE | 0x80305D29 | -2144314071 | 0x80315D29 | -2144248535 | The target PE is not reachable in the current topology. |
| <a id="AXCL_ERR_SHMEM_SIGNAL_EXHAUSTED"></a>AXCL_ERR_SHMEM_SIGNAL_EXHAUSTED | 0x80305D28 | -2144314072 | 0x80315D28 | -2144248536 | The symmetric signal heap is exhausted. |
| <a id="AXCL_ERR_SHMEM_SYMMETRY_MISMATCH"></a>AXCL_ERR_SHMEM_SYMMETRY_MISMATCH | 0x80305D26 | -2144314074 | 0x80315D26 | -2144248538 | PEs disagree on the collective symmetric allocation sequence. |
| <a id="AXCL_ERR_SHMEM_TIMEOUT"></a>AXCL_ERR_SHMEM_TIMEOUT | 0x80305D05 | -2144314107 | 0x80315D05 | -2144248571 | The operation timed out. |
| <a id="AXCL_ERR_SHMEM_UNSUPPORT"></a>AXCL_ERR_SHMEM_UNSUPPORT | 0x80305D04 | -2144314108 | 0x80315D04 | -2144248572 | The requested operation is not supported. |
| <a id="AXCL_ERR_SHMEM_UNSUPPORTED_ROUTE"></a>AXCL_ERR_SHMEM_UNSUPPORTED_ROUTE | 0x80305D2A | -2144314070 | 0x80315D2A | -2144248534 | No C2C route (direct or multi-hop) exists for the target PE. |
| <a id="AXCL_ERR_SHMEM_WINDOW_EXHAUSTED"></a>AXCL_ERR_SHMEM_WINDOW_EXHAUSTED | 0x80305D27 | -2144314073 | 0x80315D27 | -2144248537 | No suitable C2C window is available or the installed mappings could not be verified. |

<br>

## USRWORK

| Symbol | Host Hex | Host Int32 | Device Hex | Device Int32 | Description |
|---|---|---|---|---|---|
| <a id="AXCL_ERR_USRWORK_BUFFER_TOO_SMALL"></a>AXCL_ERR_USRWORK_BUFFER_TOO_SMALL | 0x80305A27 | -2144314841 | 0x80315A27 | -2144249305 | The receive buffer is too small for the complete userworker message. |
| <a id="AXCL_ERR_USRWORK_DECODE"></a>AXCL_ERR_USRWORK_DECODE | 0x80305A09 | -2144314871 | 0x80315A09 | -2144249335 | A userworker response could not be decoded. |
| <a id="AXCL_ERR_USRWORK_EMPTY_FILE"></a>AXCL_ERR_USRWORK_EMPTY_FILE | 0x80305A22 | -2144314846 | 0x80315A22 | -2144249310 | The userworker executable is empty. |
| <a id="AXCL_ERR_USRWORK_ENCODE"></a>AXCL_ERR_USRWORK_ENCODE | 0x80305A08 | -2144314872 | 0x80315A08 | -2144249336 | A userworker request could not be encoded. |
| <a id="AXCL_ERR_USRWORK_EXECUTE_FAIL"></a>AXCL_ERR_USRWORK_EXECUTE_FAIL | 0x80305A20 | -2144314848 | 0x80315A20 | -2144249312 | Executing a userworker operation failed. |
| <a id="AXCL_ERR_USRWORK_ILLEGAL_PARAM"></a>AXCL_ERR_USRWORK_ILLEGAL_PARAM | 0x80305A03 | -2144314877 | 0x80315A03 | -2144249341 | An invalid userworker parameter was passed. |
| <a id="AXCL_ERR_USRWORK_INVALID_PATH"></a>AXCL_ERR_USRWORK_INVALID_PATH | 0x80305A24 | -2144314844 | 0x80315A24 | -2144249308 | A userworker path is invalid. |
| <a id="AXCL_ERR_USRWORK_NULL_POINTER"></a>AXCL_ERR_USRWORK_NULL_POINTER | 0x80305A02 | -2144314878 | 0x80315A02 | -2144249342 | A null pointer was passed to a userworker API. |
| <a id="AXCL_ERR_USRWORK_OPEN_CHANNEL"></a>AXCL_ERR_USRWORK_OPEN_CHANNEL | 0x80305A25 | -2144314843 | 0x80315A25 | -2144249307 | The userworker communication channel could not be opened, is not open, or has been closed. |
| <a id="AXCL_ERR_USRWORK_OPEN_FILE"></a>AXCL_ERR_USRWORK_OPEN_FILE | 0x80305A21 | -2144314847 | 0x80315A21 | -2144249311 | Opening a userworker executable failed. |
| <a id="AXCL_ERR_USRWORK_PROCESS_NOT_FOUND"></a>AXCL_ERR_USRWORK_PROCESS_NOT_FOUND | 0x80305A23 | -2144314845 | 0x80315A23 | -2144249309 | The specified userworker process was not found, or it exited after communication was established. |
| <a id="AXCL_ERR_USRWORK_SEND_DATA"></a>AXCL_ERR_USRWORK_SEND_DATA | 0x80305A26 | -2144314842 | 0x80315A26 | -2144249306 | Sending userworker data failed. |
| <a id="AXCL_ERR_USRWORK_TIMEOUT"></a>AXCL_ERR_USRWORK_TIMEOUT | 0x80305A05 | -2144314875 | 0x80315A05 | -2144249339 | A userworker operation timed out, or the userworker did not complete initialization in time. |
| <a id="AXCL_ERR_USRWORK_UNEXPECT_RESPONSE"></a>AXCL_ERR_USRWORK_UNEXPECT_RESPONSE | 0x80305A0A | -2144314870 | 0x80315A0A | -2144249334 | An unexpected userworker response was received. |

<br>

## WORKER

| Symbol | Host Hex | Host Int32 | Device Hex | Device Int32 | Description |
|---|---|---|---|---|---|
| <a id="AXCL_ERR_WORKER_ABORTED"></a>AXCL_ERR_WORKER_ABORTED | 0x80305690 | -2144315760 | 0x80315690 | -2144250224 | The operation was aborted during shutdown. |
| <a id="AXCL_ERR_WORKER_ALREADY_EXISTS"></a>AXCL_ERR_WORKER_ALREADY_EXISTS | 0x80305625 | -2144315867 | 0x80315625 | -2144250331 | The worker resource already exists. |
| <a id="AXCL_ERR_WORKER_ALREADY_INIT"></a>AXCL_ERR_WORKER_ALREADY_INIT | 0x80305621 | -2144315871 | 0x80315621 | -2144250335 | The worker is already initialized. |
| <a id="AXCL_ERR_WORKER_BUSY"></a>AXCL_ERR_WORKER_BUSY | 0x80305606 | -2144315898 | 0x80315606 | -2144250362 | The worker is busy. |
| <a id="AXCL_ERR_WORKER_COMM_OPEN"></a>AXCL_ERR_WORKER_COMM_OPEN | 0x80305623 | -2144315869 | 0x80315623 | -2144250333 | Opening the communication channel failed. |
| <a id="AXCL_ERR_WORKER_CTX_CREATE"></a>AXCL_ERR_WORKER_CTX_CREATE | 0x80305630 | -2144315856 | 0x80315630 | -2144250320 | Context creation failed. |
| <a id="AXCL_ERR_WORKER_CTX_DESTROY_DEFAULT"></a>AXCL_ERR_WORKER_CTX_DESTROY_DEFAULT | 0x80305633 | -2144315853 | 0x80315633 | -2144250317 | The default context cannot be destroyed. |
| <a id="AXCL_ERR_WORKER_CTX_LIMIT"></a>AXCL_ERR_WORKER_CTX_LIMIT | 0x80305632 | -2144315854 | 0x80315632 | -2144250318 | The context limit has been exceeded. |
| <a id="AXCL_ERR_WORKER_CTX_NOT_FOUND"></a>AXCL_ERR_WORKER_CTX_NOT_FOUND | 0x80305631 | -2144315855 | 0x80315631 | -2144250319 | The context was not found. |
| <a id="AXCL_ERR_WORKER_DECODE"></a>AXCL_ERR_WORKER_DECODE | 0x80305663 | -2144315805 | 0x80315663 | -2144250269 | Packet decoding failed. |
| <a id="AXCL_ERR_WORKER_DISPATCH"></a>AXCL_ERR_WORKER_DISPATCH | 0x80305660 | -2144315808 | 0x80315660 | -2144250272 | Dispatch failed. |
| <a id="AXCL_ERR_WORKER_ENCODE"></a>AXCL_ERR_WORKER_ENCODE | 0x80305664 | -2144315804 | 0x80315664 | -2144250268 | Response encoding failed. |
| <a id="AXCL_ERR_WORKER_ENQUEUE"></a>AXCL_ERR_WORKER_ENQUEUE | 0x80305670 | -2144315792 | 0x80315670 | -2144250256 | Task enqueue failed. |
| <a id="AXCL_ERR_WORKER_EVENT_ALREADY_RECORDING"></a>AXCL_ERR_WORKER_EVENT_ALREADY_RECORDING | 0x80305656 | -2144315818 | 0x80315656 | -2144250282 | An overlapping Record request was rejected. |
| <a id="AXCL_ERR_WORKER_EVENT_CREATE"></a>AXCL_ERR_WORKER_EVENT_CREATE | 0x80305650 | -2144315824 | 0x80315650 | -2144250288 | Event creation failed. |
| <a id="AXCL_ERR_WORKER_EVENT_DESTROYED"></a>AXCL_ERR_WORKER_EVENT_DESTROYED | 0x80305654 | -2144315820 | 0x80315654 | -2144250284 | The event was destroyed while waiting. No longer returned: destroying an event does not release its waiters. |
| <a id="AXCL_ERR_WORKER_EVENT_LIMIT"></a>AXCL_ERR_WORKER_EVENT_LIMIT | 0x80305652 | -2144315822 | 0x80315652 | -2144250286 | The event limit has been exceeded. |
| <a id="AXCL_ERR_WORKER_EVENT_NOT_FOUND"></a>AXCL_ERR_WORKER_EVENT_NOT_FOUND | 0x80305651 | -2144315823 | 0x80315651 | -2144250287 | The event was not found. |
| <a id="AXCL_ERR_WORKER_EVENT_RECORD_FAILED"></a>AXCL_ERR_WORKER_EVENT_RECORD_FAILED | 0x80305657 | -2144315817 | 0x80315657 | -2144250281 | The record point was rejected, because the stream queue was full or the event does not exist. |
| <a id="AXCL_ERR_WORKER_EVENT_SYNC_IN_PROGRESS"></a>AXCL_ERR_WORKER_EVENT_SYNC_IN_PROGRESS | 0x80305655 | -2144315819 | 0x80315655 | -2144250283 | A concurrent SyncEvent request was rejected. No longer returned: concurrent SyncEvent requests are allowed. |
| <a id="AXCL_ERR_WORKER_EVENT_WAIT_TIMEOUT"></a>AXCL_ERR_WORKER_EVENT_WAIT_TIMEOUT | 0x80305653 | -2144315821 | 0x80315653 | -2144250285 | Waiting for the event timed out. |
| <a id="AXCL_ERR_WORKER_EXECUTE"></a>AXCL_ERR_WORKER_EXECUTE | 0x80305665 | -2144315803 | 0x80315665 | -2144250267 | Handler execution failed. |
| <a id="AXCL_ERR_WORKER_ILLEGAL_PARAM"></a>AXCL_ERR_WORKER_ILLEGAL_PARAM | 0x80305603 | -2144315901 | 0x80315603 | -2144250365 | An invalid parameter was passed. |
| <a id="AXCL_ERR_WORKER_INIT"></a>AXCL_ERR_WORKER_INIT | 0x80305620 | -2144315872 | 0x80315620 | -2144250336 | Worker initialization failed. |
| <a id="AXCL_ERR_WORKER_INTERRUPTED"></a>AXCL_ERR_WORKER_INTERRUPTED | 0x80305680 | -2144315776 | 0x80315680 | -2144250240 | Communication was interrupted. |
| <a id="AXCL_ERR_WORKER_NOT_FOUND"></a>AXCL_ERR_WORKER_NOT_FOUND | 0x80305624 | -2144315868 | 0x80315624 | -2144250332 | The requested worker resource was not found. |
| <a id="AXCL_ERR_WORKER_NOT_INIT"></a>AXCL_ERR_WORKER_NOT_INIT | 0x80305622 | -2144315870 | 0x80315622 | -2144250334 | The worker has not been initialized. |
| <a id="AXCL_ERR_WORKER_NO_MEMORY"></a>AXCL_ERR_WORKER_NO_MEMORY | 0x80305607 | -2144315897 | 0x80315607 | -2144250361 | Memory allocation failed. |
| <a id="AXCL_ERR_WORKER_NULL_POINTER"></a>AXCL_ERR_WORKER_NULL_POINTER | 0x80305602 | -2144315902 | 0x80315602 | -2144250366 | A null pointer was passed. |
| <a id="AXCL_ERR_WORKER_RECV_ERROR"></a>AXCL_ERR_WORKER_RECV_ERROR | 0x80305681 | -2144315775 | 0x80315681 | -2144250239 | Consecutive receive errors occurred. |
| <a id="AXCL_ERR_WORKER_SDK_API"></a>AXCL_ERR_WORKER_SDK_API | 0x80305682 | -2144315774 | 0x80315682 | -2144250238 | An AX SDK API call failed. |
| <a id="AXCL_ERR_WORKER_SDK_INVALID_RESULT"></a>AXCL_ERR_WORKER_SDK_INVALID_RESULT | 0x80305683 | -2144315773 | 0x80315683 | -2144250237 | The AX SDK API succeeded but returned an invalid result. |
| <a id="AXCL_ERR_WORKER_STREAM_CREATE"></a>AXCL_ERR_WORKER_STREAM_CREATE | 0x80305640 | -2144315840 | 0x80315640 | -2144250304 | Stream creation failed. |
| <a id="AXCL_ERR_WORKER_STREAM_DESTROYED"></a>AXCL_ERR_WORKER_STREAM_DESTROYED | 0x80305646 | -2144315834 | 0x80315646 | -2144250298 | The stream was destroyed while waiting. |
| <a id="AXCL_ERR_WORKER_STREAM_DESTROY_DEFAULT"></a>AXCL_ERR_WORKER_STREAM_DESTROY_DEFAULT | 0x80305644 | -2144315836 | 0x80315644 | -2144250300 | The default stream cannot be destroyed. |
| <a id="AXCL_ERR_WORKER_STREAM_LIMIT"></a>AXCL_ERR_WORKER_STREAM_LIMIT | 0x80305642 | -2144315838 | 0x80315642 | -2144250302 | The stream limit has been exceeded. |
| <a id="AXCL_ERR_WORKER_STREAM_NOT_FOUND"></a>AXCL_ERR_WORKER_STREAM_NOT_FOUND | 0x80305641 | -2144315839 | 0x80315641 | -2144250303 | The stream was not found. |
| <a id="AXCL_ERR_WORKER_STREAM_STICKY_ERROR"></a>AXCL_ERR_WORKER_STREAM_STICKY_ERROR | 0x80305647 | -2144315833 | 0x80315647 | -2144250297 | The task was skipped because the stream has a sticky error. |
| <a id="AXCL_ERR_WORKER_STREAM_SYNC"></a>AXCL_ERR_WORKER_STREAM_SYNC | 0x80305643 | -2144315837 | 0x80315643 | -2144250301 | Stream synchronization failed. |
| <a id="AXCL_ERR_WORKER_STREAM_SYNC_IN_PROGRESS"></a>AXCL_ERR_WORKER_STREAM_SYNC_IN_PROGRESS | 0x80305645 | -2144315835 | 0x80315645 | -2144250299 | A concurrent SyncStream request was rejected. |
| <a id="AXCL_ERR_WORKER_TASK_CANCELLED"></a>AXCL_ERR_WORKER_TASK_CANCELLED | 0x80305671 | -2144315791 | 0x80315671 | -2144250255 | The task was canceled. |
| <a id="AXCL_ERR_WORKER_TIMEOUT"></a>AXCL_ERR_WORKER_TIMEOUT | 0x80305605 | -2144315899 | 0x80315605 | -2144250363 | The operation timed out. |
| <a id="AXCL_ERR_WORKER_UNKNOWN_API"></a>AXCL_ERR_WORKER_UNKNOWN_API | 0x80305662 | -2144315806 | 0x80315662 | -2144250270 | The API ID is unknown. |
| <a id="AXCL_ERR_WORKER_UNKNOWN_MODULE"></a>AXCL_ERR_WORKER_UNKNOWN_MODULE | 0x80305661 | -2144315807 | 0x80315661 | -2144250271 | The module ID is unknown. |
| <a id="AXCL_ERR_WORKER_UNSUPPORT"></a>AXCL_ERR_WORKER_UNSUPPORT | 0x80305604 | -2144315900 | 0x80315604 | -2144250364 | The requested operation is not supported. |
