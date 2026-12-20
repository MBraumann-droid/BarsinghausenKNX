# AGENTS.md – Project Instructions for Barsinghausen KNX (`BarsinghausenKnx`)

- **Lokale Regeln & ETS-GUID-Guard (KRITISCH):** Siehe [GEMINI.md](GEMINI.md) und [KNOWLEDGE_BASE.md](KNOWLEDGE_BASE.md). Vor **jeder** `knx-ets5`-Aktion zwingend `ets_list_projects` + `project_get_info` prüfen (nur **`Hausbau`**, niemals Kundenprojekt!). Kein `device_program` ohne Master-Go; keine `.knxkeys` im Git.
- **Übergeordnete Technik-Standards:** [`02-Systemplanung-Blueprint/CODING_STANDARDS.md`](../../../../02-Systemplanung-Blueprint/CODING_STANDARDS.md) & [`docs/KNX_ARCHITECTURE.md`](../../../../02-Systemplanung-Blueprint/docs/KNX_ARCHITECTURE.md).
- **Git-Identität (Privat-Referenz):** `MBraumann-droid` (`m.braumann@web.de`).
- **Skills (`.agents/skills.json`):** 6 Prozess-Skills (inkl. `tech-ux-review` für Taster-/Szenen-Bedienlogik) + `tech-knx-engineer`.
