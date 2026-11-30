# Antigravity Project Instructions – Barsinghausen KNX (`BarsinghausenKnx`)

Willkommen im eigenständigen KNX-Repository für die private Referenz-Instanz **Barsinghausen** (`MBraumann-droid/BarsinghausenKNX`).
Detailliertes System- und Hardwarewissen findest du in [KNOWLEDGE_BASE.md](KNOWLEDGE_BASE.md).

---

## Verbindliche Regeln & Schutzmechanismen

1. **ETS-Projekt-Schutz (KRITISCH):**
   - Vor **jeder** `knx-ets5`-MCP-Aktion zwingend `ets_list_projects` + `project_get_info` aufrufen und prüfen, ob wirklich **`Hausbau`** (GUID `83bbc196-e8ef-461a-afd5-ff924335f999`) geöffnet ist!
   - Ist ein Kundenprojekt (z. B. `Martin Schleef`) geöffnet: **sofort abbrechen** und den Nutzer informieren.
2. **Kein direktes Editieren von `.knxproj` oder `extracted/`:**
   - Änderungen erfolgen ausschließlich live in ETS5 (über `knx-ets5` MCP oder ETS5-GUI).
   - Dateien unter `extracted/` und `reports/` werden ausschließlich durch `02-Systemplanung-Blueprint/tools/knx_sync.py` erzeugt.
3. **Bus-Downloads (`device_program`):**
   - Niemals ohne explizite Freigabe des Nutzers auslösen.
4. **Geheimnisse & KNX Secure:**
   - `.knxkeys`, `.license`, Projektpasswörter und BCU-Schlüssel niemals in Git speichern (durch `.gitignore` gesperrt).
5. **Sync-Ablauf nach ETS-Änderungen:**
   - Per `project_create_snapshot` neuen Snapshot unter temporärem Namen exportieren → nach `ets/Barsinghausen.knxproj` verschieben → `python C:\smarthomestudio.tech\02-Systemplanung-Blueprint\tools\knx_sync.py --knx-repo . --openhab-repo ..\BarsinghausenOpenhab` ausführen → `git diff extracted/ reports/` prüfen → committen & pushen (`m.braumann@web.de`).
6. **Knowledge-Absicherung (Definition of Done):**
   - Nach jeder architektonischen oder strukturellen KNX-Änderung (z. B. Abschluss eines Raums in der Szenen-Migration, neue Aktoren/GAs, geklärte DPT-Abweichungen) [KNOWLEDGE_BASE.md](KNOWLEDGE_BASE.md) und bei openHAB-Auswirkung auch `../BarsinghausenOpenhab/KNOWLEDGE_BASE.md` nachziehen.
