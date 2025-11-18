# 🛡️ Suspicious Process Snapshot (PowerShell)

Fast Windows endpoint triage for **Tier 1 SOC Analysts** and **Incident Responders**.

This repository contains a PowerShell script that captures a detailed snapshot of **running processes** and optional **network connections**, then applies simple Tier 1 heuristics to highlight potentially suspicious activity.

---

## 🎯 Objective

When an alert fires (AV, EDR, SIEM, user report), you often need quick answers:

- What processes are running right now?
- Are any shells (PowerShell / CMD) using suspicious command lines?
- Is anything executing from Temp or Downloads?
- Which processes have active outbound connections?

This script gives you that situational awareness **without needing EDR**, making it ideal for:

- SOC Tier 1 / Tier 2 investigations  
- Malware / phishing triage  
- Home lab & blue-team practice  
- Quick endpoint checks in enterprise environments  

---

## 🔧 Script Overview

**Script name:** `Get-SuspiciousProcess.ps1`

### Core Capabilities

- Enumerates running processes with:
  - Process name
  - PID / Parent PID
  - Executable path
  - Command line
  - Timestamp captured

- Optionally maps **network connections**:
  - Per-process remote IP:port
  - Established TCP connections

- Applies lightweight **suspiciousness heuristics**:
  - `powershell.exe` / `pwsh.exe` / `cmd.exe` with:
    - Encoded commands (`-enc`, `EncodedCommand`)
    - Web download patterns (`Invoke-WebRequest`, `curl`, `wget`, `DownloadString`, `IEX`)
  - Processes executing from:
    - `Temp`
    - `Downloads`
    - Browser cache-like locations
  - Processes with **no executable path** (excluding known system processes)
  - Shell processes with outbound network connections

Each record includes:

- `IsSuspicious` (Boolean)
- `SuspiciousReason` (one or more reasons joined with `; `)

---

## 📦 Requirements

- Windows host
- PowerShell 5.1+ (or PowerShell 7)
- Ability to run local scripts  
  - If needed for the current session:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
