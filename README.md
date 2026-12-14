# TPMS 3 Widget (`com.syt.tmps`)

Patched build of the Android TPMS monitor (`com.syt.tmps`) featuring **3 live home-screen widgets** while keeping the **stock Main Activity UI**.

## Screenshots

### Casio Tactical LCD Widget (Live on Android Head Unit)
> *Replace the image path below with your committed file (e.g. `screenshots/casio_widget_headunit.jpg`) or drag-and-drop the photo directly into GitHub's README editor.*

![Casio Tactical LCD TPMS Widget](screenshots/casio_widget_headunit.jpg)

### Classic & Cyberpunk Widgets
> *Upload your screenshots of the Classic (`widget_tpms_cn`) and Cyberpunk (`widget_tpms_cyberpunk`) widgets to `screenshots/` in your repo or drag-and-drop them here.*

| Classic Telemetry (`widget_tpms_cn`) | Cyberpunk Telemetry (`widget_tpms_cyberpunk`) |
| :---: | :---: |
| ![Classic TPMS Widget](screenshots/classic_widget.jpg) | ![Cyberpunk TPMS Widget](screenshots/cyberpunk_widget.jpg) |

## Supported Devices & Hardware

- **Head Units & Android Devices:**
  - Android aftermarket car head units (tested on Qualcomm Snapdragon Android head units running 1280×720 / 2000×1200 widescreen launchers, such as Eonon UX7ST)[span_2](start_span)[span_2](end_span)[span_3](start_span)[span_3](end_span)
  - Android phones and tablets (Android 8.0+ / API 26+, `targetSdkVersion 30`)
  - Custom car launchers supporting standard Android AppWidgets (`AppWidgetProvider`)[span_4](start_span)[span_4](end_span)[span_5](start_span)[span_5](end_span)
- **TPMS Receivers & Sensors:**
  - Standard USB 433.92 MHz external/internal TPMS receiver dongles compatible with the `com.syt.tmps` / `TpmsDataSrcUsb` serial protocol
  - 4-wheel monitoring (`FL`, `FR`, `RL`, `RR`) plus optional **5th Spare Tire** monitoring[span_6](start_span)[span_6](end_span)[span_7](start_span)[span_7](end_span)
  - Supported pressure units: **Psi**, **Bar**, and **kPa**[span_8](start_span)[span_8](end_span)[span_9](start_span)[span_9](end_span)
  - Supported temperature units: **°C** and **°F**[span_10](start_span)[span_10](end_span)[span_11](start_span)[span_11](end_span)

## What's Included in This Release

- **Stock Main Activity UI:** Retains the original main app screen layout and USB TPMS background service (`TpmsService`) workflow.
- **3 Live Home-Screen Widgets:**
  1. **Classic Telemetry (`TpmsWidgetProvider`):** Dark-border 4-wheel layout (`widget_tpms_cn`).
  2. **Casio Tactical LCD (`TpmsCasioWidgetProvider`):** Retro G-Shock / Casio LCD 4-wheel layout (`widget_tpms_casio`)[span_12](start_span)[span_12](end_span)[span_13](start_span)[span_13](end_span).
  3. **Cyberpunk Telemetry (`TpmsCyberpunkWidgetProvider`):** Neon 4-wheel layout (`widget_tpms_cyberpunk`).
- **Fixes & Improvements:**
  - **Simultaneous 3-Widget Live Sync (`Tpms3`):** Scoped `TPMS_APP_STATE_SEND` broadcasts to `com.syt.tmps` with `FLAG_RECEIVER_INCLUDE_BACKGROUND` and direct `updateFromTpms` dispatches so all three widgets receive live tire pressure, temperature, battery, and alarm updates reliably on modern Android versions.
  - **Widget Scaling & Alignment:** Added uniform text auto-sizing and header spacing across all three widgets so wheel labels (`FL`, `FR`, `RL`, `RR`), battery indicators, and status badges (`NORMAL`, `LOW`, `HIGH`, `NO SIGNAL`) scale cleanly without clipping when resized[span_14](start_span)[span_14](end_span)[span_15](start_span)[span_15](end_span).
  - **Casio Widget Cleanups:** Adjusted container/tile inset padding and hid unused corner wheel icons (`casio_img_side_*`)[span_16](start_span)[span_16](end_span)[span_17](start_span)[span_17](end_span).
  - **Battery & Pressure Unit Handling:** Fixed normal/low battery icon states and standardized `"Kpa"` pressure unit parsing in widget updates.

## Installation

1. Download `TPMS 3 widget.apk` from the **Releases** page.
2. Install it on your Android head unit or phone (or update over an existing build via `adb install -r`).
3. Open your launcher's **Widgets** picker and place any of the 3 TPMS widgets on your home screen.

### Optional: Install via ADB

```bash
adb install -r "TPMS 3 widget.apk"
adb shell am force-stop com.syt.tmps
adb shell monkey -p com.syt.tmps -c android.intent.category.LAUNCHER 1
