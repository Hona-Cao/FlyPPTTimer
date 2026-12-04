# FlyPPTTimer 1.20.0 Release Notes (vs. 1.19.6)

## New Features
- **Native Embedded Warm-Up Video Player & Thumbnails**: Conference backgrounds now support local videos (MP4, MOV, MKV, WebM, AVI, WMV) powered by a zero-dependency native Windows Media Foundation fullscreen player (borderless, no hover bar, hidden cursor, `Esc` to exit), complete with a desktop preview window (play/pause, mute, seek bar) and first-frame thumbnails on mobile.
- **Standalone PDF-to-Background Import**: Import selected pages or page ranges from local PDF files directly into the conference background list without invoking PowerPoint or WPS; exported images are automatically named with original filename + page number.
- **Drag-to-Reorder Background List (Desktop & Mobile)**: Long-press and drag background items to reorder on both Desktop Settings and the Mobile remote controller.
- **Show Conference Background When Idle**: Configurable idle background mode that adapts automatically to display topology:
  - **Extended Display Mode**: Continuously displays the default conference background on the target screen; seamlessly replaced by manual cues or speaker photos, automatically restored on close, and yields during PPT slideshows.
  - **Mirrored / Single-Display Mode**: Automatically shows the default conference background after configurable input inactivity (default 5 seconds) and hides immediately on mouse/keyboard activity; direct manual playback is also supported in mirrored/single-display mode.
- **Show Conference Background After Slideshow**: Seamlessly displays the conference background when PowerPoint/WPS reaches the end-of-show screen and cleanly exits the slideshow underneath, avoiding black exit screens or desktop flashes, while coordinating cleanly with Idle Background mode.
- **Timer Trigger App Blocklist**: Added a dual-pane process blocklist at the bottom of Behavior Settings to pick running programs (such as screen recorders or video players) that should never trigger automatic fullscreen timing.
- **Show Current Time When Idle (Highest Topmost Priority)**: Displays a clean single-line `HH:MM:SS` clock when idle (hiding secondary per-slide and page rows) and elevates the clock timer window to highest topmost priority—staying visible even over conference backgrounds and speaker photos.
- **Enhanced Remote Document & File Management**: Added folder location reveal, natural numeric sorting, mobile folder upload, remote rename, and host health status indicators.

## Improvements & UX Polish
- **Seamless Speaker Intro to Slideshow Handoff**: Playing a speaker photo automatically opens or focuses the linked presentation underneath; clicking "Start PPT" automatically dismisses any active conference background, video, or speaker photo and transitions straight into the slideshow.
- **Zero-Flash Transitions & 60 FPS Animation Pipeline**: Unified single-instance stage switching with pre-ready handoffs to eliminate desktop flashes across Image ↔ Video and PPT-End → Background transitions; optimized 2K/4K transition blitting for smooth 60 FPS animations.
- **Single-Line Timer & Unlimited Mode Margins**: Added a subtle vertical divider (`|`) between total time and per-slide timer in single-line mode with automatic expansion for 3–4 digit slide times, and tightened left/right margins in Unlimited mode.
- **Clean Portable Package**: Streamlined the portable ZIP to just the executable and a concise README—extract and run immediately.

## Bug Fixes
- **WPS 12+ Slideshow Recognition & Per-Slide Timing**: Fixed multi-process `wpp.exe` COM binding so WPS slideshows reliably report per-slide timers, page numbers, and accept mobile controls; fixed 1-based WPS PDF page reporting.
- **Accidental Exit Grace Resume**: Fixed an issue where resuming the same presentation during the accidental-exit grace window could reset the timer when the slideshow window handle changed.
- **Stale Presentation State After Closing Documents**: Fixed stale filename and page readouts remaining on mobile and timer windows after closing all presentations or closing unlisted external documents.
- **Cross-DPI Multi-Monitor Scaling & Settings Scroll**: Fixed occasional partial-screen rendering on mixed-DPI displays (e.g. 150% + 125%) and fixed the Conference Background settings scroll viewport clipping the bottom row.
- **Stage Z-Order Priority**: Ensured conference backgrounds and speaker photos stay above the timer window by default (unless "Show current time when idle" is explicitly enabled).
