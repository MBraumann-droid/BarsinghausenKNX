# Barsinghausen KNX – Knowledge Base (`BarsinghausenKNX`)

Diese Knowledge Base dokumentiert die KNX-Anlage der privaten Referenz-Instanz **Barsinghausen** (`MBraumann-droid/BarsinghausenKNX`) als dauerhaftes Gegenstück zu `BarsinghausenOpenhab`.

---

## 1. Projekt-Steckbrief & Kennzahlen

- **ETS-Projektname:** `Hausbau` (`P-02C9`, GUID `83bbc196-e8ef-461a-afd5-ff924335f999`)
- **ETS-Version:** ETS5 Professional (`5.7.1428.39779`) + `KNX-MCP` (`1.2.1.0`)
- **KNX/IP-Tunnel-Interface:** `192.168.179.111:3671` (Gegenstelle openHAB: `192.168.179.105`)
- **Gruppenadress-Stil:** 3-stufig (`Hauptgruppe/Mittelgruppe/Untergruppe`)
- **Bestand (Stand Snapshot `2026-11-30`):**
  - **57 KNX-Geräte** (u. a. MDT Glastaster II Smart `BE-GT2Tx.01`, MDT Glas-LED-Anzeige `SCN-GLED1x.01`, MDT Präsenzmelder, MDT Heizungsaktoren `AKH-0400.02`, Interra 16-fach Schaltaktoren `ITR516-16A`, Theben 8-fach Dimmaktoren `DM 8-2 T`, ABB Spannungsversorgung `SV/S30.640.5.1`, B.E.G. Präsenzmelder `PD11-KNX-FLAT-DX-DE`)
  - **1.599 Gruppenadressen** (1.135 mit Geräten verknüpft, 1.576 mit DPT)
  - **11.190 konfigurierte Geräte-Parameter** (vollständig Git-diffbar in `extracted/parameters.yaml`)

---

## 2. Gruppenadress-Struktur (Überblick)

- **Hauptgruppe `1`:** Beleuchtung (Schalten, Status, Dimmen, Dimmwert, Sammel-Aus `1/0/*`)
- **Hauptgruppe `2`:** Steckdosen / schaltbare Verbraucher / Strommessung
- **Hauptgruppe `3`:** Beschattung / Jalousien (Auf/Ab, Stopp/Lamelle, Position, Sperren)
- **Hauptgruppe `4`:** Heizung / Einzelraumregelung / Diagnose
- **Hauptgruppe `7`:** Präsenz- und Bewegungsmelder (Präsenz, Helligkeit, Sperren)
- **Hauptgruppe `8`:** Sensoren (Temperatur `8/0`, Feuchte `8/1`, CO2 `8/2`, Helligkeit `8/3`, Fenster-/Türkontakte `8/5`, Zähler `8/6`)
- **Hauptgruppe `10`:** Szenen (`10/0/0` DPT `18.001`)
- **Hauptgruppe `13`:** Zentralfunktionen (Abwesenheit, Tag/Nacht, Alarme/Wetter)

Exakte Detaildaten liegen automatisch generiert in:
- `extracted/devices.yaml`
- `extracted/group_addresses.yaml`
- `extracted/parameters.yaml`
- `extracted/building_tree.yaml`

---

## 3. Laufende Umbauten & bekannte Muster

### 3.1 Szenenkonvertierung & Präsenzmelder-Logik (gekoppelt an `BarsinghausenOpenhab`)
- Ziel: Umstellung der Präsenzmelder von alten *Alles-Aus*-KNX-Szenen (`10/0/0`) auf raumweise Sammel-Aus-GAs (`1/0/*`) über die interne MDT-`Logikfunktion` (*nur `0` senden bei Änderung Ausgang*).
- **Bereits umgestellt:** `Wohnzimmer`, `Kueche`, `Flur`, `Gaestetoilette`, `Galerie` (`1/0/130`), `Schlafzimmer` (`1/0/163`), `Elternbad` (`1/0/177`, inkl. Präsenzmelder `1.1.107` Logik-Objektnummern `12` / `2` am 30.11.2026), `Kinderzimmer` (`1/0/138`).
- **Noch offen:** `Ruheraum` (`41..45` + `1/0/18`), `Grillterrasse` (`46..48`), `Loungeecke` (`50..51`), `Ruheterrasse` (`52..53`).

### 3.2 Offene Abgleichpunkte (`reports/validation_report.md`)
- Alle **1.044 aktiven GA-Referenzen** in `BarsinghausenOpenhab/things/knx.things` existieren im ETS-Projekt (**0 fehlende GAs**).
- Es wurden **94 DPT-Abweichungen** zwischen `knx.things` und ETS festgestellt (u. a. Feuchte `9.001` vs. `9.007`, Heizungsdiagnose `16.001` vs. `16.000`, Jalousie-Stopp `1.010` vs. `1.001`) sowie **22 mehrfach referenzierte GAs** – bei Gelegenheit sukzessive bereinigen.

---

## 4. Wartungs- & Sicherungshinweise

- `project_create_snapshot` überschreibt aus Sicherheitsgründen keine vorhandene Datei → immer auf einen temporären Namen exportieren und danach atomar auf `ets/Barsinghausen.knxproj` verschieben.
- Das aktive ETS5-Arbeitsverzeichnis (`ProjectStore` / `ProductStore`) liegt derzeit auf OneDrive; durch regelmäßige Snapshots in `BarsinghausenKNX` (GitHub) besteht ein unabhängiges, vollständiges Backup.
