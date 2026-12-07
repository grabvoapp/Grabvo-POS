# Grabvo POS downloads

Download pages for the Grabvo apps. Each version is a [release](../../releases) with the installable file and its SHA-256 checksum.

## Grabvo POS for Android

The Grabvo POS in an Android app (`app.grabvo.pos`). It opens the live POS at `pos.grabvo.app` and prints through a built-in plugin: network printer (IP address, port 9100), Bluetooth, USB, the printer built into Sunmi terminals, and Android's own print dialog.

- **Needs:** Android 7.0 or newer with Android System WebView 111 or newer.
- **Install:** open the [releases](../../releases), download `grabvo-pos-<version>.apk`, allow "install from unknown sources" once, open the file. Every version is signed with the same key, so a new version installs over the old one.
- **Check the download:** compare `sha256sum grabvo-pos-<version>.apk` with the value in the `.sha256` file next to it.

The newest version is always at <https://grabvo.app/download/android>. More: <https://grabvo.app/android-pos>.

When publishing: attach `grabvo-pos.apk` (that exact name) next to the versioned file and mark the release as latest, not pre-release.

Questions or a problem? support@grabvo.app
