<div align="center">

# FlyPPTTimer

**A Windows presentation timer and live stage control tool for PowerPoint, WPS Presentation, and full-screen PDFs**

[![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011%20(x64)-0078D6?style=flat-square&logo=windows)](https://github.com/Hona-Cao/FlyPPTTimer/releases/latest)
[![Release](https://img.shields.io/github/v/release/Hona-Cao/FlyPPTTimer?style=flat-square&label=Latest)](https://github.com/Hona-Cao/FlyPPTTimer/releases/latest)
[![Afdian](https://img.shields.io/badge/Afdian-Get%20Pro-946CE6?style=flat-square)](https://afdian.com/a/caohunan)
[![Stars](https://img.shields.io/github/stars/Hona-Cao/FlyPPTTimer?style=flat-square)](https://github.com/Hona-Cao/FlyPPTTimer/stargazers)

[Download](#download--installation) · [Changelog](CHANGELOG.md) · [Get Pro on Afdian](https://afdian.com/a/caohunan) · [User Guide](docs/USER_GUIDE.en.md) · [Website](https://flyppttimer.cn/) · [简体中文](README.zh-CN.md)

</div>

---

FlyPPTTimer starts timing automatically the moment you launch a slideshow in Microsoft PowerPoint, WPS Presentation, or full-screen PDF. With notch-style overlays, per-deck page-range timing, multi-monitor support, phone/tablet remote control, **LAN remote desktop**, **multi-PC LAN sync**, **conference stage & secondary display control**, and **Enterprise multi-seat / offline licensing**, it keeps talks, lectures, defenses, and large live events running smoothly on schedule.

<p align="center">
  <img src="docs/media/readme/v1.20.2/hero-notch-slideshow.jpg" alt="FlyPPTTimer notch timer overlay during a live PowerPoint presentation" width="100%">
</p>

## Quick-Start Video (16 min, Chinese)

<p align="center">
  <a href="https://www.bilibili.com/video/BV1jzyszfEAa/" target="_blank">
    <img src="docs/media/readme/quick-start-video-BV1jzyszfEAa.jpg" alt="16-minute FlyPPTTimer walkthrough on Bilibili" width="760">
  </a>
</p>

<p align="center">
  <a href="https://www.bilibili.com/video/BV1jzyszfEAa/"><strong>▶ Watch on Bilibili: 16-Minute FlyPPTTimer Walkthrough</strong></a>
</p>

## Download & Installation

- **GitHub Releases**: [Download Latest](https://github.com/Hona-Cao/FlyPPTTimer/releases/latest) ([All Releases](https://github.com/Hona-Cao/FlyPPTTimer/releases))
- **Gitee Mirror (China)**: [Gitee Releases](https://gitee.com/hona-cao/fly-ppttimer/releases)
- **Official Website**: [flyppttimer.cn](https://flyppttimer.cn/)

| Package | Best For | Details |
| --- | --- | --- |
| **Portable** (`portable-win-x64.zip`) | USB drives, shared venue PCs, no admin rights | Extract and run; settings stay inside the app folder |
| **Installer** (`setup-win-x64.zip`) | Personal laptops, dedicated podium/room PCs | Standard setup wizard with Start Menu shortcut and launch-at-startup |

> System Requirements: Windows 10 / 11 (64-bit).

## Key Features

### 1. Automatic Slideshow & Page-Range Timing

- **Slideshow Sync**: Works with Microsoft PowerPoint, WPS Presentation, and full-screen PDFs. Starts automatically when a slideshow begins, stops or resets when it ends, and supports an accidental-exit grace window plus a per-file exclusion list.
- **Flexible Modes**: Countdown, count-up, and unlimited timing, with per-file duration rules.
- **Page-Range Timing**: Split a single PPT or PDF deck into timed slide ranges (ideal when multiple speakers share one combined deck), automatically starting or resetting the timer on target pages.
- **Multi-Stage Alerts**: Visual color shifts, flashing cues, and sound alerts in both simple and custom multi-checkpoint modes.

| Duration Rules & Page-Range Timing | Slideshow Sync & Reminders |
| :---: | :---: |
| <img src="docs/media/readme/v1.20.2/timer-page-range.png" alt="Duration settings and page-range timing dialog" width="440"> | <img src="docs/media/readme/v1.20.2/reminders-behavior.png" alt="Slideshow behavior and reminder settings" width="440"> |

### 2. Multi-Screen Overlays, Notch Style & Quick Controls

- **Clean Overlays**: Multiple themes, custom fonts/sizes, compact single-line mode, and a sleek edge-docked **Notch** style that stays out of your slide content.
- **Multi-Monitor Control**: Independent display options for presenter and audience screens, full-screen timer output, per-slide visibility rules, and remembered window positions.
- **Hotkeys & Touch Support**: Global shortcuts (start/pause, reset, adjust time, show/hide), configurable single/double-click actions for touch whiteboards, and launch-at-startup.

| Appearance, Themes & Notch Style | Hotkeys, Window Actions & Startup |
| :---: | :---: |
| <img src="docs/media/readme/v1.20.2/appearance-display.png" alt="Appearance and display settings" width="440"> | <img src="docs/media/readme/v1.20.2/hotkeys-startup.png" alt="Hotkeys and window controls" width="440"> |

### 3. Phone/Tablet Remote, LAN Remote Desktop & Multi-PC Sync (Pro)

- **Scan to Control & Widescreen 3-Column Console**: Connect from any phone, tablet, or laptop browser on the same local network—no companion app required. Automatically expands on iPad and desktop browsers into a side-by-side layout combining Timer, Decks, and Venue Stage Control, with remote timer window positioning, target-screen switching, and slide jump in both edit and slideshow modes.
- **LAN Remote Desktop (New in v1.21.0)**: Open a standalone browser remote desktop right from the web remote with **Start Viewing / Start Control**, adaptive H.264 / HEVC / JPEG streaming, and monitor switching. Includes pinned PPT shortcut buttons in the top bar (Prev/Next, Start from Beginning/Current, Black Screen, End Show), mobile/tablet trackpad gestures, and automatic pause when backgrounded.
- **Multi-PC LAN Sync**: Pro PCs on the same LAN automatically discover each other with pairing authorization (Accept / Trust / Reject) and expand into a side-by-side dual-PC console on tablets and desktops.
- **Browser Stage Display & LAN Upload**: Turn any browser screen into a full-screen stage timer monitor, and wirelessly upload PPT, PDF, or venue media with real-time progress bars.

> Security Notice: LAN Remote Desktop streams over local HTTP and provides full computer input control. Use only on trusted local networks and disable **Allow Remote Desktop** on the host PC when finished.

<p align="center">
  <img src="docs/media/readme/v1.20.2/remote-widescreen.png" alt="Widescreen 3-column browser remote control console" width="92%">
</p>

<p align="center">
  <img src="docs/media/readme/v1.20.2/remote-control-window.png" alt="Desktop Remote Control window with QR codes and projection modes" width="560">
</p>

### 4. Conference Stage Control: Backgrounds, Stage Display & Speakers (Pro)

- **Conference Backgrounds & Looping Warm-Up Video**: Display event backdrops, PDF cover slides, or auto-looping warm-up videos on the audience screen whenever idle or between talks—no exposed desktop or awkward switching.
- **Stage Display & 3-Zone Slideshow**: Dedicated **Stage Display** alongside Backgrounds and Speakers, all supporting ordered **image slideshows**, **click-to-play**, and List / 2- / 3- / 4-column thumbnail views.
- **Unified Media Library & Speaker Transitions**: Manage local and wirelessly uploaded images/videos in one bottom Media Library with thumbnails and one-click dispatch; link speaker portraits with PPT / PDF decks for smooth transitions without losing window focus.

| Conference Backgrounds & Audience Preview | Speaker Profiles & Linked Decks |
| :---: | :---: |
| <img src="docs/media/readme/v1.20.2/venue-backgrounds.png" alt="Conference background settings" width="440"> | <img src="docs/media/readme/v1.20.2/speakers-settings.png" alt="Speaker settings and linked decks" width="440"> |

### 5. Scenario Presets & Presentation Analytics

- **Scenario Presets**: Save complete timer, theme, alert, and stage configurations for different events (conferences, thesis defenses, classes) and switch in one click.
- **Presentation Review**: Automatically records total session time and per-slide pacing with exportable reports for rehearsal and post-event review.

<p align="center">
  <img src="docs/media/readme/v1.20.2/scenarios.png" alt="Scenario presets" width="480">
</p>

## Free, Pro & Enterprise

Core presentation timing features are **free forever** for personal talks, classes, and defenses. **Pro** adds remote control, LAN remote desktop, multi-PC sync, and live conference stage management with a built-in **7-day full-feature trial**. **Enterprise** adds centralized multi-seat management and offline activation for organizations and air-gapped venues.

| Feature | Free | Pro | Enterprise |
| --- | :---: | :---: | :---: |
| Auto timing for PowerPoint, WPS & full-screen PDF | ✅ | ✅ | ✅ |
| Per-deck duration rules & page-range timing | ✅ | ✅ | ✅ |
| Countdown / count-up / unlimited modes & multi-stage alerts | ✅ | ✅ | ✅ |
| Themes, Notch overlay, multi-screen & hotkeys | ✅ | ✅ | ✅ |
| Scenario presets & presentation pacing reports | ✅ | ✅ | ✅ |
| Phone / tablet browser remote & LAN file upload | — | ✅ | ✅ |
| LAN Remote Desktop (view / control / adaptive quality) | — | ✅ | ✅ |
| Multi-PC LAN sync (auto discovery & dual-PC console) | — | ✅ | ✅ |
| Full-screen Browser Timer Display (stage confidence monitor) | — | ✅ | ✅ |
| Conference backgrounds, warm-up video, Stage Display & speakers | — | ✅ | ✅ |
| Centralized multi-seat sub-keys, seat recovery & offline activation | — | — | ✅ |

### Get Pro or Enterprise

**Personal Pro**: Purchase directly on **[Afdian · FlyPPTTimer](https://afdian.com/a/caohunan)**:

- **3 Months**: ¥5 CNY
- **1 Year**: ¥10 CNY
- **Lifetime**: ¥20 CNY

> **Instant Auto-Activation**: Clicking **Purchase** inside the app opens Afdian checkout and activates Pro automatically within **2–3 seconds** after payment. You can also deactivate a device anytime inside the app to transfer your license to another PC. Legacy manual activation keys remain supported.

**Enterprise / Volume Licensing**: Issue online sub-keys and device-bound offline sub-keys from a management PC for conference venues, campuses, and offline rooms. Send your **seat count and license duration** to `caohunan@foxmail.com`.

## FAQ

**Why does Windows Defender / SmartScreen warn on first run?**  
FlyPPTTimer is independently developed and not signed with a commercial EV certificate, so SmartScreen may show an unknown publisher prompt. Always download directly from [GitHub Releases](https://github.com/Hona-Cao/FlyPPTTimer/releases/latest), [Gitee Releases](https://gitee.com/hona-cao/fly-ppttimer/releases), or [flyppttimer.cn](https://flyppttimer.cn/).

**Which presentation apps are supported?**  
Microsoft PowerPoint, WPS Presentation, and full-screen PDF viewing in common browsers and PDF readers.

**Does remote control require internet access?**  
No. Your presentation PC and phone/tablet only need to be on the same local network (or a phone hotspot).

**Where can I find the full documentation?**  
See the complete [User Guide](docs/USER_GUIDE.en.md).

## Feedback & Links

- **Issues & Feature Requests**: [GitHub Issues](https://github.com/Hona-Cao/FlyPPTTimer/issues)
- **Email**: `caohunan@foxmail.com`
- **QQ Group**: `1019155045`
- **License**: See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Star History

<a href="https://star-history.com/#Hona-Cao/FlyPPTTimer&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Hona-Cao/FlyPPTTimer&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=Hona-Cao/FlyPPTTimer&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=Hona-Cao/FlyPPTTimer&type=Date" />
 </picture>
</a>
