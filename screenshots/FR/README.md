# User Interface — French Version (28 Screens)

[← Back to Project Home](/README.md)

## 1. Boot & Fuel Gauge (Page 1)

| Splash Screen | Full Tank (8.2 L) | Mid Level (5.2 L) |
| :---: | :---: | :---: |
| ![Splash](/screenshots/FR/FR_01_splash.png)<br>**01. Boot Splash Screen**<br>CAN bus initialization at ignition on. | ![Full](/screenshots/FR/FR_02_jauge_pleine.png)<br>**02. Normal Fuel Level**<br>Displays remaining liters, percentage, and green bar. | ![Mid](/screenshots/FR/FR_14_jauge_milieu.png)<br>**03. Intermediate Level**<br>Real-time tracking via ECU injector pulse width. |

| Standby & Sender Alert | Reserve Active (1.8 L) | CAN Bus Fault |
| :---: | :---: | :---: |
| ![Standby](/screenshots/FR/FR_03_jauge_attente.png)<br>**04. Reserve Standby**<br>Freezes at 2.8 L in yellow until physical sender trips. | ![Reserve](/screenshots/FR/FR_04_jauge_reserve.png)<br>**05. Low Fuel Reserve**<br>Turns red with blinking banner below 2.7 L. | ![CAN Fault](/screenshots/FR/FR_05_defaut_can.png)<br>**06. CAN Communication Lost**<br>Alert after 5s silence showing last known fuel level. |

## 2. Consumption, Range & Performance Chrono (Page 2)

| Riding Consumption (L/100) | Idle Consumption (L/h) | Engine Off / CAN OFF |
| :---: | :---: | :---: |
| ![Conso](/screenshots/FR/FR_06_conso.png)<br>**07. Moving Consumption**<br>Instant (L/100), 1-min average, and estimated range. | ![Idle](/screenshots/FR/FR_15_conso_ralenti.png)<br>**08. Idle Consumption**<br>Automatically switches to L/h below 3 km/h. | ![Off](/screenshots/FR/FR_16_conso_off.png)<br>**09. Engine Stopped**<br>Displays `---` when RPM is below 400. |

| Performance Chrono Menu | Stop Required (Safety) | Chrono Armed & Ready |
| :---: | :---: | :---: |
| ![Chrono Menu](/screenshots/FR/FR_07_chrono_menu.png)<br>**10. Run Selection**<br>Choose between 0-100 km/h and 400m standing start. | ![Stop](/screenshots/FR/FR_17_chrono_arret.png)<br>**11. Vehicle Moving**<br>Requires a full stop (`0 km/h`) to arm launch. | ![Ready](/screenshots/FR/FR_08_chrono_pret.png)<br>**12. Armed & Ready**<br>Timer starts automatically the instant the bike moves. |

| Live 400m Run | Final Result | Footer Notification |
| :---: | :---: | :---: |
| ![Run](/screenshots/FR/FR_18_chrono_course.png)<br>**13. Live Telemetry**<br>Elapsed time and real-time 400m progress bar. | ![Result](/screenshots/FR/FR_19_chrono_resultat.png)<br>**14. Final Run Result**<br>Displays elapsed time and finish trap speed. | ![Notif](/screenshots/FR/FR_26_conso_notif.png)<br>**15. Action Feedback**<br>Temporary banner confirming refuel or average reset. |

| 0-100 km/h Result | | | | | |
| :---: | :---: | :---: |
| ![0-100 Result](/screenshots/FR/FR_28_chrono_0_100.png)<br>**28. 0-100 km/h Result**<br>Displays standing-start acceleration time (`4.82 s`). | | | | | |

## 3. Refuel History, Auto-Prompt & Settings (Page 3)

| Last 7 Refuels History | Auto Refuel Detection | Settings Menu (Top) |
| :---: | :---: | :---: |
| ![History](/screenshots/FR/FR_09_historique.png)<br>**16. Refuel History**<br>Logged volume and average consumption for last 7 fills. | ![Refuel Prompt](/screenshots/FR/FR_10_ajout_essence.png)<br>**17. Fuel Added Prompt**<br>Triggered on startup after exiting reserve (60s timer). | ![Menu Top](/screenshots/FR/FR_11_menu_options.png)<br>**18. Settings (Options 1–5)**<br>Reset, manual fill, night brightness, tank size, language. |

| Settings Menu (Bottom) | Active Parameter Edit | Night Brightness Preview |
| :---: | :---: | :---: |
| ![Menu Bottom](/screenshots/FR/FR_20_menu_options_bas.png)<br>**19. Settings (Options 3–7)**<br>Unit system toggle (Metric/Imperial) and exit. | ![Edit](/screenshots/FR/FR_21_menu_edition_vert.png)<br>**20. Edit Mode Active**<br>Green highlight: short click changes, long press saves. | ![Night](/screenshots/FR/FR_22_luminosite_nuit.png)<br>**21. Live Night Backlight**<br>Adjust minimum night brightness directly on Page 1. |

## 4. Factory Reset & Wi-Fi OTA Update

| Reset Confirmation (NO) | Reset Confirmation (YES) | Factory Reset Done |
| :---: | :---: | :---: |
| ![Reset No](/screenshots/FR/FR_12_confirmation_reset.png)<br>**22. Safety Confirmation**<br>Defaults to NO to prevent accidental data loss. | ![Reset Yes](/screenshots/FR/FR_25_confirm_oui.png)<br>**23. Confirm Wipe**<br>YES highlighted in red to wipe settings and calibration. | ![Reset Done](/screenshots/FR/FR_23_reset_effectue.png)<br>**24. Reset Complete**<br>Restores factory defaults and injector calibration. |

| OTA Boot Countdown | Wi-Fi Update Mode | Receiving Firmware |
| :---: | :---: | :---: |
| ![Boot OTA](/screenshots/FR/FR_24_boot_ota_countdown.png)<br>**25. Boot Hold Countdown**<br>Hold button for 3s at ignition on to enter OTA mode. | ![Mode OTA](/screenshots/FR/FR_13_mode_ota.png)<br>**26. Wi-Fi AP Active**<br>Displays SSID, auto-generated password, and local URL. | ![Recv OTA](/screenshots/FR/FR_27_ota_reception.png)<br>**27. Firmware Upload**<br>Live status while flashing the `.bin` file over Wi-Fi. |
