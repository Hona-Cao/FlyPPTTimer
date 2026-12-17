# FlyPPTTimer v1.20.3 Release Notes

Release Date: 2026-12-10

**v1.20.3** is a major feature and usability release. Below is the complete summary of additions, improvements, and fixes compared with **v1.20.2**:

## Stage Display & Venue Control Upgrades
- **New Stage Display & Preloaded Image Materials**: Added a dedicated Stage Display page and material management in both Desktop Settings and Web Remote. Stage playback is explicitly operator-controlled without automatically mirroring the main venue background.
- **Unified Image Slideshow Across All 3 Sections**: Conference Backgrounds, Speaker Introductions, and Stage Display all share the unified slideshow workflow — tap images in order with numbered corner badges, choose the interval, and start, stop, or reselect anytime.
- **Multiple Views & List Management**: Backgrounds, Speakers, and Stage Display all support **List / 2-col / 3-col / 4-col** view switching. In List view, items support move up/down, rename, hide/unhide, and remove; in multi-column grid views, item management buttons automatically stay hidden to keep previews clean.
- **Unified Bottom Media Library**: Consolidated per-section upload and browse controls into one bottom **Media Library** card. Load single files, multiple files, or entire folders from your phone — or browse local PC media — and dispatch them into Backgrounds, Speakers, or Stage Display with one tap. Removed redundant per-section transition selectors in favor of consistent cross-fade.

## Multi-PC Sync (LAN Auto-Discovery & Collaborative Control)
- **Instant LAN Discovery & Authorization Flow**: Pro-enabled devices on the same LAN automatically discover each other and appear in a single dropdown for one-click connection requests. The target PC receives both a bottom-right desktop toast and a highlighted Settings row with **Accept**, **Trust** (auto-approves future requests), and **Reject**.
- **Adaptive Single / Tiled / Tabbed Remote Views**: When an online linked PC is connected, desktop and tablet browsers (`>= 768px`) automatically expand into a full-width side-by-side tiled workspace, while phones show a compact device switcher inline with the Theme selector. When no linked PC is online, the UI automatically stays in single-device mode.

## Web Remote Usability Improvements
- **Remote Window Position Controls**: Added a compact **Window Position** card under the Timer card with a 9-anchor dropdown, `-2% / +2%` step buttons, integer-only manual offset inputs, and one-click Reset Position.
- **Slide Jump in Both Edit & Slideshow Modes**: Jumping to a specific slide number now works seamlessly in both PowerPoint / WPS slideshow mode and normal editor mode.
- **Compact & Consistent UI**: Collapsed the Scenario selector into a single compact row, removed the legacy history recovery block and idle "No files selected" placeholder, hid all native file inputs cleanly, and standardized small rounded corners throughout Web Remote.

## Desktop Settings, Drag/Paste & Dialog Polish
- **Black Screen Preview & Reminder Cleanup**: Redesigned the time-up black screen editor into a two-column layout with live preview and immediate visibility when Black Screen is selected; unavailable options are now hidden instead of dimmed. Merged custom prompt sound controls into a single **Custom Voice Alert** row with automatic local caching, and streamlined Simple reminder mode to Sound + Flash.
- **Drag-and-Drop & `Ctrl+V` File Paste**: Increased Multi-File Rules list height with inner scrolling and empty-state guidance. All document and media lists now support both drag-and-drop and `Ctrl+V` file paste, and the timing exclusion list accepts dragging an app window directly into it.
- **Streamlined General Settings & Dynamic Benefits**: Condensed My License to 2 rows (compact status + inline Device ID with Copy ID button), Buy Pro to 2 rows (all 3 plans on one row + Purchase Guide), merged **Benefits** into Activation & Deactivation with dynamic per-plan feature summaries, combined Config & File Locations into one 5-button row, and removed the duplicate Diagnostics section.
- **Selectable Text in All Popup Windows**: Every popup dialog (Info, Confirm, Choice, Feedback, Payment, Update Notes, Diagnostics, and Pair Request Toast) now supports mouse text selection and `Ctrl+C` copying, with full Chinese/English localization consistency.

## Release Packages
- `FlyPPTTimer-v1.20.3-portable-win-x64.zip`: Portable build (extract and double-click `FlyPPTTimer.exe` to run)
- `FlyPPTTimer-v1.20.3-setup-win-x64.zip`: Standard installer (contains `FlyPPTTimer-v1.20.3-setup-win-x64.exe`)
