# FlyPPTTimer 1.20.2 Release Notes

Release date: 2026-12-07

**FlyPPTTimer 1.20.2** is a feature, usability, and licensing update over **1.20.1**:

## New Features & Licensing
- **Afdian Automatic Checkout & Auto-Activation (New 3-Month Tier)**
  - Consolidated Pro purchases into Afdian instant activation with three tiers: **3 Months ¥5 / 1 Year ¥10 / Permanent ¥20** (replacing manual Alipay and Patreon channels).
  - Clicking a tier in **Settings → General → Buy Pro** opens Afdian checkout; once paid, FlyPPTTimer verifies the order and **automatically activates within 2–3 seconds** while displaying and copying your backup activation code.
  - **100% Backward Compatible**: The activation box automatically accepts existing `FPPT-...` online codes, `FPTL1...` offline licenses, and Afdian order IDs. All previously issued codes continue working as before, including self-service **Deactivate** for device transfers.
- **Launch at Startup Option**
  - Added **Launch at Startup** (off by default) right below **Close Button** under **Hotkeys & Window**, synced cleanly with Windows `HKCU\...\Run`.
- **Dedicated Feedback Dialog**
  - Added a clean **Feedback → View** entry under **General → About** opening a unified dialog with feedback email (`caohunan@foxmail.com`), QQ Feedback Group (`1019155045`), and one-click **Copy Email**, **Copy QQ Group**, and **Export Logs** actions.

## Unified Native Popup Dialogs & Layout Polish
- **Native OS Popup Windows Across the App**
  - Upgraded **Page-Range Timing**, **Batch Edit**, **Save Scenario**, and **Add Reminder** to native Windows `Dialog` windows matching **Feedback** and **About**: native app icon, system-accent titlebar, window controls, unified `#eef2f7` canvas background, and silky-smooth native DWM dragging.
  - All popup dialogs consistently support closing via **`ESC`** or **clicking outside the dialog**.
- **Conference Button Layout & Minimum Width Fixes**
  - Increased `SettingsWindow` minimum width to `880px` (`720px` for standalone Venue Control) and made the Conference Background and Speaker button rows responsive so buttons never clip or overflow.

## Defaults & Bug Fixes
- **Fixed Extended-Screen Idle Background Interrupting ESC Exit**: Extended mode now respects both the configured input-inactivity threshold and post-slideshow cooldown (e.g., 5s) before displaying the idle conference background.
- **Cleaner Defaults**: **Accidental Exit Protection** now defaults to `0` (disabled) and **Idle Conference Background** defaults to off; both remain configurable in Settings.

## Release Assets
- `FlyPPTTimer-v1.20.2-portable-win-x64.zip`: Portable edition (extract and run `FlyPPTTimer.exe`)
- `FlyPPTTimer-v1.20.2-setup-win-x64.zip`: Windows installer package (`FlyPPTTimer-v1.20.2-setup-win-x64.exe`)
