# Glossary

| Term | Description |
|---|---|
| AXCL | A Host-side development kit for AXERA AI devices. |
| Host | The control system that runs user applications and AXCL Host-side libraries. |
| Device | An AXERA AI compute device managed by AXCL, and the object that represents it in the Runtime API. One device is a single AXERA chip. The `deviceId` / `device_id` of AXCL APIs is a logical device ID, mapped to a physical device according to [AXCL_VISIBLE_DEVICES](environment_variables.md#AXCL_VISIBLE_DEVICES). |
| Card | An accelerator card: a group of devices connected to each other through C2C. A card can hold several devices; "card" never refers to a single device. Device-to-Device copy between different devices is supported only within the same card. When a card is removed, remaining cards retain their original card IDs (card IDs may be non-contiguous). In the `Card/Dev` column of the `axcl-smi` summary, `Card` is the card ID and `Dev` is the device index; `-c` in `axcl-smi topo`, `axcl-smi fw`, and `axcl-smi reboot` selects a card ID, whereas `-d` in `axcl-smi` (including `fw` and `reboot`) and `axcl-collect-logs` selects a device index. |
| devPtr | Device memory address managed by the AXCL runtime for AXCL APIs, supporting byte-offset arithmetic within a single allocation or registration. It must not be dereferenced on the Host and is neither a Device PA nor a Device VA. |
| Device PA | The physical address of Device memory, used by NATIVE APIs and Device hardware. [axclrtMemGetDevAddr](../develop/c/memory_api.md#axclrtMemGetDevAddr) and [axclrtMemMapDevAddr](../develop/c/memory_api.md#axclrtMemMapDevAddr) convert between a Device memory address (`devPtr`) and Device PA / VA. |
| Device VA | The virtual address of Device memory in a Device-side process, provided by NATIVE APIs and used by the Device CPU. It may be absent (0), for example for memory imported through IPC. |
| Local Device | The on-chip device side when the Host itself is an AX8860 SoC running AXCL Host components directly without attaching an external card over PCIe. |
| Runtime | The AXCL runtime layer that manages devices, resources, tasks, and synchronization. |
| Context | An execution environment bound to one device. It owns the streams created in it and has a default stream. |
| Stream | A FIFO task queue in a context. Tasks in one stream run in submission order; tasks in different streams can run in parallel. |
| FIFO | First In, First Out. In an AXCL stream, tasks in the same task queue execute in submission order. |
| Event | An object used for task progress recording, elapsed-time measurement, and stream synchronization. |
| RPC | Remote Procedure Call. AXCL forwards Host API calls as requests to the Device, which executes them and returns the results. |
| NATIVE SDK | The Device-side media and system SDK (such as `sys`, `ivps`, `ive`, `vdec`, `venc`, `audio`, and `dmadim`). AXCL exposes it to Host applications through NATIVE APIs. |
| IPC | Inter-Process Communication. In AXCL, IPC allows processes on the same Host to share Device memory addresses (IPC Memory) or synchronization events (IPC Event) on the same device. |
| C2C | Chip-to-Chip high-speed interconnect between multiple AXERA devices on the same accelerator card. Intra-card Peer Access copy, collective communication, and symmetric shared memory rely on C2C. |
| AXCCL | AXCL Collective Communication Library, providing collective and point-to-point operations such as AllReduce, AllGather, ReduceScatter, Broadcast, AllToAll, and Send/Recv across devices in the same reachable C2C domain (within the same card). |
| AXSHMEM | AXCL Symmetric Shared Memory Library, providing symmetric heap allocation, one-sided Put/Get, signal synchronization, and barriers across devices in the same reachable C2C domain (within the same card). |
| PE | Processing Element, the logical participant index (`0` to `nPes - 1`) in AXSHMEM shared-memory communication. |
| CPU Kernel | A user-supplied custom compute operator (shared library) loaded onto the Device ARM64 CPU and executed in stream order. |
| Userworker | A user-supplied standalone Device-side process (launched via `axclrtExecWorker`) for custom Host-Device control or message-based workload handling. |
| NPU | Neural Processing Unit. |
| VDEC | Video Decoder. |
| VENC | Video Encoder. |
| IVE | Intelligent Video Engine, a hardware acceleration module in intelligent analysis systems. |
| IVPS | Image Video Process System, a video and image processing subsystem. |
| DMA | Direct Memory Access. |
| CMM | Contiguous Memory Manager, the physically contiguous memory pools on an AXERA device. |
| PCIe | PCI Express, the high-speed interconnect between Host and Device. |
| RC | Root Complex, the PCIe controller-side role, usually corresponding to Host. |
| EP | Endpoint, the PCIe endpoint-side role, usually corresponding to Device. |
| SPL | Secondary Program Loader, the onboard boot firmware stored in the NOR Flash of a PCIe accelerator card. It performs early initialization after power-on or reset and hands off to the system firmware. On cards with A/B slot support, you can check SPL version and slot status or update SPL online with `axcl-smi fw`. |
