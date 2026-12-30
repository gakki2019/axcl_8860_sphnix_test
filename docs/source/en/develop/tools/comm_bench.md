# Communication Benchmark

`axcl_comm_bench` is the host-side AXCL communication benchmark and link health diagnosis tool. It automatically discovers physical cards, chips, and reachable same-card C2C links (supporting single-chip, single-card multi-chip, and mixed multi-card hosts), audits the full PCIe path (Endpoint -> Switch -> Root Port) and AER error deltas, and measures AXCL runtime data-plane bandwidth, control-plane latency, and data integrity.

The tool is built on [axclInit](../c/system_api.md#axclInit), [axclrtSetDevice](../c/device_api.md#axclrtSetDevice), [axclrtMalloc](../c/memory_api.md#axclrtMalloc), [axclrtMemcpy](../c/memory_api.md#axclrtMemcpy), [axclrtMemcpyAsync](../c/memory_api.md#axclrtMemcpyAsync), [axclrtMemcpy2d](../c/memory_api.md#axclrtMemcpy2d), [axclrtMemcpyBatch](../c/memory_api.md#axclrtMemcpyBatch), [axclrtEventElapsedTime](../c/event_api.md#axclrtEventElapsedTime), and [axclrtDeviceCanAccessPeer](../c/device_api.md#axclrtDeviceCanAccessPeer). Reported numbers reflect application-visible end-to-end performance and asynchronous stream Device Event timings rather than raw driver or PCIe physical-layer throughput.

```{note}
- AXHELIX inter-device copy supports **same-card C2C only (`path=c2c`)**; cross-card / PCIe P2P is not supported. Reachable C2C paths are probed automatically on each card and tested across Write (Push), Read (Pull), and Bidirectional modes. Single-chip cards and single-device `-d` runs skip multi-device concurrent and C2C tests without reporting `FAIL`.
- `-d` takes a 0-based visible logical device index (affected by `AXCL_VISIBLE_DEVICES`); `-c` takes a physical card ID matching the `Card` column of `axcl-smi`.
```

## 1. Commands & Schedules

| Command | Description |
| --- | --- |
| *(default / no subcommand)* | Auto-detects all visible devices and reachable same-card C2C topology, then runs `diagnosis`, `bandwidth`, and `message` into a single combined report. |
| `diagnosis` | Fast health check: PCIe link and downgrade audit, basic device copies, unaligned loopback integrity verification (`4099 B / 262151 B / 4194311 B` byte-for-byte check), 4 KB same-card C2C Write/Read handshake, control-plane message RTT (`message`), and full-path AER delta audit. |
| `bandwidth` | Data-plane benchmark suite: 1D H2D/D2H (synchronous and 2-stream asynchronous with Device Event timing), 2D strided DMA, 64-segment Batch DMA, Host<->Device full-duplex, intra-device D2D, multi-device concurrent aggregate, and same-card reachable C2C (Write / Read / Bidir). Use `--only` to select a subset. |
| `message` | Control-plane message loopback RTT (`32 / 64 / 256 / 512 B`, 500 samples per size with `Avg / P50 / P99 μs`) and echo verification. |

Payload presets (`--mode`) and custom sizes (`--sizes`):

| Mode | Per-Device Host / Intra / 2D / Batch / Bidir | Same-Card C2C / Concurrent | Typical Use Case |
| --- | --- | --- | --- |
| `quick` | `4 KB`, `4 MB`, `128 MB` (3 sizes) | Same 3 sizes | Fast bring-up or post-upgrade smoke check |
| `standard` (default) | `1/16/64/128 KB`, `1/16/64/128 MB` (8 sizes) | Same 8 sizes | Regular release acceptance and baseline comparison |
| `shmoo` | 2x steps `4 KB .. 256 MB` (capped at `128 MB` if free CMM `< 640 MB`) | `4 KB .. 128 MB` | Saturation knee-point and `pageable` performance profiling |
| `--sizes <list>` | Custom comma-separated list (e.g. `4K,256K,4M,128M`, max `1 GB` each) | Same list | Targeted reproduction and stress testing |

## 2. Options

Both `--opt val` and `--opt=val` forms are supported:

| Option | Default | Description |
| --- | --- | --- |
| `-c, --card <card_id>` | all cards | Test only the specified physical card and its chips/C2C; mutually exclusive with `-d` (exit `2`). |
| `-d, --device <dev_id>` | all visible devices | Test only the specified logical device (skips C2C and concurrent tests); mutually exclusive with `-c` (exit `2`). |
| `--mode <mode>` | `standard` | Preset payload schedule: `quick`, `standard`, or `shmoo`. Mutually exclusive with `--sizes` (exit `2`). |
| `--sizes <list>` | - | Comma-separated custom payload list (`B/K/KB/M/MB/G/GB`, max `1 GB` per entry). Mutually exclusive with `--mode`. |
| `--memory <type>` | `both` for 1D sync & diag loopback; `pinned` for others | Host memory allocation type: `pinned` ([axclrtMallocHost](../c/memory_api.md#axclrtMallocHost)), `pageable` (4 KB page-aligned pageable memory), or `both`. Asynchronous streams use `pinned` by default and under `both`, switching to pageable only when `pageable` is explicitly specified. |
| `--only <list>` | all items | Valid only with `bandwidth`: comma-separated subset of `h2d,d2h,2d,batch,bidir,intra,concurrent,c2c`. |
| `-o, --out-dir <dir>` | `/tmp/axcl_comm_bench/<YYYYMMDD_HHMMSS>-<4hex>/` | Report output directory; using the default path automatically updates `/tmp/axcl_comm_bench/latest`. |
| `--config <json>` | empty | Path to the JSON config file passed to [axclInit](../c/system_api.md#axclInit). |
| `-h, --help` | - | Print help text and exit `0` (effective at any argument position). |

## 3. Common Examples

```bash
# Auto-detect full topology and run the full suite (single-chip, multi-chip, mixed multi-card)
axcl_comm_bench
axcl_comm_bench --mode=quick

# Run fast health diagnosis (all cards or physical card 0)
axcl_comm_bench diagnosis
axcl_comm_bench diagnosis -c 0

# Scope to a single physical card or logical device
axcl_comm_bench -c 0 --mode=quick
axcl_comm_bench -d 0 --memory=pinned --mode=shmoo

# Run same-card C2C and multi-device concurrent bandwidth only
axcl_comm_bench bandwidth --only=c2c,concurrent --mode=quick

# Run with custom payload sizes and output directory
axcl_comm_bench bandwidth --sizes=4K,256K,4M,64M -o ./bench_out
```

## 4. Report Files & Metric Conventions

Each run generates 3 report files in the output directory:

| File | Description |
| --- | --- |
| `report.log` | Full console output, including PCIe link audit, card/C2C topology, bandwidth/latency/P50/P99/CV%/efficiency tables, and full-path AER deltas. |
| `report.json` | Structured JSON report (`schema_version: 2`, containing `scope`, `cards`, `devices`, `pcie_aer_nodes`, and `rows`) for scripting and CI integration. |
| `report.html` | Offline interactive HTML report (opens directly in any browser without internet access), with dark/light theme toggle, `GB/s` and `MB/s` switch, 4 views (Topology & Diagnosis, Bandwidth Curves, Same-Card C2C Matrix, Raw Details), and built-in CSV export. |

Metric and verification conventions:

- **Units**: Payload sizes use binary multiples (`1 KB = 1024 B`, `1 MB = 1024² B`). Bandwidth uses decimal SI units: **`1 GB/s = 1000 MB/s = 10⁹ B/s`**.
- **Latency Methodology**: Synchronous transfers `<= 4 KB` and control-plane `message` loopbacks (`32..512 B`, 500 samples each) measure per-operation latency (`Avg / P50 / P99 μs`). Larger payloads (`> 4 KB`) report average `Time/Op (μs)`.
- **Data Integrity Verification**: Data-plane bandwidth tests (1D sync/async, 2D including inter-row padding, Batch including inter-segment gaps, full-duplex, and same-card C2C) perform full byte-for-byte verification **outside the timed window**, ensuring zero impact on measured throughput while immediately failing on silent corruption or out-of-bounds writes.
- **Same-Card C2C Matrix States**: Matrix cells distinguish measured bandwidth from `N/A` (confirmed unreachable), `SKIP` (hardware/firmware unsupported), and `FAIL` (probe or transfer failure).
- **PCIe AER Error Audit**: Deduplicated AER counters across all PCIe nodes along the path (Endpoint / Switch / Root Port) are sampled before and after execution. If any node fails post-sampling (partially or completely), deltas are marked unavailable with warnings in the log, JSON (`post_failed` / `aer_post_failed`), and HTML report rather than silently reported as `0`.

## 5. Status, Exit Codes & Notes

- **Row status**: `PASS`, `FAIL` (stage and error code recorded in `note`), `SKIP_UNSUPPORTED` (unsupported by current hardware/firmware; not equivalent to `0 MB/s`).
- **Exit codes**: `0` if no `FAIL`; `1` if initialization, runtime, or any test case reports `FAIL`; `2` for invalid CLI arguments (such as combining `-c` with `-d`, `--mode` with `--sizes`, or using `--only` outside `bandwidth`).
- **Kernel logs & CMM headroom**: When write permission is available, `/proc/sys/kernel/printk` is temporarily quieted during the run to keep console output readable and restored on exit or `SIGINT`/`SIGTERM` (skipped automatically without permission). Check device CMM free memory with [axcl-smi](smi.md) before running large payload sweeps.
