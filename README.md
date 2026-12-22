**Android apps on your Apple silicon Mac, from a native Mac app.**

Google playstore app emulator is project to let you run google playstore apps/games on your mac.
> Apple silicon (arm64) only. macOS 13 or newer.

## Features

- 🛍️ **Play Store tab**: search and download apps.
- ⚙️ **Settings tab**: profile and account on top, extra options under "Show more options" (Android check, reinstall, reset).
- 🔊 **Sound, microphone and webcam** are passed through from your Mac to the app/game.

## Install

1. Download `Google PlayStore emulator.dmg` from the Releases page.
2. Drag the app to Applications.
3. The app is ad-hoc signed, so on first open use right-click > Open.
4. On first start, choose an Android image:
   - **Light**: about 770 MB, no Google services.
   - **With Google services**: about 1.8 GB (default).

## Status

Tested:
- Offline self test (72 of 72 pass).
- Real Android emulator boot, APK install, launch and uninstall.
- Native window, screen stream, mouse, keyboard, back button.
- Sign-in, Play Store search and download.

## Known limits

- Apple silicon only. No Intel Macs.
- Games that need OpenGL ES 3.2 will not run.
