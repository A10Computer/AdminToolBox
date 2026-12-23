# Alpha10 Admin Toolbox Pro

![Version](https://img.shields.io/badge/Version-2.6.5-2E5496)
![Windows](https://img.shields.io/badge/Windows-10_%7C_11-0078D4)
![PowerShell](https://img.shields.io/badge/PowerShell-5.1-5391FE)
![Lizenz](https://img.shields.io/badge/Lizenz-Freeware-8A6D00)

Deutsch | [English](README.en.md)

DISM, SFC, ipconfig, netstat, dazu ein halbes Dutzend PowerShell-Befehle: Was man an einem Windows-PC sonst immer wieder eintippt, liegt hier auf Knöpfen. 165 Werkzeuge in einem Fenster, mit lesbarer Ausgabe. Das Programm ist eine einzelne EXE und wird nicht installiert.

![Sicherheits-Schnellcheck](screenshot-de.png)

Tool-Seite und Download: https://alpha10.de/tools/Windows-Admin-ToolBox-Pro.php

## Was man damit macht

**Überblick verschaffen.** Systemübersicht, ein Health Score von 0 bis 100, der jeden Abzug einzeln nennt, und das Datum, an dem die Sicherheitsupdates für die installierte Windows-Version enden.

**Windows reparieren.** DISM, SFC und Check Disk mit laufender Fortschrittsanzeige. Die Update-Reparatur setzt ein hängendes Windows Update zurück und hebt die alten Ordner als Sicherung auf.

**Netzwerkfehler finden.** Ein Diagnoselauf prüft Adapter, DNS, Gateway, Proxy und die Verbindung nach außen. Dazu kommen Ping, Traceroute, Porttest, der WLAN-Bericht von Windows und eine Suche nach SMB-Freigaben, die für alle offen sind.

**Sicherheit prüfen.** Der Schnellcheck umfasst Virenschutz, Firewall, UAC, BitLocker, Secure Boot, TPM, Speicherintegrität, Smart App Control und Remotedesktop. Ist ein anderer Virenscanner als Defender aktiv, wird er erkannt.

**Den PC verwalten.** Dienste steuern, Prozesse beenden, Autostart-Programme ein- und ausschalten, das Programm hinter einem Port finden, lokale Benutzer anlegen, Kennwörter zurücksetzen, Programme deinstallieren. Ausgewählt wird aus Listen mit Suchfeld.

**Berichte schreiben.** Als Text, als farbiges HTML oder als Diagnose-ZIP mit Logs für denjenigen, der weiterhilft.

| Reiter | Werkzeuge | Inhalt |
|---|---|---|
| Dashboard | 20 | Übersicht, Health Score, Supportstatus, Lizenz, Datenträger, Berichte |
| Wartung | 26 | DISM, SFC, Check Disk, Bereinigung, Update-Reparatur, Wiederherstellungspunkt, Registry-Backup |
| Netzwerk | 39 | Diagnose, Ping, Ports, DNS, WLAN, SMB-Freigaben, Domäne, Wake-on-LAN |
| Sicherheit | 22 | Schnellcheck, Updates, Defender, Kernisolierung, UAC, BitLocker, RDP, SMBv1 |
| Dienste | 9 | Status, Starttyp, Dienstkonto, gestoppte Auto-Dienste |
| Prozesse | 9 | Speicher, Portbesitzer, unsignierte Prozesse, Autostart |
| Benutzer | 11 | Lokale Konten, Kennwörter, Administratoren, Anmeldungen |
| Tools & Logs | 29 | Ereignisse, Update-Historie, Programme, Treiber, Tasks, Gruppenrichtlinien |

## Loslegen

1. ZIP von [alpha10.de](https://alpha10.de/tools/Windows-Admin-ToolBox-Pro.php) laden und entpacken.
2. `AdminToolBox.exe` starten.
3. Für Änderungen am System oben auf „Als Admin neu starten“ klicken.

Die EXE ist nicht signiert. SmartScreen kann deshalb beim ersten Start warnen („Weitere Informationen“, dann „Trotzdem ausführen“).

Ein Rechtsklick auf eine Schaltfläche legt sie als Favorit ab. Das Feld unten links durchsucht alle Werkzeuge. Sprache (Deutsch/Englisch) und helles oder dunkles Design stellt man oben rechts um. Die PDF-Anleitung führt auf Deutsch und Englisch durch die häufigsten Aufgaben.

## Voraussetzungen

Windows 10 oder 11, 32 oder 64 Bit. PowerShell 5.1 und .NET Framework 4 sind dort schon dabei. Einzelne Funktionen hängen von der Edition ab, die BitLocker-Verwaltung fehlt zum Beispiel in Windows Home. Das Programm sagt, wenn etwas nicht verfügbar ist.

## Was es ändert und was nicht

Die meisten Werkzeuge lesen nur. Vor größeren Eingriffen fragt das Programm nach, und Änderungen am System brauchen Adminrechte. Lebenswichtige Dienste schaltet das Programm nicht ab, und Prozesse, deren Ende Windows abstürzen ließe, beendet es nicht. Vor größeren Reparaturen trotzdem einen Wiederherstellungspunkt anlegen.

Es sendet keine Daten an mich oder andere und sucht nicht nach Updates. Netzwerktests gehen nur auf Knopfdruck ins Internet. Logs und Berichte bleiben unter `C:\Temp\Alpha10-Admin-Toolbox`, Logs werden nach 30 Tagen gelöscht. Zum Entfernen die EXE und diesen Ordner löschen.

## Lizenz

Freeware für Privatpersonen, gemeinnützige Vereine und Schulen. Kommerzielle Nutzung braucht eine schriftliche Genehmigung, Anfrage über [alpha10.de](https://alpha10.de). Weitergeben darf man das Programm unverändert und kostenlos. Die Nutzung erfolgt auf eigene Verantwortung. 

© Alpha10.de 2026
