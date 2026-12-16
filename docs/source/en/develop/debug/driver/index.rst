Driver
======

AXCL host kernel drivers expose runtime status and configuration interfaces under ``/proc/ax_proc/`` for troubleshooting device enumeration, physical links, communication pipes, DMA transfers, Runtime sessions, and IPC shared-memory issues.

Ensure that the corresponding kernel modules are loaded before using these nodes. If ``/proc/ax_proc/`` or a target node is missing, check ``lsmod`` for loaded AXCL drivers and inspect ``dmesg`` for driver initialization messages.

.. toctree::
    :maxdepth: 1

    comm
    rt
    pcie

Driver Debugging Interfaces
---------------------------

.. list-table::
    :header-rows: 1
    :widths: 14 28 16 42

    * - Driver
      - Proc Nodes
      - Permissions
      - Primary Use
    * - :doc:`COMM <comm>`
      - ``/proc/ax_proc/comm/info``
      - ``0444``
      - Inspect communication devices, handshake status, pipe queues and traffic statistics, DMA tasks, and DMA memory blocks.
    * - :doc:`RT <rt>`
      - ``/proc/ax_proc/rt/info``, ``/proc/ax_proc/rt/ipc_info``
      - ``0444`` / ``0400``
      - Inspect host-side Runtime process sessions, pipe groups, and global IPC shared-memory export records.
    * - :doc:`PCIe <pcie>`
      - ``/proc/ax_proc/pcie/host/*``
      - ``0444`` / ``0440`` / ``0640`` / ``0644``
      - Inspect host-side PCIe topology, device lifecycle, handshake, interrupts, address mappings, message rings, and HDMA queues/statistics, and configure log levels, heartbeat timeout, and crash dumps (sysdump).

Cross-Driver Troubleshooting Workflow
-------------------------------------

Choose a troubleshooting direction based on the symptom:

- **Application call failures (top-down):** Start with :doc:`RT <rt>` to find the device identifier, pipe groups, and port numbers for the target application PID (and inspect ``rt/ipc_info`` for shared-memory import failures). Next, inspect the matching device and pipes in :doc:`COMM <comm>` for pipe state, receive backlog, traffic rates, DMA tasks, and DMA memory blocks. If messages stall or DMA requests remain stuck, continue to :doc:`PCIe <pcie>` to inspect message ring pointers, interrupts, and HDMA queues and error counters.
- **Missing devices or initialization failures (bottom-up):** Start with :doc:`PCIe <pcie>` to verify ``lspci`` hardware enumeration, ``state=ready``, ``link=up``, and handshake status. Once the physical link and handshake are healthy, verify device online status and the handshake pipe in :doc:`COMM <comm>`, and finally check application sessions in :doc:`RT <rt>`.

Collecting Diagnostic Information
---------------------------------

When an issue occurs, run the following commands on the host to save driver proc snapshots and kernel logs into a dedicated directory. When investigating resource leaks or stalled tasks, capture once before and once after the operation for comparison.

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

    - Each proc node reflects its state at the moment it is read rather than an atomic system-wide snapshot. Account for application activity and capture timestamps when correlating outputs.
    - Read-only nodes do not reset statistics counters. Reading proc nodes consumes CPU time and temporary memory and may contend with driver locks on active I/O paths; collect on demand and avoid high-frequency polling.
    - ``hdma/regs`` reads hardware registers directly, is a slow node, and requires root permissions, so it is omitted from the routine script above. Read it manually only when investigating low-level DMA hardware issues.
    - Before sharing diagnostic captures externally, check whether sharing keys, device addresses, hostnames, or process information need to be redacted.
