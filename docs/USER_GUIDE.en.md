# FlyPPTTimer User Guide

> Applies to: **v1.21.0** · System Requirements: Windows 10 / 11 (64-bit)  
> [Back to README](../README.md) · [Changelog](../CHANGELOG.md) · [Download Latest](https://github.com/Hona-Cao/FlyPPTTimer/releases/latest) · [Get Pro on Afdian](https://afdian.com/a/caohunan) · [16-Min Video Walkthrough (CN)](https://www.bilibili.com/video/BV1jzyszfEAa/) · [简体中文指南](USER_GUIDE.zh-CN.md)

## Table of Contents

1. [Installation & First Launch](#1-installation--first-launch)
2. [5-Minute Quick Start](#2-5-minute-quick-start)
3. [Duration Rules & Page-Range Timing](#3-duration-rules--page-range-timing)
4. [Slideshow Sync, Reminders & Exclusion List](#4-slideshow-sync-reminders--exclusion-list)
5. [Appearance, Notch Overlay & Multi-Screen](#5-appearance-notch-overlay--multi-screen)
6. [Hotkeys, Touch Whiteboards & Window Controls](#6-hotkeys-touch-whiteboards--window-controls)
7. [Phone/Tablet Remote, LAN Remote Desktop & Multi-PC Sync (Pro)](#7-phonetablet-remote-lan-remote-desktop--multi-pc-sync-pro)
8. [Conference Stage Control: Backgrounds, Stage Display & Speakers (Pro)](#8-conference-stage-control-backgrounds-stage-display--speakers-pro)
9. [Scenario Presets & Presentation Review](#9-scenario-presets--presentation-review)
10. [Free, Pro & Enterprise License Management](#10-free-pro--enterprise-license-management)
11. [Troubleshooting & Support](#11-troubleshooting--support)

---

## 1. Installation & First Launch

Download the latest package from [GitHub Releases](https://github.com/Hona-Cao/FlyPPTTimer/releases/latest), [Gitee Releases](https://gitee.com/hona-cao/fly-ppttimer/releases), or [flyppttimer.cn](https://flyppttimer.cn/):

- **Portable (`portable-win-x64.zip`)**: Extract to any folder and run directly. Settings stay in the app folder—ideal for USB drives or shared venue PCs.
- **Installer (`setup-win-x64.zip`)**: Extract and run the setup wizard—best for personal laptops and dedicated podium or conference-room PCs.

After launching, the floating timer window appears on screen along with a FlyPPTTimer icon in the system tray. Right-click either the timer window or the tray icon to open **Settings**, **Remote Control**, **Presentation Review**, or to exit.

---

## 2. 5-Minute Quick Start

1. Launch FlyPPTTimer and right-click the floating timer to open **Settings**.
2. In **Duration**, set your default countdown (for example, `08:00`).
3. Keep slideshow sync enabled in **Behavior**.
4. Start a slideshow in Microsoft PowerPoint, WPS Presentation, or full-screen PDF—the timer starts automatically and stops or resets when the slideshow ends.

<p align="center">
  <img src="media/readme/v1.20.2/hero-notch-slideshow.jpg" alt="Notch timer overlay running during a live PowerPoint slideshow" width="95%">
</p>

---

## 3. Duration Rules & Page-Range Timing

In the **Duration** tab, you can configure global defaults and per-file timing rules:

- **Timing Modes**: Supports **Countdown**, **Count-Up**, and **Unlimited** timing.
- **Accidental-Exit Grace Window**: If you accidentally press `Esc` mid-talk and re-enter the slideshow within the configured grace period, the timer resumes seamlessly instead of resetting.
- **Per-Deck Duration Rules**: Assign custom durations and modes to specific PPT or PDF filenames so each talk loads its own timing automatically.
- **Page-Range Timing**: When multiple speakers share a single combined PPT or PDF file, click **Pages** next to a file rule to define separate slide ranges with independent durations and auto-trigger behavior. Entering a configured slide range starts or resets that segment's timer automatically.

<p align="center">
  <img src="media/readme/v1.20.2/timer-page-range.png" alt="Duration settings and page-range timing dialog" width="680">
</p>

---

## 4. Slideshow Sync, Reminders & Exclusion List

In the **Behavior** tab, customize how slideshows trigger timing and how alerts are shown:

- **Slideshow Sync**: Supports Microsoft PowerPoint, WPS Presentation, and full-screen PDFs. Configure what happens when a slideshow starts, exits, or reaches zero (stop, continue counting overtime, etc.).
- **Reminder Modes**:
  - **Simple Reminders**: Quickly set a warning threshold with sound, color change, or flashing.
  - **Custom Reminders**: Add multiple time checkpoints with individual colors, flashing cues, and alert sounds (e.g., 3 minutes left, 1 minute left, time up).
- **Display Options**: Toggle paused-state blinking, compact single-line mode, and overtime display styles.
- **Exclusion List (Blacklist)**: Add warm-up decks, agenda slides, or non-timed files so opening them in slideshow mode will not trigger the timer.

| Slideshow Sync & Reminders | Display Styles & Exclusion List |
| :---: | :---: |
| <img src="media/readme/v1.20.2/reminders-behavior.png" alt="Slideshow behavior and reminder settings" width="440"> | <img src="media/readme/v1.20.2/behavior-blacklist.png" alt="Overtime styles and exclusion blacklist" width="440"> |

---

## 5. Appearance, Notch Overlay & Multi-Screen

In the **Appearance & Display** tab, tailor the visual style and screen placement:

- **Themes & Layout**: Choose from built-in light and dark themes, custom fonts, font sizes, transparency, and window layouts.
- **Notch Style**: Docks a sleek, minimal timer bar centered at the top edge of the screen so it stays clearly visible without covering slide content.
- **Slide Counter**: Optionally display the current slide number alongside the timer.
- **Multi-Monitor & Stage Timer Screen**: When connected to a projector or extended monitor, choose whether the floating timer appears on the presenter screen or the audience display—or enable a dedicated **full-screen Timer Display** for a podium confidence monitor.

| Themes, Typography & Notch Style | Slide Counter, Multi-Screen & Stage Display |
| :---: | :---: |
| <img src="media/readme/v1.20.2/appearance-display.png" alt="Appearance, theme and notch settings" width="440"> | <img src="media/readme/v1.20.2/appearance-multiscreen.png" alt="Slide counter, multi-monitor and stage display settings" width="440"> |

---

## 6. Hotkeys, Touch Whiteboards & Window Controls

In the **Hotkeys & Window** tab, configure keyboard shortcuts and pointer interactions:

- **Global Hotkeys**: Start/pause, reset, adjust time, and show/hide the timer even while PowerPoint or WPS has full-screen focus.
- **Mouse & Touch Whiteboard Actions**: Assign custom actions to **single-click** and **double-click** on the floating timer (ideal for classroom interactive boards), and lock window position to prevent accidental dragging.
- **Launch at Startup**: Start automatically in the background when Windows signs in.

<p align="center">
  <img src="media/readme/v1.20.2/hotkeys-startup.png" alt="Hotkeys, window actions and launch at startup" width="680">
</p>

---

## 7. Phone/Tablet Remote, LAN Remote Desktop & Multi-PC Sync (Pro)

Remote Control lets AV staff manage timing from off-stage, take over the podium desktop over LAN, coordinate dual-PC setups, or turn any tablet into a podium confidence monitor. Your PC and mobile device only need to be on the same local network (or phone hotspot)—no internet access and no companion app required.

### Connecting via QR Code

1. Enable Remote Control in **Settings → Remote Control** (or open the standalone **Remote Control** window).
2. Scan the QR code with your phone, tablet, or second laptop browser:
   - **Remote Control QR**: Opens the web remote to control timing (start/pause/reset/adjust time, fine-tune timer window position), switch decks, jump to slides in both edit and slideshow modes, switch target projection screen, and manage conference backgrounds, Stage Display, or speakers.
   - **Browser Display QR**: Opens a full-screen synchronized timer display in any browser—ideal as a stage confidence monitor.
3. On widescreen devices such as an iPad or laptop browser, the remote automatically expands into a **3-column console** showing Timer, Decks, and Venue Stage Control side by side.

### LAN Remote Desktop (New in v1.21.0)

- **Standalone Browser Desktop**: After enabling **Allow Remote Desktop** on the host PC, launch the dedicated Remote Desktop view directly from the web remote. Click **Start Viewing** to watch the screen, or **Start Control** to send mouse and keyboard input; reconnect anytime using the same link.
- **Pinned PPT Shortcuts & Touch Gestures**: The top bar keeps Prev/Next Slide, Start from Beginning/Current, Black Screen, and End Show within reach; phones and tablets support trackpad gestures.
- **Adaptive Quality & Monitor Switching**: Switch monitors, resolution, and frame rate on the fly. Prefers H.264 by default (HEVC optional) with automatic fallback to JPEG; adaptive quality adjusts smoothly while keeping the previous frame during transitions, and automatically pauses streaming when the tab goes to the background.
- **Security Notice**: LAN Remote Desktop runs over local HTTP with full desktop control. Use only on trusted local networks, keep the link private, and turn off **Allow Remote Desktop** on the host PC when done.

### Multi-PC LAN Sync

- Pro PCs on the same local network automatically discover each other and can send pairing control requests. The target PC prompts with **Accept**, **Trust** (auto-approve next time), or **Reject**.
- When paired secondary PCs are online, tablet and desktop browsers expand into a full-width dual-PC console, while phones show compact switcher tabs in the top bar.

<p align="center">
  <img src="media/readme/v1.20.2/remote-widescreen.png" alt="Widescreen 3-column browser remote control console" width="95%">
</p>

### Desktop Remote Window & LAN File Upload

- **Quick Projection Modes**: Switch between PC screen only, Duplicate, Extend, and Second screen only directly from the desktop Remote Control window.
- **Wireless LAN Upload**: Enable LAN file receive in Remote Control settings so speakers or staff can upload PPT, PDF, or venue media from a browser straight to the venue PC with live upload progress percentage and transferred size—no USB swapping needed.
- **Port Management**: If a default port is busy, change it in settings and refresh the QR codes.

<p align="center">
  <img src="media/readme/v1.20.2/remote-control-window.png" alt="Desktop Remote Control window" width="560">
</p>

| Remote Control & QR Codes | Port Management & LAN Upload |
| :---: | :---: |
| <img src="media/readme/v1.20.2/remote-settings.png" alt="Remote control settings" width="440"> | <img src="media/readme/v1.20.2/remote-ports.png" alt="Port management and LAN file receive settings" width="440"> |

---

## 8. Conference Stage Control: Backgrounds, Stage Display & Speakers (Pro)

Keep the audience projector looking polished between talks without ever exposing your desktop:

- **Conference Backgrounds & Looping Warm-Up Video**: Import event backdrop images, PDF pages, or auto-looping warm-up videos in **Conference Backgrounds**, and enable automatic display while idle or right after a slideshow ends.
- **Stage Display & 3-Zone Slideshow**: Dedicated **Stage Display** joins Backgrounds and Speakers with unified **ordered image slideshows**, **click-to-play**, List / 2- / 3- / 4-column thumbnail views, and drag-and-drop / `Ctrl+V` import on desktop.
- **Unified Media Library & Speakers**: Use the bottom **Media Library** to browse local or wirelessly uploaded image/video thumbnails and dispatch them in one click; configure speaker portraits and linked PPT / PDF files in **Speakers** for smooth transitions without losing window focus.

| Conference Backgrounds & Audience Preview | Speaker Profiles & Linked Decks |
| :---: | :---: |
| <img src="media/readme/v1.20.2/venue-backgrounds.png" alt="Conference background settings" width="440"> | <img src="media/readme/v1.20.2/speakers-settings.png" alt="Speaker settings and linked decks" width="440"> |

---

## 9. Scenario Presets & Presentation Review

- **Scenario Presets**: Save complete timer, reminder, appearance, and stage settings as named presets (for example, *8-Min Talk*, *Thesis Defense*, *45-Min Lecture*) and switch between them in one click.
- **Presentation Review**: Automatically records total session time and per-slide pacing for each completed slideshow. Open **Presentation Review** from the tray menu to inspect pacing and export reports.

<p align="center">
  <img src="media/readme/v1.20.2/scenarios.png" alt="Scenario presets" width="640">
</p>

---

## 10. Free, Pro & Enterprise License Management

- **Free**: Core presentation timing features are free forever (PowerPoint / WPS / full-screen PDF auto sync, per-deck rules, page-range timing, multi-stage reminders, themes & Notch overlay, multi-screen support, scenario presets, and presentation review).
- **Pro**: Unlocks phone/tablet remote control, LAN remote desktop, multi-PC LAN sync, full-screen Browser Display, LAN file upload, conference backgrounds & warm-up video, Stage Display, and speaker switching, with a built-in **7-day full-feature trial**.
- **Enterprise**: Built for universities, hospitals, AV teams, and air-gapped rooms, adding **centralized sub-key management**, seat tracking/recovery, and **device-bound offline activation**.

### Personal Pro Purchase & Auto-Activation

1. Open **Settings → General / License** and click **Purchase**, or visit [Afdian · FlyPPTTimer](https://afdian.com/a/caohunan).
2. Choose a plan:
   - **3 Months**: ¥5 CNY
   - **1 Year**: ¥10 CNY
   - **Lifetime**: ¥20 CNY
3. Orders initiated from inside the app activate automatically within **2–3 seconds** after payment.
4. To move your license to another PC, click **Deactivate** on the current computer and activate on the new one.
5. Legacy manual activation keys remain fully supported.

### Enterprise Centralized & Offline Licensing

- **Management PC**: Activating an Enterprise master key online turns that computer into the Management PC, unlocking **Settings → General → Sub-Account Settings** to issue online or device-bound offline sub-keys, inspect binding status, edit notes/expiration, and revoke seats.
- **Offline PC Activation**: Copy the target PC's Device ID and generate a device-specific offline sub-key from the Management PC while online; paste the full sub-key into the offline PC's activation box—no external license file needed.
- **Volume Inquiries**: Email your required **seat count and license duration** to `caohunan@foxmail.com`.

---

## 11. Troubleshooting & Support

**1. Windows SmartScreen says "Windows protected your PC" on first run**  
FlyPPTTimer is independently developed and not signed with a commercial EV certificate. Click **More info → Run anyway**. Always download only from GitHub Releases, Gitee Releases, or `flyppttimer.cn`.

**2. Timer does not start automatically when launching a slideshow**  
- Make sure slideshow sync is enabled in **Behavior**.
- Check that the filename is not listed in the **Exclusion List (Blacklist)**.
- For PDFs, make sure the viewer is in full-screen presentation mode.

**3. Phone cannot open the remote page after scanning the QR code**  
- Confirm both devices are on the **same Wi-Fi / LAN** (some corporate or public Wi-Fi networks enable AP isolation; test with a phone hotspot if unsure).
- Allow FlyPPTTimer through Windows Firewall when prompted.
- If the port is occupied, change it in **Settings → Remote Control → Port Management** and scan again.

**4. Upgrading while keeping settings**  
- **Installer**: Run the newer installer over the existing installation—settings and license are preserved automatically.
- **Portable**: Back up your config file in the app folder, then replace the app files with the new release.

**5. Feedback & Contact**  
- GitHub Issues: [Report an issue or request a feature](https://github.com/Hona-Cao/FlyPPTTimer/issues)
- Email: `caohunan@foxmail.com`
- QQ Group: `1019155045`
