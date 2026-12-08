<div align="center">

# FlyPPTTimer

**[Official website](https://flyppttimer.cn/)**

### Presentation timing, without breaking your flow.

A Windows presentation timer and control companion for **Microsoft PowerPoint** and **WPS Presentation**.

[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows11&logoColor=white)](#compatibility)
[![Architecture](https://img.shields.io/badge/Architecture-x64-555555)](#compatibility)
[![Rust](https://img.shields.io/badge/Built%20with-Rust-000000?logo=rust&logoColor=white)](#technology)
[![Slint](https://img.shields.io/badge/UI-Slint-2379F4)](#technology)
[![Release](https://img.shields.io/badge/Release-v1.20.2-blue)](https://github.com/Hona-Cao/FlyPPTTimer/releases)
[![Afdian](https://img.shields.io/badge/Afdian-Buy%20Pro-946CE6)](https://afdian.com/a/caohunan)
[![Stars](https://img.shields.io/github/stars/Hona-Cao/FlyPPTTimer?style=flat&logo=github)](https://github.com/Hona-Cao/FlyPPTTimer/stargazers)

**[Download](https://github.com/Hona-Cao/FlyPPTTimer/releases)** · **[Buy Pro (Afdian)](https://afdian.com/a/caohunan)** · **[User Guide](docs/USER_GUIDE.en.md)** · **[简体中文](README.zh-CN.md)**

</div>

Current version: **v1.20.2** · [Release notes](docs/RELEASE_NOTES_v1.20.2.md)

## Quick-start video tutorial

New to FlyPPTTimer? Watch the **16-minute installation and getting-started walkthrough** on Bilibili. The video shows how to install and start using the software.

<p align="center">
  <a href="https://www.bilibili.com/video/BV1jzyszfEAa/" title="Watch the FlyPPTTimer quick-start tutorial on Bilibili">
    <img src="docs/media/readme/quick-start-video-BV1jzyszfEAa.jpg" alt="FlyPPTTimer installation and usage video tutorial — click to watch on Bilibili" width="720">
  </a>
</p>

<p align="center"><strong>▶ <a href="https://www.bilibili.com/video/BV1jzyszfEAa/">Watch the quick-start video on Bilibili</a></strong> · 16 min · Chinese</p>

<a id="download"></a>

## Download FlyPPTTimer

Choose **GitHub** or **Gitee** under Settings → Software Update. The [Gitee repository](https://gitee.com/hona-cao/fly-ppttimer) remains maintained; release assets may appear at different times.

**[Download from Gitee](https://gitee.com/hona-cao/fly-ppttimer/releases)**

Choose the **Windows x64** package that suits your setup:

| Package | Best for | Getting started |
|---|---|---|
| **Portable** | Clean, extract-and-run folder deployment | Clean 2-file ZIP (`FlyPPTTimer.exe` + `README.txt`): extract and launch directly. |
| **Setup** | A regular installation on your presentation PC | Extract the Setup package and run the included installer. |

Both editions provide the same timer features. **Free covers everyday local presentation timing**; optional Pro features and the explicitly started seven-day trial are explained [below](#free-and-pro).

Upgrading? Back up your configuration and custom alert sounds first. Follow the [user guide](docs/USER_GUIDE.en.md) to keep your settings.

## Why FlyPPTTimer?

A thesis defense, a five-minute pitch, a classroom session: each needs a different pace. FlyPPTTimer keeps the timing close to the presentation, with controls you can prepare before you step on stage.

- **Keep your attention on the talk.** A compact desktop overlay puts remaining or elapsed time within view, with slide numbers and current-slide seconds when a compatible slideshow is active.
- **Prepare once, present with confidence.** Set reminders, choose a monitor and save a scenario for the next defense, competition or meeting.
- **Make the next rehearsal better.** Review recorded slide time, find the slides that took longest and see how the talk compares with its target.

## From rehearsal to the live presentation

### Single-line layout and custom sizing

Choose single-line or two-line display. In single-line mode, choose whether to show the total time, per-slide timer and page number; a subtle vertical divider separates total time and per-slide timing while auto-expanding cleanly for 3–4 digit slide times, and Unlimited mode keeps compact left/right margins. The control bar uses four horizontal buttons in single-line mode and retains its 2×2 layout in two-line mode. Custom window dimensions update live; both layouts share font-size settings, and the window grows to fit text instead of shrinking the font.

<p align="center">
  <img src="docs/media/readme/v1.20.0/single-line-divider.png" alt="v1.20.0 single-line layout showing vertical divider between total time and per-slide timer followed by page count" width="420">
  <br>
  <em>Single-line mode with subtle vertical divider and automatic width expansion for 3–4 digit slide times.</em>
</p>

### 1. Keep time and slide progress in view

Choose **countdown**, **count up** or **unlimited elapsed timing**. The floating timer can stay on top of your desktop; adjust its font, colors, opacity and position to suit your slides and viewing distance.

With compatible desktop **Microsoft PowerPoint**, **WPS Presentation (including WPS 12+ and WPS PDF)**, or generic fullscreen viewers, the overlay tracks **current slide / total slides** and the **seconds spent on the current visit to a slide**. It also supports **Accidental Exit Grace** (resuming the same deck continues timing), **Show current time when idle** (a clean single-line `HH:MM:SS` clock with highest topmost priority even over conference backgrounds and speaker photos), and a dual-pane **Ignore Fullscreen Apps** blocklist so screen recorders or video players never trigger the timer by mistake.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/media/readme/v1.20.0/timer-settings-en.png" alt="v1.20.0 Timer settings: default duration, mode, accidental exit grace, and per-file rules" width="410">
    </td>
    <td width="50%" align="center">
      <img src="docs/media/readme/v1.20.0/behavior-idle-clock-en.png" alt="Behavior settings showing slideshow integration and Show current time when idle toggle" width="410">
    </td>
  </tr>
  <tr>
    <td align="center"><strong>Timer duration, grace protection &amp; file rules</strong></td>
    <td align="center"><strong>Slideshow behavior &amp; idle clock</strong></td>
  </tr>
</table>

<p align="center">
  <img src="docs/media/readme/v1.20.0/behavior-blocklist-en.png" alt="Behavior settings showing Overtime Style and dual-pane Ignore Fullscreen Apps blocklist" width="820">
  <br>
  <em>Overtime styling and dual-pane Ignore Fullscreen Apps blocklist.</em>
</p>

Presentation integration also supports per-deck timing rules and configurable automatic start, stop and reset around fullscreen presentations. You can still run the timer independently when you do not need slideshow integration.

For a five-minute introduction followed by a fifteen-minute keynote, assign each deck its own duration instead of changing the default between speakers.

<p align="center">
  <a href="docs/media/readme/v1.18.0/presentation-timer-zh-CN.png"><img src="docs/media/readme/v1.18.0/presentation-timer-zh-CN.png" alt="Actual PPT slideshow with the timer at the top center. This is the placement used for this presentation; customize the monitor, anchor and offsets for your setup. The Chinese slide is shared with the Chinese documentation." width="820"></a>
  <br>
  <em>Actual PPT slideshow with the timer at the top center. This is the placement used for this presentation; customize the monitor, anchor and offsets for your setup. The Chinese slide is shared with the Chinese documentation.</em>
</p>

**Local timing, slide information and presentation rules are available in Free.**

### 2. Rehearse with controls beside the timer

During practice, a quick pause or restart should be easy to reach. The rehearsal control bar is enabled by default and appears when you hover near the timer.

<p align="center">
  <img src="docs/media/readme/v1.20.0/controls-hotkeys-en.png" alt="v1.20.0 Hotkeys and Window settings: global shortcuts, rehearsal control bar, click-through, and position lock" width="820">
  <br>
  <em>Hotkeys &amp; Window settings with global shortcuts and the default rehearsal control bar.</em>
</p>

<table>
  <tr>
    <td width="50%" align="center"><a href="docs/media/readme/v1.18.0/presentation-timer-zh-CN.png"><img src="docs/media/readme/v1.18.0/presentation-timer-closeup-zh-CN.png" alt="Menu retracted: main time, current-slide seconds and slide number" width="450"></a></td>
    <td width="50%" align="center"><a href="docs/media/readme/v1.18.0/presentation-rehearsal-expanded-zh-CN.png"><img src="docs/media/readme/v1.18.0/presentation-rehearsal-closeup-zh-CN.png" alt="Menu expanded: Reset, Restart, Pause and Resume" width="450"></a></td>
  </tr>
  <tr>
    <td align="center"><strong>Menu retracted: main time, current-slide seconds and slide number</strong></td>
    <td align="center"><strong>Menu expanded: Reset, Restart, Pause and Resume</strong></td>
  </tr>
</table>

<em>Top-area crops of actual screenshots, captured at different timer moments. Click either crop to view its complete slideshow screenshot.</em>

| Control | What it does |
|---|---|
| **Reset** | Clears elapsed time and stops the round. |
| **Restart** | Clears elapsed time and starts a new round. |
| **Pause / Resume** | Pauses a running round or continues a paused round. |

The menu retracts about **700 ms** after you leave both the timer and menu. A **2 DIP** gap keeps it visually separate, and showing it does not move or shrink the timer body. It follows the timer's appearance and fits beside it, including on the left near a screen's right edge.

This is a **Free** feature. With **mouse click-through enabled**, the menu stays hidden and cannot be clicked. Global shortcuts remain useful for hands-off operation.

### 3. Get reminders that fit your talk

Use **Simple** for a straightforward reminder before the endpoint, at time up and after overtime begins. Shared sound, background flash and speech options keep setup short.

Use **Custom** when you want to edit reminder points and their effects in detail. The two profiles save independently: switching modes does not overwrite the other profile.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/media/readme/v1.18.0/reminders-simple-en.png" alt="Behavior settings showing the Simple reminder profile and pre-end offset" width="410">
    </td>
    <td width="50%" align="center">
      <img src="docs/media/readme/v1.18.0/reminders-custom-en.png" alt="Behavior settings showing the Custom reminder profile, reminder point and time-up controls" width="410">
    </td>
  </tr>
  <tr>
    <td align="center"><strong>Simple: quick setup</strong></td>
    <td align="center"><strong>Custom: detailed control</strong></td>
  </tr>
</table>

Fresh installations start with **Simple**. Existing configurations keep **Custom** so their detailed reminders are retained.

Need a cue after the talk runs over? Configure a post-overtime reminder, allow timing to **continue into overtime** and choose **Alert only** as the time-up action. It fires only after the endpoint has actually passed while the timer is running.

<p align="center">
  <img src="docs/media/readme/v1.18.0/reminders-overtime-en.png" alt="Custom post-overtime reminder editor with after-end offset and reminder effects" width="820">
  <br>
  <em>Set the after-end offset and effects for an overtime reminder.</em>
</p>

Free runs the enabled Custom reminder **nearest the endpoint on each side**, plus the time-up reminder. Pro runs multiple enabled Custom points. Extra saved points are retained when Pro is unavailable.

While running or paused, switching reminder profiles or applying **any scenario**, including the current one, asks you to confirm a fresh round. Cancel keeps the current round; confirm clears elapsed time and reminder/slide feedback, then keeps the running or paused state.

### 4. Control the presentation from your phone (Pro)

Open **Remote Control** on the PC, then connect a phone browser on the same trusted local network. **No phone app is required.** The connection screen prioritizes setup guidance and service status; technical options sit under **Advanced details**.

**Pro browser Remote** provides timer commands and presentation controls, including previous/next slide, starting or ending a slideshow, jumping to a page, black/white screen, closing the current or all presentations, and quitting PowerPoint/WPS. The controlled list includes `PPT` / `PDF` badges, real-time search and type filters, natural numeric sorting, remote rename, mobile PDF/folder upload, and slide timing.

<table>
  <tr>
    <td width="33%" align="center"><strong>Timer &amp; Round Extension</strong></td>
    <td width="33%" align="center"><strong>Presentation &amp; PPT/PDF List</strong></td>
    <td width="33%" align="center"><strong>Conference Stage &amp; Speakers</strong></td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <img src="docs/media/readme/v1.20.0/mobile-timer-en.png" alt="v1.20.0 mobile Timer tab: run controls, scenario switcher, duration adjustment, and +30s / +1m extension" width="260">
    </td>
    <td width="33%" align="center" valign="top">
      <img src="docs/media/readme/v1.20.0/mobile-presentation-en.png" alt="v1.20.0 mobile Presentation tab: slide navigation, Close all presentations, search filter, and PPT/PDF badges" width="260">
    </td>
    <td width="33%" align="center" valign="top">
      <img src="docs/media/readme/v1.20.0/mobile-conference-en.png" alt="v1.20.0 mobile Conference Control tab: venue backgrounds, warm-up video VID thumbnail, transitions, and speaker intros" width="260">
    </td>
  </tr>
</table>

*All three mobile browser remote tabs—Timer, Presentation, and Conference Control—work out of the box with no phone app required.*

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/media/readme/v1.20.0/remote-connection-en.png" alt="v1.20.0 desktop Remote Control settings: LAN QR code, control URL, and Browser Display" width="410">
    </td>
    <td width="50%" align="center">
      <img src="docs/media/readme/v1.20.0/remote-upload-en.png" alt="v1.20.0 desktop Remote Control and File Receiving settings: port, save folder, and optional password" width="410">
    </td>
  </tr>
  <tr>
    <td align="center"><strong>Remote connection &amp; Browser Display</strong></td>
    <td align="center"><strong>Port management &amp; mobile file receiving</strong></td>
  </tr>
</table>

Browsing local PPT files from the phone requires **separate permission on the PC**. Connect only trusted devices and keep the connection QR code and full Remote URL private.

**Pro Remote** can add **+30 seconds / +1 minute (+60 seconds)** to a running or paused finite round. Additions accumulate; a paused round stays paused. These commands leave the saved duration, scenarios and per-deck rules unchanged. Reset or restart clears added time; stopped, finished and unlimited rounds cannot be extended.

For a separate browser-based timer screen, **Browser Display (Pro)** supplies a view without presentation-control buttons. If the connection drops, it keeps the last valid display and retries automatically.

See the [Free / Pro comparison](#free-and-pro) and [connection guide](docs/USER_GUIDE.en.md) before choosing this workflow.

### 5. Conference stage: venue backgrounds, warm-up videos & speakers (Pro)

For live conferences and events, switch the audience display seamlessly from either desktop or phone without exposing the Windows desktop or PowerPoint's black end-of-show screen:

- **Venue backgrounds & native warm-up videos**: Supports static images and local videos (MP4, MOV, MKV, WebM, AVI, WMV) via a built-in Windows Media Foundation borderless fullscreen player (hidden cursor, no hover bar, `Esc` to exit), with a desktop preview window and first-frame thumbnails on mobile.
- **Standalone PDF import & drag-to-reorder**: Export selected PDF pages directly into the background list without invoking PowerPoint or WPS; drag to reorder on both desktop and mobile with fluid 60 FPS transitions.
- **Idle background & post-show background**: In Extended mode, keep the default conference background pinned whenever idle (restoring automatically when manual cues or speaker photos close); in Mirrored or single-display mode, show the background after configurable inactivity (default 5 seconds) and hide immediately on mouse/keyboard activity. When a PPT slideshow reaches its end screen, seamlessly transition to the conference background and exit the slideshow underneath.
- **Speaker introductions with linked decks**: Pair each speaker photo with their PPT or PDF. Playing a speaker photo opens or focuses the linked deck underneath; clicking "Start PPT" automatically dismisses any active background or speaker photo and enters the slideshow seamlessly.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/media/readme/v1.20.0/venue-backgrounds-en.png" alt="v1.20.0 Venue backgrounds settings showing background list, Import PDF, audience preview, and idle/post-show background toggles" width="410">
    </td>
    <td width="50%" align="center">
      <img src="docs/media/readme/v1.20.0/speakers-settings-en.png" alt="v1.20.0 Speakers settings showing speaker list, batch import, photo preview, and Linked PPT binding" width="410">
    </td>
  </tr>
  <tr>
    <td align="center"><strong>Venue backgrounds &amp; warm-up video settings</strong></td>
    <td align="center"><strong>Speaker photos &amp; linked deck settings</strong></td>
  </tr>
</table>

### 6. Put the right timer on each screen

Use a compact overlay for the speaker and a **dedicated fullscreen timer** for a moderator or confidence monitor. Select the target **monitor**, choose one of **nine anchor positions** and fine-tune offsets, size and opacity.

The dedicated big-screen view can show time alone or include slide metadata. Choose its screen deliberately so it fits your presentation setup.

**Scenarios** save a working setup: timing, reminders, appearance, displays, controls and presentation rules. Keep a defense setup ready, then switch to a competition or classroom setup without rebuilding each setting.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/media/readme/v1.20.0/appearance-theme-en.png" alt="v1.20.0 Appearance & Display settings: UI theme, color schemes, and text/background opacity" width="410">
    </td>
    <td width="50%" align="center">
      <img src="docs/media/readme/v1.20.0/appearance-multidisplay-en.png" alt="v1.20.0 Multi-display & Big Screen Timer settings: per-slide styling, show on all screens, and target display" width="410">
    </td>
  </tr>
  <tr>
    <td align="center"><strong>Theme, color schemes &amp; opacity</strong></td>
    <td align="center"><strong>Per-slide style, multi-display &amp; big screen</strong></td>
  </tr>
</table>

<p align="center">
  <img src="docs/media/readme/v1.20.0/scenarios-settings-en.png" alt="v1.20.0 Scenarios settings: saved scenarios, hotkey binding, and badge color" width="820">
  <br>
  <em>Scenario presets: save and switch full timing, appearance, and display profiles in one click.</em>
</p>

| Example scenario | A setup you might save |
|---|---|
| **Defense** | Eight-minute countdown, advance reminder, compact speaker overlay |
| **Competition** | Five-minute countdown, overtime reminder, fullscreen moderator timer |
| **Classroom** | Unlimited count up, slide information, selected display placement |

Free includes one available scenario and local multi-display output. Pro enables additional scenarios. Applying a scenario during a running or paused round requires fresh-round confirmation on the desktop, including requests made from the phone.

### 7. Learn from the completed presentation

Open **Presentation Review** after a slideshow to see **effective time used**: the sum of valid recorded slide time. Revisited slides accumulate. This measure comes from slide records rather than the wall-clock span between starting and finishing.

The summary compares effective time with the **final target**, highlights the longest accumulated slide and retains detailed slide statistics and history. With a temporary extension, it shows **original plan + added time + final target**. Unlimited rounds omit target comparison.

<p align="center">
  <img src="docs/media/readme/v1.18.0/review-extension-en.png" alt="Presentation Review summary showing effective time, original plan, added time and final target" width="390">
  <br>
  <em>See how the completed talk compares with its final time allowance.</em>
</p>

**Base Review is Free.** For repeated practice, Pro lets you explicitly select a review of the **same presentation** as a rehearsal baseline. Its comparison uses the effective time of both runs; it is separate from the final-target comparison.

<p align="center">
  <img src="docs/media/readme/v1.18.0/review-baseline-en.png" alt="Presentation Review summary with comparison against an explicitly selected rehearsal baseline" width="390">
  <br>
  <em>Compare a later run with a selected rehearsal baseline.</em>
</p>

A baseline is never chosen automatically. Standalone timer practice does not create a slideshow Review record.

### 8. Troubleshoot with a safe diagnostic report

Open **Settings → Other → Diagnostics Center**, or use its tray entry, to check app, presentation observer, display, Remote, Browser Display, license-summary and updater status.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/media/readme/v1.20.0/general-settings-en.png" alt="v1.20.0 General settings: GitHub/Gitee update source, config import/export, logs folder, and Diagnostics entry" width="410">
    </td>
    <td width="50%" align="center">
      <img src="docs/media/readme/v1.18.0/diagnostics-en.png" alt="Diagnostics Center with status groups and safe summary and export actions" width="410">
    </td>
  </tr>
  <tr>
    <td align="center"><strong>General settings: updates, backup &amp; diagnostics</strong></td>
    <td align="center"><strong>Diagnostics Center: safe summary &amp; export</strong></td>
  </tr>
</table>

**Copy safe summary** and **Export diagnostic report** include only allowed status fields. They omit Remote tokens, activation data, presentation paths/content, raw configuration and logs. Refreshing Diagnostics does not start a trial or contact licensing/update services.

Use the report when asking for help with detection or connectivity. Review any additional screenshots before sharing them.

<a id="free-and-pro"></a>

## Free vs Pro

Start with Free for everyday local timing. Choose Pro when your workflow needs phone operation, more saved setups or rehearsal comparisons.

| Feature | Free | Pro |
|---|---|---|
| Countdown, count up, unlimited timing and overtime | Included | Included |
| Slide numbers, current-slide seconds and per-deck rules | Included | Included |
| Local overlays, monitor placement and fullscreen timer | Included | Included |
| Optional hover rehearsal menu | Included | Included |
| Simple / Custom reminders | Simple; nearest enabled Custom pre-end and post-overtime point, plus time up | Multiple enabled Custom points |
| Saved scenarios | One available scenario | Additional scenarios, up to eight |
| Base Presentation Review and Diagnostics Center | Included | Included |
| Phone Remote and Browser Display | Requires Pro | Included |
| Conference stage (venue backgrounds, native warm-up videos, PDF import & speaker intros) | Requires Pro | Included |
| Remote +30 / +60 seconds for the current finite round | Requires Pro | Included |
| Selected rehearsal baseline and pace comparison | Requires Pro | Included |

Extra stored Pro reminder points and scenarios remain saved when Pro is unavailable; they become available again with Pro.

The **seven-day trial starts only after explicit confirmation**. To purchase, go to **Settings → General → Buy Pro**.

[AFDIAN automatic delivery](https://afdian.com/a/caohunan) offers 3 months for ¥5, 1 year for ¥10, or a permanent license for ¥20. The app activates in 2–3 seconds after payment and supports self-service deactivation to transfer the license to another device.

## Quick start

1. **Download** a Windows x64 package [above](#download), then extract Portable or run the Setup installer.
2. **Launch FlyPPTTimer** and open Settings. Choose a duration, timing mode and your preferred reminder profile.
3. **Place the timer** on the monitor you will use; adjust its appearance and enable rehearsal controls if useful.
4. **Start a practice round.** Default shortcuts: **F3** starts, pauses or resumes; **F4** stops and resets. Start a compatible PowerPoint/WPS slideshow for slide-aware timing.
5. **Prepare the live setup.** Save a scenario, check your display placement and reminders, and connect Remote if you use Pro phone control.

The [complete English guide](docs/USER_GUIDE.en.md) walks through presentation rules, display placement, controls, Remote and troubleshooting.

## Frequently asked questions

**Does it work without Office?**

Yes, standalone timing works without Office. Slide information and presentation control require a compatible desktop PowerPoint or WPS Presentation installation on Windows 10/11 x64.

**Portable or Setup—and will an update keep my settings?**

Use Portable for a folder-based installation or Setup for an installed copy. Back up your configuration and alert sounds before upgrading. For Portable, follow the guide when transferring them; avoid replacing personal settings with the new package's defaults. Existing configurations retain Custom reminders and saved shape choices.

**Why will my phone not connect, and is Remote safe to share?**

Phone and PC must be on a reachable, trusted local network; check firewall access and network isolation. Keep QR codes and authenticated connection URLs private. Local file browsing needs separate PC permission. Do not expose the service to the public internet.

**Why is the hover menu missing?**

The rehearsal control bar is enabled by default and appears when you hover near the timer. Mouse click-through hides the menu completely; use configured hotkeys or disable click-through to interact with it.

**Can an unexpired trial resume offline after restarting the app?**

Restarting still requires **online reconfirmation**. The original seven-day period does not reset. Do not rely on offline trial recovery after a restart.

## Compatibility

- **Windows 10 / Windows 11, x64.**
- Standalone timing needs no presentation software.
- Slideshow integration requires compatible desktop **Microsoft PowerPoint** or **WPS Presentation**.
- Remote uses a modern browser on a device with local-network access to the PC.

Check the presentation software, displays and network you plan to use during rehearsal.

## Technology

The desktop app is built with **Rust + Slint** and native Windows integration. Remote and Browser Display are browser interfaces served by the PC.

The top badges describe the current application. This public repository also contains release material and documentation.

## Documentation and support

| Resource | Link |
|---|---|
| User guides | [English](docs/USER_GUIDE.en.md) · [简体中文](docs/USER_GUIDE.zh-CN.md) |
| v1.20.2 release notes | [English](docs/RELEASE_NOTES_v1.20.2.md) · [简体中文](docs/RELEASE_NOTES_v1.20.2.zh-CN.md) |
| v1.20.1 release notes | [English](docs/RELEASE_NOTES_v1.20.1.md) · [简体中文](docs/RELEASE_NOTES_v1.20.1.zh-CN.md) |
| v1.20.0 release notes | [English](docs/RELEASE_NOTES_v1.20.0.md) · [简体中文](docs/RELEASE_NOTES_v1.20.0.zh-CN.md) |
| v1.19.6 release notes | [English](docs/RELEASE_NOTES_v1.19.6.md) · [简体中文](docs/RELEASE_NOTES_v1.19.6.zh-CN.md) |
| v1.19.3 release notes | [English](docs/RELEASE_NOTES_v1.19.3.md) · [简体中文](docs/RELEASE_NOTES_v1.19.3.zh-CN.md) |
| v1.19.3a test build notes | [English](docs/RELEASE_NOTES_v1.19.3a.md) · [简体中文](docs/RELEASE_NOTES_v1.19.3a.zh-CN.md) |
| v1.19.2 release notes | [English](docs/RELEASE_NOTES_v1.19.2.md) · [简体中文](docs/RELEASE_NOTES_v1.19.2.zh-CN.md) |
| v1.18.0 release notes | [English](docs/RELEASE_NOTES_v1.18.0.md) · [简体中文](docs/RELEASE_NOTES_v1.18.0.zh-CN.md) |
| Bugs and feature requests | [GitHub Issues](https://github.com/Hona-Cao/FlyPPTTimer/issues) |
| Legal information | [License](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Brand policy](TRADEMARKS.md) |

Feedback email: [caohunan@foxmail.com](mailto:caohunan@foxmail.com). QQ feedback group: **1019155045**.

For feedback, include the app, Windows and PowerPoint/WPS versions, reproduction steps and a safe Diagnostics summary if relevant. Remove private content, live QR codes and Remote URLs from screenshots.

For privacy, distinguish a safe diagnostic report from other material you choose to share. Enabling phone file browsing exposes folder and PPT names to devices with a valid Remote connection; grant that access only when needed.

## Star History

If FlyPPTTimer is useful in your presentation workflow, starring the repository makes it easier to find again and helps show how the project is growing.

<a href="https://www.star-history.com/?repos=Hona-Cao%2FFlyPPTTimer&type=date&legend=top-left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=Hona-Cao/FlyPPTTimer&type=date&theme=dark&legend=top-left">
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=Hona-Cao/FlyPPTTimer&type=date&legend=top-left">
    <img alt="FlyPPTTimer Star History Chart" src="https://api.star-history.com/chart?repos=Hona-Cao/FlyPPTTimer&type=date&legend=top-left">
  </picture>
</a>
