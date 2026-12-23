# Alpha10 Admin Toolbox Pro

![Version](https://img.shields.io/badge/Version-2.6.5-2E5496)
![Windows](https://img.shields.io/badge/Windows-10_%7C_11-0078D4)
![PowerShell](https://img.shields.io/badge/PowerShell-5.1-5391FE)
![License](https://img.shields.io/badge/License-Freeware-8A6D00)

[Deutsch](README.md) | English

DISM, SFC, ipconfig, netstat and half a dozen PowerShell commands: what you keep typing on Windows PCs sits behind buttons here. 165 tools in one window, with readable output. The program is a single EXE, there is nothing to install.

![Security quick check](docs/screenshot-en.png)

The data in the screenshot is made up.

## What you can do with it

**Get an overview.** System overview, a health score from 0 to 100 that lists every deduction, and the date on which security updates for the installed Windows version end.

**Repair Windows.** DISM, SFC and Check Disk with live progress. The update repair resets a stuck Windows Update and keeps the old folders as a backup.

**Find network problems.** One diagnostic run covers adapters, DNS, gateway, proxy and the connection to the outside. There is also ping, traceroute, a port test, the Windows Wi-Fi report and a check for SMB shares that are open to everyone.

**Check security.** The quick check covers antivirus, firewall, UAC, BitLocker, Secure Boot, TPM, memory integrity, Smart App Control and Remote Desktop. If a third-party antivirus is active, it is recognized as such.

**Manage the PC.** Control services, end processes, turn startup programs on and off, find out which program holds a port, create local users, reset passwords, uninstall programs, all from searchable lists.

**Write reports.** Text, colored HTML, or a diagnostic ZIP with logs for whoever helps you.

| Tab | Tools | Contents |
|---|---|---|
| Dashboard | 20 | Overview, health score, support status, license, disks, reports |
| Maintenance | 26 | DISM, SFC, Check Disk, cleanup, update repair, restore point, registry backup |
| Network | 39 | Diagnostics, ping, ports, DNS, Wi-Fi, SMB shares, domain, Wake-on-LAN |
| Security | 22 | Quick check, updates, Defender, core isolation, UAC, BitLocker, RDP, SMBv1 |
| Services | 9 | Status, startup type, service account, stopped auto services |
| Processes | 9 | Memory, port owner, unsigned processes, startup |
| Users | 11 | Local accounts, passwords, administrators, logons |
| Tools & Logs | 29 | Events, update history, programs, drivers, tasks, Group Policy |

## Getting started

1. Download the ZIP from [alpha10.de](https://alpha10.de) and unpack it.
2. Run `AdminToolBox.exe`.
3. For changes to the system, click "Restart as admin" at the top.

The EXE is not signed, so SmartScreen may show a warning on first start ("More info", then "Run anyway").

Right-click a button to make it a favorite. The box at the bottom left searches all tools. Language (German/English) and light or dark theme are switched at the top right. The PDF manual walks through the most common tasks in German and English.

## Requirements

Windows 10 or 11, 32 or 64 bit. PowerShell 5.1 and .NET Framework 4 come with Windows. Some functions depend on the edition; BitLocker management, for example, is not part of Windows Home. The program tells you when something is not available.

## What it changes, and what it doesn't

Most tools only read. The program asks before major changes, and changing the system needs admin rights. The program refuses to stop vital services or kill processes that would crash Windows. Still, create a restore point before larger repairs.

It sends no data to me or anyone else and does not look for updates. Network tests go online only when you click them. Logs and reports stay in `C:\Temp\Alpha10-Admin-Toolbox`; logs are deleted after 30 days. To remove everything, delete the EXE and that folder.

## Building it yourself

```powershell
Install-Module ps2exe -Scope CurrentUser   # once
powershell -ExecutionPolicy Bypass -File build.ps1
```

`build.ps1` checks the script and the embedded license text, then creates the EXE and the ZIP. The manual comes from `docs/make_pdfs.py` (Python with reportlab), the screenshots from `docs/make_screenshots.ps1`.

## License

Freeware for private individuals, non-profit associations and schools. Commercial use needs written permission; just ask via [alpha10.de](https://alpha10.de). You may pass the program on unchanged and free of charge. Use is at your own risk. The full terms are in [LICENSE.txt](LICENSE.txt).

If it saved you some time: [ko-fi.com/alpha10](https://ko-fi.com/alpha10)

© Björn Scherf 2026
