# Resource Monitor

**Expose. Explore. Explain.**

Resource Monitor is a read-only live CPU, memory, disk and network monitor with Linux-native detail views, optional helper-backed visibility, a configurable Overview and a parallel TUI.

Current release: **1.0.7**

Repository: <https://github.com/linspectacles/linux-resmon>

<p align="center">
  <a href="https://github.com/linspectacles/linspectacles/blob/main/screenshots/applets/linux-resmon.png">
    <img
      src="https://raw.githubusercontent.com/linspectacles/linspectacles/main/screenshots/applets/linux-resmon.png"
      alt="Resource Monitor screenshot"
      width="900"
    >
  </a>
</p>

## Overview

Resource Monitor answers a focused question: **what resources are active right now, which processes/services/sockets are involved, and what does Linux report between refresh samples?**

Resource Monitor is inspired in part by the **Windows Resource Monitor (`resmon.exe`)**, especially its clear CPU / Memory / Disk / Network organisation. It is not intended as a clone: LinSpectacles keeps the implementation Linux-native, using Linux data sources and terminology rather than translating Linux behaviour into Windows concepts.

Its design was also informed by several **Microsoft Sysinternals** utilities: **Process Explorer** for process/service context, **Handle / ListDLLs** for associated handles and mapped modules, **TCPView** for socket-oriented network inspection, and **RAMMap / VMMap** for deeper memory views. Those ideas are adapted to Linux-native interfaces and semantics rather than reproduced one-for-one.

The applet reports information available from its documented Linux sources. Data that is unavailable, restricted, or not reported by those sources remains explicitly unavailable rather than being inferred.

## Highlights

- Movable/persisted resource tabs for **CPU, Memory, Disk and Network** plus a configurable Overview.
- CPU views for processes, systemd services, associated file handles and mapped modules/files.
- Memory views for process inventory, lazy selected-process `smaps_rollup` / `smaps` detail, and Linux-native physical-memory / VM activity information.
- Disk views based on process I/O, per-device counters, mounted usage and sysfs in-flight I/O where reported.
- Network views for process-owned sockets, per-interface activity, TCP connections, UDP endpoints and listening/bound ports.
- Whole-service CPU deltas use reported systemd cgroups where available, with MainPID process information as a fallback.
- Optional helper adds narrow read-only visibility for process descriptors/maps, selected-process memory maps and system socket data; the GUI/TUI itself is never elevated.
- A parallel TUI uses the same broad resource model without the GUI Overview page.

## Data sources and acquisition

- `psutil` for process, disk and network counters/inventories used by the applet.
- `/proc/<pid>/fd`, `/proc/<pid>/smaps_rollup`, `/proc/<pid>/smaps`, `/proc/meminfo` and `/proc/vmstat`.
- `systemctl` plus `/sys/fs/cgroup/<ControlGroup>/cpu.stat` for the services view.
- `/sys/class/block/<device>/stat` where current in-flight I/O is exposed.
- Optional helper data from `/proc/net/{tcp,tcp6,udp,udp6}` and fixed per-process procfs operations.

Optional privileged helper queries are limited to their documented procfs operations and do not replace unrelated resource acquisition paths.

## Interface

Resource Monitor uses five main tabs: **Overview, CPU, Memory, Disk and Network**. A contextual **View** dropdown switches between the available views within each resource tab.

The Overview presents four configurable resource cards in **Quadrants** or **Stripes** arrangements. The main tabs and Overview cards can be repositioned while **Lock Layout** is disabled.

CPU and memory process views provide contextual inspection tables for the selected process. Individual tables provide filtering where applicable, and splitters allow the inspection areas to be resized.

**Options** provides **Appearance**, **Helper**, **Sources**, and **About**.

## Read-only and scope boundaries

Rate values are interval measurements derived from successive counters. Privileged network visibility is additive rather than a replacement for ordinary-visible sockets. Memory classes are Linux-native counters and are not presented as a partition that must sum to total RAM. Resource Monitor does not write to the inspected procfs/sysfs/systemd interfaces.

## Useful keyboard shortcuts

| Command | Shortcut |
| --- | --- |
| Options | `Ctrl+/` |
| Toggle Overview Quadrants / Stripes while unlocked | `Ctrl+L` |
| Toggle Lock Layout | `Ctrl+Shift+L` |
| Next main tab | `Ctrl+Tab` |
| Previous main tab | `Ctrl+Shift+Tab` |

## Running from source

The supplied source is directly runnable on Linux. The Python-side requirements are:

- Python 3.
- PyQt6 for the graphical interface.
- `psutil` for the live resource collectors.

Create a local virtual environment if you do not already have the required Python packages in the environment you want to use:

From the parent directory of the extracted source folder, named `linspectacles_linux_resmon`:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install PyQt6 psutil
python3 linspectacles_linux_resmon/standalone.py
```

## LinSpectacles Hub

This applet can run independently, but it can also be installed and used inside **[LinSpectacles Hub](https://github.com/linspectacles/linspectacles-hub)**.

LinSpectacles Hub is the optional workbench for the LinSpectacles applet family. It provides shared applet discovery, navigation and management while each inspector remains independently runnable.

To install a portable or user applet through the Hub, open **Configuration... → Applets** and add the applet ZIP. Once discovered, the applet can be enabled and opened from the Hub navigation.

System-installed applets are discovered by the Hub from its system applet store and remain managed by the system package manager.

## Source layout and LinSpectacles integration

The applet source is contained in:

```text
linspectacles_linux_resmon/
├── __init__.py
├── applet.json
├── LICENSE
├── README.md
├── standalone.py
├── standalone_tui.py
└── linux_resmon/
    ├── __init__.py
    ├── _support.py
    ├── _tui_support.py
    ├── applet.py
    ├── CHANGELOG.md
    ├── icon.png
    ├── privilege.py
    ├── PRIVILEGED.md
    ├── README.md
    ├── tui_applet.py
    └── privileged/
        ├── install-helper.sh
        └── linspectacles-linux-resmon-helper
```

`applet.json` defines the applet's LinSpectacles identity and integration metadata. `standalone.py` provides direct standalone launching, while the applet entrypoint allows the same inspector to run inside LinSpectacles Hub.

## Configuration

Resource Monitor retains the overview layout, item order and content, layout lock, splitter sizes and main-tab order. Table presentation settings are saved separately.

Persisted UI state does not grant the applet permission to modify the inspected Linux subsystem.

## License

GNU General Public License v3.0 or later. See [`LICENSE`](LICENSE).

## Links

- LinSpectacles organisation: <https://github.com/linspectacles/>
- LinSpectacles Hub: <https://github.com/linspectacles/linspectacles-hub>
- LinSpectacles Fedora COPR: <https://copr.fedorainfracloud.org/coprs/brunonlinespace/linspectacles/>
- Repository: <https://github.com/linspectacles/linux-resmon>
- Issues: <https://github.com/linspectacles/linux-resmon/issues>

<p align="center">
  <a href="https://github.com/linspectacles/linux-resmon">
    <img
      src="linux_resmon/icon.png"
      alt="Resource Monitor"
      width="256"
    >
  </a>
</p>
