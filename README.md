# Minagi Alarm ✦

> [简体中文](README.zh.md) · [日本語](README.ja.md)

A refined, elegant desktop alarm clock—**Alarms, Timer, Clock Mode, Desktop Mode**—all in one.

Built with **Tauri v2** (React + Rust), lightweight, beautiful, and ready to use.
Supports **Windows 10** and **Windows 11**.

---

## ✨ Features

- 🕐 **Alarms** — Supports multiple alarms with custom ringtones, custom notes, and different repeat schedules
- ⏳ **Timer** — Preset and custom countdown durations, with custom ringtone and custom reminder text
- 🎵 **Custom Ringtones** — Import `mp3 / wav / ogg / flac / m4a / aac`, plus built-in refined chimes
- 🖼️ **Clock Mode** — Compact and elegant clock display, draggable & resizable. Supports up to 5 sticky notes with custom content. Built-in music player with imported music support and shuffle mode
- 🪟 **Desktop Mode** — Embeds the window into the desktop with mouse-through support. Right-click the tray icon to exit Desktop Mode
- 🌐 **Multilingual** — Supports 简体中文 · 繁體中文 · English · 日本語 interface languages
- 🎨 **Theme Colors** — Custom accent color with sakura blossom mouse-trail particle effects
- 🖼️ **Custom Backgrounds** — Custom background images with mouse parallax tracking
- 🪟 **Window Opacity** — Independent transparency control for the software UI and Desktop Mode
- 🖱️ **System Tray** — Tray resident support with right-click context menu shortcuts
- 🚀 **Performance** — ~20 MB installer, built on Tauri v2 + Rust, instant startup

---

## 📖 Usage

| Action | Description |
|:---|:---|
| 🕐 **Add Alarm** | Go to the Alarm tab, click "Add", set the time, ringtone, and repeat rules |
| ⏳ **Timer** | Switch to the Timer tab, select a preset or custom duration |
| 🎨 **Change Theme** | In Settings, click the theme color swatch to pick your color |
| 🖼️ **Background Image** | In Settings, pick a background image, adjust opacity, scale & offset |
| 🌸 **Sakura Effect** | In Settings, enable the sakura effect, adjust count, color & opacity |
| 🖥️ **Clock Mode** | Double-click the time display, or set the startup page to Clock Mode |
| 📝 **Sticky Notes** | Right-click empty space in Clock Mode to add a note (up to 5); drag to reposition / double-click to edit / right-click the pin to delete or export as Markdown |
| 🎵 **Background Music** | Double-click the clock in Clock Mode to open the music player; supports shuffle mode |
| 🪟 **Desktop Mode** | Click the button on the title bar or use the tray menu to enter Desktop Mode; right-click the tray icon to exit |
| 🗣️ **Switch Language** | Select your language in Settings — supports 简体中文 · 繁體中文 · English · 日本語, applies immediately |

---

## 🖼 Screenshots

![](screenshots/en/EN-01.jpg)

*01: Alarm UI*

![](screenshots/en/EN-02.jpg)

*02: Edit Alarm*

![](screenshots/en/EN-03.jpg)

*03: Timer UI*

![](screenshots/en/EN-04.jpg)

*04: Settings 1*

![](screenshots/en/EN-05.jpg)

*05: Settings 2*

![](screenshots/en/EN-06.jpg)

*06: Settings 3*

![](screenshots/en/EN-07.jpg)

*07: Settings 4*

![](screenshots/en/EN-08.jpg)

*08: Settings 5*

![](screenshots/en/EN-09.jpg)

*09: Clock Mode UI*

![](screenshots/en/EN-10.jpg)

*10: Clock Mode Music Player*

![](screenshots/en/EN-11.jpg)

*11: Clock Mode Help*

---

## 🎬 Video

Watch the introduction video on Bilibili: [Minagi Alarm 介绍视频](https://www.bilibili.com/video/BV1duGK6CEdB)

> 💬 The video only has Chinese audio and subtitles.

---

## 📦 Download

Download the latest installer from the [Releases](https://github.com/TohnoSeika/minagi-alarm/releases) page.

> 💡 Current version **v1.6.2**, ~20 MB installer. Windows build is an NSIS setup program.

---

## 📋 Changelog

### v1.6.2
1. Fixed the window popping back up when clicking minimize after starting a countdown, and improved the feature code and UI experience.

### v1.6.1
1. Missed alarms ring within a 10-minute window; occurrences that already rang are remembered so they won't repeat after a restart. One-time alarms switch off automatically once the window passes.
2. Snooze state is now persisted — it resumes after a restart and is cleaned up if the app was closed for too long.
3. A corrupted store file is backed up to `.bad` instead of being overwritten.
4. Fixed custom ringtones occasionally staying silent; falls back to the built-in chime when loading fails.
5. Fixed some buttons still showing the default pink on hover or press after changing the theme color.
6. Buttons and selected items switch to dark text on very light theme colors for better contrast.
7. Desktop-mode opacity now previews live only while in desktop mode; when launched hidden at startup, entering desktop mode from the tray now shows the window.
8. Translated the remaining file dialogs and error messages; notification texts are localized; no more white flash at startup; the installer overwrites in place without asking you to uninstall first.

### v1.6.0
1. Clicking the alarm / countdown notification now brings the app window back.
2. Background images are saved to disk instead of being embedded in the settings file.
3. Performance and stability improvements (idle sakura effect, drag handling, background throttling).
4. Fixed: one-time alarms now switch themselves off after ringing; startup no longer wipes saved alarms.

### v1.5.0
1. Officially open-sourced (MIT License).
2. Fixed potential software bugs.

### v1.4.0
1. Migrated from Electron to Tauri architecture.
2. Wallpaper Mode renamed to Desktop Mode.
3. Multilingual interface support: 简体中文 · 繁體中文 · English · 日本語.
4. Resolved numerous UI and functionality issues caused by the architecture migration.
5. Extensive UI and functionality optimizations and bug fixes.

### v1.3.0
1. Added Wallpaper Mode (now Desktop Mode).
2. Added auto-start on boot.
3. Extensive UI and functionality optimizations and bug fixes.

### v1.2.0
1. Added option to start the app in Clock Mode.
2. Added seconds display toggle.
3. Renamed "Background Opacity" to "Background Image Opacity", "Interface Opacity" to "Window Opacity".
4. Show "Mouse Effect Opacity" text when hovering over the opacity slider.
5. Removed "(without exiting)" from the close-to-tray description.
6. Sakura mouse effect now defaults to off.
7. Timer ring re-centers when no reminder text is set.
8. Added sticky notes in Clock Mode with full functionality.
9. Added music player in Clock Mode with full functionality.
10. Added startup page selection.
11. Added player volume control.
12. Fixed numerous bugs and improved many features.
13. Extensive UI and functionality optimizations and bug fixes.

### v1.1.0
1. Added Clock Mode — displays only the time and background image.
2. Extensive UI and functionality optimizations and bug fixes.

### v1.0.0
Completed basic functionality.

---

## 🤖 AI Assistance

Parts of this project's code and UI design were created with AI assistance.

---

## 📜 License

Released under the [MIT License](./LICENSE).
See [LICENSE](./LICENSE) · [LICENSE.zh](./LICENSE.zh) · [LICENSE.ja](./LICENSE.ja) for details.

---

> This software is free of charge and will never ask for payment.
> Developed by Tohno Seika
