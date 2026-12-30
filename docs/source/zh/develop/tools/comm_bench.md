# 通信测试

`axcl_comm_bench` 是运行在主控侧的 AXCL 通信基准测试与链路健康诊断工具，可自动识别主控上的物理加速卡、芯片数量以及同卡可达的 C2C 互联路径（支持单芯卡、单卡多芯及多卡混插环境），检查完整 PCIe 链路（Endpoint → Switch → Root Port）状态与 AER 误码增量，并评估 AXCL Runtime 层的数据面带宽、控制面时延与数据完整性。

工具基于 [axclInit](../c/system_api.md#axclInit)、[axclrtSetDevice](../c/device_api.md#axclrtSetDevice)、[axclrtMalloc](../c/memory_api.md#axclrtMalloc)、[axclrtMemcpy](../c/memory_api.md#axclrtMemcpy)、[axclrtMemcpyAsync](../c/memory_api.md#axclrtMemcpyAsync)、[axclrtMemcpy2d](../c/memory_api.md#axclrtMemcpy2d)、[axclrtMemcpyBatch](../c/memory_api.md#axclrtMemcpyBatch)、[axclrtEventElapsedTime](../c/event_api.md#axclrtEventElapsedTime) 与 [axclrtDeviceCanAccessPeer](../c/device_api.md#axclrtDeviceCanAccessPeer) 实现，测得的是应用可见的端到端性能及异步流 Device Event 设备侧耗时，而非驱动或 PCIe 裸链路带宽。

```{note}
- AXHELIX 跨设备拷贝**仅支持同卡芯片间 C2C 互联（`path=c2c`），不支持跨卡 / PCIe P2P**。工具会自动探测每张物理卡内的可达 C2C 路径，并对所有可达路径测试 Write（Push）、Read（Pull）与双向聚合带宽；单芯卡或通过 `-d` 指定单设备运行时，会自动跳过多芯并发与 C2C 测试，不会报 `FAIL`。
- `-d` 使用当前进程可见的逻辑设备编号（从 `0` 开始，受 `AXCL_VISIBLE_DEVICES` 影响）；`-c` 使用物理卡号（与 `axcl-smi` 输出中的 `Card` 一致）。
```

## 1. 命令与测试项

| 命令 | 说明 |
| --- | --- |
| *(默认 / 无子命令)* | 自动发现全部可见设备与同卡可达 C2C 拓扑，依次执行 `diagnosis`、`bandwidth` 与 `message`，并汇总输出同一份报告。 |
| `diagnosis` | 快速健康诊断：PCIe 链路与降级检查、设备基础拷贝、非对齐尺寸数据回环校验（`4099 B / 262151 B / 4194311 B` 逐字节比对）、同卡 C2C 4 KB 读写握手、控制面消息往返时延（`message`）及全链路 AER 误码增量检查。 |
| `bandwidth` | 数据面带宽测试：1D H2D/D2H（同步及 2-Stream 异步 / Device Event）、2D Strided DMA、64 段 Batch DMA、Host↔Device 双向全双工、片内 D2D、多芯片并发聚合，以及同卡可达 C2C（Write / Read / 双向）；支持通过 `--only` 指定子项。 |
| `message` | 控制面消息通道回环时延测试（`32 / 64 / 256 / 512 B`，各采样 500 次，输出 `Avg / P50 / P99 μs`）及回显内容校验。 |

数据块尺寸预设（`--mode`）与自定义尺寸（`--sizes`）：

| 模式 | 单设备 Host / 片内 / 2D / Batch / 全双工 | 同卡 C2C / 多芯并发 | 适用场景 |
| --- | --- | --- | --- |
| `quick` | `4 KB`, `4 MB`, `128 MB`（3 档） | 同左 3 档 | 上电、升级后的快速冒烟与链路体检 |
| `standard`（默认） | `1/16/64/128 KB`, `1/16/64/128 MB`（8 档） | 同左 8 档 | 常规版本验收与基线对比 |
| `shmoo` | 2 倍步进 `4 KB .. 256 MB`（单芯可用 CMM `< 640 MB` 时自动封顶 `128 MB`） | `4 KB .. 128 MB` | 带宽饱和拐点与 `pageable` 性能精细分析 |
| `--sizes <list>` | 用户自定义列表（如 `4K,256K,4M,128M`，单块上限 `1 GB`） | 同指定列表 | 定点复现与专项压测 |

## 2. 选项说明

支持 `--opt val` 与 `--opt=val` 两种写法：

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `-c, --card <card_id>` | 全部卡 | 仅测试指定物理卡及其卡内芯片与 C2C；与 `-d` 互斥（混用返回 `2`）。 |
| `-d, --device <dev_id>` | 全部可见设备 | 仅测试指定逻辑设备（自动跳过 C2C 与多芯并发）；与 `-c` 互斥（混用返回 `2`）。 |
| `--mode <mode>` | `standard` | 预设尺寸档位：`quick` / `standard` / `shmoo`；与 `--sizes` 互斥（混用返回 `2`）。 |
| `--sizes <list>` | - | 逗号分隔的自定义尺寸（支持 `B/K/KB/M/MB/G/GB`，单块上限 `1 GB`）；与 `--mode` 互斥。 |
| `--memory <type>` | 1D 同步与诊断回环 `both`，其余 `pinned` | Host 内存类型：`pinned`（由 [axclrtMallocHost](../c/memory_api.md#axclrtMallocHost) 分配的锁页内存）、`pageable`（4 KB 页对齐的普通可分页内存）或 `both`。其中异步流在默认及 `both` 模式下使用 `pinned`，仅在显式指定 `pageable` 时切为可分页内存。 |
| `--only <list>` | 全部项 | 仅在 `bandwidth` 子命令下有效，逗号组合：`h2d,d2h,2d,batch,bidir,intra,concurrent,c2c`。 |
| `-o, --out-dir <dir>` | `/tmp/axcl_comm_bench/<YYYYMMDD_HHMMSS>-<4hex>/` | 报告输出目录；使用默认路径时自动更新 `/tmp/axcl_comm_bench/latest` 软链接指向最新一次报告。 |
| `--config <json>` | 空 | 传给 [axclInit](../c/system_api.md#axclInit) 的 JSON 配置文件路径。 |
| `-h, --help` | - | 打印帮助信息并退出（位于命令行任意位置均生效，返回 `0`）。 |

## 3. 常用示例

```bash
# 全量自动探测并运行（单芯、多芯及多卡混插通用）
axcl_comm_bench
axcl_comm_bench --mode=quick

# 快速健康诊断（整机或指定物理卡 0）
axcl_comm_bench diagnosis
axcl_comm_bench diagnosis -c 0

# 指定单卡或单设备运行
axcl_comm_bench -c 0 --mode=quick
axcl_comm_bench -d 0 --memory=pinned --mode=shmoo

# 仅测试同卡 C2C 与多芯并发聚合带宽
axcl_comm_bench bandwidth --only=c2c,concurrent --mode=quick

# 自定义数据块尺寸并指定输出目录
axcl_comm_bench bandwidth --sizes=4K,256K,4M,64M -o ./bench_out
```

## 4. 报告文件与指标说明

每次运行在输出目录中生成 3 个报告文件：

| 文件 | 说明 |
| --- | --- |
| `report.log` | 控制台完整文本日志，包含 PCIe 链路拓扑审计、卡/C2C 拓扑、各档带宽/时延/P50/P99/CV%/效率及全链路 AER 误码增量。 |
| `report.json` | 结构化 JSON 报告（`schema_version: 2`，含 `scope`、`cards`、`devices`、`pcie_aer_nodes`、`rows` 等字段），便于脚本与 CI 自动化解析。 |
| `report.html` | 离线交互式 HTML 报告（无需联网即可在浏览器中直接打开），支持深色/浅色主题及 `GB/s` 与 `MB/s` 切换，包含 4 个视图（拓扑与健康诊断、带宽曲线、同卡 C2C 矩阵、原始数据明细），并支持一键导出 CSV。 |

指标与校验口径：

- **单位约定**：数据块大小按二进制 `1024` 换算（`1 KB = 1024 B`，`1 MB = 1024² B`）；带宽统一按国际十进制 **`1 GB/s = 1000 MB/s = 10⁹ B/s`** 计算。
- **时延统计**：对 `≤ 4 KB` 的同步传输及 `32..512 B` 控制面 `message` 回环（各 500 次）执行逐次采样，输出 `Avg / P50 / P99 (μs)`；大于 `4 KB` 的数据块记录批量平均单次耗时 `Time/Op (μs)`。
- **数据完整性校验**：主要数据面带宽测试（1D 同步与异步、2D 含行间 padding、Batch 含段间 gap、双向全双工、同卡 C2C）均在**计时窗口之外**对完整有效负载及间隙进行逐字节比对，既不影响测速结果，也能在发生静默数据损坏或越界写时立即判为 `FAIL`。
- **同卡 C2C 矩阵状态**：矩阵单元格明确区分正常带宽数值、`N/A`（确认硬件不可达）、`SKIP`（硬件/固件不支持）与 `FAIL`（探测或传输失败）。
- **PCIe AER 增量审计**：测试前后对链路沿线去重后的所有 PCIe 节点（Endpoint / Switch / Root Port）采样 AER 计数并计算本轮增量；若测试期间发生部分或全部节点后采样失败，工具不会误报为 `0`，而会在日志、JSON（`post_failed` / `aer_post_failed`）及 HTML 报告中以告警状态标明增量不可用。

## 5. 状态、退出码与注意事项

- **用例状态**：`PASS`（通过）、`FAIL`（失败，`note` 字段记录失败阶段与错误码）、`SKIP_UNSUPPORTED`（当前硬件或固件不支持，不等价于 `0 MB/s`）。
- **进程退出码**：`0` 表示无 `FAIL`；`1` 表示初始化、运行或用例存在 `FAIL`；`2` 表示命令行参数无效（例如 `-c` 与 `-d` 同时指定、`--mode` 与 `--sizes` 冲突，或在非 `bandwidth` 子命令下使用 `--only`）。
- **内核日志与内存余量**：工具具备写权限时会在运行期间临时调低 `/proc/sys/kernel/printk` 以减少内核日志刷屏，并在正常退出或收到 `SIGINT`/`SIGTERM` 时自动恢复（无权限时自动跳过，不影响测试）。运行大块测试前建议先用 [axcl-smi](smi.md) 确认各芯片的可用 CMM 内存余量。
