# FlyPPTTimer v1.21.0 Release Notes

### LAN remote desktop

- Open the desktop in a separate browser tab. Select Start viewing to receive the screen and Control to use the mouse and keyboard. Reconnect with the same link after disconnecting.
- The toolbar provides shortcuts for previous and next slides, starting from the beginning or the current slide, toggling a black screen and ending the slide show. Phones and tablets support trackpad gestures.
- Select the monitor, resolution and frame rate. Automatic mode prefers H.264. HEVC is optional, with JPEG as a fallback when video is unavailable.
- Automatic quality adjusts frame rate and resolution as network conditions change. The last frame stays visible during transitions. Streaming pauses when the tab is in the background.

### Slide shows, settings and stability

- Improved slide show detection, slide numbering and confirmation of start and exit in PowerPoint and WPS Presentation.
- Updated remote control settings, custom dropdown menus and file list hints; fixed dropdown selection, live color scheme updates and Free-edition scenario editing.
- Added retry and fallback handling for configuration saves, non-intrusive hotkey conflict notices, custom install-directory update detection and expanded diagnostic logs.
- Updated Chinese and English labels, and light and dark themes.

Remote desktop uses unencrypted HTTP on the LAN and allows control of the entire computer. Use it only on a trusted network, keep the link private and turn off remote desktop on the host when finished.
