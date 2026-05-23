# 🛡️ Windows Incident Response Toolkit for Healthcare

[![PowerShell](https://img.shields.io/badge/PowerShell-5.1+-blue.svg)](https://github.com/PowerShell/PowerShell)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Security](https://img.shields.io/badge/Security-Incident%20Response-red.svg)](https://github.com/anurzaddd)

> Lightweight PowerShell scripts for rapid security triage on Windows servers in hospital environments.

## 🏥 Why This Toolkit?

HIPAA, GDPR, and other healthcare regulations require **audit logging** and **prompt incident response**. This toolkit helps IT security teams:
- Quickly identify brute-force attacks on domain controllers, EHR servers, or PACS.
- Extract actionable data (timestamp, username, source IP) without log parsing expertise.
- Reduce mean time to detect (MTTD) from hours to seconds.

## 📦 Scripts

| Script | Purpose | Use case |
|--------|---------|----------|
| `Check-FailedLogins.ps1` | Analyze failed login events (Event ID 4625) | Detect password spraying / brute-force |

## 🚀 Quick Start

```powershell
# Clone the repository
git clone https://github.com/anurzaddd/windows-incident-response.git
cd windows-incident-response

# Run the script (Administrator recommended)
.\Check-FailedLogins.ps1 -Count 20 -ShowReason
