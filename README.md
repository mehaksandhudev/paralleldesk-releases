<div align="center">

# ParallelDesk

**Native Windows Multi-Instance Workspace Orchestrator & Licensed Fleet Manager**

[![.NET 9](https://img.shields.io/badge/.NET-9.0%20WPF-512BD4?style=for-the-badge&logo=dotnet)](https://dotnet.microsoft.com/)
[![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20Edge%20Functions-3ECF8E?style=for-the-badge&logo=supabase)](https://supabase.com/)
[![Vercel](https://img.shields.io/badge/Admin%20Panel-Vercel-000000?style=for-the-badge&logo=vercel)](https://paralleldesk.mehak-sandhu.in)
[![Windows](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6?style=for-the-badge&logo=windows)](https://www.microsoft.com/windows)

Built by **[Mehak Sandhu (@mehaksandhudev)](https://github.com/mehaksandhudev)**

</div>

---

## Overview

**ParallelDesk** is a lightweight, native C# `.NET 9` WPF desktop orchestrator built on top of **Sandboxie-Plus** and **Supabase**. It automates multi-profile isolation, workload-aware capacity planning, atomic `SendInput` batch control, live process/login telemetry, and user-consented payout verification—paired with a live web Admin Dashboard.

---

## Key Features

- **Hardware-Bound Licensing & Remote Control**
  - SHA-256 `machine_id` binding (Motherboard UUID + CPU ID + `MachineGuid`) with `blocked_machines` enforcement and **24-hour offline grace**.
  - Remote **Revoke**, **Activate**, **Reset PC**, **Maintenance Mode**, and in-app **Auto-Updater** (`SHA-256` verified).
- **Workload-Aware PC Capacity Advisor**
  - Reserves CPU/RAM based on actual user activity (*Casual Browsing*, *Office/Meetings*, *Coding/CAD/Design*, *Gaming/3D*) and recommends safe limits for **Open Windows** vs. **Tray Mode**.
- **Non-Destructive Sandboxie-Plus Orchestration**
  - Automatically detects existing `rec*` boxes in `C:\WINDOWS\Sandboxie.ini` without touching existing profiles/logins, suppresses noisy `SBIE2205` popups, and verifies `SbieDrv` state across reboots.
- **Atomic `SendInput` Batching & Desktop 2 Workflow**
  - Non-overlapping grid tiling (`2x1`, `2x2`, `3x2`, `4x2`) + `~20ms` atomic `SendInput` `Start All` / `Stop All` + optional **`Win+Ctrl+Left`** switch back to Desktop 1.
  - Optional `WDA_EXCLUDEFROMCAPTURE` (`Hide ParallelDesk window from screen recordings`).
- **Live Telemetry & Consented Payout Reports**
  - Tracks `Logged In` vs. `Not Logged In` (`Local Storage`) and `Recording` vs. `Idle` (`loggy3-kernel.exe`).
  - 3-way consented Payout Report capture (Payout Eve, Manual, or Admin **Ask Report**) with user **Upload History** and **Report to Developer** diagnostic logs.

---

## Architecture

| Component | Stack | Purpose |
| :--- | :--- | :--- |
| **Desktop Client** | C# `.NET 9` WPF + `WPF-UI` | Native UI, WMI scanner, Win32 `SendInput`, Sandboxie automation |
| **Backend & Storage** | Supabase (Postgres + Edge Functions + Private Storage) | `paralleldesk-api` & `paralleldesk-admin`, RLS-protected tables |
| **Admin Dashboard** | Single-Page Web App on Vercel | Live fleet view, license management, signed-URL report viewer |
| **Installer** | Inno Setup 6 (`ParallelDesk.iss`) | EULA/Consent (`TERMS_AND_CONSENT.txt`), Start Menu & clean uninstall |

---

## Project Structure

```text
├── ParallelDesk/               # C# .NET 9 WPF Desktop App
│   ├── Core/                   # HardwareScanner, SandboxieManager, WindowManager, AutomationVerifier, PayoutReporter
│   ├── Services/               # AppConfig, ApiClient, UpdaterService
│   ├── installer/              # Inno Setup script, TERMS_AND_CONSENT.txt, uninstall_cleanup.ps1
│   └── assets/                 # App icons & logos
├── ParallelDeskAdmin/          # Vercel-hosted Admin Web Dashboard
└── docs/                       # PRD, TECH_ARCHITECTURE, UI_DESIGN_SPEC, USER_FLOW, USER_GUIDE, ERROR_CATALOG
```

---

## Author

**Mehak Sandhu** — Automation Architect & Backend/DevOps Engineer  
GitHub: [github.com/mehaksandhudev](https://github.com/mehaksandhudev) · Admin: [paralleldesk.mehak-sandhu.in](https://paralleldesk.mehak-sandhu.in)
