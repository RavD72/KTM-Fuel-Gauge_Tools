# KTM Fuel Gauge — Owner's Manual

**Firmware v7.3 · Skynette RvD**

[Français](OWNER_MANUAL_FR.md)

> Screen pictures in this manual are simulations made from the firmware. The values shown (for example 1.4 G and 60%) are examples only. Your gauge shows your motorcycle's real values.

## 1. Presentation

Your KTM already knows a lot. It just does not show you, in plain numbers, how much fuel is really left. This gauge does.

<img src="screenshots/product-studio.webp" alt="KTM Fuel Gauge and converter" width="640">

One connector. No extra button to mount, no phone app to open, no account. You control the gauge with the ABS button already on your handlebar, and the colour display sits where you can read it at a glance, with or without glasses.

<img src="screenshots/product-installed.webp" alt="KTM Fuel Gauge installed above the motorcycle display" width="640">

What it gives you, including adjustable tank capacity if you fit a larger tank (for example an Acerbis larger tank): set the new capacity in the menu (TankCap) and recalibrate.

- **Fuel quantity in numbers** — litres or gallons, percent, and a large bar, instead of guessing from blocks.
- **A real reserve warning** at 2.7 L, confirmed by the motorcycle itself, that stays on until you refuel.
- **Estimated range**, instant and average consumption, and a history of your last fill-ups.
- **A low-battery warning** — a red battery icon appears only when the voltage is actually low. Nothing is shown when all is well, so page 1 stays clean.
- **Performance chrono** — 0–100 km/h (0–60 mph) and 400 m (quarter-mile), armed at a stop and started automatically when the motorcycle moves.
- **Five languages** — French, English, Spanish, German and Italian — and metric or imperial units.
- **Wi-Fi updates from the gauge itself**, with the engine off, plus an automatic recovery update mode if the gauge ever fails to start three times in a row. Your settings and calibration are preserved by updates.
- **It learns your motorcycle.** Fill up, ride, and the gauge refines its calibration from your real fill-ups and the motorcycle's own reserve signal. You do not need to open it, ever.

If you do nothing at all, the gauge simply shows your fuel quantity. Everything else is there when you want it.

## 2. Installation

1. Turn the ignition **off** before connecting or disconnecting anything.
2. Mount the display where you can read it without looking away from the road for long, normally above the motorcycle's own display. Route the cable so it cannot be pinched by the steering, pulled tight at full lock, or rubbed by a sharp edge. Turn the handlebar fully left and right and check the cable again.
3. Plug in the single connector until it is fully seated. That one connector carries power and the motorcycle data the gauge listens to. The gauge only listens; it does not change how the motorcycle runs.
4. Turn the ignition on. The gauge shows a start screen, then page 1, the fuel quantity.

### The ABS button and MENU

In **Road (STREET) mode**, the ABS button on the handlebar is also the gauge button:

- **Short click** (press and release): move to the next page, or move the selection in a menu.
- **Long press** (hold about 1.5 seconds or more): confirm, open, or go back, depending on the screen. Each section below says exactly what a long press does there.

On page 1, the word **MENU** tells you which mode you are in:

- **MENU in green** — Road mode. The ABS button controls the gauge.
- **MENU in red, crossed out** — Offroad mode. The ABS button belongs to the motorcycle again, so the gauge locks itself to page 1, fuel quantity only, and closes any menu that was open. This is intentional: off-road, nothing should distract you or fight the motorcycle for its own button. Switch back to Road mode and the gauge functions return.

One exception: if a chrono run is already in progress when you switch to Offroad, the run finishes and shows its result for 3 seconds, then the gauge returns to page 1 with MENU red and crossed out.

If you do nothing, the gauge stays on the page you left it on and keeps updating its values.

## 3. Page 1 — Fuel quantity

<img src="screenshots/01-page1-quantity-en.png" alt="Page 1 fuel quantity example" width="360">

Page 1 is the main screen. It shows:

- A large vertical bar. The red part at the bottom is the reserve zone; the green part is the fuel above reserve.
- The quantity in large numbers, in litres or gallons, with the percentage below it.
- **MENU** in green or red crossed out, as explained above.
- The fuel reminder, 91 octane.

A short click moves to page 2. Pages go 1 → 2 → 3 → 1.

### Reserve

<img src="screenshots/02-page1-reserve-en.png" alt="Page 1 reserve example" width="360">

When the motorcycle itself signals reserve (2.7 L), the gauge confirms it with repeated readings, recalibrates the level to 2.7 L, and the **RESERVE** warning stays on for the rest of that tank. It does not flicker off in corners or on slopes. Refuel and the warning clears. If you ignore it, the quantity keeps counting down from 2.7 L — plan your stop.

### Low-battery icon

<img src="screenshots/11-page1-low-battery-en.png" alt="Page 1 with red low-battery icon to the right of MENU" width="360">

A **red battery icon**, to the right of MENU, appears only when the measured voltage is low:

- **Below 12.0 V with the engine off** — the battery itself is weak. Charge it or have it tested before it strands you.
- **Below 12.7 V with the engine running above 1000 rpm** — the charging system is not keeping up. Have the charging system checked.

Between 400 and 1000 rpm the engine is treated as starting, so no warning is shown during cranking. If the voltage cannot be read, no icon is shown — the gauge never invents a voltage. When the voltage returns to normal, the icon disappears by itself. The icon is a warning only; it does not stop the motorcycle or the gauge.

### SENDER and STANDBY banners

- **SENDER** — the motorcycle's fuel-level signal has gone silent while the rest of the data still arrives. The gauge keeps showing its calculated quantity. If this banner stays on ride after ride, have the connector and wiring checked.
- **STANDBY** — the gauge's calculation has reached the reserve zone but the motorcycle has not signalled reserve yet. The displayed quantity is held at 2.8 L, just above reserve, and the gauge believes the motorcycle: when the motorcycle signals reserve, the level is set to 2.7 L and the RESERVE warning takes over. If you ride a long way in STANDBY with no reserve signal, something is wrong with the sender — refuel and have it checked.

If you do nothing, these banners simply stay until their condition clears.

### Refuelling prompt

When the gauge detects that fuel was added, it may ask **FUEL ADDED?** with three choices: full, partial, or ignore. Short clicks move the choice; a long press confirms. If you do nothing, the prompt ignores itself after 60 seconds and the gauge carries on with its own detection. Answering honestly — especially a full tank — helps the gauge learn your motorcycle faster.

## 4. Speed sub-page and range

<img src="screenshots/03-speed-subpage-en.png" alt="Speed sub-page example" width="360">

From page 1, a long press opens the speed sub-page when there is no active alert. It shows your current speed in large numbers and, at the bottom in a cyan frame, the **estimated range** remaining — how far the fuel in the tank should take you at your recent consumption. The range frame appears only when the gauge has a valid full-tank reference; if it is missing, the bottom of the screen stays empty rather than showing a made-up number.

A long press of about 2 seconds returns to the fuel quantity. If you do nothing, the speed and range keep updating as you ride. In Offroad mode this sub-page is closed and page 1 quantity is shown instead.

## 5. Page 2 — Consumption

<img src="screenshots/04-page2-consumption-en.png" alt="Page 2 consumption example" width="360">

A short click from page 1 brings you here. Page 2 shows:

- **INSTANT** consumption at the top — what the engine is using right now. While riding it is shown per distance (L/100 km or MPG); at a standstill with the engine running, per hour. With the engine off it shows dashes, not a fake number.
- **AVERAGE** consumption — your running average. It survives ignition cycles until you reset it.
- **ESTIMATED RANGE** and the fuel **Used** since the last fill.

To reset the average: on page 2, press and **hold for 5 seconds**. A confirmation screen appears with **NO** selected by default, so an accidental hold erases nothing. Short click to switch between NO and YES; long press to confirm. If you do nothing for 10 seconds, the confirmation closes and the average is kept.

## 6. Performance chrono

<img src="screenshots/05-chrono-menu-en.png" alt="Chrono menu example" width="360">

On page 2, press the ABS button and **release it after about 2 seconds** (before 5 seconds). The chrono menu opens with two runs and a way back:

- **0–100 km/h** (0–60 mph in imperial units)
- **400 m standing start** (quarter-mile in imperial units), with trap speed
- **BACK** to page 2

Short clicks move the selection; a long press confirms. The chrono menu only opens at low speed, and if you do nothing for 10 seconds it closes by itself and nothing is launched.

<img src="screenshots/06-chrono-ready-en.png" alt="Chrono ready example" width="360">

Once a run is chosen, stop completely. The screen shows **READY!** and the chrono arms itself. It starts automatically the moment the motorcycle moves — no button to press at the launch.

<img src="screenshots/07-chrono-result-en.png" alt="Chrono result example" width="360">

At the target speed or distance, the final result is shown: time, and for the distance run, the speed at the finish. A short click re-arms for another run; a long press returns to the chrono menu. In Road mode the result stays on screen until you leave it. Use the chrono only where it is legal and safe.

## 7. Page 3 — History

<img src="screenshots/08-page3-history-en.png" alt="Page 3 history example" width="360">

A short click from page 2 brings you here. Page 3 lists your recent fill-ups, most recent first: the consumption for that tank and the fuel used. Up to 7 fill-ups are kept. Empty lines simply mean those fill-ups have not happened yet.

From page 3, a **long press opens the settings menu** (next section). A short click returns to page 1. If you do nothing, the history stays on screen.

## 8. Settings menu — 9 options

<img src="screenshots/09-menu-9-options-en.png" alt="Settings menu showing option 8 OTA WiFi Update selected, option 9 Exit Menu" width="360">

Open the menu from page 3 with a long press. Five options are visible at a time; short clicks move the selection and the list scrolls, wrapping from option 9 back to option 1. A long press confirms the highlighted option. The small lines under the list show injector and sender information and the light-sensor reading — useful for support, nothing for you to adjust.

The 9 options:

1. **Manual Fill** — tell the gauge what you just did at the pump: full 100%, partial, or ignore. Short clicks change the choice, long press confirms.
2. **Night BL** — minimum screen brightness at night, as a percentage. The screen otherwise follows the ambient light. Short clicks add 2% (wrapping back after 70%); long press saves.
3. **Language** — French, English, Spanish, German, Italian. Short clicks cycle; long press saves. The menu redraws in the new language.
4. **TankCap** — tank capacity, 9.0 to 18.0 L (or gallons). If you replace the tank with a larger one (for example an Acerbis larger tank), adjust this capacity setting to the new tank size, then recalibrate. Short clicks add 0.5 L (0.1 gal); long press saves. Set this once to your tank's real capacity.
5. **Units** — Metric or Imperial. This changes litres/gallons, km/miles, L/100 km/MPG and the chrono targets together.
6. **Speed Cal.** — calibrate the speed reading against GPS. Road mode is required. Ride at the GPS target speed shown on screen, hold it steady, and click the ABS button; the gauge measures for a few seconds and reports OK or out of range (valid correction 0.75 to 1.25). A long press cancels. Never calibrate in traffic — use a quiet, legal stretch of road, or skip it: the factory reading is already close.
7. **Factory Reset** — erases settings, injector calibration and history. A confirmation screen appears with **NO** selected by default. Short click switches to YES; long press confirms. There is no undo. If you do nothing for 10 seconds, the confirmation closes and nothing is erased.
8. **OTA WiFi Upd.** — start a Wi-Fi firmware update. See section 9.
9. **Exit Menu** — leave the menu and return to the normal pages.

While the motorcycle is moving, options 2 to 8 are shown disabled and cannot be confirmed — settings and updates are for a stopped motorcycle. If you open the menu and do nothing for 10 seconds, it closes by itself without changing anything.

<img src="screenshots/10-confirmation-reset-en.png" alt="Confirmation screen example with NO selected" width="360">

## 9. Wi-Fi update (OTA)

Updates are free and keep your settings, calibration and history. You need the update `.bin` file downloaded on your phone or computer first, from the project's GitHub releases page.

**Safety rule: the engine must be off.** The gauge enforces this itself.

1. Stop, put the motorcycle in Road mode, ignition **on**, engine **off**.
2. Go to page 3, long-press to open the menu, select **8. OTA WiFi Upd.**, long-press to confirm.
3. The screen shows **CHECKING ENGINE** while the gauge verifies, from the motorcycle's own data, that engine speed is below 400 rpm and road speed is zero, continuously for 5 seconds. This takes a few seconds.
   - If the engine is running, the screen shows **ENGINE RUNNING** and the update is refused. The gauge restarts normally. Turn the engine off and try again.
   - If the motorcycle does not answer, the screen shows **WAITING FOR CAN** and the update is refused. Check the ignition is on and the connector is seated, then try again.
4. When the check passes, the screen shows **UPDATE MODE** with three steps: the Wi-Fi network name (it looks like `FuelGauge-XXXXXX`), the address `http://192.168.4.1`, and a warning to keep the ignition on.
5. On your phone, join that Wi-Fi network. It has no password and no Internet — that is normal; your phone may warn you, stay connected anyway. Then open `http://192.168.4.1` in the browser.
6. Choose the `.bin` file and tap **SEND**. A progress bar shows the transfer. Keep the ignition on and do not ride.
7. When the screen and page say it is done, the gauge restarts by itself into the new version, back on page 1. Rejoin your normal Wi-Fi on your phone.

Ways out, if you change your mind:

- Tap **CANCEL** on the update web page. The gauge restarts normally.
- Turn the ignition off and back on. The gauge restarts normally.
- Do nothing: after 5 minutes with no activity, the gauge restarts normally by itself.

An invalid or wrong file is refused with an error message and the gauge keeps its current version. Never turn the ignition off while the progress bar is moving.

## 10. Automatic recovery update

If the gauge ever crashes repeatedly — three abnormal restarts in a row, without reaching 5 minutes of stable operation — it protects itself: on the next start it goes straight into update mode, with the same engine-off check, Wi-Fi network, web page and CANCEL button as section 9. No button press is needed, and no tools are needed.

Normal use never triggers this. Short ignition on/off cycles do not count. A single isolated crash does not count up to recovery either: after 5 minutes of stable running, the counter is cleared.

If you ever see update mode appear by itself:

- To fix the gauge, send the latest `.bin` file exactly as in section 9, steps 5 to 7.
- To simply ride, tap **CANCEL** on the web page, or turn the ignition off and back on, or wait 5 minutes. The gauge restarts normally. If it returns to recovery mode again, send the update file, and contact support if the problem persists.

## 11. Troubleshooting

- **Red battery icon on page 1** — voltage below 12.0 V engine off, or below 12.7 V running above 1000 rpm. Charge/test the battery, or have the charging system checked. See section 3.
- **MENU red and crossed out, button does nothing** — the motorcycle is in Offroad mode. The gauge is locked to fuel quantity on purpose. Switch to Road mode to use the button.
- **SENDER banner** — fuel-level signal silent. Check the connector is fully seated. If it persists, contact support.
- **STANDBY for a very long distance** — the motorcycle never signalled reserve. Refuel, then have the sender checked.
- **CAN malfunction screen with last level** — the gauge is not hearing the motorcycle. Check ignition on and connector seated. The last known fuel level is shown so you are not left guessing.
- **ENGINE RUNNING / update refused** — turn the engine off, keep the ignition on, retry. Updates are never allowed with the engine running.
- **WAITING FOR CAN / update refused** — ignition on, connector seated, retry.
- **Phone cannot find the FuelGauge Wi-Fi** — make sure the gauge screen shows UPDATE MODE, stay close to the motorcycle, and turn the phone's Wi-Fi off and on. The network exists only during update mode.
- **Update page does not open** — confirm the phone is still joined to the FuelGauge network (phones like to jump back to a network with Internet), then open `http://192.168.4.1` again.
- **Wrong file / invalid file message** — download the `.bin` again from the official releases page and retry. The gauge keeps its current version after a refused file.
- **Quantity looks wrong after a fill** — answer the refuelling prompt honestly, or use menu option 1, Manual Fill. A few full-to-reserve cycles let the gauge refine its calibration.
- **Screen too bright or too dim at night** — adjust menu option 2, Night BL.

## 12. Specifications

- Display: 2-inch colour screen, 240 × 320, portrait, automatic brightness following ambient light, adjustable night minimum.
- Connection: single plug-in connector; listens to the motorcycle data bus; controlled by the handlebar ABS button in Road mode.
- Fuel: quantity in litres or US gallons, percent, reserve warning at 2.7 L confirmed by the motorcycle, tank capacity adjustable 9.0–18.0 L, self-calibrating from fill-ups.
- Consumption: instant and average, L/100 km or MPG (per hour at a standstill); estimated range; history of the last 7 fill-ups.
- Battery warning: red icon below 12.0 V engine off, below 12.7 V running above 1000 rpm.
- Chrono: 0–100 km/h / 0–60 mph; 400 m / quarter-mile with trap speed.
- Languages: French, English, Spanish, German, Italian. Units: metric or imperial.
- Updates: Wi-Fi from the gauge (engine off, verified), settings and calibration preserved; automatic recovery update mode after 3 abnormal restarts without 5 minutes of stable operation.
- Firmware covered by this manual: v7.3.

**Skynette RvD**
