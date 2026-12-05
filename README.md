<div align="center">

<img src="assets/banner.png" alt="MorsingMaster – Learn · Practice · Transmit" width="100%">

<br>

[![Platform](https://img.shields.io/badge/platform-Android%206.0%2B-55d8a4?style=for-the-badge&logo=android&logoColor=white&labelColor=060a0e)](#requirements)
[![Version](https://img.shields.io/badge/version-1.0.0-55d8a4?style=for-the-badge&labelColor=060a0e)](../../releases)
[![Status](https://img.shields.io/badge/status-active%20development-b388ff?style=for-the-badge&labelColor=060a0e)](ROADMAP.md)
[![Language](https://img.shields.io/badge/language-German%20(EN%20soon)-ffb74d?style=for-the-badge&labelColor=060a0e)](#-language-availability)

**Learn Morse code the proven way, practice it every day, and transmit it with sound, light or vibration.**

[Download](#-download--installation) · [Features](#-features) · [Roadmap](ROADMAP.md) · [Privacy](PRIVACY.md) · [Report a bug](../../issues/new/choose)

</div>

---
<p align="center">
  <a href="https://github.com/thePinboard/MorsingMaster/tree/main/release">
    <img src="https://img.shields.io/badge/DOWNLOAD-ANDROID_APK-198754?style=for-the-badge&logo=android&logoColor=white" alt="Download MorsingMaster APK" width="420">
  </a>
</p>
## 📡 About

**MorsingMaster** is an Android app for learning, practicing and using **Morse code and digital telegraphy**. It combines a structured, Koch-method-based training course with a hand-key practice mode, a real-time microphone decoder and several ways to send Morse signals – all in a focused, dark interface that stays out of your way.

Whether you are a complete beginner, a ham radio enthusiast or just curious about the language of dots and dashes: MorsingMaster takes you from your first letter to confident copying.

> [!IMPORTANT]
> ## 🌐 Language availability
> **The current release (v1.0.0) is available in German only.**
> A new version **with language selection** (including English) is planned for release **within the next few days**. Watch this repository (**Watch → Custom → Releases**) to get notified as soon as it is out.

---

## ✨ Features

### 🎓 Learn
- **Koch method training** – start with just two characters (**K** and **M**); every time you reach **9 out of 10** correct answers, a new character is unlocked.
- **Morse tree** – an interactive decision tree: start at the antenna, follow a dot to the next round node and a dash to the next rectangular node. Tap any letter to see its path and hear its tone.
- **Morse alphabet** – full reference including digits, umlauts and punctuation, with tap-to-hear playback and search by character or Morse sequence.
- **Progress overview** – your personal learning status at a glance.

### 🏋️ Practice
- **Reading sequences** – read the Morse pattern and pick the correct text.
- **Short characters & mixed groups** – recognize characters with irregular spacing and longer pauses between groups.
- **Timed rounds** – detect the signal before the response time runs out.
- **Farnsworth timing** – learn characters at full speed with extended gaps, the classic way to avoid counting dots.
- **Historical radio mode** – copy messages with the sound of a vintage receiver and classic telegraphy rhythm.
- **Hand key** – tap *DIT* or *DAH*, or hold the key and let the app separate characters from your natural pauses. Choose between a clean tone and a **mechanical key sound**.

### 📶 Transmit & receive
- **Morse terminal** – type a message (up to 320 characters) and send it as **sound**, **light** (device flashlight or screen flash) or **vibration**.
- **Microphone decoder** – hold your phone near an audible Morse signal and watch it being decoded live.
- **Adjustable speed and pitch** – set speed in **WPM** and tone frequency in **Hz**.
- **Message archive** – save messages locally on your device and reload them any time.
- **Share** – export plain text and Morse code to any app that accepts text.

---

## 📲 Download & installation

1. <p align="center">
  <a href="https://github.com/thePinboard/MorsingMaster/tree/main/release">
    <img src="https://img.shields.io/badge/DOWNLOAD-ANDROID_APK-198754?style=for-the-badge&logo=android&logoColor=white" alt="Download MorsingMaster APK" width="420">
  </a>
</p>
2. Open the file on your Android device.
3. If prompted, allow installation from this source (*Settings → Apps → Special access → Install unknown apps*).
4. Launch **MorsingMaster** and start with your first characters.

**Verify your download (optional)**

```text
SHA-256  2558fa2e252b185068afa950f9a19f98fd32d628836e40f9c7f4213ac1fe7d5f
```

```bash
# Linux / macOS
sha256sum MorsingMaster-1.0.0.apk
# Windows (PowerShell)
Get-FileHash .\MorsingMaster-1.0.0.apk -Algorithm SHA256
```

---

## 📋 Requirements

| | |
|---|---|
| **Operating system** | Android 6.0 (API 23) or newer |
| **Package name** | `de.morsingmaster.app` |
| **Size** | ~100 KB |
| **Optional hardware** | Microphone (decoder), camera flash (light output), vibration motor |

All hardware features are optional – the app works without them.

---
<p align="center">
  <a href="https://github.com/thePinboard/MorsingMaster/tree/main/release">
    <img src="https://img.shields.io/badge/DOWNLOAD-ANDROID_APK-198754?style=for-the-badge&logo=android&logoColor=white" alt="Download MorsingMaster APK" width="420">
  </a>
</p>

## 🔐 Permissions & privacy

MorsingMaster requests only what each feature needs, and only when you use it:

| Permission | Used for |
|---|---|
| `RECORD_AUDIO` | Microphone decoder – audio is processed live on your device |
| `CAMERA` | Controlling the flashlight to send Morse as light – no photos or video are taken |
| `VIBRATE` | Sending Morse as vibration and haptic feedback |

The app does **not** request internet access, has no accounts, no ads and no analytics. Saved messages stay on your device. Details in [PRIVACY.md](PRIVACY.md).

---

## 🗺️ Roadmap

- [x] v1.0.0 – Initial release (German)
- [ ] **Language selection incl. English – coming in the next few days**
- [ ] More languages
- [ ] Further training modes and statistics

See [ROADMAP.md](ROADMAP.md) for details and [CHANGELOG.md](CHANGELOG.md) for release notes.

---

## 🐞 Feedback & support

Found a bug or have an idea? [Open an issue](../../issues/new/choose) and include your device model and Android version. Feedback during active development is very welcome.

---

## 📄 License

Copyright © 2026 Daniel Kiebler. All rights reserved. See [LICENSE](LICENSE).

---

<div align="center">

**Developed by Daniel Kiebler** · Made with ❤️ for everyone who loves the sound of dots and dashes

<sub>· · · &nbsp; — — — &nbsp; · · ·</sub>

</div>
