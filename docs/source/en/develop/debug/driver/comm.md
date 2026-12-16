# COMM

The COMM driver `info` node reports communication devices, handshake status, pipe traffic statistics, DMA tasks, and DMA memory. Use it to investigate connection failures, message transfer issues, receive queue buildup, and DMA transfer problems.

Run the following command on the host running the AXCL application. The node has permissions `0444` and is readable by regular users. If it is missing, check that the COMM driver is loaded and that its version includes the interface.

```bash
cat /proc/ax_proc/comm/info
```

Example values are illustrative; details may be empty when no pipes, tasks, or memory blocks exist.

## 1. Device Overview

```text
================================================================================
Comm Devices
  pipe_buf_capacity: 1536 bytes
================================================================================

  Device  devid   card  phyid c2c_chip_id type   status  ref
  1       0x0     0     0     0           PCIE-H ONLINE  3

Device 1
--------------------------------------------------------------------------------
  bdf: 0000:02:00.0
```

| Field | Description |
| --- | --- |
| `pipe_buf_capacity` | Data capacity of each cacheable receive buffer (cookie), in bytes. The default is `1536` and can be adjusted via a module parameter (capped at `65536` bytes; `0` disables buffer reuse). |
| `Device` | Device index in this output, starting at 1. |
| `devid` | COMM driver device identifier in hexadecimal. When correlating with `rt/info`, note that `rt/info` prints `devid` in decimal (for example, `0x10` corresponds to decimal `16`); match both the device identifier and port number. The `Device` column only indicates output order. |
| `card` | Physical card index that the device belongs to. Shown as `-` for local device types (`LOC-H`, `LOC-S`). |
| `phyid` | Physical chip index within the card. Shown as `-` for local device types (`LOC-H`, `LOC-S`). |
| `c2c_chip_id` | Chip ID in the C2C topology. Shown as `-` when not applicable. |
| `type` | Device type: `PCIE-H`, `USB-H`, and `LOC-H` are host types; `PCIE-S`, `USB-S`, and `LOC-S` are device types. |
| `status` | `ONLINE`, `OFFLINE`, `REMOVED`, or `UNKNOWN`. |
| `ref` | Kernel reference count of the device object. |
| `bdf` | PCI address of a host PCIe device, in `domain:bus:device.function` format. Use it to correlate system enumeration data. Omitted for other device types. |

For connection issues, first confirm that the target device exists and is `ONLINE`, then check handshake status and application pipes.

## 2. Handshake and Communication Pipes

```text
    Handshake:
      type  port  status   tx(msg/byte)   rx(msg/byte)
      0     1     READY    10/320         10/320

    Pipes(1):
      id       type  port  status   loc-gen    peer-gen   rx_queue     cookie_reuse/requests(%)
      0x2089   1     6798  READY    0xc15882a7 0xb0452f6d 2(8)         90/100(90.00%)

      id       tx(msg/byte)             rx(msg/byte)             tx(msg/s)                rx(msg/s)
      0x2089   100/6400                 80/5120                  20(1.28KB/s)             16(1.02KB/s)
```

`Handshake` shows the device handshake pipe. `Pipes(n)` shows the regular pipes in this snapshot and their count. Pipe counts do not have a one-to-one correspondence with application connection counts.

| Field | Description |
| --- | --- |
| `id` | Driver pipe handle identifier in hexadecimal. Use it to correlate the status and traffic tables in this output. |
| `type` / `port` | Pipe type number and port number. Type `0` is a control pipe, `1` is a data pipe, and `2` is a debug pipe. |
| `status` | Current pipe state; see the table below. |
| `loc-gen` / `peer-gen` | Local and peer handshake generation identifiers, used to distinguish pipe instances before and after recreation. They are generated independently and can differ. |
| `rx_queue` | `current(peak)`, where the values are the current message count and its historical peak. For example, `2(8)` means 2 messages are queued and the historical peak is 8. |
| `cookie_reuse/requests(%)` | Receive buffer (cookie) reuse count, request count, and reuse percentage. The percentage is `-` when the request count is 0. |
| `tx(msg/byte)` / `rx(msg/byte)` | Cumulative successful sends and receives for this pipe, as `message count/byte count`. DMA task information is reported separately. |
| `tx(msg/s)` / `rx(msg/s)` | Last updated rate, as `message rate(byte rate)`, in messages per second and KB/s. Here, `KB` is 1000 bytes. |

| State | Meaning and Checks |
| --- | --- |
| `INIT` | Initial state. |
| `CREATED` | The pipe is created but the readiness handshake is incomplete. If it remains in this state, check the peer and handshake logs. |
| `READY` | The pipe is ready. Check traffic counters and application results to verify operation. |
| `PCLSD` | The peer has closed. Check peer exit, pipe release, or recreation. |
| `DESTROY` | The pipe is being destroyed. |
| `UNKNOWN` | No display name is defined for the current state value. Check the driver version and logs. |

Rates update on successful message transfers over a window of at least 1 second. A rate is shown as `-` if no valid rate is available or if it has not been updated for more than 3 seconds. Reading does not reset cumulative counters or the measurement window, so the polling interval does not determine the rate measurement period.

### Troubleshooting

- **Message receive issues:** Check the device and port, confirm that the pipe is `READY`, inspect changes in cumulative `tx/rx` counters, and check peer receive logic. Account for endpoint, pipe, and collection-time differences when comparing counters. The COMM pipe layer does not expose underlying ring buffer read/write pointers; to inspect PCIe channel ring watermarks, see [PCIe Message Channels](pcie.md#pcie-msg-channel).
- **Increasing receive latency:** Collect `rx_queue` repeatedly. If the current queue keeps growing, check how quickly the application reads messages or runs callbacks. The historical peak records only the largest previous backlog.
- **Pipe recreation:** Correlate `id`, `port`, `loc-gen`, and `peer-gen` with application logs. A new pipe starts with initial counter values.
- **`... snapshot truncated ...`:** New pipes were added after snapshot capacity was determined. The pipe list is incomplete; collect it again.
- **`Pipes: snapshot allocation failed`:** Pipe snapshot allocation failed, so complete pipe details are unavailable. Check available memory and retry.

## 3. DMA Tasks

Devices that support DMA transfers display a `DMA` section. Tasks are grouped by owner as `TGID (process name)`, with `Summary`, `Tasks`, and `Resources` sections. Statistics cover tasks that still exist at collection time; reclaimed tasks are no longer listed.

```text
    DMA:
      attrs: coherent,sg-map (0x3)
      total: tasks 1, sync 0, async 1, h2d 1, d2h 0, created 0, pending 1, running 0, completed 0, aborted 0

      1234 (app_name)
        Summary: tasks 1, sync 0, async 1, h2d 1, d2h 0, created 0, pending 1, running 0, completed 0, aborted 0
        Tasks:
          id       mode   dir      status       size         create_us  xfer_us    hw_task_id
          1024     async  h2d      pending      0xa00000     28         1375       0x1386
        Resources:
          id       mem_type  mapped   pinned   sg_nents orig_nents
          1024     memblk    yes      no       1        3
```

### 3.1 Attributes and Task Information

| Field | Description |
| --- | --- |
| `attrs` | DMA coherency, scatter-gather mapping mode, and attribute bits, shown as `coherent/non-coherent` and `sg-map/direct-sg`. Unrecognized flag bits are appended as `unknown(0x...)`. |
| `total` / `Summary` | Device-wide or per-process task counts, classified by synchronous/asynchronous mode, direction, and state. |
| `id` | DMA task identifier. |
| `mode` | `sync` for a synchronous task; `async` for an asynchronous task. |
| `dir` | `h2d` for host to device; `d2h` for device to host. |
| `status` | `created`, `pending`, `running`, `completed`, `aborted`, `cleanup`, or `unknown`. |
| `size` | Task transfer size in hexadecimal, in bytes. |
| `create_us` | Time spent creating the task, in microseconds. |
| `xfer_us` | Time from submission to completion. For unfinished tasks, the value is the time from submission to collection; for unsubmitted tasks, it is `-`. The unit is microseconds; this is not pure hardware transfer time. |
| `hw_task_id` | Underlying transfer task identifier in hexadecimal. |

### 3.2 Task Resources

| Field | Description |
| --- | --- |
| `mem_type` | Task memory type: `pinned` for pinned user pages; `memblk` for a driver memory block. |
| `mapped` | Whether DMA mapping is currently established (`yes` or `no`). |
| `pinned` | Whether pinned user pages are currently held (`yes` or `no`). |
| `sg_nents` / `orig_nents` | Current and original scatter-gather entry counts. DMA mapping can merge entries, so the counts can differ. |

If a task remains `pending` or `running` for an extended period, check task size, `xfer_us`, device status, interface return codes, and kernel logs, and inspect queue and hardware channel status in [PCIe DMA Transfers](pcie.md#pcie-hdma). A `completed` task may remain briefly until its result is read or its resources are reclaimed. Compare multiple captures when investigating a resource leak.

`DMA: snapshot allocation failed` indicates that DMA task information could not be collected completely. Check available memory and retry.

## 4. DMA Memory

`DMA Memory` displays `host` or `slave` by DMA character device type (the host always shows `host`, and also shows `slave` when local-device mode is enabled; the device side shows only `slave`), then groups records by owner process. It covers DMA memory blocks registered with the COMM driver, not all device memory, temporarily pinned user pages, or Runtime IPC export records.

```text
================================================================================
DMA Memory
================================================================================

  host:
    total: blocks 1, needed_total 0xa00000, allocated_total 0xa00000

    1234 (app_name)
      Summary: blocks 1, needed_total 0xa00000, allocated_total 0xa00000
      Blocks:
        id       needed         allocated      type      sg_nents
        1        0xa00000       0xa00000       buddy     3
```

| Field | Description |
| --- | --- |
| `blocks` | Number of memory blocks in the current snapshot. |
| `needed_total` / `allocated_total` | Total requested and allocated sizes in hexadecimal, in bytes. |
| `id` | Memory block identifier. |
| `needed` / `allocated` | Requested and allocated sizes of one block. Allocation granularity or alignment requirements can make the allocated size larger than the requested size. |
| `type` | Memory source type: `buddy` (kernel page allocation), `coherent` (coherent DMA allocation), or `registered` (registered user-space memory). |
| `sg_nents` | Number of scatter-gather entries in the memory block. |

To investigate memory release issues, collect output before the operation and after resource release, compare records by process and block identifier, and confirm that the application has released the memory, associated tasks, and driver handles. Continuously growing `needed_total` and `allocated_total` values typically indicate unreleased DMA memory blocks.

`host: snapshot allocation failed` or `slave: snapshot allocation failed` indicates that the corresponding memory block information is unavailable. Check available memory and retry.

## 5. Related Diagnostics

- To locate devices and port numbers by application PID, or to troubleshoot shared-memory import failures, see [RT User Information](rt.md#rt-user-info) and [IPC Export Records](rt.md#rt-ipc-info).
- To drill down into PCIe physical links, message ring pointers, or HDMA channel errors, see [PCIe](pcie.md).
- For the cross-driver troubleshooting workflow, unified diagnostic collection script, and general reading guidelines, see [Driver Debugging Overview](index.rst).
