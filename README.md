<p align="center"><strong>English</strong> · <a href="README.es.md">Español</a></p>

<p align="center">
<picture>
  <source media="(max-width: 600px)" srcset="images/brand/mobile-en.jpg">
  <img width="100%" src="images/brand/cover-en.jpg" alt="Kopetunes for Android. Record tracks, find chords and separate instruments.">
</picture>
</p>

<p align="center"><a href="https://github.com/pavillavic/Kopetunes/releases/download/v0.40.3/Kopetunes-pruebas.apk"><img width="214" src="images/brand/download-en.svg" alt="Download APK"></a></p>

<p align="center"><img height="23" src="images/brand/badges/version-en.svg" alt="Version 0.40.3"> <img height="23" src="images/brand/badges/platform-en.svg" alt="Platform Android 8+ · ARM64"> <img height="23" src="images/brand/badges/apk-en.svg" alt="APK 369.5 MB"> <img height="23" src="images/brand/badges/license-en.svg" alt="License Freeware"> <img height="23" src="images/brand/badges/phase-en.svg" alt="Status Stable"> <img height="23" src="images/brand/badges/languages-en.svg" alt="2 languages"></p>

[Screenshots](GALLERY.md) · [Manual](MANUAL.md) · [Changelog](CHANGELOG.md) · [Release notes](https://github.com/pavillavic/Kopetunes/releases/tag/v0.40.3)

Record a guitar part, put on headphones and sing along on a second track. Kopetunes brings multitrack recording, chord charts and stem mixing together on an Android phone. The audio models run on your device.

## Install or update

[Download the APK](https://github.com/pavillavic/Kopetunes/releases/download/v0.40.3/Kopetunes-pruebas.apk) from the [official release](https://github.com/pavillavic/Kopetunes/releases/tag/v0.40.3). On first install, allow Android to open the APK from the app you used to download it. For an update, open the file and choose **Update**. Keep your existing installation to preserve your library.

The file is named **Kopetunes-pruebas.apk** for compatibility with the updater. Version 0.40.3 is stable. In **Settings**, tap **Check for updates**. **Later** brings the reminder back at the next launch. [Verify the SHA-256](https://github.com/pavillavic/Kopetunes/releases/download/v0.40.3/SHA256SUMS.txt).

## First session

1. In **Record → Multitrack**, arm an empty track with **R**, tap the red button and play. Stop and wait for the project to save.
2. Connect headphones, add a track with **+**, return to the start and record your next part. Open **Export mix** to save a WAV.
3. To explore without recording, open **Detect → Analyze demo**. Tap a chord to hear the passage. Find the **Visual guide** under **Settings → Help**.

## Inside Kopetunes

- **Record** a single voice take with filters and an eight-band EQ, or combine takes in horizontal rows or vertical columns. Set a count-in and accents for your own time signature.
- **Detect** chords, review fingerings and adjust chord boundaries. Start lyric recognition from **Lyrics & chords**. Use **Rhythm** to practice a bar at a time.
- **Split** a song into four or six stems. Listen to individual parts, adjust the mix or analyze chords from the saved instruments.

## Screenshots

Tap a screenshot to enlarge it. The interface is in English. Multitrack and mixer examples use simulated audio data.

| Tracks in horizontal rows | Tracks in vertical columns | Time signature and accents |
| :---: | :---: | :---: |
| <a href="images/0.40.3/en/rows.png"><img width="232" src="images/0.40.3/en/rows.png" alt="Tracks in horizontal rows"></a> | <a href="images/0.40.3/en/columns.png"><img width="232" src="images/0.40.3/en/columns.png" alt="Tracks in vertical columns"></a> | <a href="images/0.40.3/en/meter.png"><img width="232" src="images/0.40.3/en/meter.png" alt="Time signature and accents"></a> |

| Voice and parametric EQ | Chord chart and fingering | Stem mixer |
| :---: | :---: | :---: |
| <a href="images/0.40.3/en/recorder.png"><img width="232" src="images/0.40.3/en/recorder.png" alt="Voice and parametric EQ"></a> | <a href="images/0.40.3/en/analysis.png"><img width="232" src="images/0.40.3/en/analysis.png" alt="Chord chart and fingering"></a> | <a href="images/0.40.3/en/mixer.png"><img width="232" src="images/0.40.3/en/mixer.png" alt="Stem mixer"></a> |

## Tool directory

[Settings and startup](MANUAL.md#settings-and-startup) · [Start](MANUAL.md#start) · [Multitrack](MANUAL.md#multitrack) · [Custom time signatures](MANUAL.md#custom-time-signatures) · [Chords](MANUAL.md#chords) · [Fingering](MANUAL.md#fingering) · [Live chords](MANUAL.md#live-chords) · [Lyrics](MANUAL.md#lyrics) · [Rhythm](MANUAL.md#rhythm) · [Practice](MANUAL.md#practice) · [Voice](MANUAL.md#voice) · [Stems](MANUAL.md#stems) · [Library](MANUAL.md#library) · [Export](MANUAL.md#export) · [Contributions](MANUAL.md#contributions) · [Updates](MANUAL.md#updates) · [Troubleshooting](MANUAL.md#troubleshooting)

## Compatibility and formats

- Android 8 or later on ARM64 with an up-to-date Android System WebView. Use a microphone for live capture and headphones for overdubbing. External inputs depend on Android and the interface.
- English and Spanish interface. Chord notation and song language have separate settings.
- Import WAV, MP3, M4A, FLAC and OGG. Voice also lists AAC. Decoding varies by device. Export WAV audio or a chart as PDF, TXT, CSV or JSON. See the manual for each tool’s storage and duration limits.

## Permissions and privacy

Kopetunes requests microphone access for recording and live tools. Audio settings control routing. A foreground service, a wake lock and a notification help separation continue while you use another app. Android may ask for permission to show notifications. Choose files and export destinations with the system picker.

Recording, analysis, mixing and the library work locally. GitHub receives network requests for release information at startup and when you check manually. These requests contain no recordings. Downloads and external links need a connection. If you opt in to a contribution, review the audio and annotations before sharing. The WAV includes a KOPT block with consent and annotations. Android sends the file to the app or recipient you choose. Export important audio before clearing data or uninstalling. The library has no cloud backup.

## Distribution and credits

Kopetunes is proprietary freeware. The compiled Android app is free to use and the source code is private. This repository distributes the installer, guides and notices.

The guitar detector uses data from [GuitarSet 1.1.0](https://zenodo.org/records/3371780) by Qingyang Xi, Rachel M. Bittner, Johan Pauwels, Xuzhou Ye and Juan Pablo Bello (2018), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See **About Kopetunes** for offline notices.

[Freeware terms](FREEWARE.txt) · [Third-party notices](THIRD-PARTY-NOTICES.txt)

<p align="center">A kope™ app<br>D. R. © 2026 Pablo Villavicencio</p>
