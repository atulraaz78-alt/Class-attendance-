# Class Attendance (Android, offline)

A native Android app (Java, no third-party libraries) for recording student
attendance day by day. All data is stored on the phone in a local SQLite
database. No internet or permissions are needed.

## Features
- Multiple classes; **class name is editable** (long-press a class on the home
  screen, or menu → *Rename class* inside a class).
- Add, edit and delete students (name + optional roll number).
- Pick any date (‹ › buttons or tap the date) and tap **P** (present) or
  **A** (absent) per student. Tap the same button again to clear.
- Menu: mark all present / all absent / clear day, delete class.
- **Report**: days present, days absent and attendance % per student, with a
  *Share* button (sends the report as text via WhatsApp, SMS, etc.).

## Get the APK (pick one)

### Option A: Android Studio (on a computer)
1. Install Android Studio and choose *Open* → select this folder.
2. Let Gradle sync, then *Build → Build APK(s)*.
3. The file is at `app/build/outputs/apk/debug/app-debug.apk`.

### Option B: No installation, build in the cloud (free GitHub account)
1. Create a new repository on github.com and upload everything in this folder
   (keep the `.github` folder).
2. Open the **Actions** tab → *Build APK* → wait about 3-5 minutes.
3. Open the finished run and download the **ClassAttendance-APK** artifact
   (a zip containing `app-debug.apk`).

### Install on the phone (offline)
Copy `app-debug.apk` to the phone (USB, Bluetooth, Drive, WhatsApp...), open
it, and allow *Install unknown apps* for your file manager when asked.
Works on Android 5.0 (API 21) and newer.
