> [!CAUTION]
> This is just the discussion/release repository of the fork of https://github.com/MohamadOday/iris-gallery<br>
> The original project is licensed under **Apache License, Version 2.0**<br>
> This fork/project (The combined work and all modifications) is licensed under **GNU General Public License Version 3 (GPLv3)**

<p align="center">
  <img src="images/icon.png" width="112" height="112" alt="Iris Gallery" style="border-radius: 24px;" />
</p>

<h1 align="center">Iris Gallery</h1>

<p align="center">
  A fast, private, 100% offline gallery app for Android built with Jetpack Compose and Material 3.
</p>

<p align="center">
  <a href="https://github.com/AndroidSuggest/iris-branch-a/releases/latest"><img src="https://img.shields.io/github/v/release/AndroidSuggest/iris-branch-a?label=GitHub%20Release&color=blue" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Android-8.0%2B%20(API%2026%2B)-green.svg" alt="Android 8.0+" />
  <img src="https://img.shields.io/badge/Network-None%20(100%25%20Offline)-brightgreen.svg" alt="100% Offline" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-GPLv3-orange.svg" alt="License" /></a>
</p>

---

<p align="center">
  <img src="images/phoneScreenshots/1_photos_timeline.png" width="18%" />
  <img src="images/phoneScreenshots/2_albums_grid.png" width="18%" />
  <img src="images/phoneScreenshots/4_photo_viewer.png" width="18%" />
  <img src="images/phoneScreenshots/5_photo_editor.png" width="18%" />
  <img src="images/phoneScreenshots/8_app_lock.png" width="18%" />
</p>

Iris Gallery is designed to be a private, responsive, and customizable local media viewer. It has zero network permissions, opens instantly, and stays out of your way.

> [!IMPORTANT]
> ## Current differences to original Iris Gallery
>
>- (16.10.2026) Corrected scrollbubble calculation, exact date flip and simplified date display detection
>- (16.10.2026) Sticky header during scrolling
>- (16.10.2026) Semi-transparent photo/video detail-sheet
>- (16.10.2026) Improved external editior functionality
>- (16.10.2026) XPTags and DocumentName parser
>- (16.10.2026) Photo/Album grid change is column exact instead over dp, for both potrait mode and landscape mode (Better consistency for screen rotations)
>- (16.10.2026) Photo Grid: 1 to 7 columns, Album Grid: 2 to 6 columns
>- (16.10.2026) More fluent pinch to zoom for grid column amount change
>- (16.10.2026) Dedicated icons for fast grid change icon and the fast grid change icon now toggles through all photo columns (1 - 7)
>- (16.10.2026) Enhanced thumbnail loading, which results in better thumbnail quality across all column settings
>- (23.11.2026) Scrollbar visibility fixes. Also fixes for the scrollbar in mosaic grid
>- (23.11.2026) Different and more dynamic mosaic grid calculation that allows more different sizes
>- (26.11.2026) Year markers next to the scrollbar

> ## Past differences
>- (16.10.2026 - 17.11.2026) Bigger video gesture area (50% instead of 16%) and video volume changes relative to the system volume instead of direct controlling the device volume. >(Following common built-in videoplayer standards)
>- (25.10.2026 - 1.11.2026) Replaced "Library > Videos" item and "Settings > Photos only" setting with a filter icon/function inside the media tab

---

## Download & Installation

### GitHub Releases
Download the signed APK directly from the [Releases](https://github.com/AndroidSuggest/iris-branch-a/releases/latest) page.
> [!NOTE]
> This is a test build signed with the debug key.
> Consider to compile your own version from the fork, that contains the source code.

---

## Highlights

- **100% Offline & Private**: Zero `INTERNET` permission in the manifest. Photos, videos, and metadata never leave your device.
- **Live Media Sync**: Automatic real-time timeline detection for new camera photos and downloads without needing app restarts.
- **Fluid Grid & Pinch Resize**: Smoothly resize the photos grid (2–6 columns) and albums grid (1–4 columns) with responsive pinch gestures.
- **Built-in Photo Editor**: Crop with aspect presets, rotate, flip, adjustments (Brightness, Contrast, Saturation, Warmth), freehand blur/pixelate brushes, resize, and external editor integration (Snapseed, Lightroom, ImageToolbox).
- **High-Res Viewer & EXIF/GPS Inspector**: Hardware canvas rendering with multi-level zoom (up to 7×), detailed camera metadata (ISO, aperture, shutter speed, focal length), and one-tap map location launcher.
- **Media3 Video Player**: Powered by ExoPlayer with sensor-aware hardware rotation, gesture seeking, auto-play, and mute controls.
- **App Lock & Private Vault**: Protect the entire app or media picker with a custom PIN and biometric fingerprint unlock, plus a dedicated encrypted vault for sensitive media.
- **Safe 30-Day Trash**: Move deleted items to the trash with easy restoration or one-tap permanent purge.
- **Album Management**: Create custom albums, move/copy media between folders, customize album covers, pin favorites, and sort by name, date, or count.
- **Duplicate & Similar Photo Finder**: Scan and clean up redundant media to reclaim device storage.
- **Smart Media Categorization**: Dedicated filters for RAW photos, animated GIFs, Motion Photos, Panoramas, and Screenshots.
- **Home Screen Photo Widget**: Customizable home screen widget with automatic memory rotation.
- **Multilingual Support**: Fully localized in 13+ languages with in-app language switcher.
- **Deep Customization**: Material You dynamic theming, pure AMOLED dark mode, adjustable corner rounding, startup tab selection, and thumbnail grid density sliders.

## Privacy

Iris Gallery does not include any analytics, crash reporters, telemetry, or network-enabled libraries. The app cannot make network requests at runtime because network permissions are completely omitted from `AndroidManifest.xml`.

## License

This project is a fork of the original work by Mohamad Oday, which is licensed under the Apache License, Version 2.0. 
The combined work and all modifications in this fork are distributed under the **GNU General Public License Version 3 (GPLv3)**.

---

### Original License Notice (Apache 2.0)
```
Copyright 2026 Mohamad Oday

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
