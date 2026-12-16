驱动
====

主控端 AXCL 内核驱动在 ``/proc/ax_proc/`` 下提供运行时状态查看与配置接口，可用于排查设备枚举、物理链路、通信管道、DMA 传输、Runtime 会话以及 IPC 共享内存问题。

使用前请确认对应内核模块已加载。若 ``/proc/ax_proc/`` 或目标子节点不存在，请检查 ``lsmod`` 中相关驱动是否已正常加载，并查看 ``dmesg`` 中的驱动初始化日志。

.. toctree::
    :maxdepth: 1

    comm
    rt
    pcie

驱动调试接口概览
----------------

.. list-table::
    :header-rows: 1
    :widths: 14 28 16 42

    * - 驱动
      - proc 节点
      - 权限
      - 主要用途
    * - :doc:`COMM <comm>`
      - ``/proc/ax_proc/comm/info``
      - ``0444``
      - 查看通信设备表、握手状态、管道队列与收发统计、DMA 任务及 DMA 内存块。
    * - :doc:`RT <rt>`
      - ``/proc/ax_proc/rt/info``、``/proc/ax_proc/rt/ipc_info``
      - ``0444`` / ``0400``
      - 查看主控侧 Runtime 进程会话、管道组分配及全局 IPC 共享内存导出记录。
    * - :doc:`PCIe <pcie>`
      - ``/proc/ax_proc/pcie/host/*``
      - ``0444`` / ``0440`` / ``0640`` / ``0644``
      - 分层查看主控侧 PCIe 拓扑、设备生命周期、握手、中断、地址映射、消息环、HDMA 队列与统计，并支持配置日志级别、心跳超时与异常转储（sysdump）。

跨驱动联合排查路径
------------------

根据故障现象选择排查方向：

- **业务调用异常（自上而下）**：先在 :doc:`RT <rt>` 中按应用 PID 找到设备标识、管道组和端口号（共享内存导入失败时同步核对 ``rt/ipc_info``）；再到 :doc:`COMM <comm>` 中定位对应设备和管道，核查状态、接收队列、收发速率、DMA 任务与 DMA 内存；若消息无响应或 DMA 持续卡滞，再下钻到 :doc:`PCIe <pcie>` 检查消息环读写指针、中断及 HDMA 队列和错误统计。
- **设备不可见或初始化失败（自底向上）**：先在 :doc:`PCIe <pcie>` 中确认 ``lspci`` 硬件枚举、设备 ``state=ready``、链路 ``link=up`` 与握手状态；链路正常后再查看 :doc:`COMM <comm>` 中的设备在线状态与握手管道，最后回到 :doc:`RT <rt>` 核对应用会话。

诊断信息采集
------------

出现问题时，可在主控端执行以下命令将各驱动 proc 快照与内核日志保存到独立目录。排查资源泄漏或任务卡滞时，建议在操作前后各采集一次以便对比。

.. code-block:: bash

    if capture_dir=$(mktemp -d ./axcl-debug.XXXXXXXX); then
        date -Iseconds > "$capture_dir/time.txt"
        uname -a > "$capture_dir/kernel.txt"
        lspci -nn -d 1f4b:8860 > "$capture_dir/lspci.txt" 2>&1 || true
        cat /proc/ax_proc/rt/info > "$capture_dir/rt-info.txt" 2>&1 || true
        sudo cat /proc/ax_proc/rt/ipc_info > "$capture_dir/rt-ipc-info.txt" 2>&1 || true
        cat /proc/ax_proc/comm/info > "$capture_dir/comm-info.txt" 2>&1 || true
        {
            for f in version summary cards; do
                echo "===== $f ====="
                cat "/proc/ax_proc/pcie/host/$f" 2>&1 || true
            done
            for card in /proc/ax_proc/pcie/host/card*; do
                [ -d "$card" ] || continue
                for sub in summary topology devices; do
                    [ -r "$card/$sub" ] || continue
                    echo "===== ${card#/proc/ax_proc/pcie/host/}/$sub ====="
                    cat "$card/$sub" 2>&1 || true
                done
            done
            for dev in /proc/ax_proc/pcie/host/card*/dev*; do
                [ -d "$dev" ] || continue
                for sub in status lifecycle backend handshake keepalive irq bar atu mcap \
                           msg/status msg/rings msg/ports msg/stats \
                           hdma/status hdma/channels hdma/queues hdma/tasks hdma/stats hdma/windows; do
                    [ -r "$dev/$sub" ] || continue
                    echo "===== ${dev#/proc/ax_proc/pcie/host/}/$sub ====="
                    cat "$dev/$sub" 2>&1 || true
                done
            done
        } > "$capture_dir/pcie-info.txt"
        sudo dmesg > "$capture_dir/dmesg.txt" 2>&1 || true
        printf 'Capture directory: %s\n' "$capture_dir"
    fi

.. note::

    - 各 proc 节点反映的是各自读取时刻的即时状态，并非同一时刻的原子快照；对比不同节点数据时请结合业务操作和采集时间。
    - 只读节点不会清零统计计数。读取操作会占用少量 CPU 与临时内存，并可能与业务路径竞争驱动锁，建议按需采集，避免高频轮询。
    - ``hdma/regs`` 直接读取硬件寄存器，属于慢节点且需 root 权限，上述常规脚本未自动采集；仅在怀疑底层 DMA 硬件异常时手动读取。
    - 对外提供采集结果前，请检查是否需要对共享标识、设备地址、主机名或进程信息进行脱敏。
