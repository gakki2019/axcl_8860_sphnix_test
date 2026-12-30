# 术语表

| 术语 | 说明 |
|---|---|
| AXCL | 面向 AXERA AI 设备的 Host 侧开发套件。 |
| Host | 运行用户应用和 AXCL Host 侧库的主控系统。 |
| Device | AXCL 管理的 AXERA AI 计算设备，也是 Runtime API 中表示该设备的对象。一个设备即一颗 AXERA 芯片。AXCL API 的 `deviceId` / `device_id` 是逻辑设备号，按 [AXCL_VISIBLE_DEVICES](environment_variables.md#AXCL_VISIBLE_DEVICES) 映射到物理设备。 |
| Card | 加速卡，即通过 C2C 相互连接的一组设备。一张卡可包含多个设备；「卡」不指代单个设备。不同设备之间的 Device-to-Device 拷贝仅在同一张卡内支持。有卡被移除后，其余在位卡保持原有卡号（卡号可能不连续）。在 `axcl-smi` 概览的 `Card/Dev` 列中，`Card` 是卡号，`Dev` 是设备索引；`axcl-smi topo`、`axcl-smi fw` 和 `axcl-smi reboot` 的 `-c` 均按卡号指定目标，而 `axcl-smi`（含 `fw`、`reboot` 等子命令）与 `axcl-collect-logs` 的 `-d` 参数均为设备索引。 |
| devPtr | AXCL Runtime 管理的设备内存地址，用于 AXCL API，支持在单块内存范围内进行字节偏移运算。不可在 Host 侧解引用，也并非 Device PA 或 Device VA。 |
| Device PA | Device 内存的物理地址，供 NATIVE API 和 Device 硬件使用。设备内存地址（`devPtr`）与 Device PA / VA 之间用 [axclrtMemGetDevAddr](../develop/c/memory_api.md#axclrtMemGetDevAddr) 和 [axclrtMemMapDevAddr](../develop/c/memory_api.md#axclrtMemMapDevAddr) 转换。 |
| Device VA | Device 内存在 Device 侧进程中的虚拟地址，由 NATIVE API 提供，供 Device CPU 访问。可能没有（为 0），例如通过 IPC 导入的内存。 |
| Local Device | 本片设备，指主控芯片自身就是 AX8860 且直接运行 AXCL Host 组件时的本机设备侧（不经过 PCIe 连接独立加速卡）。 |
| Runtime | AXCL 运行时层，负责设备、资源、任务和同步管理。 |
| Context | 绑定到一个 device 的执行环境，拥有在其中创建的 stream，并带有一个默认 stream。 |
| Stream | context 中的 FIFO 任务流。同一 stream 中的任务按提交顺序执行，不同 stream 中的任务可以并行执行。 |
| FIFO | First In, First Out，先进先出。AXCL stream 中同一任务流内的任务按提交顺序执行。 |
| Event | 用于任务进度记录、耗时统计和 stream 间同步的对象。 |
| RPC | Remote Procedure Call，远程过程调用。AXCL 将 Host 侧的 API 调用作为请求转发给 Device，由 Device 执行并返回结果。 |
| NATIVE SDK | Device 侧的媒体与系统 SDK（如 `sys`、`ivps`、`ive`、`vdec`、`venc`、`audio`、`dmadim`）。AXCL 通过 NATIVE API 将其提供给 Host 应用。 |
| IPC | Inter-Process Communication，进程间通信。在 AXCL 中可用于在同一主控的不同进程之间共享同设备的设备内存地址（IPC Memory）或同步事件（IPC Event）。 |
| C2C | Chip-to-Chip，同一张加速卡内多个 AXERA 设备之间的片间高速互连。同卡内跨设备的 Peer Access 拷贝、集合通信和对称共享内存均依托 C2C 互连。 |
| AXCCL | AXCL 集合通信库，在同一可达 C2C 域（同卡）的多个设备之间提供 AllReduce、AllGather、ReduceScatter、Broadcast、AllToAll、Send/Recv 等集合与点对点通信能力。 |
| AXSHMEM | AXCL 对称共享内存库，在同一可达 C2C 域（同卡）的多个设备之间提供对称堆分配、单边 Put/Get、信号同步与栅栏等细粒度通信能力。 |
| PE | Processing Element，处理单元，AXSHMEM 中参与共享内存通信的逻辑执行单元编号（范围为 `0` 到 `nPes - 1`）。 |
| CPU Kernel | 加载到 Device 侧 ARM64 CPU 上并按 stream 顺序执行的用户自定义计算算子（动态库）。 |
| Userworker | 用户自定义的 Device 侧独立进程（通过 `axclrtExecWorker` 启动），用于承接 Host 与 Device 之间的自定义控制或业务消息交互。 |
| NPU | Neural Processing Unit，神经网络处理单元。 |
| VDEC | Video Decoder，视频解码模块。 |
| VENC | Video Encoder，视频编码模块。 |
| IVE | Intelligent Video Engine，智能分析系统中的硬件加速模块。 |
| IVPS | Image Video Process System，视频图像处理子系统。 |
| DMA | Direct Memory Access，直接内存访问。 |
| CMM | Contiguous Memory Manager，连续内存管理器，即 AXERA 设备上的物理连续内存池。 |
| PCIe | PCI Express，Host 与 Device 之间的高速互连。 |
| RC | Root Complex，PCIe 主控侧角色，通常对应 Host。 |
| EP | Endpoint，PCIe 端点侧角色，通常对应 Device。 |
| SPL | Secondary Program Loader，板载引导固件，存储在 PCIe 加速卡的板载 NOR Flash 中，负责上电或复位后的早期初始化并引导后续系统固件。支持 A/B 双槽的加速卡可通过 `axcl-smi fw` 查询版本与槽位状态并在线升级 SPL。 |
