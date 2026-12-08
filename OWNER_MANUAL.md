# KTM Fuel Gauge — Owner's Manual & Installation Guide
**Firmware Version:** v7.0 | **Designed by:** RavD

<img src="/screenshots/EN/EN_04_splash.png" width="160" alt="Boot Splash Screen"> 


---

## 1. Installation Overview

- **Plug & Play Connection:** The KTM Fuel Gauge requires only a **single connection to the red 6-pin OBD2 diagnostic connector** located under the motorcycle seat.
- **Handlebar Integration:** Reads the factory left handlebar **ABS button** and **Ride Mode (`STREET` / `OFFROAD`)** directly over the CAN bus—no extra buttons or wiring on the handlebars.

---

## 2. How the Fuel Calculation Works

Unlike standard float-based gauges, the KTM Fuel Gauge combines **real-time ECU fuel injector data** with the **factory fuel reserve sensor** for high accuracy:

1. **Real-Time Fuel Consumption:** Once the engine is running (≥ 400 RPM), the module reads the exact fuel injector pulse width (ms) and engine RPM directly from the CAN bus to calculate the exact volume of fuel injected (in Liters or US Gallons).
2. **Automatic Reserve Calibration (`2.7 L` / `0.71 Gal`):**
   - When the factory fuel sensor switches to **Reserve**, the gauge automatically recalibrates the remaining volume to **2.7 L (0.71 US Gal)**.
   - If you started from a **100% Full** tank, the gauge also fine-tunes its injector flow calibration automatically to match your specific bike.
3. **Standby Mode (`STANDBY`):**
   - If the calculated volume reaches **2.7 L** before the physical reserve sensor triggers, the bar graph turns **yellow** and holds at **2.8 L** with a **`STANDBY`** badge until the physical sensor confirms reserve.

   <img src="/screenshots/EN/EN_06_p1_jauge_pleine.png" width="160" alt="Main Fuel Gauge"> <img src="/screenshots/EN/EN_08_p1_jauge_attente.png" width="160" alt="Reserve Standby"> <img src="/screenshots/EN/EN_09_p1_jauge_reserve.png" width="160" alt="Low Fuel Reserve">

4. **Refuel Detection Prompt (`FUEL ADDED?`):**
   - When starting the motorcycle after being in Reserve, if the sensor detects added fuel while stationary, a prompt automatically appears asking you to select:
     1. **100% Full** *(enables full tank tracking, range estimate on Speed subpage, automatic injector calibration, and fuel log history)*
     2. **50% Partial Fill** *(resets level to half tank without altering injector calibration)*
     3. **Ignore** *(keeps previous fuel level)*
   - *Note: Starting to ride (≥ 3 km/h) or waiting 60 seconds automatically dismisses the prompt safely.*

   <img src="/screenshots/EN/EN_05_ajout_essence.png" width="160" alt="Fuel Added Prompt">

---

## 3. Navigation & Controls

All screens, menus, and performance timers are controlled with the **gauge push button** (plus the factory **left handlebar ABS button** during Speed Calibration):

- **Short Press (< 1.5 sec):**
  - On main screens: Cycles through **Page 1 → Page 2 → Page 3 → Page 1**.
  - Inside menus or edit modes: Moves to the next option or increments the selected value.
- **Long Press (≥ 1.5 sec):**
  - Opens a menu, confirms a selection, or saves a setting.
  - **On Page 1:** Hold **2 seconds** to toggle between the **Fuel Gauge** and the **Giant Speed Subpage** (your choice is remembered when cycling pages).
  - **On Page 2:** Hold **2 seconds** to reset Average Consumption, or hold **5 seconds** (while stopped) to open Performance Timers.

---

## 4. Display Pages

### Page 1: Fuel Level Gauge & Speed Subpage

<img src="/screenshots/EN/EN_06_p1_jauge_pleine.png" width="150" alt="Normal Fuel Level"> <img src="/screenshots/EN/EN_07_p1_jauge_milieu.png" width="150" alt="Mid Fuel Level"> <img src="/screenshots/EN/EN_10_p1_defaut_can.png" width="150" alt="CAN Bus Fault"> <img src="/screenshots/EN/EN_11_sous1_vitesse_auto.png" width="150" alt="Giant Speed & Range"> <img src="/screenshots/EN/EN_12_sous1_vitesse_seule.png" width="150" alt="Giant Speed Only">

- **Vertical Bar Graph:**
  - **Green:** Normal fuel level above Reserve.
  - **Yellow (`STANDBY`):** Waiting for physical reserve switch confirmation.
  - **Red (Flashing `RESERVE`):** Active Reserve mode (flashes faster as the tank approaches empty).
- **Digital Readout:** Displays exact remaining fuel volume (**L** or **G**) and tank percentage (**%**).
- **Giant Speed Subpage (Hold 2 sec on Page 1):**
  - Displays calibrated speed in large digits (**`KM/H`** or **`MPH`**).
  - Displays **`ESTIMATED RANGE`** below only when the current tank was confirmed as a **100% Full** fill-up.
  - Automatically returns to the main gauge if Reserve, Standby, Sender, or CAN Fault alerts occur.
- **Sensor / CAN Alerts:**
  - **`SENDER` badge (Orange):** Factory fuel sensor signal missing while CAN bus is active.
  - **`CAN MALFUNCTION` screen (Red):** Displayed if CAN bus communication is lost for more than 5 seconds, along with the last known valid fuel level and diagnostic line.
- **Automatic Night Brightness:** Automatically dims the backlight based on the motorcycle's ambient light sensor (configured via Option 2).

---

### Page 2: Trip Consumption & Estimated Range

<img src="/screenshots/EN/EN_13_p2_conso_route.png" width="150" alt="Riding Consumption"> <img src="/screenshots/EN/EN_14_p2_conso_ralenti.png" width="150" alt="Idle Consumption"> <img src="/screenshots/EN/EN_15_p2_conso_off.png" width="150" alt="Engine Stopped"> <img src="/screenshots/EN/EN_16_p2_conso_notif.png" width="150" alt="Footer Notification"> <img src="/screenshots/EN/EN_17_p2_reset_moy.png" width="150" alt="Average Reset">

- **Instant Consumption (`INSTANT`):**
  - Displays **`L/100`** (or **`MPG`**) while riding (≥ 3 km/h), switches to **`L/h`** (or **`G/h`**) at idle, and **`---`** when the engine is off.
- **Average Consumption (`AVERAGE`):**
  - Rolling 60-second average (**`L/100`** or **`MPG`**). Hold button for **2 seconds** until the yellow prompt appears and release to reset.
- **Estimated Range (`ESTIMATED RANGE`):**
  - Remaining distance (**`km`** or **`mi`**) calculated using a smoothed consumption average, plus total fuel **`Used`** since the last fill-up.
- **Dynamic Footer Status:**
  - Shows active mode (**`[INJ]`** / **`[RES]`**), learned injector flow (**`cc`**), and shortcuts (`Chrono:5s` grays out while moving above `5 km/h`).

---

### Page 3: Refuel History & Settings Menu

   <img src="/screenshots/EN/EN_25_p3_historique.png" width="160" alt="Refuel History"> 

- **Refuel History (Default View):**
  - Lists your last **7 complete tanks** (`1.` most recent to `7.` oldest), showing total fuel consumed (`L` or `G`) and overall tank average (`L/100` or `MPG`) for tanks filled to **100%** with at least **15 km** and **1.0 L** used.

- ## 5. Settings Menu (`SETTINGS`)

   <img src="/screenshots/EN/EN_26_sous3_menu_haut.png" width="150" alt="Settings Menu Top"> <img src="/screenshots/EN/EN_27_sous3_menu_bas.png" width="150" alt="Settings Menu Bottom"> <img src="/screenshots/EN/EN_28_sous3_menu_roulant.png" width="150" alt="Settings Riding Lock">

From **Page 3**, **press and hold (1.5 sec)** to open the **Settings Menu**. Use **short presses** to scroll through the 8 options and **long presses** to select or save:

- **Riding Safety Lock:** When riding above **5 km/h (3 mph)**, options **2 through 7** are grayed out and locked; only **`1. Manual Fill`** and **`8. Exit Menu`** remain active.
- **Auto-Cancel Timeout:** Menus automatically close and return to Page 1 after **20 seconds** of inactivity (except during Speed Calibration).

1. **`1. Manual Fill`:**
   - Manually log a fill-up at any time (**`100%`**, **`Partial`**, or **`Ignore`**).
2. **`2. Night BL` (Night Brightness):**
   - Previews Page 1 in real time while you adjust the minimum night backlight level from **2% to 70%** (in 2% steps). Long press to save.

   <img src="/screenshots/EN/EN_30_sous3_luminosite_nuit.png" width="160" alt="Night Backlight Preview">

3. **`3. Language`:**
   - Cycles through the 5 built-in languages: **Français, English, Español, Deutsch, Italiano**.
4. **`4. TankCap` (Tank Capacity):**
   - Sets your motorcycle's total usable tank size from **9.0 L to 18.0 L** (in `0.5 L` steps) or **2.4 G to 4.8 G** (in `0.1 G` steps).

   <img src="/screenshots/EN/EN_29_sous3_menu_edition.png" width="160" alt="Settings Edit Mode">

5. **`5. Units`:**
   - Switches all gauges, distances, and timers between **Metric** (`L`, `L/100`, `km`, `KM/H`, `400 m`) and **Imperial** (`G`, `MPG`, `mi`, `MPH`, `1/4 MILE`).
6. **`6. Speed Cal.` (GPS Speed Calibration):**
   - Calibrates the speed reading (and performance timers) against an external GPS while stationary/riding in **`STREET`** mode. *(See Section 6 below).*
7. **`7. Factory Reset`:**
   - Restores all settings, tank capacity, speed factor (`x1.00`), injector flow (`240 cc`), language, units, and refuel history to factory defaults. Requires confirmation (**`NO` / `YES`**).

   <img src="/screenshots/EN/EN_36_sous3_confirm_non.png" width="160" alt="Reset Confirmation"> <img src="/screenshots/EN/EN_37_sous3_confirm_oui.png" width="160" alt="Reset Confirm Yes"> <img src="/screenshots/EN/EN_38_sous3_reset_effectue.png" width="160" alt="Reset Done">

8. **`8. Exit Menu`:**
 
    <img src="/screenshots/EN/EN_27_sous3_menu_bas.png" width="160" alt="Settings Bottom Options">
    
   - Returns to Page 3 (Refuel History).

- **Live Sensor Diagnostics (Menu Footer):**
  - **`Inj: 240cc`:** Current learned injector flow rate.
  - **`TFT Fuel: 141`:** Raw fuel sender value read from the KTM cluster over CAN (~141 above reserve, ~70 in reserve).
  - **`Light sensor: 500 Lux`:** Live ambient light reading from the dashboard sensor.

---

## 6. GPS Speed Calibration (`SPEED CALIB.`)

<img src="/screenshots/EN/EN_31_sous3_calib_vit_street.png" width="150" alt="Street Mode Ready"> <img src="/screenshots/EN/EN_32_sous3_calib_vit_offroad.png" width="150" alt="Offroad Mode Alert"> <img src="/screenshots/EN/EN_33_sous3_calib_vit_mesure.png" width="150" alt="5s Sampling"> <img src="/screenshots/EN/EN_34_sous3_calib_vit_ok.png" width="150" alt="Calibration OK"> <img src="/screenshots/EN/EN_35_sous3_calib_vit_annule.png" width="150" alt="Calibration Canceled">

1. **Select Option 6 (`Speed Cal.`)** while the motorcycle is stopped (`<= 5 km/h`).
2. **Verify Ride Mode:** Ensure your KTM is set to **`STREET`** mode (`Mode: STREET` shown in green). If **`OFFROAD`** mode is active, calibration is blocked for safety—and riding away in `OFFROAD` mode triggers a 3-second **`CANCELED! OFFROAD mode`** alert before returning to Page 1.
3. **Ride at Target GPS Speed:** Accelerate and hold a steady **`100 km/h`** (or **`60 mph`** in Imperial) according to an external GPS device.
4. **Trigger 5-Second Sampling:** Short-press the **left handlebar `ABS` button** (or gauge button) to start the 5-second countdown. Keep speed steady until the bar completes.
5. **Automatic Save:** Once **`CALIBRATION OK!`** displays your new correction factor (`0.75` to `1.25`), the gauge saves it and returns to Page 1. *(Hold the gauge button at any time to cancel).*

---

## 7. Performance Timers (`PERF. CHRONO`)

From **Page 2** while stopped (`<= 5 km/h`), **press and hold the button for 5 seconds** to open the **Performance Timer Menu**:

<img src="/screenshots/EN/EN_18_sous2_chrono_menu.png" width="150" alt="Chrono Menu"> <img src="/screenshots/EN/EN_19_sous2_chrono_menu_grise.png" width="150" alt="Chrono Moving Lock"> <img src="/screenshots/EN/EN_20_sous2_chrono_stop.png" width="150" alt="Chrono Stop"> <img src="/screenshots/EN/EN_21_sous2_chrono_pret.png" width="150" alt="Chrono Ready"> 
<img src="/screenshots/EN/EN_22_sous2_chrono_course_400m.png" width="150" alt="400m Live Run"> <img src="/screenshots/EN/EN_23_sous2_chrono_res_400m.png" width="150" alt="400m Final Result"> <img src="/screenshots/EN/EN_24_sous2_chrono_res_100.png" width="150" alt="0-100 Result">

1. **`0 - 100 KM/H`** *(or **`0 - 60 MPH`** in Imperial)*: Measures standing-start acceleration time.
2. **`400M STANDING`** *(or **`1/4 MILE RUN`** in Imperial)*: Measures standing-start drag time and final trap speed.
3. **`BACK`**: Exits the performance menu (always active even while moving).

### How to Run a Timed Test
1. While stopped, select your desired test with a **short press**, then confirm with a **long press** (runs are grayed out and locked above `5 km/h`).
2. When at a complete stop (`0 km/h`), the green **`READY!`** banner appears. If the bike is still rolling, a red **`STOP`** banner is shown until speed reaches `0`.
3. The timer starts **automatically** the instant the bike moves (`> 0 km/h`) and freezes when the target speed or distance is reached.
4. **Controls during a run:**
   - **Short press:** Re-arms the timer for a new run.
   - **Long press (1.5 sec):** Returns to the Performance Timer menu.

---

## 8. Wireless Firmware Update (`UPDATE MODE` / Wi-Fi OTA)

<img src="/screenshots/EN/EN_01_boot_ota_countdown.png" width="160" alt="OTA Boot Countdown"> <img src="/screenshots/EN/EN_02_mode_ota.png" width="160" alt="Wi-Fi Update Mode"> <img src="/screenshots/EN/EN_03_ota_reception.png" width="160" alt="Firmware Upload">

1. **Enter Update Mode:** With the ignition off, press and hold the push button while turning the ignition key ON. Keep holding during the **3-second countdown** until **`UPDATE MODE`** appears.
2. **Connect via Wi-Fi:** Connect your phone or computer to the unique Wi-Fi network **`FuelGauge-XXXXXX`** (e.g., `FuelGauge-8F3A12`) using the device password displayed on screen (e.g., `KTM-8F3A12`).
3. **Upload Firmware:** Open your browser, go to **`http://192.168.4.1`**, select the new `.bin` firmware file, and tap **SEND**.
4. **Automatic Reboot:** Keep the ignition ON during the upload. Once **`Done!`** appears, the module automatically restarts with the updated firmware. *(Pressing the button before uploading exits Update Mode safely.)*

---

### US Imperial Units Display (`GAL` / `MPG` / `MPH`)

<img src="/screenshots/EN_IMP/EN_IMP_01_p1_jauge_imp.png" width="150" alt="Imperial Fuel Gauge"> <img src="/screenshots/EN_IMP/EN_IMP_02_sous1_vitesse_imp.png" width="150" alt="Imperial Speed Subpage"> <img src="/screenshots/EN_IMP/EN_IMP_03_p2_conso_imp.png" width="150" alt="Imperial Consumption"> <img src="/screenshots/EN_IMP/EN_IMP_04_sous2_chrono_imp.png" width="150" alt="Imperial Chrono"> <img src="/screenshots/EN_IMP/EN_IMP_05_sous3_calib_mesure_imp.png" width="150" alt="Imperial Speed Calib"> <img src="/screenshots/EN_IMP/EN_IMP_06_sous3_calib_ok_imp.png" width="150" alt="Imperial Calib OK">

## 9. Complete UI Galleries by Language

- 🇬🇧 **[English (38 Screens + US Imperial Bonus)](/screenshots/EN/README.md)**
- 🇫🇷 **[French / Français (38 Screens + US Imperial Bonus)](/screenshots/FR/README.md)**
- 🇪🇸 **[Spanish / Español (38 Screens)](/screenshots/ES/README.md)**
- 🇩🇪 **[German / Deutsch (38 Screens)](/screenshots/DE/README.md)**
- 🇮🇹 **[Italian / Italiano (38 Screens)](/screenshots/IT/README.md)**
