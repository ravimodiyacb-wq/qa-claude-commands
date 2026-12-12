# QA Claude commands

Shared Claude Code slash commands for app QA.

## Commands

| Command | What it does |
|---|---|
| `/test-localization` | Asks for a build (APK, Play Store link, or installed package), installs it on an Android emulator, switches every language through the app's own language menu, takes screenshots, and writes `localization-report.md` with untranslated text, truncation, RTL and formatting issues. |
| `/test-display` | Asks for a build, then checks every main screen (including the caller-ID popup and after-call screen, using fake calls on the emulator) in dark mode, large fonts (130%/200%), display zoom, a bigger screen, landscape, and bold/high-contrast text. Restores all settings after and writes `display-report.md` with cut-off text, overlaps, dark-mode colour problems and crashes. |
| `/seed-contacts` | Fills the emulator with fake test data: contacts (fast vCard import), call history (incoming, outgoing, missed, rejected, blocked, private numbers, spread over 30 days) and SMS (OTP, bank, Hindi, long text). Sets: small, realistic, edge cases (long names, emoji, other scripts, odd number formats, duplicates) and stress (2000 contacts). Can clear old data first. |

## Install

**Option A — for every project (personal):** copy the command files into your Claude folder.

```powershell
git clone https://github.com/ravimodiyacb-wq/qa-claude-commands.git "$env:USERPROFILE\qa-claude-commands"
```

```powershell
Copy-Item "$env:USERPROFILE\qa-claude-commands\.claude\commands\*.md" "$env:USERPROFILE\.claude\commands\" -Force
```

**Option B — only in this repo:** open a Claude Code session in this folder; commands in `.claude/commands` load automatically.

To get updates later: `git pull`, then copy again (Option A).

## Requirements

- Android Studio SDK at `%LOCALAPPDATA%\Android\Sdk` (adb, emulator, build-tools)
- Java (Android Studio's bundled `jbr` works)
- An Android 13+ (API 33+) emulator. If you don't have one, the command offers to create `Loc_Small_API<NN>` (small screen, best for spotting cut-off text), installing the Android SDK command-line tools first if needed.

Create one yourself:

```powershell
$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"
& "$env:LOCALAPPDATA\Android\Sdk\cmdline-tools\latest\bin\avdmanager.bat" create avd -n Loc_Small_API37 -k "system-images;android-37.0;google_apis_playstore;x86_64" -d small_phone
```

## Use

```
/test-localization
/test-localization C:\builds\app-release.apk
```
