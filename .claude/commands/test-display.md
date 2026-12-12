---
description: Test an Android app's screens in dark mode, large fonts, display zoom, small/large screens and landscape on an emulator
argument-hint: [optional: APK path, Play Store link, or package name]
---

You are doing display / UI QA on an Android app (e.g. a caller app) on an emulator. Goal: find cut-off text, overlapping views, unreadable colours and broken layouts.

## Step 1 — Ask (every time)

If `$ARGUMENTS` is empty, use AskUserQuestion to ask:
- "What should I test?": "APK file (give path)", "Play Store link", "App already installed (give package name)".
- "Which display checks?" (multiSelect): "All (Recommended)", "Dark mode", "Font size", "Display zoom / screen size", "Landscape", "Bold & high-contrast text".
Never reuse an old build or package without asking.

## Step 2 — Emulator and install

Follow the same emulator and install steps as `/test-localization` (Steps 2–3 of `test-localization.md` in this folder):
- adb: `$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe`, always with `-s emulator-XXXX`. Never change a real phone's settings.
- Prefer the `Loc_Small_API37` emulator (small 720x1280 screen). If missing, ask, then create it as described there.
- Install with `adb install -r -g`, or for a Play link open the store page and let the user install.

Before changing anything, **save the current values** so you can restore them:
`cmd uimode night`, `settings get system font_scale`, `wm density`, `wm size`, `wm user-rotation`, `settings get secure font_weight_adjustment`, `settings get secure high_text_contrast_enabled`.

## Step 3 — Pick the screens

Ask the user which screens matter, or default to these caller-app screens:
1. Onboarding / welcome + permission explanation screens
2. Home (call log / recents), Contacts, Dialer
3. Caller ID popup / overlay during an incoming call — trigger with `adb -s emulator-5554 emu gsm call 5551234567`, end with `adb -s emulator-5554 emu gsm cancel 5551234567`
4. After-call screen — trigger by a call then `gsm cancel`
5. Settings, Language menu, Paywall / premium, any ad screen

For each screen, write down how to reach it (taps from the UI dump `bounds`, `input tap X Y`, back with `input keyevent 4`) so you can repeat it in every display setting.

## Step 4 — Run each display setting

For every setting below: apply it, `am force-stop <pkg>`, relaunch with `monkey -p <pkg> -c android.intent.category.LAUNCHER 1`, wait ~3 s, then visit every screen and save
`adb exec-out screencap -p > shots\<setting>\<NN>_<screen>.png` plus a UI dump (`uiautomator dump`).

| Setting | Apply | Reset |
|---|---|---|
| `baseline` | defaults | — |
| `dark` | `cmd uimode night yes` | `cmd uimode night no` |
| `font_130` | `settings put system font_scale 1.3` | `settings put system font_scale 1.0` |
| `font_200` | `settings put system font_scale 2.0` (Android 14+ max) | same as above |
| `zoom_large` | `wm density 400` (on the 320 dpi small phone) | `wm density reset` |
| `zoom_small` | `wm density 260` | `wm density reset` |
| `big_screen` | `wm size 1080x2400` + `wm density 420` | `wm size reset` + `wm density reset` |
| `landscape` | `wm user-rotation lock 1` (confirm the screenshot is wider than tall) | `wm user-rotation free` |
| `bold_contrast` | `settings put secure font_weight_adjustment 300` + `settings put secure high_text_contrast_enabled 1` | `settings delete secure font_weight_adjustment` + `settings put secure high_text_contrast_enabled 0` |
| `dark_font_130` | dark + font 1.3 together (worst common case) | both resets |

Reset each setting before the next one so they don't mix, unless the row combines them.

## Step 5 — Check every screenshot

Open each PNG (Read it) next to its `baseline` version and check:
- **Text**: cut off, `...` where it shouldn't be, text running outside buttons/cards, overlapping lines, text hidden behind other views
- **Layout**: buttons pushed off-screen or unreachable without scrolling, content not scrollable, overlapping views, big empty gaps, wrong alignment in landscape
- **Dark mode**: dark text on dark background, white boxes left over, icons/logos invisible, hard-coded colours, status/navigation bar wrong colour
- **Caller overlay / after-call**: still fully visible, buttons (answer, block, save contact, message) reachable, name and number not cut off at large fonts
- **Touch targets**: buttons smaller than ~48dp (use UI dump `bounds` and the density)
- **Images**: stretched, blurry, or cropped icons and illustrations
- **Landscape**: screen locked to portrait is OK if intended; note it. Note any crash or lost input after rotating.
- **Crashes**: run `adb logcat -d -b crash` after each setting; any crash = High.

## Step 6 — Restore and report

Restore every value saved in Step 2 (and `wm user-rotation free`).

Write `display-report.md` in the working folder (screenshots in `shots\<setting>\`):
- Build tested (file/link, package, `versionName`), emulator, date
- Table: Setting | Screens checked | Issues | Pass/Fail
- Each issue: setting, screen, screenshot path (and baseline path), what is wrong, severity (High = crash, unreadable or unreachable main action; Medium = cut-off text or overlapping layout; Low = cosmetic)
Give the user a short summary and send the report with SendUserFile.
