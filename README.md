# GoKartGP Android downloads

[**Download the latest APK — Preview 5 (192.20 MiB)**](https://github.com/jeroen-leverman/GoKartGP-downloads/releases/download/v1.2.0-preview.5/GoKartGP-Preview-1.2.0-preview.5.apk)

No GitHub account or sign-in is required. [All releases and checksums](https://github.com/jeroen-leverman/GoKartGP-downloads/releases).

## Install on Android

1. Open the APK download link on an ARM64 Android phone running Android 7.0 or newer.
2. Open the downloaded file. If Android asks, allow this browser to install apps, then continue installation.
3. Launch **Go Kart GP Preview**. All cups are unlocked for testing, with Nebula Run selected.

This debug-signed preview installs alongside the original game and uses separate progress and settings. Preview 5 updates earlier previews with the same application ID and signing key. APK files do not install on iPhones.

## Current preview

- Version: `1.2.0-preview.5` (Android version code 9).
- Size: 201,541,002 bytes (192.20 MiB), unchanged from preview 4.
- Includes 15 tracks, including the original space-inspired Nebula Run circuit.
- Jumps now have raised edge beams, side supports, metal decks and smoother airtime camera framing.
- The fire/item control sits above the right steering button on touch screens.
- Create custom personas in the garage and play two-player local Wi-Fi/hotspot races.
- Bluetooth multiplayer is not included.
- Automated checks and Android emulator smoke testing passed. Physical-phone frame pacing, battery use and multi-device Wi-Fi reliability still need testing.

SHA-256 for `GoKartGP-Preview-1.2.0-preview.5.apk`:

```text
91c62815f2a194584511827eabfe9ef986f65138c01a47b8855d5ba64cf90655
```

## Distribution, cost and privacy

This repository contains public download instructions only. APKs and checksums are attached to versioned GitHub Releases rather than committed to Git history. GitHub's automatically generated source archives for this repository contain only these instructions. The development repository, its source checkout and Git history remain private.

The existing signed APK is uploaded without rebuilding it. This downloads repository uses no GitHub Actions workflows, paid hosting service or paid API. GitHub documents release assets under 2 GiB and no total release-size or bandwidth limit. [GitHub Releases limits](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases#storage-and-bandwidth-quotas).

A private development repository does not make a distributed app's contents secret: an APK contains compiled scripts and game assets that recipients can inspect. This repository does not publish signing keys or credentials. Public availability does not grant an open-source license to the game. Third-party components retain their respective terms.

The game uses [Godot Engine](https://godotengine.org/license/), with Bungee and Figtree fonts under the SIL Open Font License. Font notices are included in the APK. Nebula Run adds no Star Wars or Star Trek characters, logos, ship assets, dialogue or music.
