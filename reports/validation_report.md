# KNX ↔ openHAB Validierungsbericht (Hausbau)

- **ETS-Quelle:** `Barsinghausen.knxproj` (ETS `5.7.1428.39779`, GUID `83bbc196-e8ef-461a-afd5-ff924335f999`)
- **openHAB-Quelle:** `C:\smarthomestudio.tech\04-Instanzen\Privat\Barsinghausen\BarsinghausenOpenhab\things\knx.things`

## Zusammenfassung

| Kennzahl | Wert |
| :--- | ---: |
| Gruppenadressen in ETS | 1601 |
| Aktive GA-Referenzen in `knx.things` | 1046 (1024 eindeutige GAs) |
| **In `knx.things` genutzt, aber NICHT in ETS vorhanden** | **0** |
| **DPT-Abweichungen (ETS vs. `knx.things`)** | **94** |
| In `knx.things` genutzt, aber in ETS ohne verknüpftes Gerät | 58 |
| Mehrfach in `knx.things` referenzierte GAs | 22 |

## 1. GAs in `knx.things`, die NICHT in der ETS existieren

Keine Auffälligkeiten – alle in `knx.things` verwendeten GAs existieren im ETS-Projekt.

## 2. DPT-Abweichungen (ETS vs. `knx.things`)

| Zeile | Channel | GA | ETS-Name | DPT (openHAB) | DPT (ETS) |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 22 | `cSensorenKontaktVorratsraumR19Fensterkontakt` | `8/5/115` | Sensoren - Kontakt - Vorratsraum - R19 - Fensterkontakt | `1.009` | `1.001` |
| 39 | `cSensorenKontaktSonstigesSig1Hebeanlage` | `8/5/236` | Sensoren - Kontakt - Sonstiges - Sig1 - Hebeanlage | `1.009` | `1.001` |
| 89 | `cSensorenFeuchteElternbadSen11Multisensor` | `8/1/170` | Sensoren - Feuchte - Elternbad - Sen11 - Multisensor | `9.001` | `9.007` |
| 90 | `cSensorenFeuchteKinderbadSen26Multisensor` | `8/1/145` | Sensoren - Feuchte - Kinderbad - Sen26 - Multisensor | `9.001` | `9.007` |
| 91 | `cSensorenFeuchteRuheraumSen17Multisensor` | `8/1/15` | Sensoren - Feuchte - Ruheraum - Sen17 - Multisensor | `9.001` | `9.007` |
| 92 | `cSensorenFeuchteWohnzimmerNetatmo` | `8/1/80` | Sensoren - Feuchte - Wohnzimmer - Netatmo | `9.001` | `9.007` |
| 93 | `cSensorenFeuchteSchlafzimmerNetatmo` | `8/1/155` | Sensoren - Feuchte - Schlafzimmer - Netatmo | `9.001` | `9.007` |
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
| 754 | `cMelderSperrenElternbadB10Praesenzmelder` | `7/3/170` | Melder - Sperren - Elternbad - B10 - Präsenzmelder | `1.001` | `1.003` |
| 762 | `cMelderSperrenRuheraumB13Praesenzmelder` | `7/3/15` | Melder - Sperren - Ruheraum- B13 - Präsenzmelder | `1.001` | `1.003` |
| 789 | `cMelderSperrenFlurB1Praesenzmelder` | `7/3/45` | Melder - Sperren - Flur - B1 - Präsenzmelder | `1.001` | `1.003` |
| 832 | `cJalousieGaestetoiletteM1Jalousie` | `3/2/75` | Jalousie - Lamellenverstellung/Stop - Gästetoilette - M1 - Jalousie | `1.010` | `1.001` |
| 834 | `cJalousieWohnzimmerM2JalousieStrasse` | `3/2/80` | Jalousie - Lamellenverstellung/Stop - Wohnzimmer - M2 - Jalousie Straße | `1.010` | `1.001` |
| 835 | `cJalousieWohnzimmerM3JalousieGartenStrasse` | `3/2/81` | Jalousie - Lamellenverstellung/Stop - Wohnzimmer - M3 - Jalousie Garten Straße | `1.010` | `1.001` |
| 836 | `cJalousieWohnzimmerM4JalousieGartenTerrasse` | `3/2/82` | Jalousie - Lamellenverstellung/Stop - Wohnzimmer - M4 - Jalousie Garten Terrasse | `1.010` | `1.001` |
| 837 | `cJalousieWohnzimmerM5JalousieTerrasse` | `3/2/83` | Jalousie - Lamellenverstellung/Stop - Wohnzimmer - M5 - Jalousie Terrasse | `1.010` | `1.001` |
| 838 | `cJalousieEsszimmerM6Jalousie` | `3/2/110` | Jalousie - Lamellenverstellung/Stop - Esszimmer - M6 - Jalousie | `1.010` | `1.001` |
| 839 | `cJalousieKuecheM7Jalousie` | `3/2/95` | Jalousie - Lamellenverstellung/Stop - Küche - M7 - Jalousie | `1.010` | `1.001` |
| 840 | `cJalousieVorratsraumM8Jalousie` | `3/2/115` | Jalousie - Lamellenverstellung/Stop - Vorratsraum - M8 - Jalousie | `1.010` | `1.001` |
| 841 | `cJalousieSchlafzimmerM14JalousieGarten` | `3/2/155` | Jalousie - Lamellenverstellung/Stop - Schlafzimmer - M14 - Jalousie Garten | `1.010` | `1.001` |
| 842 | `cJalousieSchlafzimmerM15JalousieTerrasse` | `3/2/156` | Jalousie - Lamellenverstellung/Stop - Schlafzimmer - M15 - Jalousie Terrasse | `1.010` | `1.001` |
| 843 | `cJalousieGalerieM9Jalousie` | `3/2/125` | Jalousie - Lamellenverstellung/Stop - Galerie - M9 - Jalousie | `1.010` | `1.001` |
| 844 | `cJalousieKinderzimmerM10Jalousie` | `3/2/135` | Jalousie - Lamellenverstellung/Stop - Kinderzimmer - M10 - Jalousie | `1.010` | `1.001` |
| 845 | `cJalousieKinderbadM11Jalousie` | `3/2/145` | Jalousie - Lamellenverstellung/Stop - Kinderbad - M11 - Jalousie | `1.010` | `1.001` |
| 846 | `cJalousieElternbadM12JalousieStrasse` | `3/2/170` | Jalousie - Lamellenverstellung/Stop - Elternbad - M12 - Jalousie Straße | `1.010` | `1.001` |
| 847 | `cJalousieElternbadM13JalousieGarten` | `3/2/171` | Jalousie - Lamellenverstellung/Stop - Elternbad - M13 - Jalousie Garten | `1.010` | `1.001` |
| 848 | `cJalousieAlleWohnzimmer` | `3/2/84` | Jalousie - Lamellenverstellung/Stop Alle - Wohnzimmer | `1.010` | `1.001` |
| 849 | `cJalousieErdgeschossSonstiges` | `3/2/235` | Jalousie - Lamellenverstellung/Stop Erdgeschoss - Sonstiges | `1.010` | `1.001` |
| 850 | `cJalousieKuecheEsszimmerSonstiges` | `3/2/236` | Jalousie - Lamellenverstellung/Stop Küche/Esszimmer - Sonstiges | `1.010` | `1.001` |
| 851 | `cJalousieObergeschossSonstiges` | `3/2/237` | Jalousie - Lamellenverstellung/Stop Obergeschoss - Sonstiges | `1.010` | `1.001` |
| 852 | `cJalousieAlleElternbad` | `3/2/172` | Jalousie - Lamellenverstellung/Stop Alle - Elternbad | `1.010` | `1.001` |
| 853 | `cJalousieAlleSchlafzimmer` | `3/2/157` | Jalousie - Lamellenverstellung/Stop Alle - Schlafzimmer | `1.010` | `1.001` |
| 854 | `cJalousieGartenWohnzimmer` | `3/2/85` | Jalousie - Lamellenverstellung/Stop Garten - Wohnzimmer | `1.010` | `1.001` |
| 855 | `cJalousieLamellenGaestetoiletteM1Jalousie` | `3/0/75` | Jalousie - Auf/Ab - Gästetoilette - M1 - Jalousie | `1.001` | `1.008` |
| 856 | `cJalousieLamellenWohnzimmerM2JalousieStrasse` | `3/0/80` | Jalousie - Auf/Ab - Wohnzimmer - M2 - Jalousie Straße | `1.001` | `1.008` |
| 857 | `cJalousieLamellenWohnzimmerM3JalousieGartenStrasse` | `3/0/81` | Jalousie - Auf/Ab - Wohnzimmer - M3 - Jalousie Garten Straße | `1.001` | `1.008` |
| 858 | `cJalousieLamellenWohnzimmerM4JalousieGartenTerrasse` | `3/0/82` | Jalousie - Auf/Ab - Wohnzimmer - M4 - Jalousie Garten Terrasse | `1.001` | `1.008` |
| 859 | `cJalousieLamellenWohnzimmerM5JalousieTerrasse` | `3/0/83` | Jalousie - Auf/Ab - Wohnzimmer - M5 - Jalousie Terrasse | `1.001` | `1.008` |
| 860 | `cJalousieLamellenEsszimmerM6Jalousie` | `3/0/110` | Jalousie - Auf/Ab - Esszimmer - M6 - Jalousie | `1.001` | `1.008` |
| 861 | `cJalousieLamellenKuecheM7Jalousie` | `3/0/95` | Jalousie - Auf/Ab - Küche - M7 - Jalousie | `1.001` | `1.008` |
| 862 | `cJalousieLamellenVorratsraumM8Jalousie` | `3/0/115` | Jalousie - Auf/Ab - Vorratsraum - M8 - Jalousie | `1.001` | `1.008` |
| 863 | `cJalousieLamellenSchlafzimmerM14JalousieGarten` | `3/0/155` | Jalousie - Auf/Ab - Schlafzimmer - M14 - Jalousie Garten | `1.001` | `1.008` |
| 864 | `cJalousieLamellenSchlafzimmerM15JalousieTerrasse` | `3/0/156` | Jalousie - Auf/Ab - Schlafzimmer - M15 - Jalousie Terrasse | `1.001` | `1.008` |
| 865 | `cJalousieLamellenGalerieM9Jalousie` | `3/0/125` | Jalousie - Auf/Ab - Galerie - M9 - Jalousie | `1.001` | `1.008` |
| 866 | `cJalousieLamellenKinderzimmerM10Jalousie` | `3/0/135` | Jalousie - Auf/Ab - Kinderzimmer - M10 - Jalousie | `1.001` | `1.008` |
| 867 | `cJalousieLamellenKinderbadM11Jalousie` | `3/0/145` | Jalousie - Auf/Ab - Kinderbad - M11 - Jalousie | `1.001` | `1.008` |
| 868 | `cJalousieLamellenElternbadM12JalousieStrasse` | `3/0/170` | Jalousie - Auf/Ab - Elternbad - M12 - Jalousie Straße | `1.001` | `1.008` |
| 869 | `cJalousieLamellenElternbadM13JalousieGarten` | `3/0/171` | Jalousie - Auf/Ab - Elternbad - M13 - Jalousie Garten | `1.001` | `1.008` |
| 870 | `cJalousieLamellenAlleWohnzimmer` | `3/0/84` | Jalousie - Auf/Ab Alle - Wohnzimmer | `1.001` | `1.008` |
| 871 | `cJalousieLamellenErdgeschossSonstiges` | `3/0/235` | Jalousie - Auf/Ab Erdgeschoss - Sonstiges | `1.001` | `1.008` |
| 872 | `cJalousieLamellenKuecheEsszimmerSonstiges` | `3/0/236` | Jalousie - Auf/Ab Küche/Esszimmer - Sonstiges | `1.001` | `1.008` |
| 873 | `cJalousieLamellenObergeschossSonstiges` | `3/0/237` | Jalousie - Auf/Ab Obergeschoss - Sonstiges | `1.001` | `1.008` |
| 874 | `cJalousieLamellenAlleElternbad` | `3/0/172` | Jalousie - Auf/Ab Alle - Elternbad | `1.001` | `1.008` |
| 875 | `cJalousieLamellenAlleSchlafzimmer` | `3/0/157` | Jalousie - Auf/Ab Alle - Schlafzimmer | `1.001` | `1.008` |
| 876 | `cJalousieLamellenGartenWohnzimmer` | `3/0/85` | Jalousie - Auf/Ab Garten - Wohnzimmer | `1.001` | `1.008` |
| 878 | `cJalousieBeschattungDiagnoseEG` | `3/1/235` | Jalousie - Beschattung - Diagnose EG | `16.001` | `16.000` |
| 879 | `cJalousieBeschattungDiagnoseOG` | `3/1/236` | Jalousie - Beschattung - Diagnose OG | `16.001` | `16.000` |
| 911 | `cJalousieBeschattungSperrenZentral` | `3/1/237` | Jalousie - Beschattung - Zentral Sperren | `1.001` | `1.003` |
| 961 | `cJalousieSonstigesDiagnoseWohnzimmerM2JalousieStrasse` | `3/7/80` | Jalousie - Sonstiges - Diagnose - Wohnzimmer - M2 - Jalousie Straße | `16.001` | `16.000` |
| 962 | `cJalousieSonstigesDiagnoseWohnzimmerM3JalousieGartenStrasse` | `3/7/81` | Jalousie - Sonstiges - Diagnose - Wohnzimmer - M3 - Jalousie Garten Straße | `16.001` | `16.000` |
| 963 | `cJalousieSonstigesDiagnoseWohnzimmerM4JalousieGartenTerrasse` | `3/7/82` | Jalousie - Sonstiges - Diagnose - Wohnzimmer - M4 - Jalousie Garten Terrasse | `16.001` | `16.000` |
| 964 | `cJalousieSonstigesDiagnoseWohnzimmerM5JalousieTerrasse` | `3/7/83` | Jalousie - Sonstiges - Diagnose - Wohnzimmer - M5 - Jalousie Terrasse | `16.001` | `16.000` |
| 965 | `cJalousieSonstigesDiagnoseGaestetoiletteM1Jalousie` | `3/7/75` | Jalousie - Sonstiges - Diagnose - Gästetoilette - M1 - Jalousie | `16.001` | `16.000` |
| 966 | `cJalousieSonstigesDiagnoseEsszimmerM6Jalousie` | `3/7/110` | Jalousie - Sonstiges - Diagnose - Esszimmer - M6 - Jalousie | `16.001` | `16.000` |
| 967 | `cJalousieSonstigesDiagnoseKuecheM7Jalousie` | `3/7/95` | Jalousie - Sonstiges - Diagnose - Küche - M7 - Jalousie | `16.001` | `16.000` |
| 968 | `cJalousieSonstigesDiagnoseVorratsraumM8Jalousie` | `3/7/115` | Jalousie - Sonstiges - Diagnose - Vorratsraum - M8 - Jalousie | `16.001` | `16.000` |
| 969 | `cJalousieSonstigesDiagnoseSchlafzimmerM14JalousieGarten` | `3/7/155` | Jalousie - Sonstiges - Diagnose - Schlafzimmer - M14 - Jalousie Garten | `16.001` | `16.000` |
| 970 | `cJalousieSonstigesDiagnoseSchlafzimmerM15JalousieTerrasse` | `3/7/156` | Jalousie - Sonstiges - Diagnose - Schlafzimmer - M15 - Jalousie Terrasse | `16.001` | `16.000` |
| 971 | `cJalousieSonstigesDiagnoseGalerieM9Jalousie` | `3/7/125` | Jalousie - Sonstiges - Diagnose - Galerie - M9 - Jalousie | `16.001` | `16.000` |
| 972 | `cJalousieSonstigesDiagnoseKinderzimmerM10Jalousie` | `3/7/135` | Jalousie - Sonstiges - Diagnose - Kinderzimmer - M10 - Jalousie | `16.001` | `16.000` |
| 973 | `cJalousieSonstigesDiagnoseKinderbadM11Jalousie` | `3/7/145` | Jalousie - Sonstiges - Diagnose - Kinderbad - M11 - Jalousie | `16.001` | `16.000` |
| 974 | `cJalousieSonstigesDiagnoseElternbadM12JalousieStrasse` | `3/7/170` | Jalousie - Sonstiges - Diagnose - Elternbad - M12 - Jalousie Straße | `16.001` | `16.000` |
| 975 | `cJalousieSonstigesDiagnoseElternbadM13JalousieGarten` | `3/7/171` | Jalousie - Sonstiges - Diagnose - Elternbad - M13 - Jalousie Garten | `16.001` | `16.000` |
| 977 | `cJalousieSonstigesReferenzfahrtEG` | `3/7/235` | Jalousie - Sonstiges - Referenzfahrt EG | `1.001` | `1.008` |
| 978 | `cJalousieSonstigesReferenzfahrtOG` | `3/7/236` | Jalousie - Sonstiges - Referenzfahrt OG | `1.001` | `1.008` |
| 980 | `cJalousieSonstigesWindalarm` | `3/7/238` | Jalousie - Sonstiges - Windalarm | `1.001` | `1.005` |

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
| 672 | `cSzenenStatusSzene4` | `10/1/4` | Szenen - Status Szene 4 |
| 673 | `cSzenenStatusSzene5` | `10/1/5` | Szenen - Status Szene 5 |
| 674 | `cSzenenStatusSzene6` | `10/1/6` | Szenen - Status Szene 6 |
| 678 | `cSzenenStatusSzene10` | `10/1/10` | Szenen - Status Szene 10 |
| 686 | `cSzenenStatusSzene18` | `10/1/18` | Szenen - Status Szene 18 |
| 689 | `cSzenenStatusSzene21` | `10/1/21` | Szenen - Status Szene 21 |
| 690 | `cSzenenStatusSzene22` | `10/1/22` | Szenen - Status Szene 22 |
| 691 | `cSzenenStatusSzene23` | `10/1/23` | Szenen - Status Szene 23 |
| 692 | `cSzenenStatusSzene24` | `10/1/24` | Szenen - Status Szene 24 |
| 693 | `cSzenenStatusSzene25` | `10/1/25` | Szenen - Status Szene 25 |
| 698 | `cSzenenStatusSzene30` | `10/1/30` | Szenen - Status Szene 30 |
| 701 | `cSzenenStatusSzene33` | `10/1/33` | Szenen - Status Szene 33 |
| 713 | `cSzenenStatusSzene45` | `10/1/45` | Szenen - Status Szene 45 |
| 714 | `cSzenenStatusSzene46` | `10/1/46` | Szenen - Status Szene 46 |
| 716 | `cSzenenStatusSzene48` | `10/1/48` | Szenen - Status Szene 48 |
| 720 | `cSzenenStatusSzene52` | `10/1/52` | Szenen - Status Szene 52 |
| 721 | `cSzenenStatusSzene53` | `10/1/53` | Szenen - Status Szene 53 |
| 744 | `cMelderBewegungEingangsbereichDoorbird` | `7/1/181` | Melder - Kamera - Eingangsbereich - Doorbird - Bewegungsmelder |
| 764 | `cMelderSperrenKellertreppeB11BewegungsmelderTreppe` | `7/3/7` | Melder - Sperren - Kellertreppe - B11 - Bewegungsmelder Treppe |
| 768 | `cMelderSperrenKellertreppeB12Praesenzmelder` | `7/3/8` | Melder - Sperren - Kellertreppe - B12 - Präsenzmelder |
| 776 | `cMelderSperrenSchlafzimmerB9PraesenzmelderBett` | `7/3/156` | Melder - Sperren - Schlafzimmer - B9 - Präsenzmelder Bett |
| 784 | `cMelderSperrenGaestetoiletteB3Praesenzmelder` | `7/3/75` | Melder - Sperren - Gästetoilette - B3 - Präsenzmelder |

## 4. Mehrfach in `knx.things` referenzierte GAs (Prüfliste)

| GA | ETS-Name | Referenzen in `knx.things` |
| :--- | :--- | :--- |
| `3/0/75` | Jalousie - Auf/Ab - Gästetoilette - M1 - Jalousie | Z.832 `cJalousieGaestetoiletteM1Jalousie` (upDown), Z.855 `cJalousieLamellenGaestetoiletteM1Jalousie` (switch) |
| `3/0/80` | Jalousie - Auf/Ab - Wohnzimmer - M2 - Jalousie Straße | Z.834 `cJalousieWohnzimmerM2JalousieStrasse` (upDown), Z.856 `cJalousieLamellenWohnzimmerM2JalousieStrasse` (switch) |
| `3/0/81` | Jalousie - Auf/Ab - Wohnzimmer - M3 - Jalousie Garten Straße | Z.835 `cJalousieWohnzimmerM3JalousieGartenStrasse` (upDown), Z.857 `cJalousieLamellenWohnzimmerM3JalousieGartenStrasse` (switch) |
| `3/0/82` | Jalousie - Auf/Ab - Wohnzimmer - M4 - Jalousie Garten Terrasse | Z.836 `cJalousieWohnzimmerM4JalousieGartenTerrasse` (upDown), Z.858 `cJalousieLamellenWohnzimmerM4JalousieGartenTerrasse` (switch) |
| `3/0/83` | Jalousie - Auf/Ab - Wohnzimmer - M5 - Jalousie Terrasse | Z.837 `cJalousieWohnzimmerM5JalousieTerrasse` (upDown), Z.859 `cJalousieLamellenWohnzimmerM5JalousieTerrasse` (switch) |
| `3/0/84` | Jalousie - Auf/Ab Alle - Wohnzimmer | Z.848 `cJalousieAlleWohnzimmer` (upDown), Z.870 `cJalousieLamellenAlleWohnzimmer` (switch) |
| `3/0/85` | Jalousie - Auf/Ab Garten - Wohnzimmer | Z.854 `cJalousieGartenWohnzimmer` (upDown), Z.876 `cJalousieLamellenGartenWohnzimmer` (switch) |
| `3/0/95` | Jalousie - Auf/Ab - Küche - M7 - Jalousie | Z.839 `cJalousieKuecheM7Jalousie` (upDown), Z.861 `cJalousieLamellenKuecheM7Jalousie` (switch) |
| `3/0/110` | Jalousie - Auf/Ab - Esszimmer - M6 - Jalousie | Z.838 `cJalousieEsszimmerM6Jalousie` (upDown), Z.860 `cJalousieLamellenEsszimmerM6Jalousie` (switch) |
| `3/0/115` | Jalousie - Auf/Ab - Vorratsraum - M8 - Jalousie | Z.840 `cJalousieVorratsraumM8Jalousie` (upDown), Z.862 `cJalousieLamellenVorratsraumM8Jalousie` (switch) |
| `3/0/125` | Jalousie - Auf/Ab - Galerie - M9 - Jalousie | Z.843 `cJalousieGalerieM9Jalousie` (upDown), Z.865 `cJalousieLamellenGalerieM9Jalousie` (switch) |
| `3/0/135` | Jalousie - Auf/Ab - Kinderzimmer - M10 - Jalousie | Z.844 `cJalousieKinderzimmerM10Jalousie` (upDown), Z.866 `cJalousieLamellenKinderzimmerM10Jalousie` (switch) |
| `3/0/145` | Jalousie - Auf/Ab - Kinderbad - M11 - Jalousie | Z.845 `cJalousieKinderbadM11Jalousie` (upDown), Z.867 `cJalousieLamellenKinderbadM11Jalousie` (switch) |
| `3/0/155` | Jalousie - Auf/Ab - Schlafzimmer - M14 - Jalousie Garten | Z.841 `cJalousieSchlafzimmerM14JalousieGarten` (upDown), Z.863 `cJalousieLamellenSchlafzimmerM14JalousieGarten` (switch) |
| `3/0/156` | Jalousie - Auf/Ab - Schlafzimmer - M15 - Jalousie Terrasse | Z.842 `cJalousieSchlafzimmerM15JalousieTerrasse` (upDown), Z.864 `cJalousieLamellenSchlafzimmerM15JalousieTerrasse` (switch) |
| `3/0/157` | Jalousie - Auf/Ab Alle - Schlafzimmer | Z.853 `cJalousieAlleSchlafzimmer` (upDown), Z.875 `cJalousieLamellenAlleSchlafzimmer` (switch) |
| `3/0/170` | Jalousie - Auf/Ab - Elternbad - M12 - Jalousie Straße | Z.846 `cJalousieElternbadM12JalousieStrasse` (upDown), Z.868 `cJalousieLamellenElternbadM12JalousieStrasse` (switch) |
| `3/0/171` | Jalousie - Auf/Ab - Elternbad - M13 - Jalousie Garten | Z.847 `cJalousieElternbadM13JalousieGarten` (upDown), Z.869 `cJalousieLamellenElternbadM13JalousieGarten` (switch) |
| `3/0/172` | Jalousie - Auf/Ab Alle - Elternbad | Z.852 `cJalousieAlleElternbad` (upDown), Z.874 `cJalousieLamellenAlleElternbad` (switch) |
| `3/0/235` | Jalousie - Auf/Ab Erdgeschoss - Sonstiges | Z.849 `cJalousieErdgeschossSonstiges` (upDown), Z.871 `cJalousieLamellenErdgeschossSonstiges` (switch) |
| `3/0/236` | Jalousie - Auf/Ab Küche/Esszimmer - Sonstiges | Z.850 `cJalousieKuecheEsszimmerSonstiges` (upDown), Z.872 `cJalousieLamellenKuecheEsszimmerSonstiges` (switch) |
| `3/0/237` | Jalousie - Auf/Ab Obergeschoss - Sonstiges | Z.851 `cJalousieObergeschossSonstiges` (upDown), Z.873 `cJalousieLamellenObergeschossSonstiges` (switch) |
