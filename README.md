<p align="center"><strong>English</strong> · <a href="README.es.md">Español</a></p>

<p align="center">
<picture>
  <source media="(max-width: 600px)" srcset="images/brand/mobile-en.jpg">
  <img width="100%" src="images/brand/cover-en.jpg" alt="Kopetunes for Android. Record tracks, find chords and separate instruments.">
</picture>
</p>

<p align="center"><a href="https://github.com/pavillavic/Kopetunes/releases/download/v0.40.4/Kopetunes-0.40.4.apk"><img width="214" src="images/brand/download-en.svg" alt="Download APK"></a></p>

<p align="center"><img height="23" src="images/brand/badges/version-en.svg" alt="Version 0.40.4"> <img height="23" src="images/brand/badges/platform-en.svg" alt="Platform Android 8+ · ARM64"> <img height="23" src="images/brand/badges/apk-en.svg" alt="APK 369.5 MB"> <img height="23" src="images/brand/badges/license-en.svg" alt="License Freeware"> <img height="23" src="images/brand/badges/phase-en.svg" alt="Status Stable"> <img height="23" src="images/brand/badges/languages-en.svg" alt="2 languages"></p>

[Screenshots](GALLERY.md) · [Manual](MANUAL.md) · [Changelog](CHANGELOG.md) · [Release notes](https://github.com/pavillavic/Kopetunes/releases/tag/v0.40.4)

Record a voice idea and switch to Multitrack to add guitar. Set the EQ and compression for each track, listen to the mix and save a WAV. Kopetunes also detects chords and separates instruments on your Android phone.

## Install or update

**Updating from an earlier version?** Download [Kopetunes-0.40.4.apk](https://github.com/pavillavic/Kopetunes/releases/download/v0.40.4/Kopetunes-0.40.4.apk) manually this time. Earlier versions look for the previous filename and may report that you are up to date. Open the file and choose **Update** to keep your library. After this update, Kopetunes recognizes the new filename format.

For a first install, allow Android to open the APK from the app you used to download it. For future updates, tap **Settings → Check for updates**. Choose **Later** to see the reminder at the next launch. [Verify SHA-256](https://github.com/pavillavic/Kopetunes/releases/download/v0.40.4/SHA256SUMS.txt).

## First session

1. In **Record → Voice**, record a take and stop. Switch to **Multitrack** and tap **EQ & effects** to edit that track.
2. Connect headphones, add a track with **+**, check that **R** is on, return to the start and record your next part. Open **Export mix** to save a WAV.
3. To explore without recording, open **Detect → Analyze demo**. Tap a chord to hear the passage. Find the **Visual guide** under **Settings → Help**.

## Inside Kopetunes

- **Record** a single voice take with filters and an eight-band EQ, or combine takes in horizontal rows or vertical columns. Set a count-in and accents for your own time signature.
- **Detect** chords, review fingerings and adjust chord boundaries. Start lyric recognition from **Lyrics & chords**. Use **Rhythm** to practice a bar at a time.
- **Split** a song into four or six stems. Listen to individual parts, adjust the mix or analyze chords from the saved instruments.

## Screenshots

Tap a screenshot to enlarge it. The interface is in English. Multitrack and mixer examples use simulated audio data.

| Vertical tracks | EQ on the vocal track | Compression and cleanup |
| :---: | :---: | :---: |
| <a href="images/0.40.4/en/columns.png"><img width="232" src="images/0.40.4/en/columns.png" alt="Vertical tracks"></a> | <a href="images/0.40.4/en/eq.png"><img width="232" src="images/0.40.4/en/eq.png" alt="EQ on the vocal track"></a> | <a href="images/0.40.4/en/fx.png"><img width="232" src="images/0.40.4/en/fx.png" alt="Compression and cleanup"></a> |

| Voice and parametric EQ | Chord chart and fingering | Stem mixer |
| :---: | :---: | :---: |
| <a href="images/0.40.4/en/recorder.png"><img width="232" src="images/0.40.4/en/recorder.png" alt="Voice and parametric EQ"></a> | <a href="images/0.40.4/en/analysis.png"><img width="232" src="images/0.40.4/en/analysis.png" alt="Chord chart and fingering"></a> | <a href="images/0.40.4/en/mixer.png"><img width="232" src="images/0.40.4/en/mixer.png" alt="Stem mixer"></a> |

## Tool directory

[Settings and startup](MANUAL.md#settings-and-startup) · [Start](MANUAL.md#start) · [Multitrack](MANUAL.md#multitrack) · [Track effects](MANUAL.md#track-effects) · [Custom time signatures](MANUAL.md#custom-time-signatures) · [Chords](MANUAL.md#chords) · [Fingering](MANUAL.md#fingering) · [Live chords](MANUAL.md#live-chords) · [Lyrics](MANUAL.md#lyrics) · [Rhythm](MANUAL.md#rhythm) · [Practice](MANUAL.md#practice) · [Voice](MANUAL.md#voice) · [Stems](MANUAL.md#stems) · [Library](MANUAL.md#library) · [Export](MANUAL.md#export) · [Contributions](MANUAL.md#contributions) · [Updates](MANUAL.md#updates) · [Troubleshooting](MANUAL.md#troubleshooting)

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
