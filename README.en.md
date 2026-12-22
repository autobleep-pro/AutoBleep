<p align="center">
  <img src="assets/icon.png" alt="AutoBleep" width="128">
</p>

# AutoBleep

**Automatic profanity bleeping in videos — locally, with no video uploads.**

[Русский](README.md) | [Українська](README.uk.md) | [English](README.en.md)

---

## Download

📦 **[Latest version — Releases](https://github.com/autobleep-pro/AutoBleep/releases/latest)**

Each release contains a single file — the installer `AutoBleep_Setup_2.2.0.exe` (about 350 MB). Nothing else needs to be downloaded: the speech recognition model, FFmpeg, dictionaries and all libraries are already included.

> Every release description includes the SHA-256 checksum and a VirusTotal report link for the installer.

---

## What it is

AutoBleep detects profanity in spoken audio and replaces it with a beep or your own sound (MP3, WAV, OGG). Speech recognition and video processing run **entirely on your computer**: your video is never uploaded anywhere.

The program works with Russian and Ukrainian speech, as well as surzhyk. The interface is available in Russian, Ukrainian and English.

### Features

- **Simple window**: choose a video, choose where to save it, press Start.
- **Two bleep modes**: "Beep" or "Custom sound" (MP3 / WAV / OGG).
- **Video language**: "Auto", "Русский", "Українська".
- **Dictionaries**: "Basic (profanity)" and "Extended (profanity)" — common and rare forms, surzhyk and coarse words.
- **Your own words**: add a word to the blocked list (with an "all word forms" checkbox) or to the whitelist. Words are stored in the `dict` folder and applied on the next run.
- **"Recognized words"**: a notebook listing every word from the last video with timestamps; you can see what the program heard and what was bleeped.
- **Live progress**: time estimate, cancellation, live log, "Open folder" and "Open log" buttons.
- **Three interface languages**: Russian, Ukrainian, English (`RU | UA | EN` switch in the window header).
- **Works offline**: no internet connection is needed for recognition or processing.

---

## Requirements

- Windows 10 or Windows 11 (64-bit).
- 16 GB of RAM (32 GB recommended).
- About 1 GB of free disk space for the installed program.
- The installer is about 350 MB.

---

## Installation

1. Open [Releases](https://github.com/autobleep-pro/AutoBleep/releases/latest) and download `AutoBleep_Setup_2.2.0.exe`.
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

- compare the **SHA-256** of the downloaded installer with the checksum in the release description (in PowerShell: `Get-FileHash .\AutoBleep_Setup_2.2.0.exe -Algorithm SHA256`);
- open the **VirusTotal** report link from the release description and check that no antivirus flags the file.

---

## Trial and activation

- The first **7 days** after the first launch are free and require no key.
- When the trial ends, the "License" window opens automatically and processing is blocked until a key is entered.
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
- The internet is only needed to download the installer, receive a key by email and (in versions with update checks) to request information about a new version from GitHub.

---

## License

The program is distributed under a proprietary license. The trial period is 7 days; further use requires an activation key. See [LICENSE.md](LICENSE.md) for the terms of use.

Copying, distributing, reselling, modifying or bypassing the program's protection without the copyright holder's permission is prohibited.

---

## Contact

- Email: **autobleep.pro@gmail.com**
- GitHub: [autobleep-pro/AutoBleep](https://github.com/autobleep-pro/AutoBleep)
- Bugs and suggestions: [GitHub Issues](https://github.com/autobleep-pro/AutoBleep/issues) or email

When requesting a key, always include the device ID from the "License" window.
