# TG TIME — Android Studio project

This project wraps the TG TIME HTML/CSS/JavaScript interface in an Android WebView and adds native Kotlin reminders.

## Project contents
- `app/src/main/assets/index.html` — updated four-tab TG TIME interface, enlarged timetable time cards, separate performance page and saved-history charts.
- `app/src/main/java/com/tgtime/app/` — Kotlin WebView bridge, AlarmManager scheduler, reminder receiver and boot/time-change receiver.
- `app/src/main/AndroidManifest.xml` — notification, exact-alarm and boot permissions/receivers.

## Build APK
1. Open the `TGTIME-Android` folder in Android Studio.
2. Allow Android Studio to sync/download the Android Gradle Plugin and Android SDK Platform 35.
3. Choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. The debug APK is normally created at `app/build/outputs/apk/debug/app-debug.apk`.
5. Transfer the APK to the Android phone and install it.

The ZIP contains Android Studio source files, not a prebuilt APK. This environment did not have Gradle/Android SDK available to compile it.

## Notifications
- On first launch, Android 13+ notification permission is requested automatically.
- Routine and event alarms are scheduled by native Kotlin `AlarmManager`; schedules are refreshed when routine or event data changes.
- Android 12+ exact-alarm access may require the user to allow the special access in system settings. If unavailable, the app falls back to inexact alarms.
- Reboot, time-change and app-replacement broadcasts trigger rescheduling.
- Force-stop, revoked permissions, Doze mode and manufacturer battery restrictions can delay or suppress notifications. No guarantee is made while force-stopped.

## Data compatibility
The HTML retains existing keys including `tg_routine_v2`, `tg_events_v2`, and `tg_day_YYYY-MM-DD`. WebView DOM storage remains enabled. Browser localStorage from a separate browser/app is not automatically imported into this app's WebView origin.
