# Benutzeroberfläche — Deutsch (38 Bildschirme + US-Imperial Bonus)

[← Zurück zur Projektübersicht](../../README.md)

## 1. Systemstart, WLAN-OTA-Update & Tankabfrage

| OTA-Countdown beim Start | WLAN-Update-Modus | Firmware-Empfang |
| :---: | :---: | :---: |
| ![Boot OTA](DE_01_boot_ota_countdown.png)<br>**01. Start-Countdown**<br>Taste beim Einschalten der Zündung 3s gedrückt halten. | ![Mode OTA](DE_02_mode_ota.png)<br>**02. WLAN-AP aktiv**<br>Zeigt eindeutige SSID, Passwort und lokale URL an. | ![Recv OTA](DE_03_ota_reception.png)<br>**03. Firmware-Upload**<br>Live-Status beim Übertragen der `.bin`-Datei über WLAN. |

| Startbildschirm | Automatische Tankerkennung |
| :---: | :---: |
| ![Splash](DE_04_splash.png)<br>**04. Startbildschirm**<br>CAN-Bus-Initialisierung beim Einschalten (`v7.0`). | ![Refuel Prompt](DE_05_ajout_essence.png)<br>**05. Tankabfrage beim Start**<br>Erscheint nach Verlassen der Reserve (60s-Timer). |

## 2. Tankanzeige & Tempo-Unterseite (Seite 1)

| Voller Tank (8.2 L) | Mittlerer Stand (5.2 L) | Standby & Geber-Warnung |
| :---: | :---: | :---: |
| ![Full](DE_06_p1_jauge_pleine.png)<br>**06. Normaler Füllstand**<br>Zeigt Restliter, Prozentwert und grünen Balken an. | ![Mid](DE_07_p1_jauge_milieu.png)<br>**07. Zwischenstand**<br>Echtzeit-Berechnung über ECU-Einspritzzeiten. | ![Standby](DE_08_p1_jauge_attente.png)<br>**08. Reserve-Standby**<br>Friert gelb bei 2.8 L ein, bis der Tankgeber schaltet. |

| Reserve aktiv (1.8 L) | CAN-Bus-Störung | Unterseite 1: Tempo + Reichweite |
| :---: | :---: | :---: |
| ![Reserve](DE_09_p1_jauge_reserve.png)<br>**09. Kraftstoffreserve**<br>Wechselt unter 2.7 L auf Rot mit blinkendem Banner. | ![CAN Fault](DE_10_p1_defaut_can.png)<br>**10. CAN-Kommunikationsfehler**<br>Warnung nach 5s Funkstille mit letztem bekannten Stand. | ![Speed Range](DE_11_sous1_vitesse_auto.png)<br>**11. Großtempo & Reichweite**<br>2s lang drücken auf Seite 1. Zeigt Reichweite bei 100 %-Füllung. |

| Unterseite 1: Nur Tempo |
| :---: |
| ![Speed Only](DE_12_sous1_vitesse_seule.png)<br>**12. Großtempo (Teilbetankung)**<br>Blendet Reichweite aus, wenn nicht zu 100 % getankt wurde. |

## 3. Verbrauch, Reichweite & Performance-Chrono (Seite 2)

| Fahrverbrauch (L/100) | Leerlaufverbrauch (L/h) | Motor aus / CAN OFF |
| :---: | :---: | :---: |
| ![Conso](DE_13_p2_conso_route.png)<br>**13. Verbrauch während der Fahrt**<br>Aktuell (L/100), 1-Min-Schnitt und Restreichweite. | ![Idle](DE_14_p2_conso_ralenti.png)<br>**14. Leerlaufverbrauch**<br>Schaltet unter 3 km/h automatisch auf L/h um. | ![Off](DE_15_p2_conso_off.png)<br>**15. Motor gestoppt**<br>Zeigt `---` bei Drehzahlen unter 400 U/min. |

| Status-Benachrichtigung | Durchschnittsverbrauch Reset | Chrono-Menü (im Stand) |
| :---: | :---: | :---: |
| ![Notif](DE_16_p2_conso_notif.png)<br>**16. Aktionsbestätigung**<br>Temporäres Banner für Tanken oder Reservekalibrierung. | ![Reset Avg](DE_17_p2_reset_moy.png)<br>**17. Durchschnitt zurückgesetzt**<br>2s drücken auf Seite 2 setzt den 1-Min-Schnitt zurück. | ![Chrono Menu](DE_18_sous2_chrono_menu.png)<br>**18. Laufauswahl**<br>Im Stand (`<= 5 km/h`) 5s drücken für 0–100 oder 400m. |

| Chrono-Menü (gesperrt in Fahrt) | Halt erforderlich (`STOP`) | Chrono scharf (`BEREIT!`) |
| :---: | :---: | :---: |
| ![Chrono Gray](DE_19_sous2_chrono_menu_grise.png)<br>**19. Fahrsicherheitssperre**<br>Läufe über 5 km/h ausgegraut; nur `ZURUECK` bleibt aktiv. | ![Stop](DE_20_sous2_chrono_stop.png)<br>**20. Fahrzeug bewegt sich (`STOP`)**<br>Erfordert kompletten Stillstand (`0 km/h`) zum Scharfschalten. | ![Ready](DE_21_sous2_chrono_pret.png)<br>**21. Startbereit**<br>Zeitmessung startet automatisch beim Anfahren. |

| Live-400m-Sprint | Endergebnis 400m | Endergebnis 0–100 km/h |
| :---: | :---: | :---: |
| ![Run 400m](DE_22_sous2_chrono_course_400m.png)<br>**22. Live-400m-Telemetrie**<br>Verstrichene Zeit, Distanzzähler und Fortschrittsbalken. | ![Res 400m](DE_23_sous2_chrono_res_400m.png)<br>**23. 400m-Endergebnis**<br>Zeigt Gesamtzeit und Zielgeschwindigkeit an. | ![Res 100](DE_24_sous2_chrono_res_100.png)<br>**24. 0–100 km/h Endergebnis**<br>Zeigt Beschleunigungszeit bei Erreichen der Zielgeschwindigkeit. |

## 4. Tankverlauf, Optionen & Tempo-Kalibrierung (Seite 3)

| Verlauf der letzten 7 Tankungen | Optionsmenü (Oben) | Optionsmenü (Unten) |
| :---: | :---: | :---: |
| ![History](DE_25_p3_historique.png)<br>**25. Tankverlauf**<br>Menge und Durchschnittsverbrauch der letzten 7 Tankungen. | ![Menu Top](DE_26_sous3_menu_haut.png)<br>**26. Optionen (1–5)**<br>Manuelles Tanken, Nachthelligkeit, Sprache, Tankgröße, Einheiten. | ![Menu Bottom](DE_27_sous3_menu_bas.png)<br>**27. Optionen (4–8)**<br>Tempo-Kalibrierung, Werksreset und Menü beenden. |

| Optionen (gesperrt in Fahrt) | Aktive Parameterbearbeitung | Nachthelligkeit-Vorschau |
| :---: | :---: | :---: |
| ![Menu Moving](DE_28_sous3_menu_roulant.png)<br>**28. Fahrsicherheitssperre**<br>Über 5 km/h sind Optionen 2–7 ausgegraut; Tanken & Beenden aktiv. | ![Edit](DE_29_sous3_menu_edition.png)<br>**29. Bearbeitungsmodus**<br>Grün hinterlegt: kurz klicken ändert, lang speichert. | ![Night](DE_30_sous3_luminosite_nuit.png)<br>**30. Live-Nachthelligkeit**<br>Minimale Nachthelligkeit direkt auf Seite 1 einstellen. |

| Tempo-Kalib. (STREET-Modus) | Tempo-Kalib. (OFFROAD-Warnung) | Tempo-Kalib. (5s-Messung) |
| :---: | :---: | :---: |
| ![Cal Street](DE_31_sous3_calib_vit_street.png)<br>**31. Kalibrierungsanleitung**<br>Zeigt aktuellen Faktor und bestätigt `STREET`-Modus. | ![Cal Offroad](DE_32_sous3_calib_vit_offroad.png)<br>**32. OFFROAD-Modus-Warnung**<br>Sperrt Kalibrierung, solange `OFFROAD` aktiv ist. | ![Cal Measure](DE_33_sous3_calib_vit_mesure.png)<br>**33. 5-Sekunden-Messung**<br>100 km/h GPS halten und linke Lenker-`ABS`-Taste drücken. |

| Kalibrierung bestätigt | Kalibrierung abgebrochen | Reset-Bestätigung (NEIN) |
| :---: | :---: | :---: |
| ![Cal OK](DE_34_sous3_calib_vit_ok.png)<br>**34. Kalibrierung gespeichert**<br>Zeigt neuen Korrekturfaktor vor Rückkehr zu Seite 1. | ![Cal Cancel](DE_35_sous3_calib_vit_annule.png)<br>**35. Auto-Abbruch bei OFFROAD**<br>3s-Warnung und Rückkehr zu Seite 1 bei Fahrt im `OFFROAD`-Modus. | ![Reset No](DE_36_sous3_confirm_non.png)<br>**36. Sicherheitsabfrage**<br>Standardmäßig auf NEIN gegen versehentliches Löschen. |

| Reset-Bestätigung (JA) | Werksreset abgeschlossen |
| :---: | :---: |
| ![Reset Yes](DE_37_sous3_confirm_oui.png)<br>**37. Löschen bestätigen**<br>JA rot markiert zum Zurücksetzen aller Daten. | ![Reset Done](DE_38_sous3_reset_effectue.png)<br>**38. Reset abgeschlossen**<br>Stellt Werkseinstellungen, Tempo- und Düsenfaktor wieder her. |