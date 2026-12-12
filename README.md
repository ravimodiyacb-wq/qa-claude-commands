# QA Claude commands

Shared Claude Code slash commands for app QA.

## Commands

| Command | What it does |
|---|---|
| `/test-localization` | Asks for a build (APK, Play Store link, or installed package), installs it on an Android emulator, switches every language through the app's own language menu, takes screenshots, and writes `localization-report.md` with untranslated text, truncation, RTL and formatting issues. |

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
- At least one emulator (AVD), e.g. `Medium_Phone_API_37.0` (Android 13+ for per-app languages)

## Use

```
/test-localization
/test-localization C:\builds\app-release.apk
```
