# PhotoCraft for Android 0.23.1-4 (unofficial build)

An unofficial, modified build of PhotoCraft for Android, made for one person's phone. It is not
made, supported or endorsed by the PhotoCraft developers, the ArtCraft Team, or the maintainer of
the Android port it is based on.

## What this build is

- PhotoCraft 0.23.1, the desktop image editor written in pure Rust, compiled for Android from the
  community port `morte2437/photocraft-android` (branch `android-port`). That port supplies the
  Android shell: GameActivity with winit and eframe/wgpu (Vulkan, OpenGL ES fallback), pen
  pressure and tilt, the Android file picker, touch gestures, the Shortcut Pad and the phone
  layout.
- arm64-v8a only, Android 8.0 (API 26) and newer, about 108 MB.

## Changes in this build, compared with the port's release

- Signed with this fork's own stable release key instead of the Android debug key, so later
  builds from this fork install as updates. The key differs from the port's, so uninstall any
  earlier build before installing this one.
- The in-app updater points at this fork's releases instead of the port's.
- Built in GitHub Actions by `.github/workflows/android-apk.yml`.

## Licence and credits

PhotoCraft is Copyright (c) 2026 ArtCraft Team and the PhotoCraft contributors, licensed under
the MIT License or the Apache License, Version 2.0, at your option. The full texts are in
LICENSE-MIT and LICENSE-APACHE, the required notices in NOTICE, and third-party material with its
licences in ATTRIBUTION.md. The ArtCraft name, wordmark and logos are trademarks of the ArtCraft
Team and are not covered by those licences.

This fork's changes are under the same MIT OR Apache-2.0 terms. The modified files are listed in
this release's commit history on branch `android-port`; the changes are the signing
configuration in `apps/photocraft-android/android/app/build.gradle`, the releases repository
constant in `apps/photocraft-android/android/app/src/main/java/ai/storyteller/photocraft/Updater.java`,
and the added `.github/workflows/android-apk.yml`.

## Install

Download the APK, allow installing from this source when Android asks, and open it.
