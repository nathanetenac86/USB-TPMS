# TPMS 3 Widget (`com.syt.tmps`)

Patched build of the Android TPMS monitor (`com.syt.tmps`) featuring **3 live home-screen widgets** while keeping the **stock Main Activity UI**.

## Supported Devices & Hardware

- **Head Units & Android Devices:**
  - Android aftermarket car head units (tested on Qualcomm Snapdragon Android head units running 1280×720 / 2000×1200 widescreen launchers, such as Eonon UX7ST)
  - Android phones and tablets (Android 8.0+ / API 26+, `targetSdkVersion 30`)
  - Custom car launchers supporting standard Android AppWidgets (`AppWidgetProvider`)
- **TPMS Receivers & Sensors:**
  - Standard USB 433.92 MHz external/internal TPMS receiver dongles compatible with the `com.syt.tmps` / `TpmsDataSrcUsb` serial protocol
  - 4-wheel monitoring (`FL`, `FR`, `RL`, `RR`) plus optional **5th Spare Tire** monitoring
  - Supported pressure units: **Psi**, **Bar**, and **kPa**
  - Supported temperature units: **°C** and **°F**

## Dynamic Color Coding & Status Indicators

All 3 widgets evaluate live sensor readings against the limits configured under the app's **Settings** (`lowpress`, `hipress`, and high temperature thresholds):

- **Pressure Readings & Status (`NORMAL`, `LOW`, `HIGH`, `NO SIGNAL`):**
  - **Normal (`NORMAL`):** Displays theme-matched **black** text (on the light Casio LCD background) or **white** text (on the dark Classic and Cyberpunk backgrounds) whenever pressure stays within the thresholds set under Settings.
  - **Low Pressure / Leakage (`LOW`):** Turns **red** when tire pressure drops below your configured minimum threshold.
  - **High Pressure (`HIGH`):** Highlights in **orange/red** when tire pressure exceeds your configured upper threshold.
  - **No Signal (`NO SIGNAL`):** Displays when no active transmission is received from the 433.92 MHz sensor.
- **Temperature Readings:**
  - Displays theme-matched **black** or **white** text during normal operation, and turns **red** when high temperature is detected above your configured threshold.
- **Battery Icons:**
  - Displays theme-matched **white** or **black** battery icons when sensor voltage is normal, and switches to **red** when low sensor battery is detected.

## What's Included in This Release

- **Stock Main Activity UI:** Retains the original main app screen layout and USB TPMS background service (`TpmsService`) workflow.
- **3 Live Home-Screen Widgets:**
  1. **Classic Telemetry (`TpmsWidgetProvider`):** Dark-border 4-wheel layout (`widget_tpms_cn`).
  2. **Casio Tactical LCD (`TpmsCasioWidgetProvider`):** Retro G-Shock / Casio LCD 4-wheel layout (`widget_tpms_casio`).
  3. **Cyberpunk Telemetry (`TpmsCyberpunkWidgetProvider`):** Neon 4-wheel layout (`widget_tpms_cyberpunk`).
- **Fixes & Improvements:**
  - **Fixed "Device Starting" Stall & Auto-Background Sensor Polling (`BKReceiver` + Widgets):** Expanded `BKReceiver` to wake `Tpms3.startTpms()` on `USER_PRESENT` and `SCREEN_ON` in addition to `BOOT_COMPLETED` and `ACC_EVENT`, and wired widget updates to start `TpmsService` and push cached/live state directly. **No need to open the main app**—as long as any widget is placed on your home screen, it automatically starts the background service and pulls live readings from your TPMS sensors after boot or sleep.
  - **Simultaneous 3-Widget Live Sync (`Tpms3`):** Scoped `TPMS_APP_STATE_SEND` broadcasts to `com.syt.tmps` with `FLAG_RECEIVER_INCLUDE_BACKGROUND` and direct `updateFromTpms` dispatches so all three widgets receive live tire pressure, temperature, battery, and alarm updates reliably on modern Android versions.
  - **Theme-Aware & Settings-Driven Color Coding:** Pressure text, temperature text, battery icons, and status labels (`NORMAL`, `LOW`, `HIGH`, `NO SIGNAL`) adapt to each widget's light/dark theme during normal readings and shift to alert colors when readings cross your Settings thresholds.
  - **Widget Scaling & Alignment:** Added uniform text auto-sizing and header spacing across all three widgets so wheel labels (`FL`, `FR`, `RL`, `RR`), battery indicators, and status badges scale cleanly without clipping when resized.
  - **Casio Widget Cleanups:** Adjusted container/tile inset padding and hid unused corner wheel icons (`casio_img_side_*`).
  - **Pressure Unit Handling:** Standardized `"Kpa"` pressure unit parsing in widget updates so Psi, Bar, and kPa readings evaluate accurately against configured thresholds.

## Installation

1. Download `TPMS 3 widget.apk` from the **Releases** page.
2. Open the downloaded APK on your Android head unit or phone, allow **Install from Unknown Sources** if prompted, and complete the installation.
3. Open your launcher's **Widgets** picker and place any of the 3 TPMS widgets on your home screen—once placed, the widget automatically pulls live sensor readings without needing to open the app.
