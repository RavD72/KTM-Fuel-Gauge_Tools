# KTM Fuel Gauge — Owner's Manual & Installation Guide
**Firmware Version:** v6.0 | **Designed by:** RavD

<img src="/screenshots/EN/EN_01_splash.png" width="160" alt="Boot Splash Screen"> <img src="/screenshots/EN/EN_02_jauge_pleine.png" width="160" alt="Main Fuel Gauge">

---

## 1. Installation Overview

- **Plug & Play Connection:** The KTM Fuel Gauge requires only a **single connection to the red 6-pin OBD2 diagnostic connector** located under the motorcycle seat.
- *(Detailed step-by-step mounting and cable routing instructions will be added here in a future update.)*

---

## 2. How the Fuel Calculation Works

Unlike standard float-based gauges, the KTM Fuel Gauge combines **real-time ECU fuel injector data** with the **factory fuel reserve sensor** for high accuracy:

1. **Real-Time Fuel Consumption:** Once the engine is running (≥ 400 RPM), the module reads the exact fuel injector pulse width (ms) and engine RPM directly from the CAN bus to calculate the exact volume of fuel injected (in Liters or US Gallons).
2. **Automatic Reserve Calibration (`2.7 L` / `0.71 Gal`):**
   - When the factory fuel sensor switches to **Reserve**, the gauge automatically recalibrates the remaining volume to **2.7 L (0.71 US Gal)**.
   - If you started from a **100% Full** tank, the gauge also fine-tunes its injector flow calibration automatically to match your specific bike.
3. **Standby Mode (`STANDBY`):**
   - If the calculated volume reaches **2.7 L** before the physical reserve sensor triggers, the bar graph turns **yellow** and holds at **2.8 L** with a **`STANDBY`** badge until the physical sensor confirms reserve.

   <img src="/screenshots/EN/EN_03_jauge_attente.png" width="160" alt="Reserve Standby"> <img src="/screenshots/EN/EN_04_jauge_reserve.png" width="160" alt="Low Fuel Reserve">

4. **Refuel Detection Prompt (`FUEL ADDED?`):**
   - When starting the motorcycle after being in Reserve, if the sensor detects added fuel while stationary, a prompt automatically appears asking you to select:
     1. **100% Full** *(enables full tank tracking, automatic injector calibration, and fuel log history)*
     2. **50% Partial Fill** *(resets level to half tank without altering injector calibration)*
     3. **Ignore** *(keeps previous fuel level)*
   - *Note: Starting to ride (≥ 3 km/h) or waiting 60 seconds automatically dismisses the prompt safely.*

   <img src="/screenshots/EN/EN_10_ajout_essence.png" width="160" alt="Fuel Added Prompt">

---

## 3. Navigation & Single-Button Controls

All screens, menus, and performance timers are controlled with a **single push button**:

- **Short Press (< 1.5 sec):**
  - On main screens: Cycles through **Page 1 → Page 2 → Page 3 → Page 1**.
  - Inside menus or edit modes: Moves to the next option or increments the selected value.
- **Long Press (≥ 1.5 sec):**
  - Opens a menu, confirms a selection, or saves a setting.
  - *(Special function on Page 2: Hold **2 seconds** to reset Average Consumption, or hold **5 seconds** to open Performance Timers).*

---

## 4. Display Pages

### Page 1: Fuel Level Gauge (Main Screen)

<img src="/screenshots/EN/EN_02_jauge_pleine.png" width="160" alt="Normal Fuel Level"> <img src="/screenshots/EN/EN_14_jauge_milieu.png" width="160" alt="Mid Fuel Level"> <img src="/screenshots/EN/EN_05_defaut_can.png" width="160" alt="CAN Bus Fault">

- **Vertical Bar Graph:**
  - **Green:** Normal fuel level above Reserve.
  - **Yellow (`STANDBY`):** Waiting for physical reserve switch confirmation.
  - **Red (Flashing `RESERVE`):** Active Reserve mode (flashes faster as the tank approaches empty).
- **Digital Readout:** Displays exact remaining fuel volume (**L** or **G**) and tank percentage (**%**).
- **Sensor / CAN Alerts:**
  - **`SENDER` badge (Orange):** Factory fuel sensor signal missing while CAN bus is active.
  - **`CAN MALFUNCTION` screen (Red):** Displayed if CAN bus communication is lost for more than 5 seconds, along with the last known valid fuel level.
  - **Technical Bus Status:** A small diagnostic line below the red alert box (e.g., `RUN t0 r0 q0 e0 f0 R0`) shows the CAN controller state, TX/RX error counters, and automatic bus reset count for troubleshooting wiring issues.
- **Automatic Night Brightness:** Automatically dims the backlight based on the motorcycle's ambient light sensor (configured via Option 3).

---

### Page 2: Trip Consumption & Estimated Range

<img src="/screenshots/EN/EN_06_conso.png" width="160" alt="Riding Consumption"> <img src="/screenshots/EN/EN_15_conso_ralenti.png" width="160" alt="Idle Consumption"> <img src="/screenshots/EN/EN_16_conso_off.png" width="160" alt="Engine Stopped"> <img src="/screenshots/EN/EN_26_conso_notif.png" width="160" alt="Footer Notification">

- **Instant Consumption (`INSTANT`):**
  - Displays **`L/100`** (or **`MPG`**) while riding (≥ 3 km/h).
  - Switches automatically to **`L/h`** (or **`G/h`**) when idling at a stop, and **`---`** when the engine is off.
- **Average Consumption (`AVERAGE`):**
  - Displays a rolling 60-second average of your current riding pace (**`L/100`** or **`MPG`**).
  - **Quick Reset:** Hold the button for **2 seconds** (until the yellow prompt appears at the bottom) and release to reset the average to **`---`** mid-ride.
- **Estimated Range (`ESTIMATED RANGE`):**
  - Displays remaining distance (**`km`** or **`mi`**) calculated using a smoothed consumption average so traffic stops do not cause sudden jumps.
  - Shows total fuel **`Used`** since the last fill-up directly below.
- **Dynamic Footer Status:**
  - **Normal Status (Gray — e.g., `[INJ] 240cc | Reset:2s Chrono:5s`):** Shows the active tracking mode (**`[INJ]`** for normal injector tracking, **`[RES]`** when the reserve switch is active), your current calibrated injector flow rate (**`cc`**), and the button shortcuts.
  - **Action Confirmation (Green — e.g., `FULL 100% (9.0L)`):** Temporarily replaces the status bar for 6 seconds to confirm a logged fill-up (`FULL 100%` / `PARTIAL 50%`), automatic reserve calibration (`RES. CALIB.`), or an average consumption reset.
  - **Hold Prompt (Yellow):** Appears after holding the button for 1.5 seconds (`Release: Reset Avg (5s: Chrono)`) to guide timing for resetting the average or entering the Performance Timers.

---

### Page 3: Refuel History & Settings Menu

<img src="/screenshots/EN/EN_09_historique.png" width="160" alt="Refuel History"> <img src="/screenshots/EN/EN_11_menu_options.png" width="160" alt="Settings Menu">

- **Refuel History (Default View):**
  - Lists your last **7 complete tanks** (`1.` most recent to `7.` oldest), showing total fuel consumed (`L` or `G`) and overall tank average (`L/100` or `MPG`).
  - *Note: A tank is logged automatically when you refuel after riding at least **15 km** and using at least **1.0 L** starting from a **100% Full** tank.*

---

## 5. Settings Menu (`SETTINGS`)

From **Page 3**, **press and hold (1.5 sec)** to open the **Settings Menu**. Use **short presses** to scroll through the 7 options and **long presses** to select or save:

1. **`1. Factory Reset`:**
   - Restores all settings, tank capacity, injector flow (`240 cc`), language, units, and refuel history to factory defaults. Requires confirmation (**`NO` / `YES`**).

   <img src="/screenshots/EN/EN_12_confirmation_reset.png" width="160" alt="Reset Confirmation"> <img src="/screenshots/EN/EN_25_confirm_oui.png" width="160" alt="Reset Confirm Yes"> <img src="/screenshots/EN/EN_23_reset_effectue.png" width="160" alt="Reset Done">

2. **`2. Manual Fill`:**
   - Manually log a fill-up at any time (**`100%`**, **`Partial`**, or **`Ignore`**).
3. **`3. Night BL` (Night Brightness):**
   - Previews Page 1 in real time while you adjust the minimum night backlight level from **2% to 70%** (in 2% steps). Long press to save.

   <img src="/screenshots/EN/EN_22_luminosite_nuit.png" width="160" alt="Night Backlight Preview">

4. **`4. TankCap` (Tank Capacity):**
   - Sets your motorcycle's total usable tank size from **9.0 L to 18.0 L** (in `0.5 L` steps) or **2.4 G to 4.8 G** (in `0.1 G` steps).

   <img src="/screenshots/EN/EN_21_menu_edition_vert.png" width="160" alt="Settings Edit Mode">

5. **`5. Language`:**
   - Cycles through the 5 built-in languages: **Français, English, Español, Deutsch, Italiano**.
6. **`6. Units`:**
   - Switches all gauges, distances, and timers between **Metric** (`L`, `L/100`, `km`, `KM/H`, `400 m`) and **Imperial** (`G`, `MPG`, `mi`, `MPH`, `1/4 MILE`).

   <img src="/screenshots/EN/EN_20_menu_options_bas.png" width="160" alt="Settings Bottom Options">

7. **`7. Exit Menu`:**
   - Returns to Page 3 (Refuel History).

   - **Live Sensor Diagnostics (Menu Footer):**
   - **`Inj: 240cc`:** Displays your current learned injector flow rate.
   - **`TFT Fuel: 141`:** Shows the raw fuel sender value read from the KTM instrument cluster over CAN (~141 above      reserve, drops below 105 when in reserve).
   - **`Light sensor: 500 Lux`:** Live ambient light reading from the bike's dashboard sensor used for automatic         night dimming.

---

## 6. Performance Timers (`PERF. CHRONO`)

From **Page 2**, **press and hold the button for 5 seconds** to open the **Performance Timer Menu**:

<img src="/screenshots/EN/EN_07_chrono_menu.png" width="150" alt="Chrono Menu"> <img src="/screenshots/EN/EN_17_chrono_arret.png" width="150" alt="Stop Vehicle"> <img src="/screenshots/EN/EN_08_chrono_pret.png" width="150" alt="Chrono Ready"> <img src="/screenshots/EN/EN_28_chrono_0_100.png" width="150" alt="0-100 Result"> <img src="/screenshots/EN/EN_18_chrono_course.png" width="150" alt="400m Live Run"> <img src="/screenshots/EN/EN_19_chrono_resultat.png" width="150" alt="400m Final Result">

1. **`0 - 100 KM/H`** *(or **`0 - 60 MPH`** in Imperial)*: Measures standing-start acceleration time.
2. **`400M STANDING`** *(or **`1/4 MILE RUN`** in Imperial)*: Measures standing-start drag time and final trap speed.
3. **`BACK`**: Exits the performance menu.

### How to Run a Timed Test
1. Select your desired test or exit with a **short press**, then confirm with a **long press**.
2. Bring the motorcycle to a complete stop (`0 km/h` / `0 mph`). If the bike is still moving, **`STOP VEHICLE`** is displayed until you come to a full stop, then the green **`READY!`** banner appears.
3. The timer starts **automatically** the instant the bike begins moving (`> 0 km/h`) and freezes automatically when the target speed or distance is reached.
4. **Controls during a run:**
   - **Short press:** Re-arms the timer for a new run.
   - **Long press (1.5 sec):** Returns to the Performance Timer menu.

---

## 7. Wireless Firmware Update (`UPDATE MODE` / Wi-Fi OTA)

The KTM Fuel Gauge supports wireless firmware updates via a built-in Wi-Fi access point—no cables or computer software required:

<img src="/screenshots/EN/EN_24_boot_ota_countdown.png" width="160" alt="OTA Boot Countdown"> <img src="/screenshots/EN/EN_13_mode_ota.png" width="160" alt="Wi-Fi Update Mode"> <img src="/screenshots/EN/EN_27_ota_reception.png" width="160" alt="Firmware Upload">

1. **Enter Update Mode:** With the ignition off, press and hold the push button while turning the ignition key ON. Keep holding during the **3-second countdown** until **`UPDATE MODE`** appears.
2. **Connect via Wi-Fi:** On your smartphone or computer, connect to the Wi-Fi network **`FuelGauge-Update`** using the unique device password displayed on screen (e.g., `KTM-8F3A12`).
3. **Upload Firmware:** Open your browser, go to **`http://192.168.4.1`**, select the new `.bin` firmware file, and tap **SEND**.
4. **Automatic Reboot:** Keep the ignition ON during the upload. Once **`Done!`** appears, the module automatically restarts with the updated firmware. *(Pressing the button before uploading exits Update Mode safely.)*

---

## 8. Complete UI Galleries by Language

- 🇬🇧 **[English (28 Screens + US Imperial Bonus)](/screenshots/EN/README.md)**
- 🇫🇷 **[French / Français (28 Screens)](/screenshots/FR/README.md)**
- 🇪🇸 **[Spanish / Español (28 Screens)](/screenshots/ES/README.md)**
- 🇩🇪 **[German / Deutsch (28 Screens)](/screenshots/DE/README.md)**
- 🇮🇹 **[Italian / Italiano (28 Screens)](/screenshots/IT/README.md)**
