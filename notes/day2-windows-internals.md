# Day 2: Windows Internals, Registry & PowerShell

**Date:** December 5, 2026  
**Environment:** Windows 11 (PowerShell, standard user)

## Windows Registry Hives
* **HKLM (`HKEY_LOCAL_MACHINE`):** System-wide hardware, OS, and software settings for all users.
* **HKCU (`HKEY_CURRENT_USER`):** Profile and application settings for the currently signed-in user.
* **HKCR (`HKEY_CLASSES_ROOT`):** File extension associations and COM object registrations.
* **HKU (`HKEY_USERS`):** Loaded registry profiles for all user accounts on the machine.
* **HKCC (`HKEY_CURRENT_CONFIG`):** Active hardware profile information used at boot.

## Local PowerShell Audit Findings
* **Privileges (`whoami /priv`):** Confirmed standard non-elevated session (`SeTimeZonePrivilege: Disabled`), aligning with the Principle of Least Privilege.
* **Protected Processes (`Get-Process`):** `MsMpEng` (Microsoft Defender, PID `4768`) and `Memory Compression` (PID `3516`) displayed blank CPU metrics because Windows restricts standard user access to privileged system processes.
* **Process Sandboxing:** Multiple `chrome` and `Code` processes appeared as separate PIDs for tab and renderer isolation.
* **Startup Persistence (`HKCU:\Software\Microsoft\Windows\CurrentVersion\Run`):** Audited user-level auto-start entries and observed Google Chrome configured with `--startup-foreground-launch`.