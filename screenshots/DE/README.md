\# User Interface — ./DE Version (27 Screens)



\[← Back to Project Home](../../README.md)



\## 1. Boot \& Fuel Gauge (Page 1)



| Splash Screen | Full Tank (8.2 L) | Mid Level (5.2 L) |

| :---: | :---: | :---: |

| !\[Splash](./DE\_01\_splash.png)<br>\*\*01. Boot Splash Screen\*\*<br>CAN bus initialization at ignition on. | !\[Full](./DE\_02\_jauge\_pleine.png)<br>\*\*02. Normal Fuel Level\*\*<br>Displays remaining liters, percentage, and green bar. | !\[Mid](./DE\_14\_jauge\_milieu.png)<br>\*\*03. Intermediate Level\*\*<br>Real-time tracking via ECU injector pulse width. |



| Standby \& Sen./DEr Alert | Reserve Active (1.8 L) | CAN Bus Fault |

| :---: | :---: | :---: |

| !\[Standby](./DE\_03\_jauge\_attente.png)<br>\*\*04. Reserve Standby\*\*<br>Freezes at 2.8 L in yellow until physical sen./DEr trips. | !\[Reserve](./DE\_04\_jauge\_reserve.png)<br>\*\*05. Low Fuel Reserve\*\*<br>Turns red with blinking banner below 2.7 L. | !\[CAN Fault](./DE\_05\_./DEfaut\_can.png)<br>\*\*06. CAN Communication Lost\*\*<br>Alert after 5s silence showing last known fuel level. |



\## 2. Consumption, Range \& Performance Chrono (Page 2)



| Riding Consumption (L/100) | Idle Consumption (L/h) | Engine Off / CAN OFF |

| :---: | :---: | :---: |

| !\[Conso](./DE\_06\_conso.png)<br>\*\*07. Moving Consumption\*\*<br>Instant (L/100), 1-min average, and estimated range. | !\[Idle](./DE\_15\_conso\_ralenti.png)<br>\*\*08. Idle Consumption\*\*<br>Automatically switches to L/h below 3 km/h. | !\[Off](./DE\_16\_conso\_off.png)<br>\*\*09. Engine Stopped\*\*<br>Displays `---` when RPM is below 400. |



| Performance Chrono Menu | Stop Required (Safety) | Chrono Armed \& Ready |

| :---: | :---: | :---: |

| !\[Chrono Menu](./DE\_07\_chrono\_menu.png)<br>\*\*10. Run Selection\*\*<br>Choose between 0-100 km/h and 400m standing start. | !\[Stop](./DE\_17\_chrono\_arret.png)<br>\*\*11. Vehicle Moving\*\*<br>Requires a full stop (`0 km/h`) to arm launch. | !\[Ready](./DE\_08\_chrono\_pret.png)<br>\*\*12. Armed \& Ready\*\*<br>Timer starts automatically the instant the bike moves. |



| Live 400m Run | Final Result | Footer Notification |

| :---: | :---: | :---: |

| !\[Run](./DE\_18\_chrono\_course.png)<br>\*\*13. Live Telemetry\*\*<br>Elapsed time and real-time 400m progress bar. | !\[Result](./DE\_19\_chrono\_resultat.png)<br>\*\*14. Final Run Result\*\*<br>Displays elapsed time and finish trap speed. | !\[Notif](./DE\_26\_conso\_notif.png)<br>\*\*15. Action Feedback\*\*<br>Temporary banner confirming refuel or average reset. |



\## 3. Refuel History, Auto-Prompt \& Settings (Page 3)



| Last 7 Refuels History | Auto Refuel ./DEtection | Settings Menu (Top) |

| :---: | :---: | :---: |

| !\[History](./DE\_09\_historique.png)<br>\*\*16. Refuel History\*\*<br>Logged volume and average consumption for last 7 fills. | !\[Refuel Prompt](./DE\_10\_ajout\_essence.png)<br>\*\*17. Fuel Ad./DEd Prompt\*\*<br>Triggered on startup after exiting reserve (60s timer). | !\[Menu Top](./DE\_11\_menu\_options.png)<br>\*\*18. Settings (Options 1–5)\*\*<br>Reset, manual fill, night brightness, tank size, language. |



| Settings Menu (Bottom) | Active Parameter Edit | Night Brightness Preview |

| :---: | :---: | :---: |

| !\[Menu Bottom](./DE\_20\_menu\_options\_bas.png)<br>\*\*19. Settings (Options 3–7)\*\*<br>Unit system toggle (Metric/Imperial) and exit. | !\[Edit](./DE\_21\_menu\_edition\_vert.png)<br>\*\*20. Edit Mo./DE Active\*\*<br>Green highlight: short click changes, long press saves. | !\[Night](./DE\_22\_luminosite\_nuit.png)<br>\*\*21. Live Night Backlight\*\*<br>Adjust minimum night brightness directly on Page 1. |



\## 4. Factory Reset \& Wi-Fi OTA Update



| Reset Confirmation (NO) | Reset Confirmation (YES) | Factory Reset Done |

| :---: | :---: | :---: |

| !\[Reset No](./DE\_12\_confirmation\_reset.png)<br>\*\*22. Safety Confirmation\*\*<br>./DEfaults to NO to prevent acci./DEntal data loss. | !\[Reset Yes](./DE\_25\_confirm\_oui.png)<br>\*\*23. Confirm Wipe\*\*<br>YES highlighted in red to wipe settings and calibration. | !\[Reset Done](./DE\_23\_reset\_effectue.png)<br>\*\*24. Reset Complete\*\*<br>Restores factory ./DEfaults and injector calibration. |



| OTA Boot Countdown | Wi-Fi Update Mo./DE | Receiving Firmware |

| :---: | :---: | :---: |

| !\[Boot OTA](./DE\_24\_boot\_ota\_countdown.png)<br>\*\*25. Boot Hold Countdown\*\*<br>Hold button for 3s at ignition on to enter OTA mo./DE. | !\[Mo./DE OTA](./DE\_13\_mo./DE\_ota.png)<br>\*\*26. Wi-Fi AP Active\*\*<br>Displays SSID, auto-generated password, and local URL. | !\[Recv OTA](./DE\_27\_ota\_reception.png)<br>\*\*27. Firmware Upload\*\*<br>Live status while flashing the `.bin` file over Wi-Fi. |



