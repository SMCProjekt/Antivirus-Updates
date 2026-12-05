# SecondMC Antivirus – Updates

Hier liegen die Programmdateien von **SecondMC Antivirus**.

**Erstinstallation:** [SecondMC-Antivirus.exe herunterladen (Version 1.5.0)](https://github.com/SMCProjekt/SecondMC-Antivirus-Updates/raw/main/releases/1.5.0/SecondMC-Antivirus.exe)
und starten. Ab Version 1.5.0 aktualisiert sich die App selbst.

## So funktioniert der Auto-Updater

Die App liest beim Start und danach alle 6 Stunden [`latest.json`](latest.json). Ist dort eine höhere Version eingetragen,
lädt sie die Datei unter `url` herunter, prüft die SHA-256-Prüfsumme und ersetzt sich selbst. Läuft die App nur im
Infobereich, passiert das still, sonst fragt sie kurz nach.

## Neue Version veröffentlichen

1. `releases/<Version>/SecondMC-Antivirus.exe` (+ `.sha256`) hinzufügen, alte Versionsordner löschen.
2. `latest.json` anpassen: `version`, `url`, `sha256`, `size`, `notes`, `published`.
3. Committen und pushen. Download-Adressen müssen auf GitHub zeigen (https).
