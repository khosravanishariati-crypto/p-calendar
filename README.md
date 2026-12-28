# Taqvim Planner

Offline Persian / Hijri / Gregorian calendar and daily planner for Android 8.0 (API 26) and later.

**Build status:** the calendar, recurrence and reminder logic is unit-tested (14 tests pass).
The Android code (database, notifications, screens) has **not yet been compiled or run**.

## Build the APKs

### On GitHub (no software to install)
1. Create a new repository on github.com.
2. Upload the **contents** of this folder. The `.github` folder is hidden on some computers; make sure it is included
   (or create `.github/workflows/build.yml` with "Add file > Create new file" and paste its contents).
3. Open the **Actions** tab and wait for "Build APK" (or press "Run workflow").
4. Open the finished run and download the **apk** artifact. It holds `debug/app-debug.apk` and `release/app-release.apk`.

If the run fails, copy the lines containing `error:` or `e:` from the log so they can be fixed.

### In Android Studio
Open the folder, let Gradle sync, then use Build > Build APK(s), or run `./gradlew assembleDebug assembleRelease`.
Needs JDK 17 and Android SDK 36. Output: `app/build/outputs/apk/`.

### Your own release key
Without one, the release APK is signed with a temporary debug key, which changes between cloud builds,
so an update cannot be installed over the old app (export a backup, uninstall, reinstall).

    keytool -genkeypair -v -keystore release.jks -alias planner -keyalg RSA -keysize 2048 -validity 10000

Add GitHub repository secrets `KEYSTORE_BASE64` (`base64 -w0 release.jks`), `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`.
Keep the file and passwords safe and private.

## Install and use
Copy the APK to the phone, open it and allow installation from that source. Allow notifications on first launch.
Some manufacturers (Xiaomi, Huawei, Samsung and others) stop background apps: set this app's battery use to unrestricted.
Tap + to add items. Settings holds language, calendar, reminders, working days, Hijri method and backup.

## Architecture
MVVM with a layered single module (`app/src/main/java/app/taqvim/planner`):

| Package | Role |
|---|---|
| `domain` | Pure Kotlin: calendar conversion, recurrence, "next reminder" rules. No Android dependencies. |
| `data` | Room database, repository, settings, JSON backup |
| `notify` | AlarmManager scheduling, notifications, boot and time-change receivers |
| `ui` | Jetpack Compose screens and ViewModels (Flow) |

Hilt wires the parts together. The domain layer is separate, but ViewModels use data classes such as notes and
categories directly instead of through use-case interfaces.

- **Database:** tasks, events and meetings share the `entries` table with a type column. `reminders`, `attachments`
  and `done_occurrences` belong to an entry; entries reference `categories`; `notes` stand alone.
  Settings are kept in SharedPreferences.
- **Reminders:** one AlarmManager alarm per reminder, for its next occurrence. When it fires, the delivery is recorded
  (no duplicates) and the following one is scheduled. Alarms are rebuilt after reboot, update, clock or time-zone change
  and app start. WorkManager is not used because it cannot fire at exact times.
- **Calendars:** Persian uses the 33-year break-table algorithm; Hijri uses Java's Umm al-Qura or the arithmetic civil
  calendar, plus a manual adjustment of up to 2 days.

## Implemented features
- Three calendars with their own month names and numerals; month, week and day views; all three dates for any day
- Tasks, events, meetings: priority, category (plus custom ones), times, due date, location, participants, notes, attachments
- Daily/weekly/monthly/yearly repeats with interval and end date; monthly and yearly can follow any of the three calendars
- Several reminders per item: presets, custom minutes, or a specific date and time; snooze, dismiss, done from the notification
- Search and filters, notes, dashboard, light/dark theme, Persian/Arabic RTL and English LTR, backup and restore

## Known limitations
- Not yet compiled or tested on a device or emulator (see checklist below).
- Targets API 36, not the newest Android SDK, to use an established set of libraries.
- Uses system fonts; no bundled Persian or Arabic typeface. The dynamic-colour theme is not used.
- Times follow the device's current time zone; an event cannot be pinned to another zone.
- Editing or deleting a repeating item affects the whole series; single occurrences can only be marked done.
- Changing the time of a repeating item does not reset which occurrences were marked done.
- Attachments are links to files; backups store the link, not the file, and it may not work on another phone.
- Due dates are shown and sorted on, but reminders are relative to the item's date and start time.
- All-day reminders are relative to 09:00.
- Umm al-Qura and civil Hijri dates can differ from local moon sighting by a day or two.
- Backup/export is JSON only (no .ics).
- A force-stopped app receives no alarms until it is opened again (Android behaviour).

## Device test checklist
1. Create a task 2 minutes ahead with "At start time", close the app, confirm the notification and each button.
2. Set a reminder 5 minutes ahead, restart the phone, confirm it arrives.
3. Change the time zone and check the next reminder on Home.
4. Deny, then allow notifications (Android 13+); revoke exact alarms (Android 12).
5. Switch to Persian, Arabic and English; check layout and the 12-hour clock.
6. Export a backup, delete an item, restore.
7. Add a monthly Persian and a yearly Hijri item and check the dates in the calendar.
