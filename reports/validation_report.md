# KNX ↔ openHAB Validierungsbericht (Hausbau)

- **ETS-Quelle:** `Barsinghausen.knxproj` (ETS `5.7.1428.39779`, GUID `83bbc196-e8ef-461a-afd5-ff924335f999`)
- **openHAB-Quelle:** `C:\smarthomestudio.tech\04-Instanzen\Privat\Barsinghausen\BarsinghausenOpenhab\things\knx.things`

## Zusammenfassung

| Kennzahl | Wert |
| :--- | ---: |
| Gruppenadressen in ETS | 1602 |
| Aktive GA-Referenzen in `knx.things` | 1005 (983 eindeutige GAs) |
| **In `knx.things` genutzt, aber NICHT in ETS vorhanden** | **0** |
| **DPT-Abweichungen (ETS vs. `knx.things`)** | **91** |
| In `knx.things` genutzt, aber in ETS ohne verknüpftes Gerät | 57 |
| Mehrfach in `knx.things` referenzierte GAs | 22 |

## 1. GAs in `knx.things`, die NICHT in der ETS existieren

Keine Auffälligkeiten – alle in `knx.things` verwendeten GAs existieren im ETS-Projekt.

## 2. DPT-Abweichungen (ETS vs. `knx.things`)

| Zeile | Channel | GA | ETS-Name | DPT (openHAB) | DPT (ETS) |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 22 | `cSensorenKontaktVorratsraumR19Fensterkontakt` | `8/5/115` | Sensoren - Kontakt - Vorratsraum - R19 - Fensterkontakt | `1.009` | `1.001` |
| 39 | `cSensorenKontaktSonstigesSig1Hebeanlage` | `8/5/236` | Sensoren - Kontakt - Sonstiges - Sig1 - Hebeanlage | `1.009` | `1.001` |
| 356 | `cSteckdosenSonstigesAlleBetriebsstundenStrommessungzuruecksetzen` | `2/4/235` | Sonstiges Alle Betriebsstunden/Stromzähler zurücksetzen | `1.001` | `1.003` |
| 452 | `cHeizungSonstigesDiagnoseFlurH1Heizung` | `4/7/45` | Heizung - Sonstiges Diagnose - Flur - H1 - Heizung | `16.001` | `16.000` |
| 453 | `cHeizungSonstigesDiagnoseGaestetoiletteH2Heizung` | `4/7/75` | Heizung - Sonstiges Diagnose - Gästetoilette - H2 - Heizung | `16.001` | `16.000` |
| 454 | `cHeizungSonstigesDiagnoseWohnzimmerH3Heizung` | `4/7/80` | Heizung - Sonstiges Diagnose - Wohnzimmer - H3 - Heizung | `16.001` | `16.000` |
| 455 | `cHeizungSonstigesDiagnoseKuecheH4Heizung` | `4/7/95` | Heizung - Sonstiges Diagnose - Küche - H4 - Heizung | `16.001` | `16.000` |
| 456 | `cHeizungSonstigesDiagnoseSchlafzimmerH5Heizung` | `4/7/155` | Heizung - Sonstiges Diagnose - Schlafzimmer - H5 - Heizung | `16.001` | `16.000` |
| 457 | `cHeizungSonstigesDiagnoseElternbadH7Heizung` | `4/7/170` | Heizung - Sonstiges Diagnose - Elternbad - H7 - Heizung | `16.001` | `16.000` |
| 458 | `cHeizungSonstigesDiagnoseKinderzimmerH8Heizung` | `4/7/135` | Heizung - Sonstiges Diagnose - Kinderzimmer - H8 - Heizung | `16.001` | `16.000` |
| 459 | `cHeizungSonstigesDiagnoseKinderbadH10Heizung` | `4/7/145` | Heizung - Sonstiges Diagnose - Kinderbad - H10 - Heizung | `16.001` | `16.000` |
| 460 | `cHeizungSonstigesDiagnoseGalerieH11Heizung` | `4/7/125` | Heizung - Sonstiges Diagnose - Galerie - H11 - Heizung | `16.001` | `16.000` |
| 461 | `cHeizungSonstigesDiagnoseKellertreppeH12Heizung` | `4/7/7` | Heizung - Sonstiges Diagnose - Kellertreppe - H12 - Heizung | `16.001` | `16.000` |
| 462 | `cHeizungSonstigesDiagnoseRuheraumH13Heizung` | `4/7/15` | Heizung - Sonstiges Diagnose - Ruheraum - H13 - Heizung | `16.001` | `16.000` |
| 463 | `cHeizungSonstigesDiagnoseGaestezimmerH15Heizung` | `4/7/30` | Heizung - Sonstiges Diagnose - Gästezimmer - H15 - Heizung | `16.001` | `16.000` |
| 464 | `cHeizungSonstigesDiagnoseGaestebadH16Heizung` | `4/7/35` | Heizung - Sonstiges Diagnose - Gästebad - H16 - Heizung | `16.001` | `16.000` |
| 525 | `cHeizungSonstigesSperrenGaestetrakt` | `4/7/235` | Heizung - Sonstiges Sperren - Gästetrakt | `1.005` | `1.001` |
| 650 | `cZentralSteuerungAbwesendSonstiges` | `13/2/6` | Zentral - Steuerung Abwesend - Sonstiges | `1.001` | `1.003` |
| 651 | `cZentralSteuerungTagNachtSchlafzimmer` | `13/2/7` | Zentral - Steuerung Tag/Nacht - Schlafzimmer | `1.001` | `1.002` |
| 657 | `cZentralSteuerungTagNachtElternbereich` | `13/2/13` | Zentral - Steuerung Tag/Nacht - Elternbereich | `1.001` | `1.002` |
| 658 | `cZentralAlarmeWetter` | `13/4/2` | Zentral - Alarme Wetter | `1.001` | `1.005` |
| 659 | `cZentralAlarmeEinbruch` | `13/4/0` | Zentral - Alarme Einbruch | `1.001` | `1.005` |
| 660 | `cZentralAlarmeFehler` | `13/4/1` | Zentral - Alarme Fehler | `1.001` | `1.005` |
| 755 | `cMelderSperrenElternbadB10Praesenzmelder` | `7/3/170` | Melder - Sperren - Elternbad - B10 - Präsenzmelder | `1.001` | `1.003` |
| 763 | `cMelderSperrenRuheraumB13Praesenzmelder` | `7/3/15` | Melder - Sperren - Ruheraum- B13 - Präsenzmelder | `1.001` | `1.003` |
| 790 | `cMelderSperrenFlurB1Praesenzmelder` | `7/3/45` | Melder - Sperren - Flur - B1 - Präsenzmelder | `1.001` | `1.003` |
| 833 | `cJalousieGaestetoiletteM1Jalousie` | `3/2/75` | Jalousie - Lamellenverstellung/Stop - Gästetoilette - M1 - Jalousie | `1.010` | `1.001` |
| 835 | `cJalousieWohnzimmerM2JalousieStrasse` | `3/2/80` | Jalousie - Lamellenverstellung/Stop - Wohnzimmer - M2 - Jalousie Straße | `1.010` | `1.001` |
| 836 | `cJalousieWohnzimmerM3JalousieGartenStrasse` | `3/2/81` | Jalousie - Lamellenverstellung/Stop - Wohnzimmer - M3 - Jalousie Garten Straße | `1.010` | `1.001` |
| 837 | `cJalousieWohnzimmerM4JalousieGartenTerrasse` | `3/2/82` | Jalousie - Lamellenverstellung/Stop - Wohnzimmer - M4 - Jalousie Garten Terrasse | `1.010` | `1.001` |
| 838 | `cJalousieWohnzimmerM5JalousieTerrasse` | `3/2/83` | Jalousie - Lamellenverstellung/Stop - Wohnzimmer - M5 - Jalousie Terrasse | `1.010` | `1.001` |
| 839 | `cJalousieEsszimmerM6Jalousie` | `3/2/110` | Jalousie - Lamellenverstellung/Stop - Esszimmer - M6 - Jalousie | `1.010` | `1.001` |
| 840 | `cJalousieKuecheM7Jalousie` | `3/2/95` | Jalousie - Lamellenverstellung/Stop - Küche - M7 - Jalousie | `1.010` | `1.001` |
| 841 | `cJalousieVorratsraumM8Jalousie` | `3/2/115` | Jalousie - Lamellenverstellung/Stop - Vorratsraum - M8 - Jalousie | `1.010` | `1.001` |
| 842 | `cJalousieSchlafzimmerM14JalousieGarten` | `3/2/155` | Jalousie - Lamellenverstellung/Stop - Schlafzimmer - M14 - Jalousie Garten | `1.010` | `1.001` |
| 843 | `cJalousieSchlafzimmerM15JalousieTerrasse` | `3/2/156` | Jalousie - Lamellenverstellung/Stop - Schlafzimmer - M15 - Jalousie Terrasse | `1.010` | `1.001` |
| 844 | `cJalousieGalerieM9Jalousie` | `3/2/125` | Jalousie - Lamellenverstellung/Stop - Galerie - M9 - Jalousie | `1.010` | `1.001` |
| 845 | `cJalousieKinderzimmerM10Jalousie` | `3/2/135` | Jalousie - Lamellenverstellung/Stop - Kinderzimmer - M10 - Jalousie | `1.010` | `1.001` |
| 846 | `cJalousieKinderbadM11Jalousie` | `3/2/145` | Jalousie - Lamellenverstellung/Stop - Kinderbad - M11 - Jalousie | `1.010` | `1.001` |
| 847 | `cJalousieElternbadM12JalousieStrasse` | `3/2/170` | Jalousie - Lamellenverstellung/Stop - Elternbad - M12 - Jalousie Straße | `1.010` | `1.001` |
| 848 | `cJalousieElternbadM13JalousieGarten` | `3/2/171` | Jalousie - Lamellenverstellung/Stop - Elternbad - M13 - Jalousie Garten | `1.010` | `1.001` |
| 849 | `cJalousieAlleWohnzimmer` | `3/2/84` | Jalousie - Lamellenverstellung/Stop Alle - Wohnzimmer | `1.010` | `1.001` |
| 850 | `cJalousieErdgeschossSonstiges` | `3/2/235` | Jalousie - Lamellenverstellung/Stop Erdgeschoss - Sonstiges | `1.010` | `1.001` |
| 851 | `cJalousieKuecheEsszimmerSonstiges` | `3/2/236` | Jalousie - Lamellenverstellung/Stop Küche/Esszimmer - Sonstiges | `1.010` | `1.001` |
| 852 | `cJalousieObergeschossSonstiges` | `3/2/237` | Jalousie - Lamellenverstellung/Stop Obergeschoss - Sonstiges | `1.010` | `1.001` |
| 853 | `cJalousieAlleElternbad` | `3/2/172` | Jalousie - Lamellenverstellung/Stop Alle - Elternbad | `1.010` | `1.001` |
| 854 | `cJalousieAlleSchlafzimmer` | `3/2/157` | Jalousie - Lamellenverstellung/Stop Alle - Schlafzimmer | `1.010` | `1.001` |
| 855 | `cJalousieGartenWohnzimmer` | `3/2/85` | Jalousie - Lamellenverstellung/Stop Garten - Wohnzimmer | `1.010` | `1.001` |
| 856 | `cJalousieLamellenGaestetoiletteM1Jalousie` | `3/0/75` | Jalousie - Auf/Ab - Gästetoilette - M1 - Jalousie | `1.001` | `1.008` |
| 857 | `cJalousieLamellenWohnzimmerM2JalousieStrasse` | `3/0/80` | Jalousie - Auf/Ab - Wohnzimmer - M2 - Jalousie Straße | `1.001` | `1.008` |
| 858 | `cJalousieLamellenWohnzimmerM3JalousieGartenStrasse` | `3/0/81` | Jalousie - Auf/Ab - Wohnzimmer - M3 - Jalousie Garten Straße | `1.001` | `1.008` |
| 859 | `cJalousieLamellenWohnzimmerM4JalousieGartenTerrasse` | `3/0/82` | Jalousie - Auf/Ab - Wohnzimmer - M4 - Jalousie Garten Terrasse | `1.001` | `1.008` |
| 860 | `cJalousieLamellenWohnzimmerM5JalousieTerrasse` | `3/0/83` | Jalousie - Auf/Ab - Wohnzimmer - M5 - Jalousie Terrasse | `1.001` | `1.008` |
| 861 | `cJalousieLamellenEsszimmerM6Jalousie` | `3/0/110` | Jalousie - Auf/Ab - Esszimmer - M6 - Jalousie | `1.001` | `1.008` |
| 862 | `cJalousieLamellenKuecheM7Jalousie` | `3/0/95` | Jalousie - Auf/Ab - Küche - M7 - Jalousie | `1.001` | `1.008` |
| 863 | `cJalousieLamellenVorratsraumM8Jalousie` | `3/0/115` | Jalousie - Auf/Ab - Vorratsraum - M8 - Jalousie | `1.001` | `1.008` |
| 864 | `cJalousieLamellenSchlafzimmerM14JalousieGarten` | `3/0/155` | Jalousie - Auf/Ab - Schlafzimmer - M14 - Jalousie Garten | `1.001` | `1.008` |
| 865 | `cJalousieLamellenSchlafzimmerM15JalousieTerrasse` | `3/0/156` | Jalousie - Auf/Ab - Schlafzimmer - M15 - Jalousie Terrasse | `1.001` | `1.008` |
| 866 | `cJalousieLamellenGalerieM9Jalousie` | `3/0/125` | Jalousie - Auf/Ab - Galerie - M9 - Jalousie | `1.001` | `1.008` |
| 867 | `cJalousieLamellenKinderzimmerM10Jalousie` | `3/0/135` | Jalousie - Auf/Ab - Kinderzimmer - M10 - Jalousie | `1.001` | `1.008` |
| 868 | `cJalousieLamellenKinderbadM11Jalousie` | `3/0/145` | Jalousie - Auf/Ab - Kinderbad - M11 - Jalousie | `1.001` | `1.008` |
| 869 | `cJalousieLamellenElternbadM12JalousieStrasse` | `3/0/170` | Jalousie - Auf/Ab - Elternbad - M12 - Jalousie Straße | `1.001` | `1.008` |
| 870 | `cJalousieLamellenElternbadM13JalousieGarten` | `3/0/171` | Jalousie - Auf/Ab - Elternbad - M13 - Jalousie Garten | `1.001` | `1.008` |
| 871 | `cJalousieLamellenAlleWohnzimmer` | `3/0/84` | Jalousie - Auf/Ab Alle - Wohnzimmer | `1.001` | `1.008` |
| 872 | `cJalousieLamellenErdgeschossSonstiges` | `3/0/235` | Jalousie - Auf/Ab Erdgeschoss - Sonstiges | `1.001` | `1.008` |
| 873 | `cJalousieLamellenKuecheEsszimmerSonstiges` | `3/0/236` | Jalousie - Auf/Ab Küche/Esszimmer - Sonstiges | `1.001` | `1.008` |
| 874 | `cJalousieLamellenObergeschossSonstiges` | `3/0/237` | Jalousie - Auf/Ab Obergeschoss - Sonstiges | `1.001` | `1.008` |
| 875 | `cJalousieLamellenAlleElternbad` | `3/0/172` | Jalousie - Auf/Ab Alle - Elternbad | `1.001` | `1.008` |
| 876 | `cJalousieLamellenAlleSchlafzimmer` | `3/0/157` | Jalousie - Auf/Ab Alle - Schlafzimmer | `1.001` | `1.008` |
| 877 | `cJalousieLamellenGartenWohnzimmer` | `3/0/85` | Jalousie - Auf/Ab Garten - Wohnzimmer | `1.001` | `1.008` |
| 879 | `cJalousieBeschattungDiagnoseEG` | `3/1/235` | Jalousie - Beschattung - Diagnose EG | `16.001` | `16.000` |
| 880 | `cJalousieBeschattungDiagnoseOG` | `3/1/236` | Jalousie - Beschattung - Diagnose OG | `16.001` | `16.000` |
| 912 | `cJalousieBeschattungSperrenZentral` | `3/1/237` | Jalousie - Beschattung - Zentral Sperren | `1.001` | `1.003` |
| 962 | `cJalousieSonstigesDiagnoseWohnzimmerM2JalousieStrasse` | `3/7/80` | Jalousie - Sonstiges - Diagnose - Wohnzimmer - M2 - Jalousie Straße | `16.001` | `16.000` |
| 963 | `cJalousieSonstigesDiagnoseWohnzimmerM3JalousieGartenStrasse` | `3/7/81` | Jalousie - Sonstiges - Diagnose - Wohnzimmer - M3 - Jalousie Garten Straße | `16.001` | `16.000` |
| 964 | `cJalousieSonstigesDiagnoseWohnzimmerM4JalousieGartenTerrasse` | `3/7/82` | Jalousie - Sonstiges - Diagnose - Wohnzimmer - M4 - Jalousie Garten Terrasse | `16.001` | `16.000` |
| 965 | `cJalousieSonstigesDiagnoseWohnzimmerM5JalousieTerrasse` | `3/7/83` | Jalousie - Sonstiges - Diagnose - Wohnzimmer - M5 - Jalousie Terrasse | `16.001` | `16.000` |
| 966 | `cJalousieSonstigesDiagnoseGaestetoiletteM1Jalousie` | `3/7/75` | Jalousie - Sonstiges - Diagnose - Gästetoilette - M1 - Jalousie | `16.001` | `16.000` |
| 967 | `cJalousieSonstigesDiagnoseEsszimmerM6Jalousie` | `3/7/110` | Jalousie - Sonstiges - Diagnose - Esszimmer - M6 - Jalousie | `16.001` | `16.000` |
| 968 | `cJalousieSonstigesDiagnoseKuecheM7Jalousie` | `3/7/95` | Jalousie - Sonstiges - Diagnose - Küche - M7 - Jalousie | `16.001` | `16.000` |
| 969 | `cJalousieSonstigesDiagnoseVorratsraumM8Jalousie` | `3/7/115` | Jalousie - Sonstiges - Diagnose - Vorratsraum - M8 - Jalousie | `16.001` | `16.000` |
| 970 | `cJalousieSonstigesDiagnoseSchlafzimmerM14JalousieGarten` | `3/7/155` | Jalousie - Sonstiges - Diagnose - Schlafzimmer - M14 - Jalousie Garten | `16.001` | `16.000` |
| 971 | `cJalousieSonstigesDiagnoseSchlafzimmerM15JalousieTerrasse` | `3/7/156` | Jalousie - Sonstiges - Diagnose - Schlafzimmer - M15 - Jalousie Terrasse | `16.001` | `16.000` |
| 972 | `cJalousieSonstigesDiagnoseGalerieM9Jalousie` | `3/7/125` | Jalousie - Sonstiges - Diagnose - Galerie - M9 - Jalousie | `16.001` | `16.000` |
| 973 | `cJalousieSonstigesDiagnoseKinderzimmerM10Jalousie` | `3/7/135` | Jalousie - Sonstiges - Diagnose - Kinderzimmer - M10 - Jalousie | `16.001` | `16.000` |
| 974 | `cJalousieSonstigesDiagnoseKinderbadM11Jalousie` | `3/7/145` | Jalousie - Sonstiges - Diagnose - Kinderbad - M11 - Jalousie | `16.001` | `16.000` |
| 975 | `cJalousieSonstigesDiagnoseElternbadM12JalousieStrasse` | `3/7/170` | Jalousie - Sonstiges - Diagnose - Elternbad - M12 - Jalousie Straße | `16.001` | `16.000` |
| 976 | `cJalousieSonstigesDiagnoseElternbadM13JalousieGarten` | `3/7/171` | Jalousie - Sonstiges - Diagnose - Elternbad - M13 - Jalousie Garten | `16.001` | `16.000` |
| 978 | `cJalousieSonstigesReferenzfahrtEG` | `3/7/235` | Jalousie - Sonstiges - Referenzfahrt EG | `1.001` | `1.008` |
| 979 | `cJalousieSonstigesReferenzfahrtOG` | `3/7/236` | Jalousie - Sonstiges - Referenzfahrt OG | `1.001` | `1.008` |
| 981 | `cJalousieSonstigesWindalarm` | `3/7/238` | Jalousie - Sonstiges - Windalarm | `1.001` | `1.005` |

## 3. In `knx.things` genutzte GAs ohne verknüpftes ETS-Gerät

| Zeile | Channel | GA | ETS-Name |
| ---: | :--- | :--- | :--- |
| 72 | `cSensorenTemperaturElternbadSen10Bodentemperatur` | `8/0/170` | Sensoren - Temperatur - Elternbad - Sen10 - Bodentemperatur |
| 74 | `cSensorenTemperaturKinderbadSen13Bodentemperatur` | `8/0/145` | Sensoren - Temperatur - Kinderbad - Sen13 - Bodentemperatur |
| 76 | `cSensorenTemperaturRuheraumSen18Bodentemperatur` | `8/0/15` | Sensoren - Temperatur - Ruheraum - Sen18 - Bodentemperatur |
| 77 | `cSensorenTemperaturRuheraumSen19RaumtemperaturSaunaI` | `8/0/16` | Sensoren - Temperatur - Ruheraum - Sen19 - Raumtemperatur Sauna I |
| 78 | `cSensorenTemperaturRuheraumSen20RaumtemperaturSaunaII` | `8/0/17` | Sensoren - Temperatur - Ruheraum - Sen20 - Raumtemperatur Sauna II |
| 79 | `cSensorenTemperaturSaunaRuheraum` | `8/0/18` | Sensoren - Temperatur Sauna - Ruheraum |
| 81 | `cSensorenTemperaturEsszimmerSen7Bodentemperatur` | `8/0/110` | Sensoren - Temperatur - Esszimmer - Sen7 - Bodentemperatur |
| 177 | `cBeleuchtungStatusAlleLampenFlur` | `1/1/50` | Beleuchtung - Status Alle Lampen - Flur |
| 208 | `cBeleuchtungStatusTerrasseSonstiges` | `1/1/242` | Beleuchtung - Status Terrasse - Sonstiges |
| 210 | `cBeleuchtungStatusAlleLampenTerrasseOben` | `1/1/207` | Beleuchtung - Schalten - Terrasse - Alles |
| 349 | `cSteckdosenSonstigesBetriebsstundenzuruecksetzenKuecheS89SteckdoseWaermeschublade` | `2/4/83` | Steckdosen - Sonstiges Betriebsstunden zurücksetzen - Kueche- S89 - Steckdose Waermeschublade |
| 471 | `cHeizungStellwertFlurH1Heizung` | `4/2/45` | Heizung - Stellwert - Flur - H1 - Heizung |
| 474 | `cHeizungStellwertGaestetoiletteH2Heizung` | `4/2/75` | Heizung - Stellwert - Gästetoilette - H2 - Heizung |
| 477 | `cHeizungStellwertSchlafzimmerH5Heizung` | `4/2/155` | Heizung - Stellwert - Schlafzimmer - H5 - Heizung |
| 480 | `cHeizungStellwertElternbadH7Heizung` | `4/2/170` | Heizung - Stellwert - Elternbad - H7 - Heizung |
| 483 | `cHeizungStellwertKinderzimmerH8Heizung` | `4/2/135` | Heizung - Stellwert - Kinderzimmer - H8 - Heizung |
| 486 | `cHeizungStellwertKinderbadH10Heizung` | `4/2/145` | Heizung - Stellwert - Kinderbad - H10 - Heizung |
| 489 | `cHeizungStellwertGalerieH11Heizung` | `4/2/125` | Heizung - Stellwert - Galerie - H11 - Heizung |
| 492 | `cHeizungStellwertKellertreppeH12Heizung` | `4/2/7` | Heizung - Stellwert - Kellertreppe - H12 - Heizung |
| 495 | `cHeizungStellwertRuheraumH13Heizung` | `4/2/15` | Heizung - Stellwert - Ruheraum - H13 - Heizung |
| 498 | `cHeizungStellwertGaestezimmerH15Heizung` | `4/2/30` | Heizung - Stellwert - Gästezimmer - H15 - Heizung |
| 501 | `cHeizungStellwertGaestebadH16Heizung` | `4/2/35` | Heizung - Stellwert - Gästebad - H16 - Heizung |
| 516 | `cHeizungStellwertAbstellraumH18HeizungWand` | `4/2/1` | Heizung - Stellwert - Abstellraum - H18 - Heizung Wand |
| 519 | `cHeizungStellwertKuecheH4Heizung` | `4/2/95` | Heizung - Stellwert - Küche - H4 - Heizung |
| 522 | `cHeizungStellwertWohnzimmerH3Heizung` | `4/2/80` | Heizung - Stellwert - Wohnzimmer - H3 - Heizung |
| 587 | `cDisplayMeldungStandardSchlafzimmerT13TasterEingang` | `12/0/155` | Display - Meldung Standard - Schlafzimmer - T13 - Taster Eingang |
| 593 | `cDisplayMeldungStandardElternbadT16TasterEingang` | `12/0/170` | Display - Meldung Standard - Elternbad - T16 - Taster Eingang |
| 599 | `cDisplayMeldungStandardRuheraumT17TasterEingang` | `12/0/15` | Display - Meldung Standard - Ruheraum - T17 - Taster Eingang |
| 604 | `cDisplayLED1PrioFlurL1LEDAnzeige` | `12/1/45` | Display - LED 1 Prio - Flur - L1 - LED Anzeige |
| 605 | `cDisplayLED1StdFlurL1LEDAnzeige` | `12/1/46` | Display - LED 1 Std - Flur - L1 - LED Anzeige |
| 640 | `cZentralPraesenzHausSonstiges` | `13/1/0` | Zentral - Präsenz Haus - Sonstiges |
| 641 | `cZentralPraesenzObergeschossSonstiges` | `13/1/1` | Zentral - Präsenz Obergeschoss - Sonstiges |
| 642 | `cZentralPraesenzErdgeschossSonstiges` | `13/1/2` | Zentral - Präsenz Erdgeschoss - Sonstiges |
| 643 | `cZentralPraesenzUntergeschossSonstiges` | `13/1/3` | Zentral - Präsenz Untergeschoss - Sonstiges |
| 647 | `cZentralSteuerungHellDunkelSonstiges` | `13/2/3` | Zentral - Steuerung Hell/Dunkel - Sonstiges |
| 648 | `cZentralSteuerungVerreistSonstiges` | `13/2/4` | Zentral - Steuerung Verreist - Sonstiges |
| 673 | `cSzenenStatusSzene4` | `10/1/4` | Szenen - Status Szene 4 |
| 674 | `cSzenenStatusSzene5` | `10/1/5` | Szenen - Status Szene 5 |
| 675 | `cSzenenStatusSzene6` | `10/1/6` | Szenen - Status Szene 6 |
| 679 | `cSzenenStatusSzene10` | `10/1/10` | Szenen - Status Szene 10 |
| 687 | `cSzenenStatusSzene18` | `10/1/18` | Szenen - Status Szene 18 |
| 690 | `cSzenenStatusSzene21` | `10/1/21` | Szenen - Status Szene 21 |
| 691 | `cSzenenStatusSzene22` | `10/1/22` | Szenen - Status Szene 22 |
| 692 | `cSzenenStatusSzene23` | `10/1/23` | Szenen - Status Szene 23 |
| 693 | `cSzenenStatusSzene24` | `10/1/24` | Szenen - Status Szene 24 |
| 694 | `cSzenenStatusSzene25` | `10/1/25` | Szenen - Status Szene 25 |
| 699 | `cSzenenStatusSzene30` | `10/1/30` | Szenen - Status Szene 30 |
| 702 | `cSzenenStatusSzene33` | `10/1/33` | Szenen - Status Szene 33 |
| 714 | `cSzenenStatusSzene45` | `10/1/45` | Szenen - Status Szene 45 |
| 715 | `cSzenenStatusSzene46` | `10/1/46` | Szenen - Status Szene 46 |
| 717 | `cSzenenStatusSzene48` | `10/1/48` | Szenen - Status Szene 48 |
| 721 | `cSzenenStatusSzene52` | `10/1/52` | Szenen - Status Szene 52 |
| 722 | `cSzenenStatusSzene53` | `10/1/53` | Szenen - Status Szene 53 |
| 745 | `cMelderBewegungEingangsbereichDoorbird` | `7/1/181` | Melder - Kamera - Eingangsbereich - Doorbird - Bewegungsmelder |
| 765 | `cMelderSperrenKellertreppeB11BewegungsmelderTreppe` | `7/3/7` | Melder - Sperren - Kellertreppe - B11 - Bewegungsmelder Treppe |
| 769 | `cMelderSperrenKellertreppeB12Praesenzmelder` | `7/3/8` | Melder - Sperren - Kellertreppe - B12 - Präsenzmelder |
| 777 | `cMelderSperrenSchlafzimmerB9PraesenzmelderBett` | `7/3/156` | Melder - Sperren - Schlafzimmer - B9 - Präsenzmelder Bett |

## 4. Mehrfach in `knx.things` referenzierte GAs (Prüfliste)

| GA | ETS-Name | Referenzen in `knx.things` |
| :--- | :--- | :--- |
| `3/0/75` | Jalousie - Auf/Ab - Gästetoilette - M1 - Jalousie | Z.833 `cJalousieGaestetoiletteM1Jalousie` (upDown), Z.856 `cJalousieLamellenGaestetoiletteM1Jalousie` (switch) |
| `3/0/80` | Jalousie - Auf/Ab - Wohnzimmer - M2 - Jalousie Straße | Z.835 `cJalousieWohnzimmerM2JalousieStrasse` (upDown), Z.857 `cJalousieLamellenWohnzimmerM2JalousieStrasse` (switch) |
| `3/0/81` | Jalousie - Auf/Ab - Wohnzimmer - M3 - Jalousie Garten Straße | Z.836 `cJalousieWohnzimmerM3JalousieGartenStrasse` (upDown), Z.858 `cJalousieLamellenWohnzimmerM3JalousieGartenStrasse` (switch) |
| `3/0/82` | Jalousie - Auf/Ab - Wohnzimmer - M4 - Jalousie Garten Terrasse | Z.837 `cJalousieWohnzimmerM4JalousieGartenTerrasse` (upDown), Z.859 `cJalousieLamellenWohnzimmerM4JalousieGartenTerrasse` (switch) |
| `3/0/83` | Jalousie - Auf/Ab - Wohnzimmer - M5 - Jalousie Terrasse | Z.838 `cJalousieWohnzimmerM5JalousieTerrasse` (upDown), Z.860 `cJalousieLamellenWohnzimmerM5JalousieTerrasse` (switch) |
| `3/0/84` | Jalousie - Auf/Ab Alle - Wohnzimmer | Z.849 `cJalousieAlleWohnzimmer` (upDown), Z.871 `cJalousieLamellenAlleWohnzimmer` (switch) |
| `3/0/85` | Jalousie - Auf/Ab Garten - Wohnzimmer | Z.855 `cJalousieGartenWohnzimmer` (upDown), Z.877 `cJalousieLamellenGartenWohnzimmer` (switch) |
| `3/0/95` | Jalousie - Auf/Ab - Küche - M7 - Jalousie | Z.840 `cJalousieKuecheM7Jalousie` (upDown), Z.862 `cJalousieLamellenKuecheM7Jalousie` (switch) |
| `3/0/110` | Jalousie - Auf/Ab - Esszimmer - M6 - Jalousie | Z.839 `cJalousieEsszimmerM6Jalousie` (upDown), Z.861 `cJalousieLamellenEsszimmerM6Jalousie` (switch) |
| `3/0/115` | Jalousie - Auf/Ab - Vorratsraum - M8 - Jalousie | Z.841 `cJalousieVorratsraumM8Jalousie` (upDown), Z.863 `cJalousieLamellenVorratsraumM8Jalousie` (switch) |
| `3/0/125` | Jalousie - Auf/Ab - Galerie - M9 - Jalousie | Z.844 `cJalousieGalerieM9Jalousie` (upDown), Z.866 `cJalousieLamellenGalerieM9Jalousie` (switch) |
| `3/0/135` | Jalousie - Auf/Ab - Kinderzimmer - M10 - Jalousie | Z.845 `cJalousieKinderzimmerM10Jalousie` (upDown), Z.867 `cJalousieLamellenKinderzimmerM10Jalousie` (switch) |
| `3/0/145` | Jalousie - Auf/Ab - Kinderbad - M11 - Jalousie | Z.846 `cJalousieKinderbadM11Jalousie` (upDown), Z.868 `cJalousieLamellenKinderbadM11Jalousie` (switch) |
| `3/0/155` | Jalousie - Auf/Ab - Schlafzimmer - M14 - Jalousie Garten | Z.842 `cJalousieSchlafzimmerM14JalousieGarten` (upDown), Z.864 `cJalousieLamellenSchlafzimmerM14JalousieGarten` (switch) |
| `3/0/156` | Jalousie - Auf/Ab - Schlafzimmer - M15 - Jalousie Terrasse | Z.843 `cJalousieSchlafzimmerM15JalousieTerrasse` (upDown), Z.865 `cJalousieLamellenSchlafzimmerM15JalousieTerrasse` (switch) |
| `3/0/157` | Jalousie - Auf/Ab Alle - Schlafzimmer | Z.854 `cJalousieAlleSchlafzimmer` (upDown), Z.876 `cJalousieLamellenAlleSchlafzimmer` (switch) |
| `3/0/170` | Jalousie - Auf/Ab - Elternbad - M12 - Jalousie Straße | Z.847 `cJalousieElternbadM12JalousieStrasse` (upDown), Z.869 `cJalousieLamellenElternbadM12JalousieStrasse` (switch) |
| `3/0/171` | Jalousie - Auf/Ab - Elternbad - M13 - Jalousie Garten | Z.848 `cJalousieElternbadM13JalousieGarten` (upDown), Z.870 `cJalousieLamellenElternbadM13JalousieGarten` (switch) |
| `3/0/172` | Jalousie - Auf/Ab Alle - Elternbad | Z.853 `cJalousieAlleElternbad` (upDown), Z.875 `cJalousieLamellenAlleElternbad` (switch) |
| `3/0/235` | Jalousie - Auf/Ab Erdgeschoss - Sonstiges | Z.850 `cJalousieErdgeschossSonstiges` (upDown), Z.872 `cJalousieLamellenErdgeschossSonstiges` (switch) |
| `3/0/236` | Jalousie - Auf/Ab Küche/Esszimmer - Sonstiges | Z.851 `cJalousieKuecheEsszimmerSonstiges` (upDown), Z.873 `cJalousieLamellenKuecheEsszimmerSonstiges` (switch) |
| `3/0/237` | Jalousie - Auf/Ab Obergeschoss - Sonstiges | Z.852 `cJalousieObergeschossSonstiges` (upDown), Z.874 `cJalousieLamellenObergeschossSonstiges` (switch) |
