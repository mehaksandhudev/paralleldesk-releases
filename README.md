<div align="center">

# ⚡ ParallelDesk — Multi-Box Windows Orchestrator

**A closed-source Windows desktop orchestrator for running multiple isolated Loggy3 instances side-by-side with zero-latency synchronized control, Virtual Desktop stealth, and cloud license management.**  
*Engineered with kernel-level container isolation, 1-click Start button calibration, a collapsible Desktop 1 status & Kill All HUD, and instant WhatsApp & cloud payout reporting.*

[![Creator: Mehak Sandhu](https://img.shields.io/badge/Creator-Mehak%20Sandhu%20(@mehaksandhudev)-gold?style=for-the-badge&logo=github&logoColor=black)](https://github.com/mehaksandhudev)
[![Platform: Windows 10/11](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/mehaksandhudev/paralleldesk-releases/releases/latest)
[![Isolation: Kernel Containers](https://img.shields.io/badge/Isolation-Kernel%20Containers-22c55e?style=for-the-badge&logo=shield&logoColor=white)](#-key-features)
[![Latest Release](https://img.shields.io/badge/Release-v1.0.2-2563eb?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mehaksandhudev/paralleldesk-releases/releases/latest)
[![Request License](https://img.shields.io/badge/License-Onboarding%20Form-10b981?style=for-the-badge&logo=googleforms&logoColor=white)](https://forms.gle/JYwe4YeMU4ZfSffx9)
[![WhatsApp Group](https://img.shields.io/badge/WhatsApp-Community%20Group-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://chat.whatsapp.com/IJItXoUjqYfFxJ8qKV5n02)
[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/mhksandhu)
[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-☕-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/mehaksandhudev)

</div>

---

## 📑 Table of Contents

- [📥 Download ParallelDesk (v1.0.2)](#-download-paralleldesk-v102)
- [🔑 How to Get a License Key](#-how-to-get-a-license-key)
- [⚡ Why ParallelDesk?](#-why-paralleldesk)
- [🏛️ How ParallelDesk Works (Visual Diagrams)](#️-how-paralleldesk-works-visual-diagrams)
- [🎯 Key Features](#-key-features)
- [🚀 Quickstart & Setup](#-quickstart--setup)
- [❓ Frequently Asked Questions & Rules](#-frequently-asked-questions--rules)
- [📧 Contact & Support](#-contact--support)
- [☕ Support & Donations](#-support--donations)
- [📄 License & Distribution Notice](#-license--distribution-notice)

---

## 📥 Download ParallelDesk (v1.0.2)

> ⚠️ **Closed-Source Binary Distribution:** This repository hosts official compiled releases only. No source code or internal architecture is published here.

| Package | Description | Direct Link |
| :--- | :--- | :--- |
| **Windows Installer (Recommended)** | Full setup wizard (`ParallelDesk-Setup-v1.0.2.exe`) with Start Menu shortcuts & clean uninstaller | [**Download Installer (.exe)**](https://github.com/mehaksandhudev/paralleldesk-releases/releases/latest/download/ParallelDesk-Setup-v1.0.2.exe) |
| **Portable Executable** | Standalone `ParallelDesk.exe` (also used by the built-in verified auto-updater) | [**Download Portable (.exe)**](https://github.com/mehaksandhudev/paralleldesk-releases/releases/latest/download/ParallelDesk.exe) |

---

## 🔑 How to Get a License Key

ParallelDesk requires an active **License Key** (bound to your Windows PC and configured with your approved box limit).

To request a License Key, join our onboarding Zoom walkthrough, or get support:
1. **Onboarding & License Form:** [Fill out the Registration Form](https://forms.gle/JYwe4YeMU4ZfSffx9)
2. **Official WhatsApp Group:** [Join the ParallelDesk WhatsApp Group](https://chat.whatsapp.com/IJItXoUjqYfFxJ8qKV5n02) *(setup help, updates & Zoom links)*
3. **Email:** [mehaksandhudev@gmail.com](mailto:mehaksandhudev@gmail.com) *(Subject: `ParallelDesk License Request`)*
4. **GitHub:** [@mehaksandhudev](https://github.com/mehaksandhudev)

Please include your **name** and **PC specs (RAM & CPU)** or **desired box limit** when requesting a key.

---

## ⚡ Why ParallelDesk?

| Challenge (Manual Setup) | Solution (With ParallelDesk) |
| :--- | :--- |
| Windows overlap & block `Start` / `Stop` buttons | **Zero-Overlap Grid Tiling** calculates exact non-overlapping coordinates for your screen |
| Clicking boxes one by one causes timing drift & missed starts | **Instant Multi-Box Sync** triggers all logged-in boxes together cleanly |
| Unlogged boxes get clicked by mistake | **Smart Login Detection** skips `Not Logged In` boxes automatically |
| Windows stay on your main screen during work | **Desktop 2 Stealth Flow** runs boxes on Virtual Desktop 2 and returns you to Desktop 1 |
| Force-closing loses unsaved recording segments | **Safe Shutdown** restores tray windows, stops cleanly, and waits for finalization |
| Taking manual screenshots for payout verification | **1-Click Payout Capture** tiles all boxes, saves JPG, and copies to clipboard for WhatsApp |

---

## 🏛️ How ParallelDesk Works (Visual Diagrams)

### 1. Virtual Desktop 2 Stealth & Multi-Box Flow

```mermaid
flowchart LR
    A["Desktop 2: ParallelDesk"] --> B["Launch All Boxes"]
    B --> C["Auto-Tile Non-Overlapping Grid"]
    C --> D{"Startup Popups?"}
    D -- "Dismiss 'Got it'" --> E["Click Start All"]
    E --> F["Skip Not-Logged-In Boxes"]
    F --> G["Start All Logged-In Boxes Simultaneously"]
    G --> H["Auto-Switch to Desktop 1 (Your Workspace)"]
```

### 2. Zero-Overlap Screen Tiling Layout

Every box is sized and positioned dynamically for your display resolution so no `Start` / `Stop` control is ever hidden behind another window:

```text
┌─────────────────────────┬─────────────────────────┬─────────────────────────┐
│  Box 1 (Logged In)      │  Box 2 (Logged In)      │  Box 3 (Logged In)      │
│                         │                         │                         │
│  [▶ Start / ■ Stop]     │  [▶ Start / ■ Stop]     │  [▶ Start / ■ Stop]     │
├─────────────────────────┼─────────────────────────┼─────────────────────────┤
│  Box 4 (Logged In)      │  Box 5 (Logged In)      │  Box 6 (Not Logged In)  │
│                         │                         │  (Skipped on Start All) │
│  [▶ Start / ■ Stop]     │  [▶ Start / ■ Stop]     │  [▶ Start / ■ Stop]     │
└─────────────────────────┴─────────────────────────┴─────────────────────────┘
```

### 3. Daily Session & Payout Proof Lifecycle

```mermaid
flowchart TD
    S1["1. Activate License Key"] --> S2["2. Hardware Advisor (Checks RAM/CPU & Prerequisites)"]
    S2 --> S3["3. Launch & Tile Boxes on Desktop 2"]
    S3 --> S4["4. Start All Recordings -> Switch to Desktop 1"]
    S4 --> S5["5. Stop All & Safe Shutdown (Clean Finalization)"]
    S5 --> S6["6. Payout Report Capture"]
    S6 --> S7["Save & Copy for WhatsApp (Ctrl+V)"]
    S6 --> S8["Confirm & Upload to Cloud"]
```

---

## 🎯 Key Features

- **Smart Box Discovery & Login Detection:** Automatically detects existing isolated boxes and distinguishes `Logged In` vs `Not Logged In` boxes before starting.
- **1-Click `Calibrate Start` Overlay:** Click once on any `Start` button through a safe glass overlay to lock in exact coordinates for your screen resolution & scaling—with green target previews across every tiled box.
- **Popup-Safe `Start All` Flow:** Minimizes ParallelDesk, tiles all logged-in windows in front, lets you dismiss any startup dialogs, starts all recordings together, and jumps straight back to **Desktop 1**.
- **Desktop 1 Circle HUD & `Ctrl + Alt + K`:** A tiny draggable `46×46` status circle follows you to **Desktop 1** (expands on click for 1-click **`Kill All`**), plus a global **`Ctrl + Alt + K`** hotkey and System Tray menu.
- **Per-Box Controls (`Launch`, `Show / Hide`, `Start`, `Stop`, `Kill`, `Remove`):** Full control over individual boxes without touching your saved logins on disk.
- **Payout Report + WhatsApp Share:** Captures a clean tiled screenshot of all visible Loggy3 windows, lets you **Save & Copy for WhatsApp** (`Ctrl+V` straight into your group) or **Confirm & Upload** directly.
- **Hardware Advisor & Safe Auto-Updates:** Recommends safe box limits for your RAM/CPU and delivers verified in-app updates without ever touching your saved boxes.

---

## 🚀 Quickstart & Setup

1. **Download & Install:** Run [`ParallelDesk-Setup-v1.0.2.exe`](https://github.com/mehaksandhudev/paralleldesk-releases/releases/latest/download/ParallelDesk-Setup-v1.0.2.exe) on Windows 10/11 (64-bit).
2. **Activate License:** Enter the License Key issued to you via [mehaksandhudev@gmail.com](mailto:mehaksandhudev@gmail.com).
3. **Run Setup Advisor:** ParallelDesk automatically verifies system prerequisites, configures your isolated environment, and recommends safe box limits for your hardware.
4. **Calibrate Once (`Calibrate Start`):** On **Windows Virtual Desktop 2** (`Win + Ctrl + Right`), click **Launch All**, log into your boxes, click **Calibrate Start**, and click once on any `Start` button so green target dots align on every box.
5. **Start & Go Stealth:** Click **Start All** — ParallelDesk starts all logged-in boxes together and switches back to **Desktop 1** with your **Circle Status & Kill All HUD**.

---

## ❓ Frequently Asked Questions & Rules

<details open>
<summary><strong>1. When should I click "Calibrate Start"?</strong></summary>

Whenever you **add or remove boxes**, **change screen resolution/display scaling**, or **move to a new monitor**, click **`Calibrate Start`** once. Window sizes adjust to fit your grid, so re-calibrating (takes 2 seconds) ensures **`Start All`** never misses a single `Start` button!

</details>

<details>
<summary><strong>2. Why is ParallelDesk free upfront?</strong></summary>

There is **no upfront fee**. You only share **`15%–20%`** from your actual 14-day payouts unlocked by ParallelDesk. If you don't earn, you pay nothing.

</details>

<details>
<summary><strong>3. Is it safe for my accounts?</strong></summary>

Yes — each box runs in its own isolated container on **Desktop 2** while you work on **Desktop 1**. At the end of a session, use **`Kill All`** from **Desktop 1** (via the **Circle HUD** or **`Ctrl + Alt + K`**) instead of switching back to Desktop 2 while recording, so other windows are never captured.

</details>

<details>
<summary><strong>4. Will updating delete my boxes or saved logins?</strong></summary>

**No.** Simply click **`Update Now`** inside the app or run the new `ParallelDesk-Setup-v1.0.2.exe` installer directly **without uninstalling first** — all your boxes, logins, and settings stay 100% intact.

</details>

<details>
<summary><strong>5. How do I hide or remove an unlogged/unused box?</strong></summary>

Click **`Remove`** on that row — it removes the box from your ParallelDesk list without deleting your data, and you can bring it back anytime with **`+ Add Box`**.

</details>

<details>
<summary><strong>6. Why did Windows SmartScreen or a Compatibility popup appear?</strong></summary>

- **SmartScreen:** Normal for newly released Windows apps without a paid corporate certificate — click **More info -> Run anyway**.
- **First-run Compatibility dialog:** Check **"In the future, don't check software compatibility"** and click **OK** (appears once only).

</details>

<details>
<summary><strong>7. What if I change my PC or reinstall Windows?</strong></summary>

Each License Key is bound to 1 PC for security. Message us in the [WhatsApp Group](https://chat.whatsapp.com/IJItXoUjqYfFxJ8qKV5n02) or email [mehaksandhudev@gmail.com](mailto:mehaksandhudev@gmail.com) for an instant **Reset PC**.

</details>

---

## 📧 Contact & Support

- **Developer:** Mehak Sandhu
- **Onboarding Form:** [https://forms.gle/JYwe4YeMU4ZfSffx9](https://forms.gle/JYwe4YeMU4ZfSffx9)
- **WhatsApp Community:** [https://chat.whatsapp.com/IJItXoUjqYfFxJ8qKV5n02](https://chat.whatsapp.com/IJItXoUjqYfFxJ8qKV5n02)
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
