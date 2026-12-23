<p align="center">
  <img src="assets/icon.png" alt="AutoBleep" width="128">
</p>

# AutoBleep

**Automatic profanity bleeping in videos — locally, with no video uploads.**

[Українська](README.md) | [Русский](README.ru.md) | [English](README.en.md)

---

## Download

📦 **[Latest version — Releases](https://github.com/autobleep-pro/AutoBleep/releases/latest)**

Each release contains a single file — the installer `AutoBleep_Setup_2.4.0.exe` (about 350 MB). Nothing else needs to be downloaded: the speech recognition model, FFmpeg, dictionaries and all libraries are already included.

> The release description includes the installer's SHA-256 checksum so you can verify the download is complete and unchanged.

---

## What it is

AutoBleep detects profanity in spoken audio and replaces it with a beep or your own sound (MP3, WAV, OGG). Speech recognition and video processing run **entirely on your computer**: your video is never uploaded anywhere.

The program works with Russian and Ukrainian speech, as well as surzhyk. The interface is available in Russian, Ukrainian and English.

### Features

- **Simple window**: choose a video, choose where to save it, press "Start processing".
- **Two bleep modes**: "Beep" or "Custom sound" (MP3 / WAV / OGG).
- **Video language**: "Auto", "Русский", "Українська".
- **Dictionaries**: "Basic (profanity)" and "Extended (profanity)" — common and rare forms, surzhyk and coarse words.
- **Your own words**: add a word to the blocked list (with an "all word forms" checkbox) or to the whitelist. Words are stored in the `dict` folder and applied on the next run.
- **"Recognized words"**: a notebook listing every word from the last video with timestamps; you can see what the program heard and what was bleeped.
- **Live progress**: time estimate, cancellation, live log and an "Open folder" button. The log file path is shown in the About window.
- **Three interface languages**: Russian, Ukrainian, English (`RU | UA | EN` switch in the window header).
- **Update check**: a "Check for updates" button in the About window — it contacts GitHub only when clicked; if a new version is available, an "Open download page" button appears.
- **Works offline**: no internet connection is needed for recognition or processing.

---

## Screenshots

<p align="center">
  <img src="assets/screenshots/main.png" alt="AutoBleep main window" width="720"><br>
  <em>Main window: processing a video</em>
</p>

<p align="center">
  <img src="assets/screenshots/main_done_masked.png" alt="Done: processing log" width="360">
  <img src="assets/screenshots/dictionary_masked.png" alt="Dictionary" width="360"><br>
  <em>Processing log and dictionary</em>
</p>

<p align="center">
  <img src="assets/screenshots/recognized_words_masked.png" alt="Recognized words" width="360">
  <img src="assets/screenshots/license.png" alt="License" width="360"><br>
  <em>Recognized words and license window</em>
</p>

<p align="center">
  <img src="assets/screenshots/about.png" alt="About" width="340"><br>
  <em>About window</em>
</p>

<p align="center">
  <em>Profanity in the screenshots is masked.</em>
</p>

---

## Requirements

- Windows 10 or Windows 11 (64-bit).
- 16 GB of RAM (32 GB recommended).
- About 1 GB of free disk space for the installed program.
- The installer is about 350 MB.

---

## Installation

1. Open [Releases](https://github.com/autobleep-pro/AutoBleep/releases/latest) and download `AutoBleep_Setup_2.4.0.exe`.
2. Run the installer. Administrator rights are not required: the program is installed for the current user only.
3. Optionally choose the installation folder (default: `%LOCALAPPDATA%\Programs\AutoBleep`). Short paths such as `C:\AutoBleep` or `J:\AutoBleep` also work.
4. A Start menu shortcut is created automatically. A desktop shortcut is optional.
5. Launch **AutoBleep** from the Start menu.

### Windows SmartScreen: this is normal

The installer is not signed with a paid code-signing certificate, so on first launch Windows may show the blue **"Windows protected your PC"** screen with "Unknown publisher".

To run it:

1. Click **More info**.
2. Click **Run anyway**.

This is the standard Windows warning for software without an expensive certificate. You can verify the file yourself:

- compare the **SHA-256** of the downloaded installer with the checksum in the release description (in PowerShell: `Get-FileHash .\AutoBleep_Setup_2.4.0.exe -Algorithm SHA256`);
- optionally upload the installer to [VirusTotal](https://www.virustotal.com/gui/home/upload) and check it with antivirus engines.

---

## Trial and activation

- The first **7 days** after the first launch are a free trial period.
- During the trial, up to **30 minutes of video per day** can be processed for free. The limit counts the duration of the videos, not how long the program runs.
- The limit resets every day. If a video does not fit into what is left for today, the program warns before starting and offers to activate a key.
- An activation key removes all limits: full access to video processing with no daily caps, around the clock (licenses are available for a month or another term).
- When the 7-day trial ends, the "License" window opens automatically and processing is blocked until a key is entered.
- An activation key is **bound to a device ID** and works offline.

How to get a key:

1. Open the **License** window in the program.
2. Click **Copy ID**.
3. Email **autobleep.pro@gmail.com** with your device ID and the desired term.
4. Paste the received key into the field and click **Activate**.

Activation does not require an internet connection. Do not share your key with anyone except the program author.

---

## Privacy

- Videos and audio are **never uploaded** and are not shared with third parties.
- Speech recognition and video processing are performed locally.
- The program creates no accounts, collects no telemetry and requires no registration.
- Settings, logs and license data are stored in `%LOCALAPPDATA%\AutoBleep`.
- Your custom dictionaries are stored in the `dict` folder next to the installed program.
- The internet is only needed to download the installer, receive a key by email and check for updates (GitHub is contacted only when you click "Check for updates" in the About window).

---

## License

The program is distributed under a proprietary license. The trial period is 7 days, with up to 30 minutes of video per day; full access without limits requires an activation key. See [LICENSE.md](LICENSE.md) for the terms of use.

Copying, distributing, reselling, modifying or bypassing the program's protection without the copyright holder's permission is prohibited.

---

## Contact

- Email: **autobleep.pro@gmail.com**
- GitHub: [autobleep-pro/AutoBleep](https://github.com/autobleep-pro/AutoBleep)
- Bugs and suggestions: [GitHub Issues](https://github.com/autobleep-pro/AutoBleep/issues) or email

When requesting a key, always include the device ID from the "License" window.
