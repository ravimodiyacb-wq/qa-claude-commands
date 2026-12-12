---
description: Fill an Android emulator with test contacts, call history and SMS (normal, edge-case and stress sets) for caller-app testing
argument-hint: [optional: small | realistic | stress | edge]
---

You are filling an Android emulator with fake test data so a caller / dialer app looks like a real user's phone.
All data is made up. Use it only on an emulator, never on a real phone.

Tools: `$adb = "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe"`, always with `-s emulator-XXXX`.
If you use the Bash tool (Git Bash), put `export MSYS_NO_PATHCONV=1` first, or device paths like `/sdcard/...` get rewritten.

## Step 1 — Ask (every time)

If `$ARGUMENTS` is empty, use AskUserQuestion:
- "Which data set?":
  - "Realistic (Recommended)": 150 contacts, 80 calls, 15 SMS
  - "Small": 20 contacts, 25 calls, 5 SMS
  - "Edge cases": ~40 tricky contacts/numbers only (see list below)
  - "Stress": 2000 contacts, 500 calls
- "Clear existing contacts and call history first?": "Yes, start clean (Recommended)" / "No, add on top".
- "Which country's number format?": "India (+91)", "US (+1)", "Mixed".

## Step 2 — Emulator

Use a running `emulator-*` from `adb devices`; prefer `Loc_Small_API37`. If none is running, start one in the background and wait for `getprop sys.boot_completed` = `1` (see `test-localization.md`). Never seed a real phone.

## Step 3 — Clear (if chosen)

- Contacts **and** call log: `adb shell pm clear com.android.providers.contacts` (they share one database).
- SMS can't be deleted with adb on this image. If the user wants SMS cleared too, ask, then restart the emulator with `-wipe-data` (this resets the whole phone, apps included).
- Check: `content query --uri content://com.android.contacts/contacts --projection _id | grep -c Row` → `0`.

## Step 4 — Contacts (fast: vCard import)

Adding contacts one by one with `content insert` takes ~4 s each, so only use it for under ~15 contacts. Otherwise:

1. Write a vCard 3.0 file in a new scratchpad folder (UTF-8, CRLF line ends), one card per contact:
   `BEGIN:VCARD / VERSION:3.0 / FN:<full name> / N:<last>;<first>;;; / TEL;TYPE=CELL:<number> / [TEL;TYPE=WORK:..] / [EMAIL:..] / [ORG:..] / END:VCARD`
2. `adb push seed.vcf /sdcard/Download/seed.vcf`
3. `adb shell am broadcast -a android.intent.action.MEDIA_SCANNER_SCAN_FILE -d file:///sdcard/Download/seed.vcf`, wait 2 s, then get its id:
   `content query --uri content://media/external/file --projection _id --where "_display_name='seed.vcf'"`
4. `adb shell am start -a android.intent.action.VIEW -d content://media/external/file/<id> -t text/x-vcard --grant-read-uri-permission -p com.google.android.contacts`
5. Dump the UI, find **"Device only"** (under "Save imported contacts to") and tap the centre of its `bounds`. Importing 100 contacts takes ~4 s.
6. Check the count matches, then delete `/sdcard/Download/seed.vcf`.

Contact mix for Realistic: mostly normal names in the chosen country's style, plus ~10% with 2 numbers, ~10% with email/company, some starred favourites, plus all the edge cases below.

## Step 5 — Edge-case contacts (always add in Realistic and Edge)

- Very long name (60+ chars), single-letter name, name with emoji (🎉 Party Ravi), name in Hindi / Gujarati / Arabic / Chinese, all-caps name
- Name that is only a number, contact with no name (number only), same name twice with different numbers
- Same number saved under two contacts
- Number formats: `+91 98765 43210`, `09876543210`, `9876543210`, `+1 (555) 010-0123`, `+44 20 7946 0958`, short code `121`, service number `1800-180-1234`, emergency-looking `112`
- Very long number (15+ digits), number with extension `+1 555 010 0199 ext 42`
- Contact with 5+ numbers

## Step 6 — Call history

One row per call; push a shell script with all the lines and run it once (`sh /data/local/tmp/calls.sh`), ~1.5 s per row:

```
content insert --uri content://call_log/calls --bind number:s:<number> --bind type:i:<type> --bind date:l:<epoch ms> --bind duration:i:<seconds> --bind new:i:<0|1>
```
- `type`: 1 incoming, 2 outgoing, 3 missed, 5 rejected, 6 blocked
- Spread `date` over the last 30 days (today, yesterday, last week, older) so date headers show; several calls in a row from the same number (grouping).
- Mix: ~45% incoming, 30% outgoing, 15% missed (`new:i:1` for unseen missed), 5% rejected, 5% blocked. Durations 0 s for missed/rejected, 5 s–45 min otherwise, plus one very long call (3 h+).
- Include saved contacts, unknown numbers, private/hidden (`number:s:` empty, add `--bind presentation:i:2`), and the edge-case numbers.

## Step 7 — SMS

Fake incoming SMS (quick): `adb emu sms send <number> "<text>"` (sender digits only, e.g. `5550100`). Include: an OTP ("Your OTP is 482913"), a bank-style alert, a delivery update, a long multi-line message, one in Hindi, one with a link, and a couple from saved contacts.

## Step 8 — Verify and report

- Counts: contacts (`content://com.android.contacts/contacts`), calls (`content://call_log/calls`), SMS (`content://sms`).
- Open the Contacts and Phone apps (or the app under test), take a screenshot of each to show the data is there.
- Tell the user: what was added (counts per type), which edge cases are included, the emulator name, and how to reset (Step 3). Remove the temp files from `/data/local/tmp`.
