# Barsinghausen KNX – Knowledge Base (`BarsinghausenKNX`)

Diese Knowledge Base dokumentiert die KNX-Anlage der privaten Referenz-Instanz **Barsinghausen** (`MBraumann-droid/BarsinghausenKNX`) als dauerhaftes Gegenstück zu `BarsinghausenOpenhab`.

---

## 1. Projekt-Steckbrief & Kennzahlen

- **ETS-Projektname:** `Hausbau` (`P-02C9`, GUID `83bbc196-e8ef-461a-afd5-ff924335f999`)
- **ETS-Version:** ETS5 Professional (`5.7.1428.39779`) + `KNX-MCP` (`1.2.1.0`)
- **KNX/IP-Tunnel-Interface:** `192.168.179.111:3671` (Gegenstelle openHAB: `192.168.179.105`)
- **Gruppenadress-Stil:** 3-stufig (`Hauptgruppe/Mittelgruppe/Untergruppe`)
- **Bestand (Stand Snapshot `2026-12-09`):**
  - **57 KNX-Geräte** (u. a. MDT Glastaster II Smart `BE-GT2Tx.01`, MDT Glas-LED-Anzeige `SCN-GLED1x.01`, MDT Präsenzmelder, MDT Heizungsaktoren `AKH-0400.02`, Interra 16-fach Schaltaktoren `ITR516-16A`, Theben 8-fach Dimmaktoren `DM 8-2 T`, ABB DALI-Gateway `DG/S2.64.1.1`, ABB Spannungsversorgung `SV/S30.640.5.1`, B.E.G. Präsenzmelder `PD11-KNX-FLAT-DX-DE`)
  - **1.602 Gruppenadressen** (inkl. `1/7/240` & `1/7/241` DALI EVG-Störungszähler, `7/1/180`, `7/1/185`, `7/1/190` mit `DPT 1.001` sowie `13/4/4` Alarm Quittieren)
  - **10.600 konfigurierte Geräte-Parameter** (vollständig Git-diffbar in `extracted/parameters.yaml`)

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
- **Bereits umgestellt:** `Wohnzimmer`, `Kueche`, `Flur`, `Gaestetoilette`, `Galerie` (`1/0/130`), `Schlafzimmer` (`1/0/163`), `Elternbad` (`1/0/177`, inkl. Präsenzmelder `1.1.107` Logik-Objektnummern `12` / `2` am 30.11.2026), `Kinderzimmer` (`1/0/138`), `Ruheraum` (`41..44` + `1/0/18`; `B13` & `T17` umgestellt, Szenen-Lernen auf `T17`/`T18` deaktiviert).
- **Noch offen:** Außenbereich (`Grillterrasse` `46..48`, `Loungeecke` `50..51`, `Ruheterrasse` `52..53`).

### 3.2 ETS5-Bereinigung & offene Abgleichpunkte (`reports/validation_report.md`)
- **Abgeschlossen (15.12.2026, Schlafzimmer `B8` `1.1.105` Präsenzempfindlichkeit & Taster-Rückfallzeit):**
  - Präsenzmelder Schlafzimmer **`1.1.105` (`B8`, MDT `SCN-P360K4.02`)**: `Präsenzempfindlichkeit` (`P-129_R-136`, Grundeinstellung für Lichtkanal 1) von `8 (hoch)` auf **`10 (sehr hoch)`** erhöht und `Rückfallzeit für Taster` (`P-148_R-209`, feste Zeit) von `30 s` auf **`10 s`** verkürzt (`Nachlaufzeit` unverändert `15 min`). Per Partial-Download programmiert; Snapshot gesichert und per `knx_sync.py` abgeglichen.
- **Abgeschlossen (15.12.2026, Reinigungskraft-Modus – Sperrverhalten `B3` Gästetoilette & `B1` Flur/Garderobe):**
  - Präsenzmelder Gästetoilette **`1.1.102` (`B3`, B.E.G. `PD11-KNX-FLAT-DX-DE`)**: `P-424_R-556` (*Verhalten bei Aktivierung der Sperrung*) von `0 (kein erneutes Wiedereinschalten)` auf **`1 = nur sperren (aktueller Zustand bleibt erhalten)`** umgestellt, damit eine bereits laufende Nachlaufzeit beim Sperren das Licht nicht mehr ausschaltet.
  - Präsenzmelder Flur/Garderobe **`1.1.100` (`B1`, MDT `SCN-G360K3.02`)**: neue GA **`7/3/70`** (*Melder - Sperren - Garderobe - B1 - Präsenzmelder*, DPT `1.001`) angelegt und auf **`O-16`** (Lichtkanal 2 Garderobe `1/2/70`, neben `13/2/6`) verknüpft sowie **`7/3/45`** (*Flur*) auf **`O-6`** (Lichtkanal 1) und `O-46` (HLK) begrenzt – damit sperrt der Reinigungsmodus die Garderobe sauber über `7/3/70`, während die Flur-Tageslichtautomatik (`7/3/45`, > 5.500 Lux) die Garderobe weiterhin helligkeitsunabhängig arbeiten lässt.
  - Beide Geräte (`1.1.102`, `1.1.100`) per Partial-Download programmiert; Snapshot gesichert und per `knx_sync.py` abgeglichen.
- **Abgeschlossen (15.12.2026, Elternbad Alles-Aus & Taster-Rückfallzeit):**
  - Glastaster Eingang Elternbad **`1.1.72` (`T16`, MDT `BE-GT20x.01`)**: Taste 6 („Alles Aus“) von obsoleter KNX-Szene `#35` (`10/0/0`, am 03.12.2026 im DALI-Gateway entfernt) auf **Schalten → `Aus`** (`O-25` sendend an **`1/0/177`** *Beleuchtung - Schalten Alle Lampen - Elternbad*, `O-28` Status an **`1/1/177`**, Symbol `Ein/Aus`) umgestellt – jetzt einheitlich mit allen übrigen Glastastern im Haus.
  - Präsenzmelder Elternbad **`1.1.107` (`B10`, MDT `SCN-P360K4.02`)**: `Rückfallzeit für Taster` (`P-148_R-209`, feste Zeit) von `30 s` auf **`10 s`** verkürzt.
  - Beide Geräte (`1.1.72`, `1.1.107`) per Partial-Download erfolgreich programmiert; Snapshot gesichert und per `knx_sync.py` abgeglichen.
- **Abgeschlossen (13.12.2026, Präsenzmelder-Rückfallzeit & Ruheraum-Nachlauf):**
  - `1.1.111` (`B13` Ruheraum), `1.1.105` (`B8` Schlafzimmer), `1.1.107` (`B10` Elternbad): `P-146_R-204` (`Rückfall externer Taster lang`) von `nach Präsenz und Nachlaufzeit` auf `nach fester Zeit` (`30 s`) umgestellt; `B13` zusätzlich `Nachlaufzeit` auf `30 min` (`1800`) und `Totzeit nach Ausschalten` auf `2 s`. Alle 3 per Partial-Download programmiert.
- **Abgeschlossen (09.12.2026, Alarmanlage – verdeckte Quittierung Flur-Glastaster `1.1.61`):**
  - Neue Gruppenadresse **`13/4/4` (`Zentral - Alarm Quittieren`, DPT `1.001`)** angelegt.
  - Flur-Glastaster II Smart **`1.1.61`** (`BE-GT20x.01`, Taste 4 `Außen`): auf `Schalten kurz/lang (mit 2 Objekten)` umgestellt – kurzer Druck schaltet unverändert `1/0/180` (`S30` Wandbeleuchtung Eingang), **langer Druck (`2,0 s` individuell)** sendet `1` (`EIN`) über Objekt 17 auf **`13/4/4`** (Display-Text `Außen` & Symbole unverändert zur Tarnung). Per Vollprogrammierung (`mode: full`, 55 s) erfolgreich auf den Bus übertragen.
- **Abgeschlossen (09.12.2026, `10/0/0`-Szenen-Kollisionsschutz):**
  - Theben 8-fach Dimmaktoren `1.1.5` (`DA1`) und `1.1.41` (`DA2`): `C8_F6_Teilnahme Zentral Szene` auf `ja (1)` ergänzt (`Alle Szenenzustände des Kanals = nach Download unverändert` auf allen 8 Kanälen), `10/0/0` einmalig an `Obj. 234` (*Zentral Szenen – Abrufen/speichern*) verknüpft und die 8 Einzel-Szenenobjekte (`Obj. 5, 25, 45, 65, 85, 105, 125, 145`) getrennt.
  - Interra 16-fach Schaltaktoren `1.1.2` (`SA1`), `1.1.3` (`SA2`), `1.1.4` (`SA3`), `1.1.40` (`SA4`): insgesamt 40 Ausgänge ohne aktive Szenen (u. a. Türöffner `S73`/`S74`, Beregnung `S81–S85`, Schwalldusche, LED-Trafos `S86`/`S87`, Fensterdeko) von `10/0/0` getrennt (`1.1.2`: 16→7, `1.1.3`: 16→5, `1.1.4`: 15→4, `1.1.40`: 12→3).
  - Alle **6 Aktoren** (`1.1.5`, `1.1.41`, `1.1.2`, `1.1.3`, `1.1.4`, `1.1.40`) per Partial-Download erfolgreich auf den Bus programmiert.
- **Abgeschlossen (06.12.2026, Kinderbereich Tag/Nacht & Duschszenario):**
  - `1.1.101` (Bewegungsmelder Kinderbad `B2`, MDT `SCN-BWM55.01`): Tag-/Nacht-Objekt (`enableDayNight`) auf `nicht verwenden (0)` gesetzt (`KO#60`/`13/2/0` & Nachtmodus entfernt; `KO#0` → `1/0/145` und `KO#10` → `7/1/145` nach ComObjectRef-Wechsel neu verknüpft), `Nachlaufzeit` Lichtkanal 1 auf `5 min (300)` erhöht und `Aktion beim Sperren` (`pm.actionOnLockObjectOn_0`) auf `schaltet EIN (0)` umgestellt; per Vollprogrammierung auf den Bus übertragen. Einheitliches Verhalten bei Tag und Nacht (300 Lux, 5 min Nachlaufzeit). Glastaster Kinderzimmer `1.1.73` bleibt für Display-Standby an `13/2/0`; `S70 Fensterdeko` (`1.1.40`) bleibt an `1/0/236`.
- **Abgeschlossen (03.12.2026, Paket B & Paket C Charge 1+2):**
  - `1.1.101` (Bewegungsmelder Kinderbad `B2`) in der Gebäudestruktur von `02 Garderobe` nach `06 Kinderbad` verschoben.
  - Fehlende DPTs auf den Außen-BWM-GAs `7/1/180`, `7/1/185`, `7/1/190` auf `1.001` ergänzt (`project_validate`: 0 Fehler, 0 `NO_DPT`-Warnungen).
  - ABB DALI-Gateway `1.1.11`: Bus B `DALI Szene 3` von obsoleter Szene `#35` (Elternbad Alles Aus) auf `#25` (`Galerie Schreibtisch`, `D17 = 0 %`) umgestellt, `#34` (`Elternbad Duschen`) ergänzt sowie alle 55 Szenen-Helligkeitswerte (Bus A & B) auf den realen openHAB-/Gerätestand abgeglichen.
  - Glastaster Schlafzimmer rechts `1.1.71`: Lamellenstatus-Objekte `#32/#42/#52` von Befehls-GA `3/5/155..157` auf Status-GA `3/6/155..157` korrigiert.
  - **9 Geräte erfolgreich auf den Bus programmiert:** `1.1.11` (partiell), `1.1.102` (partiell), `1.1.43` (partiell) sowie `1.1.74`, `1.1.75`, `1.1.101`, `1.1.110`, `1.1.70`, `1.1.71` (MDT-Vollprogrammierung).
  - **Verbleibende `DOWNLOAD_PENDING`-Warnungen (nur noch 3, Charge 3 – Infrastruktur):** `1.1.3` (Interra 16-fach Schaltaktor), `1.1.134` (Zehnder ComfoConnect), `1.1.136` (Elektrozähler).
- Alle **1.005 aktiven GA-Referenzen** in `BarsinghausenOpenhab/things/knx.things` existieren im ETS-Projekt (**0 fehlende GAs**).
- Verbleibend: **89 Minor-DPT-Abweichungen** zwischen `knx.things` und ETS (Heizungs-/Jalousiediagnose `16.001` vs. `16.000`, Sperr-/Jalousie-1-Bit-Subtypen) sowie **22 mehrfach referenzierte Jalousie-GAs** (`3/0/*`).

---

## 4. Wartungs- & Sicherungshinweise

- `project_create_snapshot` überschreibt aus Sicherheitsgründen keine vorhandene Datei → immer auf einen temporären Namen exportieren und danach atomar auf `ets/Barsinghausen.knxproj` verschieben.
- Das aktive ETS5-Arbeitsverzeichnis (`ProjectStore` / `ProductStore`) liegt derzeit auf OneDrive; durch regelmäßige Snapshots in `BarsinghausenKNX` (GitHub) besteht ein unabhängiges, vollständiges Backup.
