---
description: Test an Android app's languages (localization) on an emulator, from a build or a link you give each time
argument-hint: [optional: APK path or Play Store link]
---

You are doing localization (language) QA on an Android app, on an emulator.

## Step 1 — Ask for the build (every time)

If `$ARGUMENTS` is empty, use AskUserQuestion to ask:
- "What should I test?" with options: "APK file (give path)", "Play Store / download link", "App already installed (give package name)".
Also ask which languages: "All languages the app ships (Recommended)" or "Only these (type them)".

Never reuse an old build or package from a previous run without asking.

## Step 2 — Prepare the emulator

Tools (not on PATH, use full paths):
- SDK: `$env:LOCALAPPDATA\Android\Sdk`
- adb: `<SDK>\platform-tools\adb.exe`
- emulator: `<SDK>\emulator\emulator.exe`
- aapt: newest folder in `<SDK>\build-tools\*\aapt.exe`

- sdkmanager / avdmanager: `<SDK>\cmdline-tools\latest\bin\*.bat` (set `$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"` first)

1. `emulator -list-avds`. Prefer `Loc_Small_API37` (small 720x1280 screen, shows cut-off text best). Also offer `Medium_Phone_API_37.0` for a normal-size check. If the user names another, use that.
2. **If no suitable emulator exists**, ask the user, then create one:
   - Command-line tools missing (`<SDK>\cmdline-tools\latest` not there)? Ask, then install them: get the Windows `cmdline-tools;latest` archive URL, size and SHA-1 from `https://dl.google.com/android/repository/repository2-3.xml`, download to a new scratchpad folder, check the SHA-1, unzip, and move `cmdline-tools` to `<SDK>\cmdline-tools\latest`.
   - Use a system image already in `<SDK>\system-images` if it is Android 13+ (API 33+). If none, ask before downloading one (about 1.5 GB): `sdkmanager "system-images;android-35;google_apis;x86_64"`. `google_apis_playstore` images have the Play Store (needed for Play links) but can't change the system language with root; `google_apis` images can.
   - Create it: `echo no | avdmanager create avd -n Loc_Small_API<NN> -k "<image id>" -d small_phone`.
3. If no `emulator-*` device is in `adb devices`, start it in the background (`run_in_background`): `emulator -avd <name> -no-audio`. Add `-wipe-data -no-snapshot-load` for a fresh-phone start (needed to test the first-launch language). Then poll `adb -s emulator-5554 shell getprop sys.boot_completed` until it is `1` (about 1–2 minutes).
4. Check it works: `adb -s emulator-5554 shell cmd locale get-app-locales com.android.settings` should answer without error.
5. Always target the emulator with `-s emulator-XXXX`. Never change a real phone's settings. When the run ends, leave the emulator running unless the user asks to close it.

## Step 3 — Install the build

- **APK file**: `adb install -r -g "<path>"` (or `install-multiple` for split APKs / unzip an .apks/.xapk first). Get the package name and shipped locales with `aapt dump badging "<path>"` (lines `package: name=` and `locales:`).
- **Play Store link**: take the `id=` from the link as the package name. Open it on the emulator with `adb shell am start -a android.intent.action.VIEW -d "market://details?id=<pkg>"` and ask the user to sign in and press Install themselves (never type passwords). Wait until `pm list packages <pkg>` shows it.
- **Direct download link**: tell the user the file name and site, and ask before downloading. Put it in its own new folder in the scratchpad.
- **Already installed**: confirm with `pm list packages <pkg>`. For locales, pull the base APK (`pm path <pkg>`, `adb pull`) and run aapt on it.

## Step 4 — Test each language

The app has its **own in-app language menu** (often in onboarding and in Settings). Test languages the way a user picks them: through that menu.

First, find the menu: launch the app, dump the UI (`uiautomator dump`), and look for "Language", "App language", a globe icon, or the language screen in onboarding. If you can't find it, ask the user where it is. Note the list of languages the menu shows and compare it with the APK's `locales:` from aapt. Report any language that is in the menu but missing from the APK (or the other way round).

For each language in the in-app menu (always include English and any RTL language like `ar`, `ur`, `fa`, `he`):

1. Open the in-app language menu and tap that language: find its exact position from the UI dump `bounds`, then `adb shell input tap X Y`. Press the Apply/Done/Save button if there is one. Screenshot the language list itself: check that each language name shows in its own script (e.g. "हिन्दी", "العربية") and that the selected one has a checkmark.
2. Check that the change applies right away **and** survives a restart: screenshot, then `adb shell am force-stop <pkg>` and `adb shell monkey -p <pkg> -c android.intent.category.LAUNCHER 1`, wait ~3 s, screenshot again. It should still be in the chosen language.
3. Once per run, also check how the in-app choice and the system work together:
   - `adb shell cmd locale set-app-locales <pkg> --locales <tag>` (API 33+): does the in-app menu show the same language?
   - The first launch after a fresh install should follow the device language, or show the language picker.
   Reset at the end with `--locales ""`.
3. Screenshot: `adb exec-out screencap -p > shots\<tag>\01_launch.png`, and dump text: `adb shell uiautomator dump /sdcard/ui.xml` + `adb pull`.
4. Walk the main screens (onboarding, permissions, home, settings, caller/after-call screens, paywall), ask the user which screens matter if unsure. Take one screenshot + UI dump per screen.
5. Look at every screenshot yourself (Read the PNG) and check:
   - Text still in English (untranslated strings) or raw keys like `@string/...`, `%s`, `%1$d`
   - Text cut off, overlapping, or `...` truncation; buttons wrapping badly
   - Wrong script / boxes (tofu □) instead of letters
   - RTL: layout mirrored, icons/arrows flipped, numbers and phone numbers still readable
   - Dates, times, numbers, currency in local format
   - Mixed languages on one screen
   - In-app language menu: names in their own script, correct checkmark, choice kept after restart, no screen stuck in the old language (e.g. notifications, after-call screen, widgets)

At the end reset: `adb shell cmd locale set-app-locales <pkg> --locales ""`.

## Step 5 — Report

Write `localization-report.md` in the working folder (and keep screenshots in `shots\<locale>\`):
- Build tested (file/link, package, version from `dumpsys package <pkg> | findstr versionName`), emulator, date
- Table: Language | Screens checked | Issues | Pass/Fail
- Each issue: language, screen, screenshot path, what is wrong, expected text if known, severity (High = unreadable/untranslated main flow, Medium = truncation/layout, Low = cosmetic)
Then give the user a short summary and send the report with SendUserFile.
