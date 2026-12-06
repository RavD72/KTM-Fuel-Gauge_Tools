# KTM Fuel Gauge — Firmware Updates & USB Recovery

Official support tools for the **KTM Fuel Gauge** module (by RavD).

---

## 1. Wi-Fi Firmware Update (Over-The-Air)

Use this method to install new firmware versions wirelessly using your smartphone or computer.

1. **Download the update file:**
2. Go to the [Latest Release](https://github.com/RavD72/KTM-Fuel-Gauge_Tools/releases) page 
3. Download the `.bin` firmware file (e.g., `Fuel_Gauge_ktm_v6_1.bin`) onto your phone or PC.

4. **Enter Update Mode:**
5. With the ignition **OFF**, press and hold the gauge button
   Turn the ignition **ON**. Keep holding the button during the 3-second countdown until **`MODE UPDATE`** appears on the screen.
6. **Connect to the gauge Wi-Fi:**
7. Open your device's Wi-Fi settings and connect to:
   - **Network (SSID):** `FuelGauge-Update`
   - **Password:** Displayed in green on the gauge screen (`KTM-XXXXXX`)
  
⚠️ **WARNING: accept connection without internet when prompted
   
8. **Open the update portal:** Open your web browser and go to:
   - `http://192.168.4.1`
9. **Upload the firmware:**
10. Select the `.bin` file you downloaded and tap **Send / Envoyer**.

 ⚠️ **WARNING: Do NOT turn off the motorcycle ignition during the update!**

11. Once the transfer reaches 100%, the gauge will automatically restart with
    the new firmware while keeping all your settings and fuel calibration intact.

   - *Note: You can also download the latest **.bin** update file directly from
   - the [USB Recovery Web Tool](https://ravd72.github.io/KTM-Fuel-Gauge_Tools/) page, but
   - the installation itself must be performed wirelessly via the gauge's Wi-Fi portal (**http://192.168.4.1**) as described below.*

---

## 2. USB Factory Reset & Firmware Recovery

Use this method if an update was interrupted or if you want to completely restore the module to factory default settings via USB.

1. Open the **[USB Recovery Web Tool](https://ravd72.github.io/KTM-Fuel-Gauge_Tools/)** using **Google Chrome** or **Microsoft Edge** on
   a Windows PC or Mac *(Safari and mobile browsers are not supported)*.
2. Connect the KTM Fuel Gauge module to your computer using a data-capable USB cable.
3. Click the orange **INSTALL FIRMWARE** button, select your USB serial port and confirm.
4. Wait until the progress bar reaches **100%** and the module reboots automatically.

### Troubleshooting USB Detection
- **No USB port appears in the list:** Install the appropriate USB-to-Serial driver for your
-   computer from the links provided on the recovery web page (**Silicon Labs CP210x** or **WCH CH340/CH341**), and
-   make sure you are not using a charge-only USB cable.

