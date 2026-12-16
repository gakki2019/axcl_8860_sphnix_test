# Communication Benchmark

`axcl_comm_bench` is the AXCL communication benchmark tool. It runs on the host to verify that the link between the host and a device is up, and to measure the data transfer bandwidth at the AXCL runtime layer.

The tool is built on public interfaces such as [axclInit](../c/system_api.md#axclInit), [axclrtSetDevice](../c/device_api.md#axclrtSetDevice), [axclrtMalloc](../c/memory_api.md#axclrtMalloc), and [axclrtMemcpy](../c/memory_api.md#axclrtMemcpy), so it measures the end-to-end bandwidth visible to an application rather than the raw driver or PCIe link bandwidth.

Typical use cases:

- Quickly confirm that the host-device communication link works after powering up a new board or upgrading the driver.
- Evaluate bandwidth across transfer directions, payload sizes, and concurrent thread counts.
- Compare how [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost) and the standard library `malloc` affect transfer performance as host memory allocators.
- Produce archivable and comparable report files when investigating performance issues.

## 1. Test Items

| Test item | Description |
| --- | --- |
| `connect` | Connectivity check. Verifies session setup, memory allocation, H2D, D2H, and D2D copies, and message loopback in sequence. |
| `bandwidth --htod` | Single-threaded Host to Device bandwidth. |
| `bandwidth --dtoh` | Single-threaded Device to Host bandwidth. |
| `bandwidth --dtod` | Same-card C2C bandwidth; explicit `--device` selects intra-device copies. |
| `bandwidth --h2h` | Host to Host copy bandwidth, used as a reference baseline. |
| `sweep` | Concurrent multi-threaded sweep covering the H2D, D2H, and D2D directions. |
| `message` | Latency and bandwidth of the internal message channel loopback. |
| `compare` | H2D -> D2H data loopback validation using `memcmp`. |

Data specification of each test item:

| Test item | Payload size | Threads | Repetitions |
| --- | --- | --- | --- |
| `bandwidth --htod` / `--dtoh` / `--dtod --device ID` | 1 KiB, 16 KiB, 64 KiB, 128 KiB, 1 MiB, 16 MiB, 64 MiB, 128 MiB | 1 | 1 warm-up + 3 timed runs |
| `bandwidth --h2h` | Same as above | 1 | 1 warm-up + 10 timed runs |
| `sweep` | 1 KiB, 16 KiB, 64 KiB, 128 KiB, 1 MiB, 16 MiB, 64 MiB, 128 MiB | 1, 2, 4, 8 | 1 run per combination |
| `message` | 32 B, 64 B, 256 B, 512 B | 1 | 1 warm-up + 1000 loopbacks |
| `compare` | 1–100 KiB, 100 KiB–1 MiB, 1–10 MiB, 10–100 MiB (random sizes and source data) | 1 | 1 H2D + 1 D2H + `memcmp` per size bracket |

```{note}
`bandwidth --h2h` uses the host CPU `memcpy` and does not go through PCIe DMA. It only provides a reference baseline for host-side memory copies. This item is not part of the full automatic run, must be requested explicitly, and always covers the four source/destination allocator combinations (including the same-allocator baselines), producing four tables.
```

```{note}
`message` uses the internal message loopback interface (not a public API). Each payload is smaller than 1 KiB and travels over the message channel instead of the DMA channel, which makes it suitable for evaluating small-packet round-trip latency. The item reports `SKIP` when the device or firmware does not support it.
```

## 2. Usage

```text
axcl_comm_bench [--device <id>] [--out-dir <dir>] [--config <json>]
                [--host-alloc malloc-host,glibc]
axcl_comm_bench bandwidth [htod|dtoh|dtod|--htod|--dtoh|--h2h|--dtod] [--device <id>] [--out-dir <dir>]
                [--config <json>] [--host-alloc malloc-host,glibc]
axcl_comm_bench bandwidth --dtod --src-device <id> --dst-device <id> [--out-dir <dir>]
                          [--config <json>]
axcl_comm_bench sweep    [--device <id>] [--out-dir <dir>] [--config <json>]
axcl_comm_bench connect  [--device <id>] [--out-dir <dir>] [--config <json>]
axcl_comm_bench message  [--device <id>] [--out-dir <dir>] [--config <json>]
axcl_comm_bench compare  [--device <id>] [--out-dir <dir>] [--config <json>]
                [--host-alloc malloc-host,glibc]
```

| Option | Default | Description |
| --- | --- | --- |
| `-d` / `--device` | bandwidth: all; others: 0 | Select a logical device ID mapped by AXCL_VISIBLE_DEVICES, in [0, visible device count - 1]. Without --device, bandwidth scans all visible devices, with D2D grouped by card; H2H uses device 0. |
| `--src-device` / `--dst-device` | - | Select one cross-device D2D direction; both are required. |
| `-o`, `--out-dir` | `./axcl_comm_bench_out` | Report output directory. It is created when it does not exist. |
| `-c`, `--config` | Empty | Path of the JSON configuration file passed to [axclInit](../c/system_api.md#axclInit). |
| `--host-alloc` | `malloc-host` (bandwidth); `malloc-host,glibc` (full auto / compare) | Host memory allocator, given as a comma-separated combination: `malloc-host` uses [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost), `glibc` uses the standard library `malloc`, and `both` tests both. It applies to the H2D / D2H steps of the full automatic run and of `bandwidth`, and to `compare`; `sweep`, `connect`, `message`, `--h2h`, and `--dtod` are not affected. |
| `-h`, `--help` | -- | Prints the usage and exits. Recognized only as the first argument. |

```{note}
`--htod`, `--dtoh`, `--h2h`, and `--dtod` are direction options of the `bandwidth` subcommand and cannot be used with the full automatic run. Without direction options, `bandwidth` runs H2D, D2H and D2D.
```

## bandwidth defaults

`axcl_comm_bench bandwidth` runs H2D, D2H and D2D in order, excluding H2H, sweep, message and compare. Without `--device`, H2D/D2H sequentially cover all visible devices and D2D covers all ordered same-card pairs. With `--device N`, Host transfers target only that device and D2D is intra-device.

~~~bash
axcl_comm_bench bandwidth
axcl_comm_bench bandwidth htod
axcl_comm_bench bandwidth dtoh
axcl_comm_bench bandwidth dtod
axcl_comm_bench bandwidth --device 0
axcl_comm_bench bandwidth htod --host-alloc both
~~~

`htod/dtoh/dtod` are equivalent to the existing `--htod/--dtoh/--dtod` options and may be combined. The bandwidth Host allocator defaults to `axclrtMallocHost` only; `--host-alloc glibc` or `both` overrides it. Results identify the card and source/destination device. Unknown card membership is displayed as unknown and does not prevent Host transfer tests. The eight payload sizes are unchanged. Running `axcl_comm_bench` without a subcommand retains its existing full-auto behavior.

## Cross-device D2D (C2C)

Only `bandwidth --dtod` without device options groups all visible devices by `AXCL_DEVICE_ATTR_CARD_ID` and sequentially measures each card's `N × (N − 1)` ordered pairs, excluding self-copies and cross-card pairs. Virtual IDs need not be consecutive; eight devices on a card produce 56 directions. Full auto and `sweep` retain their existing single-device behavior.

~~~bash
# All ordered device pairs within every card.
axcl_comm_bench bandwidth --dtod

# One same-card direction; both options are required and cannot be combined with --device or other directions.
axcl_comm_bench bandwidth --dtod --src-device 0 --dst-device 1

# Original intra-device copy.
axcl_comm_bench bandwidth --dtod --device 0
~~~

Source and destination must differ. Explicit cross-card or out-of-range pairs exit with `2` before testing. In automatic mode, unknown card membership is `SKIP_UNSUPPORTED` and topology query errors are `FAIL`; other known cards are still tested. Single-visible-device cards and pairs without C2C capability are `SKIP_UNSUPPORTED`.

Cross-device D2D uses eight sizes: 1/16/64/128 KiB and 1/16/64/128 MiB. Each pair allocates one 128 MiB Device buffer at each endpoint and two 128 MiB verification buffers on the Host, reused across sizes. Allocation failure marks all sizes of that pair `FAIL`; other pairs continue and payloads are never silently reduced.

The source Context issues synchronous `axclrtMemcpy` after enabling access with existing APIs. Copies use C2C without Host staging. Each size is warmed up and calibrated toward about 200 ms per round, capped at 100000 copies per round, then measured for three rounds. Bandwidth is total copied bytes divided by total elapsed time; latency is the average synchronous call time. Allocation, initialization, calibration and readback verification are excluded.

After timing each size, the destination is read back and checked with `memcmp`. Mismatches are `FAIL` with no valid bandwidth. Intra-device tests keep their original timing and do not gain verification. No runtime, worker or communication threshold changes are required.

CSV appends `card_id,src_device,dst_device,path,repeats,verification` after the existing columns. `path=c2c` identifies cross-device copies and `intra_device` identifies intra-device bandwidth tests. For C2C, `repeats` counts all timed copies across three rounds, excluding calibration. The console, `report.log` and `report.md` include per-card, per-size matrices: self-copies are `—`, unselected reverse directions are `NOT_TESTED`, and unsuccessful entries are `FAIL` / `SKIP`.

## 3. Typical Usage

Without a subcommand, the tool performs the full automatic run: `connect`, H2D, D2H, D2D, `sweep`, and `message`. `bandwidth --h2h` and `compare` are not included; run them explicitly when needed.

```bash
axcl_comm_bench --device 0
```

Running a single item:

```bash
# Connectivity check only
axcl_comm_bench connect --device 0

# Host to Device only, with axclrtMallocHost as the host allocator
axcl_comm_bench bandwidth --htod --device 0 --host-alloc malloc-host

# Host-side copy baseline
axcl_comm_bench bandwidth --h2h --device 0

# Concurrent sweep, with reports written to a dedicated directory
axcl_comm_bench sweep --device 0 --out-dir /tmp/bench-sweep

# Small-packet message loopback
axcl_comm_bench message --device 0

# H2D -> D2H data loopback validation
axcl_comm_bench compare --device 0
```

## 4. Output

The tool prints results to the console in real time and writes three files under `--out-dir` when it finishes:

| File | Content |
| --- | --- |
| `report.log` | Verbatim console output, convenient for direct reading. |
| `report.md` | Markdown results with device, topology, timing and verification fields, plus per-card D2D matrices. |
| `report.csv` | Structured per-row data, convenient for scripting and comparing multiple runs. |

Columns of `report.csv`:

```text
device,mode,direction,host_alloc,src_alloc,dst_alloc,size_bytes,size_label,threads,mean_MBps,latency_us,status,note,card_id,src_device,dst_device,path,repeats,verification
```

`src_alloc` and `dst_alloc` identify the memory source of the source and destination: `malloc_host` is host memory allocated by [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost), `glibc_malloc` is host memory allocated by the standard library `malloc`, and `device` is device memory. They make results of different allocators distinguishable within the same direction.

### 4.1. Connectivity Check Output

```text
AXCL Connectivity, device 0
AXCL runtime  (no bandwidth)  threads=1

  Check                      Status
  session                      PASS
  malloc                       PASS
  memcpy H2D                   PASS
  memcpy D2H                   PASS
  memcpy D2D                   PASS
  msg loopback                 PASS

  overall: PASS
```

`overall` is determined by memory allocation and the H2D and D2H copies only. The D2D and message loopback results are for reference and do not affect `overall`; when they are unsupported, they show `SKIP`.

### 4.2. Bandwidth Output

One table is printed per direction and host allocator; bandwidth defaults to one table for `axclrtMallocHost` per direction and device; `--host-alloc both` adds the standard library `malloc` table.

```text
Host to Device Bandwidth, device 0
AXCL axclrtMemcpy  HOST_TO_DEVICE   threads=1  host_alloc=axclrtMallocHost

  Transfer Size          Bandwidth (MB/s)
  1.00 KiB                            xxx
  16.00 KiB                           xxx
  64.00 KiB                           xxx
  128.00 KiB                          xxx
  1.00 MiB                            xxx
  16.00 MiB                           xxx
  64.00 MiB                           xxx
  128.00 MiB                          xxx

  peak: xxx MB/s at 128.00 MiB  host_alloc=axclrtMallocHost
```

### 4.3. Concurrent Sweep Output

```text
Concurrent Sweep, device 0
AXCL axclrtMemcpy  H2D/D2H/D2D   threads={1,2,4,8}  host_alloc=axclrtMallocHost

  Transfer Size    Threads     H2D (MB/s)     D2H (MB/s)     D2D (MB/s)
  1.00 KiB               1            xxx            xxx            xxx
  ...

  peak H2D: xxx MB/s at 128.00 MiB threads=8
  peak D2H: xxx MB/s at 128.00 MiB threads=8
  peak D2D: xxx MB/s
```

For each payload size, `sweep` splits the payload evenly across the threads, starts all transfers at the same time, and measures the elapsed time until the last thread finishes, so the result reflects the aggregated concurrent bandwidth.

```{note}
`sweep` always prints one table per host allocator, first for `axclrtMallocHost` and then for the standard library `malloc`, and is not controlled by `--host-alloc`. D2D does not involve host memory, so it is measured only in the first table and the second table reuses that result.
```

### 4.4. Message Loopback Output

```text
AXCL Message Loopback (internal, not public API), device 0
AXCL internal msg loopback  threads=1  count=1000

  Transfer Size          Latency (us)     Bandwidth (MB/s)
  32 B                            xxx                  xxx
  64 B                            xxx                  xxx
  256 B                           xxx                  xxx
  512 B                           xxx                  xxx

  peak: xxx MB/s at 512 B
```

`Latency (us)` is the average single round-trip latency over 1000 loopbacks.

### 4.5. Data Validation Output

```text
Data Compare Loopback, device 0
AXCL axclrtMemcpy  H2D -> D2H -> memcmp   random_sizes  host_alloc=axclrtMallocHost

  Transfer Size          Compare
  23616 B                         PASS
  216751 B                        PASS
  5856875 B                       PASS
  15986800 B                      PASS

  overall: PASS
```

Each size bracket generates a random payload length and source data, performs H2D and D2H copies, and compares the result byte by byte against the source. With the default `--host-alloc`, one table is printed for `axclrtMallocHost` and another for standard library `malloc`.

## 5. Status and Return Value

Every result row carries a status:

| Status | Meaning |
| --- | --- |
| `PASS` | The item succeeded and its bandwidth or latency data is valid. |
| `FAIL` | The item failed. When available, the `note` column records the failing stage and the error code. |
| `SKIP_UNSUPPORTED` | The current device or firmware does not support the capability. The console shows `SKIP`. |

```{note}
`SKIP` means not tested; it is not equivalent to 0 MB/s. When comparing reports, keep `SKIP` distinct from `FAIL` and from low bandwidth.
```

Process return value: `0` means no executed test item failed; `1` means a test item failed, or initialization or device selection failed; `2` means the command line arguments were invalid. In `connect`, only memory allocation and the H2D and D2H copies count as failures.

## 6. Notes

- Bandwidth is reported in MB/s with 1 MB = 10^6 bytes, which is a different base from the `MiB` payload labels in the same report.
- While running, the tool temporarily lowers the kernel console log level by writing `/proc/sys/kernel/printk` so that kernel prints do not disturb the timing, and restores the original value when it finishes. The step is skipped without permission and does not affect the test. If the tool is interrupted, for example with `Ctrl+C`, the original value is not restored; check `/proc/sys/kernel/printk` and restore it manually if needed.
- Except for `bandwidth` without device options, which scans all visible devices (D2D grouped by card), a single run targets one device. For multi-card setups, run the tool per `--device` and use `--out-dir` to keep the reports separate.
- The 128 MiB payload requires 128 MiB of memory on the host and on the device; D2D needs a source and a destination buffer, so it requires 256 MiB on the device. Compare requires up to about 200 MiB on the host and 100 MiB on the device; H2H requires 256 MiB on the host. Cross-device D2D uses 128 MiB on each device and 256 MiB on the host for verification. Confirm that host memory and device CMM have enough free space; check device CMM with [axcl-smi](smi.md).
- Avoid running other heavy workloads on the device during the test; otherwise the bandwidth numbers are not comparable.
