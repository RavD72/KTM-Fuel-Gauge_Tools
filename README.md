# KTM Fuel Gauge — Firmware Updates & USB Recovery

Official support tools for the **KTM Fuel Gauge** module (by RavD).

 **[Read the Complete Owner's Manual & User Guide](OWNER_MANUAL.md)**

## UI Preview (v6.0)

| Main Fuel Gauge | Consumption & Range | Performance Chrono | History & Settings |
| :---: | :---: | :---: | :---: |
| ![Fuel Gauge](screenshots/EN/EN_02_jauge_pleine.png) | ![Consumption](screenshots/EN/EN_06_conso.png) | ![Chrono](screenshots/EN/EN_07_chrono_menu.png) | ![History](screenshots/EN/EN_09_historique.png) |

### Full Screen Galleries by Language (27 Screens + US Imperial)
* 🇬🇧 **[English (27 Screens + US Imperial Bonus)](screenshots/EN/README.md)**
* 🇫🇷 **[French / Français (27 Screens)](screenshots/FR/README.md)**
* 🇪🇸 **[Spanish / Español (27 Screens)](screenshots/ES/README.md)**
* 🇩🇪 **[German / Deutsch (27 Screens)](screenshots/DE/README.md)**
* 🇮🇹 **[Italian / Italiano (27 Screens)](screenshots/IT/README.md)**

---

## 1. Wi-Fi Firmware Update (Over-The-Air)

Use this method to install new firmware versions wirelessly with your smartphone or computer.

### Steps

1. **Download the update file**
   - Go to the [Latest Release](https://github.com/RavD72/KTM-Fuel-Gauge_Tools/releases) page
   - Download the `.bin` firmware file (example: `Fuel_Gauge_ktm_v6_1.bin`)


   - You can also download the latest version with **[USB Recovery Web Tool](https://ravd72.github.io/KTM-Fuel-Gauge_Tools/)** by clicking
           on Wi-Fi Firmware Updates (OTA) button 


2. **Enter Update Mode**
   - Turn the motorcycle ignition **OFF**
   - Press and **hold** the gauge button
   - Turn the ignition **ON** while still holding the button
   - <img src="/screenshots/EN/EN_24_boot_ota_countdown.png" width="160" alt="3-second OTA countdown">
   - Keep holding until the 3-second countdown finishes and **`MODE UPDATE`** appears on the screen

3. **Connect to the gauge Wi-Fi**
   - Open your phone/computer Wi-Fi settings
   - Connect to:
   -  <img src="/screenshots/EN/EN_13_mode_ota.png" width="160" alt="OTA Wi-Fi screen"> 
     - **Network (SSID):** `FuelGauge-Update`
     - **Password:** shown in green on the gauge screen (`KTM-XXXXXX`)
   - Accept the “no internet” / “limited connectivity” warning if prompted

4. **Open the update portal**
   - Open a web browser and go to: [http://192.168.4.1](http://192.168.4.1)

5. **Upload the firmware**
   - Select the `.bin` file you downloaded
   - Tap **Send / Envoyer**
<img src="/screenshots/EN/EN_27_ota_reception.png" width="160" alt="OTA upload in progress">
6. Wait until the progress reaches 100%. The gauge will restart automatically with the new firmware.  
   Your settings and fuel calibration are preserved.

> ⚠️ **Important:** Do **not** turn off the motorcycle ignition during the update.

---

## 2. USB Factory Reset & Firmware Recovery

Use this method if a Wi-Fi update was interrupted and no more able to update only. It will restore the module to factory defaults.
You will need to update OTA (WI-FI) to get the new firmware after a factory reset. 

### Requirements
- Google Chrome or Microsoft Edge (Windows PC or Mac)
- A **data-capable** USB cable (charge-only cables will not work)

### Steps

1. Open the **[USB Recovery Web Tool](https://ravd72.github.io/KTM-Fuel-Gauge_Tools/)**
2. Connect the KTM Fuel Gauge module to your computer with a USB cable
3. Click the orange **INSTALL FIRMWARE** button
4. Select the correct USB serial port (CP210x / CH340 / USB Serial) and confirm
5. Wait until the progress bar reaches **100%**. The module will reboot automatically.

### Troubleshooting – No USB port detected

1. Install the correct USB-to-Serial driver:
   - [Silicon Labs CP210x](https://community.silabs.com/s/article/legacy-os-software-and-driver-packages?language=en_US)
   - [WCH CH340 / CH341](https://www.wch.cn/downloads/CH341SER_EXE.html)
2. Make sure you are using a proper data USB cable
3. Try a different USB port on your computer

---

## Notes

- The USB recovery tool completely erases the flash and writes a full factory firmware image.
- The Wi-Fi OTA method is safer for normal updates (it keeps your settings).
- Always prefer the Wi-Fi method when possible.
