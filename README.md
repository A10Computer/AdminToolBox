# Alpha10 Admin Toolbox Pro

![Version](https://img.shields.io/badge/Version-2.6.3-2E5496)
![Windows](https://img.shields.io/badge/Windows-10_%7C_11-0078D4)
![PowerShell](https://img.shields.io/badge/PowerShell-5.1-5391FE)
![Lizenz](https://img.shields.io/badge/Lizenz-Freeware_privat-8A6D00)

Deutsch | [English](#english)

Werkzeugkasten für Windows 10 und 11 mit 165 Admin- und Diagnosefunktionen in einem Fenster. Eine EXE, keine Installation, keine Telemetrie.

## Was drin ist

| Reiter | Inhalt |
|---|---|
| Dashboard | Systemübersicht, Health Score, Supportstatus mit Enddatum, Lizenz, Berichte, Diagnose-ZIP |
| Wartung | DISM, SFC, Check Disk mit Live-Ausgabe, Bereinigung, Update-Reparatur, Wiederherstellungspunkt |
| Netzwerk | Diagnoseprofil, Ping, Traceroute, Porttest, DNS, WLAN-Bericht, SMB-Freigaben, Domäne |
| Sicherheit | Schnellcheck, Defender, Kernisolierung/VBS, Smart App Control, UAC, BitLocker, RDP, SMBv1 |
| Dienste, Prozesse | Steuern per Auswahlliste, unsignierte Prozesse, Autostart, Portbesitzer |
| Benutzer | Lokale Konten anlegen, sperren, löschen, Kennwort, Administratorengruppe |
| Tools & Logs | Ereignisse, Update-Historie, Programme deinstallieren, Treiber, Tasks, GPResult, HTML-Bericht |

Favoriten per Rechtsklick, Suchfeld unten links, Hell/Dunkel und Deutsch/Englisch umschaltbar.

## Start

`AdminToolBox.exe` starten. Anzeigen funktionieren ohne Adminrechte, für Änderungen am System oben auf „Als Admin neu starten“ klicken. Kurzanleitung: `Readme.pdf`, ausführlicher: `Alpha10-Admin-Toolbox-Handbuch.pdf`.

Selbst bauen (einmalig `Install-Module ps2exe -Scope CurrentUser`):

```powershell
powershell -ExecutionPolicy Bypass -File build.ps1
```

## Datenschutz

Es werden keine Daten an mich oder Dritte gesendet. Netzwerktests gehen nur auf Knopfdruck an öffentliche Server. Logs und Berichte bleiben lokal unter `C:\Temp\Alpha10-Admin-Toolbox`.

## Haftung

Einige Funktionen ändern Firewall, Registry, Dienste und Benutzerkonten. Nutzung auf eigene Verantwortung, vorher einen Wiederherstellungspunkt anlegen.

## Lizenz

Freeware für Privatpersonen, gemeinnützige Vereine und Schulen. Kommerzielle Nutzung nur mit schriftlicher Genehmigung, Anfrage über [alpha10.de](https://alpha10.de). Weitergabe nur unverändert und kostenlos. Volltext: [LICENSE.txt](LICENSE.txt).

Wer das Projekt unterstützen möchte: [ko-fi.com/alpha10](https://ko-fi.com/alpha10)

---

## English

Toolbox for Windows 10 and 11 with 165 admin and diagnostic functions in one window. Single EXE, no installation, no telemetry.

| Tab | Contents |
|---|---|
| Dashboard | System overview, health score, support status with end date, license, reports, diagnostic ZIP |
| Maintenance | DISM, SFC, Check Disk with live output, cleanup, update repair, restore point |
| Network | Diagnostic profile, ping, traceroute, port test, DNS, Wi-Fi report, SMB shares, domain |
| Security | Quick check, Defender, core isolation/VBS, Smart App Control, UAC, BitLocker, RDP, SMBv1 |
| Services, Processes | Control via pick lists, unsigned processes, startup, port owner |
| Users | Create, disable, delete local accounts, passwords, admin group |
| Tools & Logs | Events, update history, uninstall programs, drivers, tasks, GPResult, HTML report |

Run `AdminToolBox.exe`. Read-only views work without admin rights; for system changes click "Restart as admin". The UI switches between German and English.

No data is sent to the developer or third parties. Some functions change the firewall, registry, services and accounts, so use it at your own risk and create a restore point first.

Freeware for private individuals, non-profit associations and schools. Commercial use requires written permission (request via [alpha10.de](https://alpha10.de)). Full text: [LICENSE.txt](LICENSE.txt).

---

© Alpha10.de 2026
