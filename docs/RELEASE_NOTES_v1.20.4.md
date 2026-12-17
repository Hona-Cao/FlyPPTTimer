# FlyPPTTimer v1.20.4 Release Notes

Release Date: 2026-12-13

Compared with **v1.20.3**, this release adds centralized enterprise licensing and offline activation for managed devices. It also improves the update dialog, localization, and dialog rendering.

## Enterprise License Management
- **Manage devices from one PC.** The first PC to activate the enterprise master code online becomes the management PC and uses one seat. Only this PC displays **Seat management** in General Settings.
- **Assign and reclaim licenses.** Connect the management PC to the internet to issue online or offline codes, check device IDs, activation dates, binding status, and time remaining. You can also copy codes, edit notes, adjust expiration dates, and archive or restore seats.
- **Track seat usage.** Archived seats still count toward your limit. Revoking a license frees its seat for reassignment. Disconnected devices cannot receive revocations or expiration changes immediately.

## Offline Device Activation
- Copy the target PC’s device ID and use it on the connected management PC to generate a device-specific offline code.
- Paste the entire code into the activation field on the target PC and select **Activate**. No license file is needed.

## Seat List
- The list shows four rows by default and scrolls independently when more seats are added.
- Search by device ID, activation code, or note. Filter by license type, binding status, or archive status. Sort by creation date, expiration date, or note.

## Updates and Interface Improvements
- Both automatic and manual update dialogs now offer **Open GitHub release page** and **Open Gitee release page** alongside the download button.
- Improved Chinese and English text in settings, seat management, and the mobile remote.
- Improved initial rendering of dialogs and file pickers to reduce blank or partially drawn windows.

## Personal Licenses and Bulk Orders
- Single-device licenses remain available through Afdian at ¥5 for 3 months (90 days), ¥10 for 1 year (365 days), or ¥20 for a lifetime license.
- The purchase area and guide now include enterprise contact details. For bulk orders, email **caohunan@foxmail.com** with the device count and preferred license term.

## Release Packages
- `FlyPPTTimer-v1.20.4-portable-win-x64.zip`: Portable build (extract and double-click `FlyPPTTimer.exe` to run)
- `FlyPPTTimer-v1.20.4-setup-win-x64.zip`: Standard installer (contains `FlyPPTTimer-v1.20.4-setup-win-x64.exe`)
