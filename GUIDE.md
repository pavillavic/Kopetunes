# Kopetunes · Android feature guide

**Preview 0.39.2 · English** · [Español](GUIA.md) · [Screenshots](GALLERY.md) · [Download APK](https://github.com/pavillavic/Kopetunes/releases/download/v0.39.2-pruebas/Kopetunes-pruebas.apk)

[Start](#start) · [Chords](#chords) · [Fingering](#fingering) · [Live chords](#live-chords) · [Lyrics](#lyrics) · [Rhythm](#rhythm) · [Practice](#practice) · [Voice](#voice) · [Stems](#stems) · [Library](#library) · [Export](#export) · [Contributions](#contributions) · [Updates](#updates) · [Testing](#testing)

## Start

Use **Chord detector** for a song chart or a live guitar input, **Voice recorder** for a spoken take, and **Separate stems** to work on an existing mix. The folder beside the theme switch opens all three types of saved work. You can switch tools after finishing or canceling a recording.

| Tool | Duration | File size | Input |
| --- | ---: | ---: | --- |
| Chord detector | 15 min | 160 MB | Microphone, built-in demo or audio file |
| Voice recorder | 5 min | 120 MB | Microphone, audio file or current detector take |
| Separate stems | 5 min | 160 MB | One mono or stereo file at a time |

The file picker accepts WAV, MP3, M4A, FLAC and OGG. Voice recorder also lists AAC. Decoding depends on the device and Android System WebView. If a file fails to open, try PCM WAV or MP3. A file within the size limit may still exceed the duration limit after decoding.

**Language, notation and transcription are independent.** Android selects Spanish when the app language is Spanish and English otherwise. The sun or moon switches the light and dark themes. **Notation** switches between letter names and fixed-do syllables without transposing the audio. Choose the language of the sung words under **Lyrics & chords**. A saved analysis keeps its own selection.

## Chords

**Try the workflow.** Tap **Analyze demo** to turn the 12-second example into an editable chart. Tap a chord card to jump to its start. Use the pencil beside the session title to name the analysis. Adjust the chart, wait for the green indicator on the folder, then reopen it from the library.

**Bring in your own audio.** Tap the red record button, allow microphone access and choose **Stop and analyze** when finished. **Cancel** discards the take in progress. **Import audio** opens Android’s picker. To replace the current analysis, use the plus button for a new take or import another file. Review any unsaved-change warning before continuing.

**Reduce vocals for chord detection** applies Open-Unmix to a working copy so the harmony engine can focus on the backing track. The original remains available for playback and audio export. **Use original audio** skips the separation stage. Kopetunes also falls back to the original if the backing track fails to yield chords.

### Navigate the waveform

| Control | What changes |
| --- | --- |
| Track header | Play or pause with the small button. Collapse the panel to give the chart more room. |
| Waveform and time ruler | Seek through the take. The highlighted region follows the selected chord. Zoom from 1× to 16×, then fit the full take back into view. |
| Start, play, pause and stop | Return to the beginning, pause in place or stop and reset playback. Stop also clears the selection loop. |
| Loop | Repeat the selected chord segment. For a whole measure, use the separate loop in **Rhythm**. |
| Playback speed | Choose 0.6×, 0.8×, 1× or 1.25×. Slower playback helps locate a boundary without changing the chart timestamps. |
| Speaker and volume | Mute or adjust the player. Use the four-channel mixer when you want those level changes in an exported mix. |

### Correct a chord and its timing

1. **Basic** simplifies the chart for playing along. **Detailed** shows the fuller detected or edited symbols. An amber dot marks a segment to review. Green marks a correction.
2. Select a card and open the pencil. Check the segment number, start, end and original reading. Use the speaker to audition that segment once. Try a suggested alternative or enter a symbol, including accidentals and slash bass notes, then choose **Apply**. **Restore** returns to the detected symbol.
3. Expand **Adjust changes**. Move the start in 0.1-second steps. A shared boundary moves the previous chord’s end too. An existing gap stays separate.
4. For a missed change, pause inside a segment at least 0.1 seconds from both edges. Choose **Split here** and enter the second symbol. **Join previous** keeps the preceding symbol and start time. It is unavailable for the first chord and will not bridge a gap longer than 0.3 seconds.
5. When available, **Group arpeggios** combines likely false changes caused by notes ringing out. Audition the marked results. **Undo adjustment** restores the last structural edit while that undo is available.

Finish or cancel lyric editing and transcription before changing boundaries. If the sheet has manually placed chord markers, undo that sheet edit first. This keeps the text attached to the intended segments.

[Waveform](images/0.39.2/en/timeline.png) · [Chord editor](images/0.39.2/en/editor.png) · [Timing controls](images/0.39.2/en/timing.png)

## Fingering

Select an instrument at the top of the detector. **Show fingering** adds a miniature diagram to each card. The diagram button opens the full guide for that chord. You can change instruments without importing the song again.

- **Guitar.** Standard tuning, string names, fret positions, sounding notes and fingers 1–4. An open circle means play the open string. A cross means skip it. The panel identifies a barre or omitted fifth when relevant. **Another fingering** cycles through available positions.
- **Inversions.** **Invert** changes the suggested bass. Inspect the new shape and bass note before applying the inversion to this segment. Closing the preview leaves the chart unchanged. A slash symbol specifies the bass explicitly.
- **Piano.** Highlighted keys show the chord, with suggested finger numbers from thumb to little finger. The guide distinguishes left- and right-hand notes when a voicing needs both hands.
- **Ukulele.** The four strings use high-G tuning, G–C–E–A. The diagram shows open strings, frets, notes, fingers and a barre when needed.

Some symbols have no playable diagram in the guide. Check the detailed symbol and its bass note in the editor.

[Guitar](images/0.39.2/en/guitar.png) · [Inversion](images/0.39.2/en/inversion.png) · [Piano](images/0.39.2/en/piano.png) · [Ukulele](images/0.39.2/en/ukulele.png)

## Live chords

Choose **Live chords** for a standard-tuned guitar and allow microphone use. The panel shows input level, elapsed time, the current chord, bass note, detected pitches and a stability or review indicator.

- Set **Capo** from fret 0 to 12 before a listening pass. The symbol describes the sounding harmony. The suggested fingering accounts for the capo.
- Open a history entry to inspect start, end, duration, notes in hertz, possible strum or arpeggio direction and a suggested position from the sixth string to the first when enough notes are available.
- Select an alternative or type a correction. The event retains the original reading alongside the edit. **Show earlier chords** expands the displayed history.
- Stop listening before clearing the history. **Export JSON** saves event data, tuning, elapsed time and corrections. The history holds up to 4,096 events during the current session. Export it before closing the app.

Live listening discards the microphone audio. For a replayable recording, use the red record button. Starting playback or the metronome ends live listening. Sending the app to the background releases the microphone.

[Live panel](images/0.39.2/en/live.png) · [Event details](images/0.39.2/en/live-detail.png)

## Lyrics

Open **Lyrics & chords** with a vocal recording. The demo is instrumental. Choose English, Spanish, Portuguese, French, Italian or German as the song language. This choice affects speech recognition only.

| Goal | Workflow |
| --- | --- |
| Transcribe a take | **Detect lyrics** runs Whisper locally and estimates word timings. Cancel a pass to try another setting. Review missed words, repeats and line breaks. |
| Separate the singer first | **Isolate vocals** runs Open-Unmix before recognition. If the result misses words, compare a pass on the original mix. |
| Work with held vowels | **Sustained singing** analyzes a faster copy of the vocal audio. Playback and the displayed timeline retain the original timing. |
| Use a known lyric sheet | **Paste lyrics** accepts one line at a time, including repeats. With detected words, **Sync to vocals** matches the pasted text to their timing and reports the matches. |
| Time lines by ear | Choose **Time lyrics** and tap **Mark start** at the beginning of each line. Pause, seek or slow down between marks. Undo a misplaced mark, then apply the lyrics. Individual word timings are approximate in this mode. |
| Place changes on syllables | In **Edit lyrics**, move each bracketed chord immediately before its target syllable. Keep the markers in order. Apply, cancel or restore the previous sheet with **Undo lyrics**. |

Tap a chord on the sheet to hear its place in the recording. Finish a draft before exporting PDF or JSON. Use TXT for a readable chart and JSON for timing data.

[Transcription](images/0.39.2/en/lyrics.png) · [Editor](images/0.39.2/en/edit-lyrics.png)

## Rhythm

The **Rhythm** tab estimates tempo and accents. The grid separates highs, mids and lows. Brighter cells indicate stronger accents. Each column represents a subdivision. Tap it to play from that time.

1. Check the estimated tempo against the recording. Enter a value from 40 to 220 BPM in 0.1 BPM steps, or use **½** and **2×** to correct a half-time or double-time interpretation.
2. Select 2/4, 3/4, 4/4 or 6/8. Pause on a downbeat and choose **Mark beat 1** to align the grid. The app shows four subdivisions per beat in the simple meters and two per pulse in 6/8.
3. Step through bars, check their time ranges and loop one bar at a time. **Set metronome** transfers the tempo and meter. The metronome uses whole BPM.

## Practice

**Metronome.** Tap the BPM button. Enter a tempo, use the slider or step through values with the minus and plus controls. Select a meter, start the pulse and switch **Click** off for a visual count. The first pulse is accented, with a secondary accent in 6/8. Headphones help keep the click out of a microphone recording.

**Tuner.** The polyphonic tuner uses A = 440 Hz and standard guitar tuning, E2–A2–D3–G3–B3–E4. Pluck a string or strum the open strings. Check the input meter and each string’s direction and deviation in cents. Green means within ±5 cents. Try high sensitivity for a weak signal or low sensitivity when other sounds trigger readings.

[Beat grid](images/0.39.2/en/rhythm.png) · [Metronome](images/0.39.2/en/metronome.png) · [Tuner](images/0.39.2/en/tuner.png)

## Voice

Open **Voice recorder**. Choose **Record voice**, **Import audio** or **Use current take** to bring in audio already open in the chord detector. Leave a short pause before speaking if you plan to sample the background. The input meter shows the signal in dB and warns about high peaks. Stop to process the take or cancel to discard it.

The processor works on a mono signal at 48 kHz. Use the waveform to seek. Switch between **Original** and **Processed** to compare the same phrase. If the processor reports too little speech, listen to both versions before exporting.

### Profiles and timing

- **Studio voice**, **Voiceover**, **Natural** and **Deep cleanup** provide different starting values for noise reduction, dynamics and tone. Adjust a control to customize the profile. **Reset profile** restores its starting values.
- **Sync** preserves the original duration and timing for video. **Reel** shortens detected pauses longer than about 0.7 seconds to roughly 0.4 seconds. The playhead accounts for these cuts when you compare versions.
- Use **Apply changes** after editing the controls. **Save original** preserves the source. **Export WAV** writes the processed version as 48 kHz, 24-bit mono PCM.

### Filters and EQ

| Control | Adjustment |
| --- | --- |
| Noise reduction | 0–100%. Start with automatic estimation. For a manual reference, place the cursor in half a second of room tone and choose **Use this pause**. If speech contaminates the sample, the processor can fall back to automatic detection. |
| Breath noise, sibilance and compression | Independent 0–100% amounts for breath attenuation, de-essing and dynamic range control. |
| Warmth, low mids, presence and air | 150 Hz, 350 Hz, 3.4 kHz and 10 kHz. Each band ranges from −6 to +6 dB in 0.5 dB steps. |
| Low-cut filter | Off through 160 Hz. Raise it gradually and check how much body remains in the voice. |
| Hum | Automatic detection, off, 50 Hz or 60 Hz. The fixed settings also target the second and third harmonics. |
| Clicks and handling | Separate switches reduce short clicks and low-frequency bumps from mic handling or plosives. |

[Recorder](images/0.39.2/en/voice.png) · [Noise controls](images/0.39.2/en/filters.png) · [EQ and output](images/0.39.2/en/eq.png)

## Stems

Choose **Separate stems → Choose file**. The four Open-Unmix UMX-HQ networks work at 44.1 kHz. They estimate vocals, drums, bass and other instruments from the same input. Processing runs locally in blocks. You can cancel a separation in progress. Keep the session open until the mixer reports **Saved to library**.

**How to use the mixer**

1. All four waveforms share a time ruler and playhead. Seek once to move the entire mix. Adjust each track from 0 to 100%.
2. Tap the speaker to mute or the headphones to solo. Multiple solo buttons can be active. Soloing a muted track clears its mute and vice versa. With any solo active, only the soloed tracks are heard.
3. For an instrumental practice track, mute the vocals, adjust the rhythm section and choose **Save WAV mix**. For just the unmodified bass stem, use the download arrow on the bass row. Both outputs use 44.1 kHz, 16-bit PCM.
4. **Reset mix** pauses playback, returns to the start, restores all four levels to 100% and clears mute and solo. Closing the song with × leaves the saved session in the library.

Individual exports use the signal before the mixer. If the peak level would clip, the app applies common attenuation across individual stem exports to preserve their relative levels. It calculates attenuation for the mixed export separately. The mixer reports any reduction in dB.

**Technical detail.** The separator analyzes 4,096-sample windows with a 1,024-sample hop. It estimates spectral masks and reconstructs the fourth track from the residual after subtracting the first three from the input. “Other” can contain several instruments and residual sound from other parts. Overlapping sources can bleed between stems.

[Separation](images/0.39.2/en/stems.png) · [Mixer](images/0.39.2/en/mix.png)

## Library

Tap the folder beside the theme switch. Choose a session by name, type, duration and date. The library inside **Separate stems** narrows the list to saved mixes and shows their storage use. Opening the app starts on the detector. Reopen saved work from the folder.

| Session | What comes back |
| --- | --- |
| Chords | Audio, waveform, original and corrected chords, boundaries, notation, detail level, playhead, lyrics, draft text and transcription language. The demo becomes a saved session when edited. |
| Voice | Source audio, processing profile, custom parameters, reference pause, duration mode, comparison selection and playhead. The app processes the source again with the saved settings. |
| Stems | Four Float32 tracks plus levels, mutes, solos and position. The mixer reopens paused without repeating separation. Each new separation creates a separate entry. |

**Before closing.** Look for the green folder indicator after editing a take or chart. The mixer has its own save status. It records position on seek, pause and about every three seconds during playback. Pause at the exact point where you want to resume.

**Storage.** Four stereo Float32 tracks at 44.1 kHz take about 85 MB per minute, or about 425 MB for five minutes, before overhead. Mixes longer than 20 seconds use blocks for storage and playback. Leave additional room for processing and exported files. If saving fails, free space and tap the warning or **Retry** with the song still open. Export the tracks before closing if storage remains unavailable.

**Remove a session.** The trash button asks for confirmation. Deleting a mix removes its four saved stems and settings. Export files you need before deleting a session, uninstalling the app or clearing its data. The library is stored in the app on this device. There is no cloud restore.

[Library](images/0.39.2/en/library.png)

## Export

Open **Downloads** below the analysis. Android asks for a destination. Canceling the picker leaves the session available.

| File | Contents and use |
| --- | --- |
| PDF | Printable chart with session name, duration, chord times, selected notation and detail level, plus lyrics when present. |
| WAV | Audio from the detector session. Voice and stem tools provide their own exports with the settings described above. |
| TXT | Plain-text chord sheet, with lyrics when available. |
| CSV | A row per segment with start and end in seconds, detected and edited symbols, basic form, review status and alternatives. |
| JSON | Structured session analysis with timing and edits. Live listening has a separate event JSON. Neither file contains the four stem waveforms. |

Use the library to resume editing. A JSON download is not a complete audio backup. Finish or cancel lyric edits before exporting PDF or session JSON.

## Contributions

**Help us improve** is optional. After analyzing at least three seconds of authorized audio, choose what to review.

- **Review clip** previews a mono excerpt up to 30 seconds long. Takes of 10 seconds or less use the entire available audio. This option excludes chord annotations.
- **Review correction** appears for an eligible edited chord. Review the detected and corrected symbols, the excerpt, the timing and the optional instrument.
- **Review full take** includes mono audio, the detected chart, segment timing and your edits. Review changes before deciding whether to share.

Only contribute recordings you have permission to share. Confirm consent to enable **Share WAV**, then select a recipient in Android. The app prepares an 11,025 Hz mono WAV with a KOPT metadata block for consent and the selected annotations. The original filename, session title and lyrics are excluded. Share the WAV as a file to preserve the metadata.

Editing or opening a review does not send audio. The Android chooser handles delivery. Kopetunes cannot confirm receipt or retract a recipient’s copy. Temporary sharing files expire after 24 hours and are cleaned up on a subsequent launch or contribution. Review and training are separate from the app.

[Downloads](images/0.39.2/en/exports.png) · [Clip](images/0.39.2/en/clip.png) · [Correction](images/0.39.2/en/correction.png) · [Full take](images/0.39.2/en/consent.png)

## Updates

Download [Kopetunes-pruebas.apk](https://github.com/pavillavic/Kopetunes/releases/download/v0.39.2-pruebas/Kopetunes-pruebas.apk) from the release assets. Use Android 8 or later with a current Android System WebView. The installed package is `app.kopetunes.pruebas`, version `0.39.2-dev`, build 42. This preview uses a test signing key. To keep the 0.38.1 library, choose **Update** over the installed app.

Microphone permission is used for recording, live chords and tuning. File import and export use Android’s system picker. The models are bundled. Audio analysis works locally without a connection.

At startup the app checks GitHub release metadata over the internet. The check looks for a newer numbered release with the expected APK, including eligible previews. **Open GitHub** leads to the release page. Download the APK there and confirm installation in Android. **Later** dismisses the notice for that version. If you change your mind, open [Releases](https://github.com/pavillavic/Kopetunes/releases). A failed check leaves the local tools available.

## Testing

| Scope | Evidence for this preview |
| --- | --- |
| Galaxy S21+ · Android 15 | Update from 0.38.1 retained a 4:51 mix, its four levels and its position. A new 28-second stereo sample was separated and reopened across languages with mute, solo, level and position intact. The solo mix matched the individual bass WAV byte for byte. |
| Galaxy audio and interface | Both languages, microphone capture and release, live input, tuner input, a chord correction, voice settings, transcription of a short spoken sample, PDF and WAV exports. The final icon build was installed and the library rechecked. |
| Local tests | 130 automated checks passed. Separate runs of the packaged interface exercised five detector exports, live JSON and voice WAV in both languages with simulated Android file handling. Update selection and prompts used simulated releases. |
| Still to measure | Live accuracy and sustained latency with a real guitar, a full five-minute separation on the phone and an end-to-end update from this build to a newer public APK. |

[Back to Kopetunes](README.md#english) · [Gallery](GALLERY.md) · [Release notes](https://github.com/pavillavic/Kopetunes/releases/tag/v0.39.2-pruebas) · [Third-party notices](https://github.com/pavillavic/Kopetunes/releases/download/v0.39.2-pruebas/THIRD-PARTY-NOTICES.txt)
