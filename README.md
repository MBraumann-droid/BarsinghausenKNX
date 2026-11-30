# Barsinghausen – KNX-Konfiguration (`BarsinghausenKnx`)

Eigenständiges KNX-Repository für die private Referenz-Instanz **Barsinghausen** (`MBraumann-droid/BarsinghausenKnx`), fachlich gekoppelt an `BarsinghausenOpenhab` (`things/knx.things`) und `BarsinghausenWalldisplay`.

## Steckbrief

- **Standort:** Barsinghausen (Privat)
- **ETS-Projektname:** `Hausbau` (GUID: `83bbc196-e8ef-461a-afd5-ff924335f999`)
- **ETS-Version:** ETS5 Professional (`5.7.1428`) + `KNX-MCP` (`1.2.1.0`)
- **KNX/IP-Interface:** `192.168.179.111:3671` (Tunnel, Gegenstelle openHAB `192.168.179.105`)
- **Ziel-GitHub-Repo:** `MBraumann-droid/BarsinghausenKNX` (privat)

## Ordnerstruktur

- `ets/` – Offiziell aus ETS5 exportierter, autarker Projekt-Snapshot (`Barsinghausen.knxproj`, erzeugt z. B. per `knx-ets5` `project_create_snapshot`) sowie optionale Gruppenadressen-XMLs (`ets/exports/`).
- `extracted/` – Automatisch erzeugte, Git-diffbare YAML/JSON-Extrakte (Topologie, Geräte, Gruppenadressen, Kommunikationsobjekte & Flags). **Nicht manuell bearbeiten.**
- `spec/` – Deklaratives GA-Schema, Mapping auf `BarsinghausenOpenhab` und strukturierte Änderungsaufträge (`spec/changes/`).
- `reports/` – Automatisch erzeugte Prüfberichte (`validation_report.md` gegen `BarsinghausenOpenhab/things/knx.things`).

## Arbeitsablauf (KI + ETS5)

1. Projekt **`Hausbau`** in ETS5 öffnen und im **KNX-MCP**-Panel starten (`http://127.0.0.1:51950/mcp`).
2. Änderungen über `knx-ets5` (MCP) direkt in ETS5 und parallel in `BarsinghausenOpenhab` vornehmen.
3. Nach dem Bus-Download in ETS5 einen neuen Snapshot erzeugen (`project_create_snapshot` → `ets/Barsinghausen.knxproj`).
4. Extraktion & openHAB-Abgleich ausführen:
   ```powershell
   python C:\smarthomestudio.tech\02-Systemplanung-Blueprint\tools\knx_sync.py --knx-repo C:\smarthomestudio.tech\04-Instanzen\Privat\Barsinghausen\BarsinghausenKnx --openhab-repo C:\smarthomestudio.tech\04-Instanzen\Privat\Barsinghausen\BarsinghausenOpenhab
   ```
5. Änderungen in `BarsinghausenKnx` committen und pushen.
