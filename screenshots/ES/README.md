\# User Interface — ES Version (27 Screens)



\[← Back to Project Home](../../README.md)



\## 1. Boot \& Fuel Gauge (Page 1)



| Splash Screen | Full Tank (8.2 L) | Mid Level (5.2 L) |

| :---: | :---: | :---: |

| !\[Splash](ES\_01\_splash.png)<br>\*\*01. Boot Splash Screen\*\*<br>CAN bus initialization at ignition on. | !\[Full](ES\_02\_jauge\_pleine.png)<br>\*\*02. Normal Fuel Level\*\*<br>Displays remaining liters, percentage, and green bar. | !\[Mid](ES\_14\_jauge\_milieu.png)<br>\*\*03. Intermediate Level\*\*<br>Real-time tracking via ECU injector pulse width. |



| Standby \& Sender Alert | Reserve Active (1.8 L) | CAN Bus Fault |

| :---: | :---: | :---: |

| !\[Standby](ES\_03\_jauge\_attente.png)<br>\*\*04. Reserve Standby\*\*<br>Freezes at 2.8 L in yellow until physical sender trips. | !\[Reserve](ES\_04\_jauge\_reserve.png)<br>\*\*05. Low Fuel Reserve\*\*<br>Turns red with blinking banner below 2.7 L. | !\[CAN Fault](ES\_05\_defaut\_can.png)<br>\*\*06. CAN Communication Lost\*\*<br>Alert after 5s silence showing last known fuel level. |



\## 2. Consumption, Range \& Performance Chrono (Page 2)



| Riding Consumption (L/100) | Idle Consumption (L/h) | Engine Off / CAN OFF |

| :---: | :---: | :---: |

| !\[Conso](ES\_06\_conso.png)<br>\*\*07. Moving Consumption\*\*<br>Instant (L/100), 1-min average, and estimated range. | !\[Idle](ES\_15\_conso\_ralenti.png)<br>\*\*08. Idle Consumption\*\*<br>Automatically switches to L/h below 3 km/h. | !\[Off](ES\_16\_conso\_off.png)<br>\*\*09. Engine Stopped\*\*<br>Displays `---` when RPM is below 400. |



| Performance Chrono Menu | Stop Required (Safety) | Chrono Armed \& Ready |

| :---: | :---: | :---: |

| !\[Chrono Menu](ES\_07\_chrono\_menu.png)<br>\*\*10. Run Selection\*\*<br>Choose between 0-100 km/h and 400m standing start. | !\[Stop](ES\_17\_chrono\_arret.png)<br>\*\*11. Vehicle Moving\*\*<br>Requires a full stop (`0 km/h`) to arm launch. | !\[Ready](ES\_08\_chrono\_pret.png)<br>\*\*12. Armed \& Ready\*\*<br>Timer starts automatically the instant the bike moves. |



| Live 400m Run | Final Result | Footer Notification |

| :---: | :---: | :---: |

| !\[Run](ES\_18\_chrono\_course.png)<br>\*\*13. Live Telemetry\*\*<br>Elapsed time and real-time 400m progress bar. | !\[Result](ES\_19\_chrono\_resultat.png)<br>\*\*14. Final Run Result\*\*<br>Displays elapsed time and finish trap speed. | !\[Notif](ES\_26\_conso\_notif.png)<br>\*\*15. Action Feedback\*\*<br>Temporary banner confirming refuel or average reset. |



\## 3. Refuel History, Auto-Prompt \& Settings (Page 3)



| Last 7 Refuels History | Auto Refuel Detection | Settings Menu (Top) |

| :---: | :---: | :---: |

| !\[History](ES\_09\_historique.png)<br>\*\*16. Refuel History\*\*<br>Logged volume and average consumption for last 7 fills. | !\[Refuel Prompt](ES\_10\_ajout\_essence.png)<br>\*\*17. Fuel Added Prompt\*\*<br>Triggered on startup after exiting reserve (60s timer). | !\[Menu Top](ES\_11\_menu\_options.png)<br>\*\*18. Settings (Options 1–5)\*\*<br>Reset, manual fill, night brightness, tank size, language. |



| Settings Menu (Bottom) | Active Parameter Edit | Night Brightness Preview |

| :---: | :---: | :---: |

| !\[Menu Bottom](ES\_20\_menu\_options\_bas.png)<br>\*\*19. Settings (Options 3–7)\*\*<br>Unit system toggle (Metric/Imperial) and exit. | !\[Edit](ES\_21\_menu\_edition\_vert.png)<br>\*\*20. Edit Mode Active\*\*<br>Green highlight: short click changes, long press saves. | !\[Night](ES\_22\_luminosite\_nuit.png)<br>\*\*21. Live Night Backlight\*\*<br>Adjust minimum night brightness directly on Page 1. |



\## 4. Factory Reset \& Wi-Fi OTA Update



| Reset Confirmation (NO) | Reset Confirmation (YES) | Factory Reset Done |

| :---: | :---: | :---: |

| !\[Reset No](ES\_12\_confirmation\_reset.png)<br>\*\*22. Safety Confirmation\*\*<br>Defaults to NO to prevent accidental data loss. | !\[Reset Yes](ES\_25\_confirm\_oui.png)<br>\*\*23. Confirm Wipe\*\*<br>YES highlighted in red to wipe settings and calibration. | !\[Reset Done](ES\_23\_reset\_effectue.png)<br>\*\*24. Reset Complete\*\*<br>Restores factory defaults and injector calibration. |



| OTA Boot Countdown | Wi-Fi Update Mode | Receiving Firmware |

| :---: | :---: | :---: |

| !\[Boot OTA](ES\_24\_boot\_ota\_countdown.png)<br>\*\*25. Boot Hold Countdown\*\*<br>Hold button for 3s at ignition on to enter OTA mode. | !\[Mode OTA](ES\_13\_mode\_ota.png)<br>\*\*26. Wi-Fi AP Active\*\*<br>Displays SSID, auto-generated password, and local URL. | !\[Recv OTA](ES\_27\_ota\_reception.png)<br>\*\*27. Firmware Upload\*\*<br>Live status while flashing the `.bin` file over Wi-Fi. |



