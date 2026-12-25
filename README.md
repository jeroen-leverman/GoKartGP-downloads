# GoKartGP Android downloads

[Download the Android preview APK](https://github.com/jeroen-leverman/GoKartGP-downloads/releases/download/v1.2.0-preview.1/GoKartGP-Preview.apk)

[Release notes and checksum](https://github.com/jeroen-leverman/GoKartGP-downloads/releases/tag/v1.2.0-preview.1)

Downloads are public and do not require a GitHub account. This repository contains download instructions only. The game's development repository and history remain private. GitHub's automatically generated source archives for this repository contain only these public instructions.

## Install on Android

1. Download `GoKartGP-Preview.apk` on an ARM64 Android phone running Android 7.0 or newer.
2. Open the downloaded file. If Android asks, allow this browser to install apps, then continue installation.
3. Launch **Go Kart GP Preview**. All cups are unlocked for testing, with Nebula Run selected.

This debug-signed preview installs alongside the original game and uses separate progress and settings. APK files do not install on iPhones. Future preview updates must use the same application ID and signing key.

## Current preview

- Version: `1.2.0-preview` (release `v1.2.0-preview.1`).
- Download size: approximately 192 MiB.
- Includes 15 tracks, including the original space-inspired Nebula Run circuit.
- Sharper road filtering, less distant highlight shimmer and gentler adaptive-resolution changes.
- Physical-phone frame pacing, battery use and thermal behavior still need testing.

SHA-256 for `GoKartGP-Preview.apk`:

```text
6eede5bed52b6d698f77878c461f858e292bd5ee6d748f6f85812168149a770e
```

## Distribution and privacy

APKs and checksums are attached to versioned GitHub Releases, rather than committed to Git history. The existing APK is uploaded without rebuilding it, and no GitHub Actions workflows or paid hosting services are used in this repository.

A private development repository does not make a distributed app's contents secret: an APK contains compiled scripts and game assets that recipients can inspect. This repository does not publish the development checkout, its Git history, signing keys or credentials. Public availability does not grant an open-source license to the game. Third-party components retain their respective terms.

The game uses [Godot Engine](https://godotengine.org/license/), with Bungee and Figtree fonts under the SIL Open Font License. Font notices are included in the APK. This preview adds no Star Wars or Star Trek characters, logos, ship assets, dialogue or music.
