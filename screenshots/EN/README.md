# User Interface — English (38 Screens + US Imperial Bonus)

[← Back to Project Home](../../README.md)

## 1. Boot, Wi-Fi OTA Update & Startup Refuel Prompt

| OTA Boot Countdown | Wi-Fi Update Mode | Receiving Firmware |
| :---: | :---: | :---: |
| ![Boot OTA](EN_01_boot_ota_countdown.png)<br>**01. Boot Hold Countdown**<br>Hold button for 3s at ignition on to enter OTA mode. | ![Mode OTA](EN_02_mode_ota.png)<br>**02. Wi-Fi AP Active**<br>Displays unique SSID, auto-generated password, and local URL. | ![Recv OTA](EN_03_ota_reception.png)<br>**03. Firmware Upload**<br>Live status while flashing the `.bin` file over Wi-Fi. |

| Splash Screen | Auto Refuel Detection |
| :---: | :---: |
| ![Splash](EN_04_splash.png)<br>**04. Boot Splash Screen**<br>CAN bus initialization at ignition on (`v7.0`). | ![Refuel Prompt](EN_05_ajout_essence.png)<br>**05. Fuel Added Prompt**<br>Triggered on startup after exiting reserve (60s auto-ignore timer). |

## 2. Fuel Gauge & Speed Subpage (Page 1)

| Full Tank (8.2 L) | Mid Level (5.2 L) | Standby & Sender Alert |
| :---: | :---: | :---: |
| ![Full](EN_06_p1_jauge_pleine.png)<br>**06. Normal Fuel Level**<br>Displays remaining liters, percentage, and green bar. | ![Mid](EN_07_p1_jauge_milieu.png)<br>**07. Intermediate Level**<br>Real-time tracking via ECU injector pulse width. | ![Standby](EN_08_p1_jauge_attente.png)<br>**08. Reserve Standby**<br>Freezes at 2.8 L in yellow until physical sender trips. |

| Reserve Active (1.8 L) | CAN Bus Fault | Subpage 1: Speed + Range |
| :---: | :---: | :---: |
| ![Reserve](EN_09_p1_jauge_reserve.png)<br>**09. Low Fuel Reserve**<br>Turns red with blinking banner below 2.7 L. | ![CAN Fault](EN_10_p1_defaut_can.png)<br>**10. CAN Communication Lost**<br>Alert after 5s silence showing last known fuel level. | ![Speed Range](EN_11_sous1_vitesse_auto.png)<br>**11. Giant Speed & Range**<br>Long press 2s on Page 1. Shows range when full tank is valid. |

| Subpage 1: Speed Only |
| :---: |
| ![Speed Only](EN_12_sous1_vitesse_seule.png)<br>**12. Giant Speed (Partial Fill)**<br>Hides range estimate when tank was not filled to 100%. |

## 3. Consumption, Range & Performance Chrono (Page 2)

| Riding Consumption (L/100) | Idle Consumption (L/h) | Engine Off / CAN OFF |
| :---: | :---: | :---: |
| ![Conso](EN_13_p2_conso_route.png)<br>**13. Moving Consumption**<br>Instant (L/100), 1-min average, and estimated range. | ![Idle](EN_14_p2_conso_ralenti.png)<br>**14. Idle Consumption**<br>Automatically switches to L/h below 3 km/h. | ![Off](EN_15_p2_conso_off.png)<br>**15. Engine Stopped**<br>Displays `---` when RPM is below 400. |

| Action Feedback Banner | Average Consumption Reset | Chrono Menu (Stopped) |
| :---: | :---: | :---: |
| ![Notif](EN_16_p2_conso_notif.png)<br>**16. Refuel / Calib. Feedback**<br>Temporary banner confirming refuel or reserve calibration. | ![Reset Avg](EN_17_p2_reset_moy.png)<br>**17. Average Reset**<br>Hold button for 2s on Page 2 to reset the 1-min average. | ![Chrono Menu](EN_18_sous2_chrono_menu.png)<br>**18. Run Selection**<br>Hold 5s while stopped (`<= 5 km/h`) to choose 0-100 or 400m. |

| Chrono Menu (Moving Lock) | Stop Required (Safety) | Chrono Armed & Ready |
| :---: | :---: | :---: |
| ![Chrono Gray](EN_19_sous2_chrono_menu_grise.png)<br>**19. Safety Lock While Moving**<br>Runs are grayed out above 5 km/h; only `BACK` remains active. | ![Stop](EN_20_sous2_chrono_stop.png)<br>**20. Vehicle Moving (`STOP`)**<br>Requires a full stop (`0 km/h`) to arm launch. | ![Ready](EN_21_sous2_chrono_pret.png)<br>**21. Armed & Ready**<br>Timer starts automatically the instant the bike moves. |

| Live 400m Run | Final 400m Result | Final 0–100 km/h Result |
| :---: | :---: | :---: |
| ![Run 400m](EN_22_sous2_chrono_course_400m.png)<br>**22. Live 400m Telemetry**<br>Elapsed time, distance counter, and real-time progress bar. | ![Res 400m](EN_23_sous2_chrono_res_400m.png)<br>**23. Final 400m Result**<br>Displays elapsed time and finish trap speed. | ![Res 100](EN_24_sous2_chrono_res_100.png)<br>**24. Final 0–100 km/h Result**<br>Displays acceleration time once target speed is reached. |

## 4. Refuel History, Settings & Speed Calibration (Page 3)

| Last 7 Refuels History | Settings Menu (Top) | Settings Menu (Bottom) |
| :---: | :---: | :---: |
| ![History](EN_25_p3_historique.png)<br>**25. Refuel History**<br>Logged volume and average consumption for last 7 fills. | ![Menu Top](EN_26_sous3_menu_haut.png)<br>**26. Settings (Options 1–5)**<br>Manual fill, night brightness, language, tank capacity, units. | ![Menu Bottom](EN_27_sous3_menu_bas.png)<br>**27. Settings (Options 4–8)**<br>Speed calibration, factory reset, and exit menu. |

| Settings (Moving Lock) | Active Parameter Edit | Night Brightness Preview |
| :---: | :---: | :---: |
| ![Menu Moving](EN_28_sous3_menu_roulant.png)<br>**28. Riding Safety Lock**<br>Above 5 km/h, options 2–7 gray out; only Manual Fill & Exit stay active. | ![Edit](EN_29_sous3_menu_edition.png)<br>**29. Edit Mode Active**<br>Green highlight: short click changes, long press saves. | ![Night](EN_30_sous3_luminosite_nuit.png)<br>**30. Live Night Backlight**<br>Adjust minimum night brightness directly on Page 1. |

| Speed Calib. (STREET Mode) | Speed Calib. (OFFROAD Alert) | Speed Calib. (5s Sampling) |
| :---: | :---: | :---: |
| ![Cal Street](EN_31_sous3_calib_vit_street.png)<br>**31. Speed Calib. Instructions**<br>Shows current factor and confirms `STREET` mode is active. | ![Cal Offroad](EN_32_sous3_calib_vit_offroad.png)<br>**32. OFFROAD Mode Warning**<br>Blocks calibration if `OFFROAD` mode is selected. | ![Cal Measure](EN_33_sous3_calib_vit_mesure.png)<br>**33. Live 5s Calibration**<br>Hold 100 km/h GPS and click left handlebar `ABS` button. |

| Speed Calib. Confirmed | Speed Calib. Canceled | Reset Confirmation (NO) |
| :---: | :---: | :---: |
| ![Cal OK](EN_34_sous3_calib_vit_ok.png)<br>**34. Calibration Saved**<br>Displays new speed correction factor before returning to Page 1. | ![Cal Cancel](EN_35_sous3_calib_vit_annule.png)<br>**35. Auto-Cancel on OFFROAD**<br>3s alert returning to Page 1 if riding while in `OFFROAD` mode. | ![Reset No](EN_36_sous3_confirm_non.png)<br>**36. Safety Confirmation**<br>Defaults to NO to prevent accidental data loss. |

| Reset Confirmation (YES) | Factory Reset Done |
| :---: | :---: |
| ![Reset Yes](EN_37_sous3_confirm_oui.png)<br>**37. Confirm Wipe**<br>YES highlighted in red to wipe settings and calibrations. | ![Reset Done](EN_38_sous3_reset_effectue.png)<br>**38. Reset Complete**<br>Restores factory defaults, speed factor, and injector calibration. |

---

## Bonus: US Imperial Units (`GAL` / `MPG` / `MPH`)

| Fuel Gauge (Gallons) | Subpage 1: Speed (`MPH` / `mi`) | Consumption (`MPG`) & Range (`mi`) |
| :---: | :---: | :---: |
| ![Imp Gauge](EN_IMP_01_p1_jauge_imp.png)<br>**Imperial Fuel Gauge**<br>Displays capacity and remaining fuel in US Gallons. | ![Imp Speed](EN_IMP_02_sous1_vitesse_imp.png)<br>**Imperial Speed Subpage**<br>Giant `MPH` readout with estimated range in miles. | ![Imp Conso](EN_IMP_03_p2_conso_imp.png)<br>**Imperial Consumption**<br>Displays instant/average in MPG and range in miles. |

| Chrono (`0–60 MPH` / `1/4 Mile`) | Speed Calib. (`60 MPH` GPS) | Speed Calib. Confirmed (`MPH`) |
| :---: | :---: | :---: |
| ![Imp Chrono](EN_IMP_04_sous2_chrono_imp.png)<br>**Imperial Performance Chrono**<br>Switches targets to 0–60 MPH and 1/4 Mile (1320 ft). | ![Imp Cal Run](EN_IMP_05_sous3_calib_mesure_imp.png)<br>**Imperial Speed Calibration**<br>5s GPS calibration at 60 MPH using the handlebar `ABS` button. | ![Imp Cal OK](EN_IMP_06_sous3_calib_ok_imp.png)<br>**Imperial Calibration Saved**<br>Confirms new correction factor and returns to Page 1. 