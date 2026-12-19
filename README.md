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

## Build from source

Needs the Swift command line tools (full Xcode is not required).

```bash
./build-app.sh   # builds the .app and the .dmg into ../Build
./quick.sh       # fast debug build, swaps the binary into the existing app
```

Test modes (run the binary with): `--selftest` (offline, fake server), `--render <dir>`, `--runtest <package>`, `--directtest <png>`, `--searchtest <query>`, `--croptest`.

## Status

Tested:
- Offline self test (72 of 72 pass).
- Real Android emulator boot, APK install, launch and uninstall.
- Native window, screen stream, mouse, keyboard, back button.
- Sign-in, Play Store search and download.

Not tested yet:
- Opening a built launcher `.app` by double click on a clean Mac.
- Camera and microphone inside a real app.
- Light image download and boot.
- Games that need OpenGL ES 3.2 (the emulator tops out at ES 3.1).

## Known limits

- Apple silicon only. No Intel Macs.
- Games that need OpenGL ES 3.2 will not run.
- Pocketplay is not made by or connected to Google. "Google" and "Google Play" belong to Google LLC. Android is a trademark of Google LLC.

## Project layout

```
Sources/Pocketplay/   Android, App, Core, Play, UI
Docs/                 Play protocol notes and SDK package lists
GraphicsLayer/        ANGLE build experiment (OpenGL ES 3.2)
Tools/                icon and Android strip scripts
build-app.sh          full build
quick.sh              fast debug build
```
