# OCLP-Horizon

**OCLP-Horizon** is an experimental, independent community fork of [Dortania's OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher), dedicated to researching and building compatibility layers for **macOS 27 Golden Gate** on Intel-based Macs.

> **⚠️ Important Notice:** This is an **unofficial, experimental community fork** and is not affiliated with, endorsed by, or supported by Dortania. **Do not ask for help with OCLP-Horizon or macOS 27 on Intel in Dortania's Discord or GitHub.** Please open all bug reports, research notes, and questions in this repository's [Issues](../../issues) tab.

---

## 🔬 Project Scope & Technical Reality

Unlike macOS Sequoia (15) and macOS Tahoe (26), **macOS 27 Golden Gate is Apple Silicon-only** and removes native x86-64 kernel/driver support as well as most Intel userspace binaries.

Because there is no official Intel build of macOS 27, **OCLP-Horizon** is an active R&D effort exploring:
* **OS & Darwin 26/27 Kernel Detection:** Updating OCLP constants, SMBIOS spoofing, and installer parsing for macOS 27.x builds.
* **Hybrid / Backported Binaries & Kexts:** Investigating Rosetta 2 / macOS 26 Tahoe userspace and kernel extension transplantation alongside custom `dyld` shared cache rebuilding.
* **Legacy Hardware Enablement:** Adapting Metal/non-Metal GPU, Wi-Fi, and T2 security patches for Golden Gate's updated frameworks.

---

## 🎯 macOS Support Status

| macOS Version | Booting / EFI Status | Root Patching Status | Notes |
| :--- | :--- | :--- | :--- |
| **macOS Golden Gate 27.x** | 🧪 Experimental R&D | 🧪 Experimental R&D | Apple Silicon-only OS; requires hybrid x86-64 kernel/userspace workarounds |
| **macOS Tahoe 26.x** | ✅ Supported (Upstream) | ✅ Supported (Upstream) | Last macOS release with official Intel x86-64 builds |
| **macOS Sequoia 15.x** | ✅ Supported (Upstream) | ✅ Supported (Upstream) | Inherited from Dortania OCLP |

---

## 🚀 Building from Source

1. Install **Python 3.11+** from [python.org](https://python.org) (do not use Xcode's bundled Python).
2. Clone and install dependencies:
   ```bash
   git clone https://github.com/Loli-26/OCLP-Horizon.git
   cd OCLP-Horizon
   python3 -m venv venv
   source venv/bin/activate
   pip3 install -r requirements.txt
   ```
3. Run the GUI directly or compile the standalone `.app`:
   ```bash
   python3 OpenCore-Patcher-GUI.command
   # Or build standalone app:
   python3 Build-Project.command
   ```

---

## ⚠️ Disclaimer

This project is strictly for **research and testing purposes**. Modifying bootloaders, system volumes, and kernel/userspace binaries can render a Mac unbootable. Always back up your data with Time Machine and test on a separate APFS volume or external drive. Use at your own risk.

---

## 🙏 Credits & License

* **Upstream Project:** Built upon [OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher) by [Dortania](https://github.com/dortania), [khronokernel](https://github.com), [DhinakG](https://github.com), and contributors.
* **Bootloader & Kexts:** Powered by [Acidanthera's](https://github.com) OpenCorePkg, Lilu, WhateverGreen, and related kernel extensions.
* **License:** Licensed under the **BSD 3-Clause License** (see `LICENSE.txt` for details).
