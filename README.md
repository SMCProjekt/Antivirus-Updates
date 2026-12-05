# SecondMC Antivirus – Updates

Hier werden die Programmdateien von **SecondMC Antivirus** veröffentlicht.

Die App (ab Version 1.5.0) sucht beim Start und danach alle 6 Stunden selbst unter
[Releases](https://github.com/SMCProjekt/SecondMC-Antivirus-Updates/releases) nach einer neuen Version,
lädt sie herunter, prüft die SHA-256-Prüfsumme und installiert sie.

**Erstinstallation:** Unter [Releases](https://github.com/SMCProjekt/SecondMC-Antivirus-Updates/releases/latest)
`SecondMC-Antivirus.exe` herunterladen und starten. Danach aktualisiert sich die App automatisch.

## Aufbau eines Releases (für neue Versionen)

- Tag: `v<Version>`, z. B. `v1.5.1` (muss größer sein als die installierte Version)
- Datei `SecondMC-Antivirus.exe` (genau dieser Name)
- Datei `SecondMC-Antivirus.exe.sha256` mit der SHA-256-Prüfsumme
- Kein „Pre-release“ und kein Entwurf, sonst wird es ignoriert
