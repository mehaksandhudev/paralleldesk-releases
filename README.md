<div align="center">

# ⚡ ParallelDesk — Multi-Box Windows Orchestrator

**A closed-source, native C# .NET 9 WPF desktop orchestrator for running isolated Loggy3 instances side-by-side with atomic zero-latency control, Virtual Desktop stealth, and cloud license management.**  
*Engineered with Sandboxie-Plus hardware isolation, single-frame `SendInput` multi-window clicking, safe recording shutdown, and instant WhatsApp & cloud payout reporting.*

[![Creator: Mehak Sandhu](https://img.shields.io/badge/Creator-Mehak%20Sandhu%20(@mehaksandhudev)-gold?style=for-the-badge&logo=github&logoColor=black)](https://github.com/mehaksandhudev)
[![Platform: Windows 10/11](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/mehaksandhudev/paralleldesk-releases/releases/latest)
[![Runtime: .NET 9 WPF](https://img.shields.io/badge/Runtime-.NET%209%20WPF-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](#️-tech-stack)
[![Isolation: Sandboxie-Plus](https://img.shields.io/badge/Isolation-Sandboxie--Plus-22c55e?style=for-the-badge&logo=shield&logoColor=white)](#️-core-architecture)
[![Latest Release](https://img.shields.io/badge/Release-v1.0.0-2563eb?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mehaksandhudev/paralleldesk-releases/releases/latest)
[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/mhksandhu)
[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-☕-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/mehaksandhudev)

</div>

---

## 📑 Table of Contents

- [📥 Download ParallelDesk (v1.0.0)](#-download-paralleldesk-v100)
- [🔑 How to Get a License Key](#-how-to-get-a-license-key)
- [⚡ Why ParallelDesk?](#-why-paralleldesk)
- [🏛️ Core Architecture](#️-core-architecture)
- [🎯 Key Features](#-key-features)
- [🚀 Quickstart & Setup](#-quickstart--setup)
- [🖥️ Tech Stack](#️-tech-stack)
- [📧 Contact & Support](#-contact--support)
- [☕ Support & Donations](#-support--donations)
- [📄 License & Distribution Notice](#-license--distribution-notice)

---

## 📥 Download ParallelDesk (v1.0.0)

> ⚠️ **Closed-Source Binary Distribution:** This repository hosts official compiled releases only. No C# source code is published here.

| Package | Description | Direct Link |
| :--- | :--- | :--- |
| **Windows Installer (Recommended)** | Full setup wizard (`ParallelDesk-Setup-v1.0.0.exe`) with Start Menu shortcuts & clean uninstaller | [**Download Installer (.exe)**](https://github.com/mehaksandhudev/paralleldesk-releases/releases/latest/download/ParallelDesk-Setup-v1.0.0.exe) |
| **Portable Executable** | Standalone single-file `ParallelDesk.exe` (also used by the built-in SHA-256 auto-updater) | [**Download Portable (.exe)**](https://github.com/mehaksandhudev/paralleldesk-releases/releases/latest/download/ParallelDesk.exe) |

---

## 🔑 How to Get a License Key

ParallelDesk requires an active **License Key** (bound to your Windows Machine ID and configured with your approved box limit).

To request a License Key or onboard your setup:
- **Email:** [mehaksandhudev@gmail.com](mailto:mehaksandhudev@gmail.com) *(Subject: `ParallelDesk License Request`)*
- **GitHub:** [@mehaksandhudev](https://github.com/mehaksandhudev)

Please include your **name** and **PC specs (RAM & CPU)** or **desired box limit** in your message.

---

## ⚡ Why ParallelDesk?

Managing multiple Loggy3 instances manually across sandboxes leads to overlapping windows, missed clicks, accidental foreground captures, and lost recording segments on shutdown. **ParallelDesk** replaces manual window juggling with a deterministic, hardware-aware control center:

- **Zero-Overlap Grid Tiling:** Automatically computes non-overlapping window geometry across your exact screen resolution so every `Start` / `Stop` button stays unobstructed.
- **Atomic Multi-Window `SendInput`:** Dispatches hardware-level mouse clicks across all logged-in boxes in milliseconds—preventing window z-order hijacking.
- **Desktop 2 Stealth Workflow:** Run all boxes on Windows Virtual Desktop 2 and jump back to Desktop 1 automatically after starting.
- **Graceful Recording Finalization:** Restores minimized tray windows, clicks `Stop` across all active instances, and waits for `loggy3-kernel.exe` to flush recordings before closing.

---

## 🏛️ Core Architecture

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                    ParallelDesk.exe (.NET 9 WPF + WPF-UI)               │
├──────────────────┬──────────────────┬──────────────────┬────────────────┤
│ HardwareScanner  │ SandboxieManager │  WindowManager   │ PayoutReporter │
│ RAM/CPU/Display  │ Box Create/Adopt │ Grid Tile Engine │ Restore & Tile │
│ Safe Box Advisor │ SbieCtrl Config  │ Atomic SendInput │ JPG + Clipboard│
└────────┬─────────┴────────┬─────────┴────────┬─────────┴───────┬────────┘
         │                  │                  │                 │
         ▼                  ▼                  ▼                 ▼
  ┌─────────────┐   ┌───────────────┐   ┌──────────────┐  ┌─────────────┐
  │  Supabase   │   │ Sandboxie-Plus│   │ Loggy3 Boxes │  │  WhatsApp   │
  │ License/API │   │  SbieDrv.sys  │   │  Desktop 2   │  │ & Admin UI  │
  └─────────────┘   └───────────────┘   └──────────────┘  └─────────────┘
```

---

## 🎯 Key Features

- **Smart Box Discovery & Login Detection:** Automatically adopts existing Sandboxie boxes and checks WebView2 `Local Storage\leveldb` state to distinguish `Logged In` vs `Not Logged In` boxes before clicking `Start All`.
- **Popup-Safe `Start All` Flow:** Launches and tiles logged-in windows first, lets you dismiss any Loggy3 startup dialogs (`Got it`), and only then fires atomic `SendInput` clicks.
- **1-Click `Stop All & Safe Shutdown`:** Restores tray-minimized boxes, tiles them, stops every active recording cleanly, and waits for disk flush.
- **Payout Report + WhatsApp Share:** Captures a clean tiled screenshot of all visible Loggy3 windows, lets you **Save & Copy for WhatsApp** (`Ctrl+V` straight into your group) or **Confirm & Upload** directly to the Admin Panel.
- **Built-In Self-Updater & Remote Announcements:** Verifies `SHA-256` hashes before swapping binaries and surfaces admin maintenance or broadcast announcements in-app.

---

## 🚀 Quickstart & Setup

1. **Download & Install:** Run [`ParallelDesk-Setup-v1.0.0.exe`](https://github.com/mehaksandhudev/paralleldesk-releases/releases/latest/download/ParallelDesk-Setup-v1.0.0.exe) on Windows 10/11 (64-bit).
2. **Activate License:** Enter the License Key issued to you via [mehaksandhudev@gmail.com](mailto:mehaksandhudev@gmail.com).
3. **Run Setup Advisor:** ParallelDesk automatically checks **Loggy3** and **Sandboxie-Plus** (`SbieDrv`), installs missing prerequisites if needed, and recommends safe box limits for your RAM/CPU.
4. **Launch & Record:** Switch to **Windows Virtual Desktop 2** (`Win + Ctrl + Right`), click **Launch All**, log into your boxes once, and click **Start All**.

---

## 🖥️ Tech Stack

- **Desktop Client:** C# / .NET 9 WPF + WPF-UI (`FluentWindow`)
- **Win32 Automation:** `SendInput` multi-point atomic dispatch, Virtual Desktop COM/hotkey switching, DPI-aware `GetWindowRect` tiling
- **Isolation Layer:** Sandboxie-Plus (`SbieCtrl.exe` / `Start.exe` / `SbieDrv`)
- **Cloud & Licensing:** Supabase Edge Functions + PostgreSQL + Private Storage

---

## 📧 Contact & Support

- **Developer:** Mehak Sandhu
- **Email:** [mehaksandhudev@gmail.com](mailto:mehaksandhudev@gmail.com)
- **GitHub:** [https://github.com/mehaksandhudev](https://github.com/mehaksandhudev)

---

## ☕ Support & Donations

If you find ParallelDesk useful or want to support ongoing development:

<a href="https://paypal.me/mhksandhu" target="_blank"><img src="https://img.shields.io/badge/Donate-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Donate with PayPal" /></a>
<a href="https://buymeacoffee.com/mehaksandhudev" target="_blank"><img src="https://img.shields.io/badge/Buy%20Me%20A%20Coffee-☕-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy Me A Coffee" /></a>

---

## 📄 License & Distribution Notice

**Proprietary Software — All Rights Reserved © 2026 Mehak Sandhu ([@mehaksandhudev](https://github.com/mehaksandhudev)).**  
Only compiled Windows release binaries are distributed through this repository. Redistribution, decompilation, or unauthorized key sharing is prohibited.
