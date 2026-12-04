# FlyPPTTimer 1.20.1 Release Notes

Release date: 2026-12-04

**FlyPPTTimer 1.20.1** is a feature and usability update over **1.20.0**:

## New Features
- **Per-Deck Page-Range Timing (PPT & PDF)**
  - Added a compact **Pages** button right below each deck's timing checkbox in both Settings and the Remote Control window (automatically disabled when timing is unchecked).
  - Automatically detects total page counts for both PPTX and PDF files and supports multiple `[start, end]` page ranges per deck.
  - Each range includes a **Reset** checkbox (checked by default): entering a new range resets and restarts the timer when checked, or continues from the previous elapsed time when unchecked.
  - Slides outside configured ranges automatically pause timing and hide the timer overlay; entering a configured range immediately shows and runs the timer.
- **Notch Timer Display Style (Small / Medium / Large)**
  - Added **Notch (small / medium / large)** to Appearance → Window shape with top-edge outer flared concave corners that blend smoothly into the screen bezel.
  - Restricts anchor choices to Top-Left / Top-Center / Top-Right and hides vertical offset when enabled; rehearsal control strip corner radius stays synced with the timer window.
- **Speaker Settings PDF Import & Empty Default List**
  - Added **Import PDF** to Speaker Settings using the standalone PDF-to-PNG pipeline with page-range selection.
  - Removed the 4 preloaded empty speaker placeholders so the list starts cleanly empty like Conference Backgrounds.
- **Touchscreen (Interactive Whiteboard) Optimizations**
  - Single-tapping the timer window toggles the rehearsal control strip (auto-hides after 3 seconds or immediately upon tapping a command); double-tapping opens the quick menu even when position is locked.
  - Double-tapping the system tray icon also opens the quick menu directly.
- **Idle / Editor Timer Sync to Focused Deck**
  - While the timer is idle/stopped, focusing a PPT/WPS/PDF document with a custom rule (or selecting it in the Remote Control window) immediately previews that deck's configured countdown duration before starting the slideshow.

## Remote Control & UI Polish
- **Mobile Presentation List & Unified Controls**
  - Removed the Video filter tag (keeping All / PPT / PDF) and bounded the presentation list height with natural scroll chaining to the outer page.
  - Compacted row actions onto a single row with crisp symbol buttons and merged Rename + Per-Deck Countdown Duration into one **Edit** modal (with locked file extensions).
  - Replaced native browser prompts, progress bars, and checkboxes with theme-consistent custom controls.
- **Widescreen (iPad / Desktop) 3-Column Tiled Layout**
  - Viewports ≥ 860px display Timer, Presentation, and Venue Control side-by-side in a 3-column uncollapsed layout.
- **Desktop Layout Consistency**
  - Renamed "Phone Remote" to "Remote Control", balanced Page 1 spacing so all four projection buttons stay cleanly visible with smooth scrolling when resized, aligned Conference/Speaker card heights and margins, and unified all Settings border radii to 4px.

## Release Assets
- `FlyPPTTimer-v1.20.1-portable-win-x64.zip`: Clean portable edition (extract and run `FlyPPTTimer.exe`)
- `FlyPPTTimer-v1.20.1-setup-win-x64.zip`: Windows installer package (`FlyPPTTimer-v1.20.1-setup-win-x64.exe`)
