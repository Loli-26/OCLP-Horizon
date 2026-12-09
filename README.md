# OCLP-Horizon

**OCLP-Horizon** is an independent community fork of [Dortania's OpenCore Legacy Patcher](https://github.com), focused on extending support to newer macOS releases on legacy Intel Macs.

> **⚠️ Important Notice:** This is an **unofficial community fork** and is not affiliated with, endorsed by, or supported by Dortania. **Do not ask for help with OCLP-Horizon in Dortania's Discord or GitHub.** Please open all bug reports and questions in this repository's [Issues](../../issues) tab.

---

## 🎯 Fork Goals & macOS Support Status

| macOS Version | Booting / EFI Status | Root Patching Status | Notes |
| :--- | :--- | :--- | :--- |
| **macOS [Target Version, e.g., Tahoe 26.x]** | 🚧 In Progress | 🚧 In Progress | Testing kernel & KDK patches |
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
3. Run the GUI directly or compile the `.app`:
   ```bash
   python3 OpenCore-Patcher-GUI.command
   # Or build standalone app:
   python3 Build-Project.command
   ```

---

## ⚠️ Disclaimer

This software modifies system files and bootloaders. Always back up your Mac with Time Machine and test on a secondary volume before installing on a daily-driver machine. Use at your own risk.

---

## 🙏 Credits & License

* **Upstream Project:** Built upon [OpenCore Legacy Patcher](https://github.com) by [Dortania](https://github.com), [khronokernel](https://github.com), [DhinakG](https://github.com), and contributors.
* **Bootloader & Kexts:** Powered by [Acidanthera's](https://github.com) OpenCorePkg, Lilu, WhateverGreen, and related kernel extensions.
* **License:** Licensed under the **BSD 3-Clause License** (see `LICENSE.txt` for details).
