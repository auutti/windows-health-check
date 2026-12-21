# Windows-Health-Check: runnervm8z2it

Erstellt am 21.12.2026 14:23 (UTC) | Gesamtstatus: **Handlungsbedarf** | OK: 10 | Warnungen: 3 | Kritisch: 1

| Bereich | Pruefung | Status | Detail |
|---|---|---|---|
| System | Betriebssystem | **INFO** | Microsoft Windows Server 2025 Datacenter (Build 26100) |
| System | Laufzeit seit Neustart | **OK** | 0 Tage |
| Updates | Letztes Windows-Update | **OK** | KB5134634 vor 12 Tagen installiert |
| Updates | Ausstehender Neustart | **OK** | Kein Neustart ausstehend |
| Speicher | Laufwerk C: | **OK** | 16.6 % frei (24.9 GB) |
| Speicher | Laufwerk D: | **OK** | 99.9 % frei (219.9 GB) |
| Speicher | Arbeitsspeicher | **OK** | 83.3 % frei von 16 GB |
| Backup | Letzte Sicherung | **WARNUNG** | Windows Server-Sicherung nicht installiert, andere Sicherungsloesung pruefen |
| Sicherheit | Microsoft Defender | **KRITISCH** | Echtzeitschutz aus, Signaturen 0 Tage alt |
| Sicherheit | Firewall (Domain) | **OK** | aktiv |
| Sicherheit | Firewall (Private) | **OK** | aktiv |
| Sicherheit | Firewall (Public) | **OK** | aktiv |
| Sicherheit | BitLocker (C:) | **WARNUNG** | Schutz: Off |
| Sicherheit | Lokale Administratoren | **INFO** | 1: runnervm8z2it\runneradmin |
| Dienste | Automatische Dienste | **WARNUNG** | 1 gestoppt: docker |
| Ereignisse | Systemfehler (24 h) | **OK** | 9 Fehler, haeufigste Quelle: Microsoft-Windows-Hyper-V-VmSwitch (3x) |
