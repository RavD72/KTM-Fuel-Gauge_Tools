

# KTM Fuel Gauge — Owner's Manual & Installation Guide
**Firmware Version:** v6.0 | **Designed by:** RavD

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
3. **Standby Mode (`ATTENTE` / `STANDBY`):**
   - If the calculated volume reaches **2.7 L** before the physical reserve sensor triggers, the bar graph turns **yellow** and holds at **2.8 L** with a **`STANDBY`** badge until the physical sensor confirms reserve.
   - <img src="/screenshots/EN/EN_03_jauge_attente.png" width="160" alt="Reserve Standby"> <img src="/screenshots/EN/EN_04_jauge_reserve.png" width="160" alt="Low Fuel Reserve">
4. **Refuel Detection Prompt (`ADD FUEL?`):**
   - When starting the motorcycle after being in Reserve, if the sensor detects added fuel while stationary, a prompt automatically appears asking you to select:
     - <img src="/screenshots/EN/EN_10_ajout_essence.png" width="160" alt="Fuel Added Prompt">
     1. **100% Full** *(enables full tank tracking, automatic injector calibration, and fuel log history)*
     2. **50% Partial Fill** *(resets level to half tank without altering injector calibration)*
     3. **Ignore** *(keeps previous fuel level)*
   - *Note: Starting to ride (≥ 3 km/h) or waiting 60 seconds automatically dismisses the prompt safely.*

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
- **Vertical Bar Graph:**
  - **Green:** Normal fuel level above Reserve.
  - **Yellow (`STANDBY`):** Waiting for physical reserve switch confirmation.
  - **Red (Flashing `RESERVE`):** Active Reserve mode (flashes faster as the tank approaches empty).
- **Digital Readout:** Displays exact remaining fuel volume (**L** or **G**) and tank percentage (**%**).
- **Sensor / CAN Alerts:**
  - **`SENDER` badge (Orange):** Factory fuel sensor signal missing while CAN bus is active.
  - **`CAN FAULT` screen (Red):** Displayed if CAN bus communication is lost for more than 5 seconds, along with the last known valid fuel level.
- **Automatic Night Brightness:** Automatically dims the backlight based on the motorcycle's ambient light sensor (configured via Option 3).

---

### Page 2: Trip Consumption & Estimated Range
- **Instant Consumption (`INSTANT`):**
  - Displays **`L/100`** (or **`MPG`**) while riding (≥ 3 km/h).
  - Switches automatically to **`L/h`** (or **`G/h`**) when idling at a stop, and **`---`** when the engine is off.
- **Average Consumption (`AVERAGE`):**
  - Displays a rolling 60-second average of your current riding pace (**`L/100`** or **`MPG`**).
  - **Quick Reset:** Hold the button for **2 seconds** (until the yellow prompt appears at the bottom) and release to reset the average to **`---`** mid-ride.
- **Estimated Range (`RANGE`):**
  - Displays remaining distance (**`km`** or **`mi`**) calculated using a smoothed consumption average so traffic stops do not cause sudden jumps.
  - Shows total fuel **`Used`** since the last fill-up directly below.
- **Footer Status:** Displays sensor state (`[INJ]` or `[RES]`), current calibrated injector flow (`cc`), and button shortcuts (`Reset:2s Chrono:5s`).

---

### Page 3: Refuel History & Settings Menu
- **Refuel History (Default View):**
  - Lists your last **7 complete tanks** (`1.` most recent to `7.` oldest), showing total fuel consumed (`L` or `G`) and overall tank average (`L/100` or `MPG`).
  - *Note: A tank is logged automatically when you refuel after riding at least **15 km** and using at least **1.0 L** starting from a **100% Full** tank.*

---

## 5. Settings Menu (`OPTION`)

From **Page 3**, **press and hold (1.5 sec)** to open the **Settings Menu**. Use **short presses** to scroll through the 7 options and **long presses** to select or save:

1. **`1. Factory Reset`:**
   - Restores all settings, tank capacity, injector flow (`240 cc`), language, units, and refuel history to factory defaults. Requires confirmation (**`NO` / `YES`**).
2. **`2. Manual Refuel`:**
   - Manually log a fill-up at any time (**`100% Full`**, **`50% Partial`**, or **`Ignore`**).
3. **`3. Night Brightness`:**
4.  <img src="/screenshots/EN/EN_22_luminosite_nuit.png" width="160" alt="Night Backlight Preview">
   - Previews Page 1 in real time while you adjust the minimum night backlight level from **2% to 70%** (in 2% steps). Long press to save.
5. **`4. Tank Capacity`:**
     <img src="/screenshots/EN/EN_21_menu_edition_vert.png" width="160" alt="Settings Edit Mode">
   - Sets your motorcycle's total usable tank size from **9.0 L to 18.0 L** (in `0.5 L` steps) or **2.4 G to 4.8 G** (in `0.1 G` steps).
6. **`5. Language`:**
   - Cycles through the 5 built-in languages: **Français, English, Español, Deutsch, Italiano**.
7. **`6. Units`:**
   - Switches all gauges, distances, and timers between **Metric** (`L`, `L/100`, `km`, `KM/H`, `400 m`) and **Imperial** (`G`, `MPG`, `mi`, `MPH`, `1/4 MILE`).
8. **`7. Exit Menu`:**
   - Returns to Page 3 (Refuel History).

---

## 6. Performance Timers (`CHRONO PERF.`)

From **Page 2**, **press and hold the button for 5 seconds** to open the **Performance Timer Menu**:

1. **`0 - 100 KM/H`** *(or **`0 - 60 MPH`** in Imperial)*: Measures standing-start acceleration time.
2. **`400 M`** *(or **`1/4 MILE`** in Imperial)*: Measures standing-start drag time and final trap speed.
3. **`Back to Page 2`**: Exits the performance menu.

### How to Run a Timed Test
1. Select your desired test or exit with short press then confirm with a **long press**.
2. Bring the motorcycle to a complete stop (`0 km/h` / `0 mph`). The screen will display a green **`READY`** banner.
3. The timer starts **automatically** the instant the bike begins moving (`> 0 km/h`) and freezes automatically when the target speed or distance is reached.
4. **Controls during a run:**
   - **Short press:** Re-arms the timer for a new run.
   - **Long press (1.5 sec):** Returns to the Performance Timer menu.

---

## 7. Firmware Updates & USB Recovery

- **Wi-Fi Over-The-Air (OTA) Updates:** Turn ignition **OFF**, press and hold the gauge button, then turn ignition **ON** and hold for **3 seconds** until **`MODE UPDATE`** appears. Connect to the **`FuelGauge-Update`** Wi-Fi network using the password shown on screen and open **`http://192.168.4.1`**.
- **Full Documentation & Recovery Tools:** Visit the official support repository in the README section at **[`KTM-Fuel-Gauge_tools`](https://github.com/RavD72/KTM-Fuel-Gauge_Tools/tree/main)**.
