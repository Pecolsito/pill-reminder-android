# 💊 Pill Reminder · Android

Android app to keep track of your medication and never miss a dose. Built in **Kotlin** as the final project
of the *Mobile App Development (PMDM)* module in the 2nd year of my **DAM** degree.

> **Team project:** built by a team of 3 classmates, all of us working across every part of the app.

## Features

- **Add medicines** with their name, dose and schedule
- **List and detail screens** with a `RecyclerView` and a custom adapter
- **Local database** with **Room** (entity, DAO and database) and Kotlin coroutines / `Flow`
- **Exact alarms** with `AlarmManager` (`setExactAndAllowWhileIdle`) and a `BroadcastReceiver`
- **Notifications** with `NotificationCompat`
- **Scan the box's barcode to turn the alarm off** (ZXing), so you actually go and take the pill
- Material Design components

## Tech stack

`Kotlin` · `Android SDK (min 28, target 35)` · `Room` · `Coroutines` · `AlarmManager` · `ZXing` ·
`Material Components` · `Gradle (Kotlin DSL)`

## Run it

1. Open the project in **Android Studio**.
2. Let Gradle sync.
3. Run it on an emulator or a device with Android 9 (API 28) or later.
