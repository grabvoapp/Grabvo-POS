# Grabvo POS downloads

Download pages for the Grabvo apps. Each version is a [release](../../releases) with the installable file and its SHA-256 checksum.

## Grabvo POS for Android

**[Download the newest version](https://grabvo.app/download/android)** (saved as `Grabvo POS v<version>.apk`). More: [grabvo.app/android-pos](https://grabvo.app/android-pos).

The Grabvo POS as an Android app (`app.grabvo.pos`). It opens the live POS at `pos.grabvo.app`, prints to USB, Bluetooth and network receipt printers, and rings for new orders in the background.

- **Needs:** Android 7.0 or newer with Android System WebView 111 or newer, and a Grabvo store account.
- **Install:** download, open the file, allow installing from your browser once, then allow the app's questions. A newer version installs over the old one.
- **Check a download:** compare its SHA-256 with the `.sha256` file in the release.

Publishing (normally done by the Android repository's pipeline): attach `Grabvo-POS-vX.Y.Z.apk`, its `.sha256` and `grabvo-pos.apk` (that exact name), and mark the release latest, not pre-release.

Questions or a problem? support@grabvo.app
