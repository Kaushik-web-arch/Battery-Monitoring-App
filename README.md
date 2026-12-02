# Ghost Drain Hunter | Android Battery Monitoring

An offline Android app for measuring battery loss while the screen is off. Start monitoring, lock the phone, and wake it later to see how many percentage points the device lost per hour.

## Try the main flow

1. Launch the app, unplug the device, and tap **Start Monitoring**.
2. Turn the screen off, then wake it after a test interval.
3. Compare the before/after readings, elapsed time, and hourly estimate. Adjust the threshold slider to see when the latest reading triggers an alert.
4. Repeat the cycle and reopen the app to review history. The app stores up to 30 sessions locally.

For example, a drop from 80% to 78% in 30 minutes is **4 percentage points per hour**. Whole-percent readings make very short intervals noisy. The app measures device-wide loss, not which app or process caused it. The dashboard does not show a live battery reading, and charging or invalid readings are excluded from the displayed drain history.

## How it works

- [Monitoring service](app/src/main/java/com/daemonhour/ghostdrain/BatteryMonitorService.kt) listens for screen and charging events in an Android foreground service and captures battery samples.
- [Drain analyzer](app/src/main/java/com/daemonhour/ghostdrain/domain/DrainInsights.kt) uses monotonic elapsed time, excludes invalid and charging sessions, and flags short samples in the domain model.
- [Local repository](app/src/main/java/com/daemonhour/ghostdrain/DrainRepository.kt) persists readings and the selected threshold in SharedPreferences. No account, server, or API key is needed.
- [Compose route](app/src/main/java/com/daemonhour/ghostdrain/ui/screens/GhostDrainRoute.kt) adapts valid sessions for the dashboard. The current UI recomputes displayed rates from wall-clock timestamps and flags readings at or above the threshold; the domain analyzer uses a strict above-threshold rule. The optional suspected-cause logic is not connected to the UI.

## Build and test

Install Android Studio with a JDK 17 Gradle runtime and Android SDK 35. The app supports Android 8.0 (API 26) or later. Open the cloned folder, sync Gradle, and run **app** on a phone or emulator.

| Platform | Build the debug APK and run the JVM tests |
| --- | --- |
| Windows PowerShell | `.\gradlew.bat :app:assembleDebug :app:testDebugUnitTest` |
| macOS/Linux | `bash ./gradlew :app:assembleDebug :app:testDebugUnitTest` |

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`. The [drain tests](app/src/test/java/com/daemonhour/ghostdrain/domain/DrainInsightsTest.kt) cover rate calculation, the exact threshold, charging, invalid readings, and short intervals. These are logic tests, not an on-device test. For a device smoke check, run the screen-off/on flow above and confirm a valid session still appears after reopening the app.

## Team and contribution

Built by a three-person team for DAEMON HOUR. I contributed the Android monitoring service, local storage, and integration. Prithvi developed the drain analysis and unit tests. Adithya built the Compose dashboard and checked the original submission on an emulator. This repository is a portfolio copy of the team project. See [copyright and attribution](COPYRIGHT.md).
