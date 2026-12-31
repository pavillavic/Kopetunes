<p align="center"><strong>English</strong> · <a href="MANUAL.es.md">Español</a></p>

[Kopetunes](README.md) · [Screenshots](GALLERY.md) · [Changelog](CHANGELOG.md) · [Release notes](https://github.com/pavillavic/Kopetunes/releases/tag/v0.40.4)

# Kopetunes 0.40.4 user manual

[Settings and startup](#settings-and-startup) · [Start](#start) · [Multitrack](#multitrack) · [Track effects](#track-effects) · [Custom time signatures](#custom-time-signatures) · [Chords](#chords) · [Fingering](#fingering) · [Live chords](#live-chords) · [Lyrics](#lyrics) · [Rhythm](#rhythm) · [Practice](#practice) · [Voice](#voice) · [Stems](#stems) · [Library](#library) · [Export](#export) · [Contributions](#contributions) · [Updates](#updates) · [Troubleshooting](#troubleshooting)

## Settings and startup

Kopetunes opens in **Record → Voice**. Tap or slide between **Record**, **Detect** and **Split**. Within Record, choose **Voice** for a single take or **Multitrack** to layer takes. The folder opens the library. The gear opens **Settings**.

On first launch, follow the **Visual guide**. Use **Next**, **Previous** and **More details** or jump to a chapter from **Index**. **Skip** closes the tour early. **Done** finishes it. Reopen it from **Settings → Help → Visual guide**.

- **Appearance.** Tap the gear to choose Black, Dark (deep blue) or Light. Follow the phone’s language or choose English or Spanish. Choose chord notation and the song language separately. Turn on **Solid panel** for an opaque Settings background.
- **App icon.** Under **Appearance → App icon**, tap a choice to apply it. **Automatic** follows the phone’s light or dark mode even if you choose a different theme in Kopetunes. **Light** keeps Ópalo and **Dark** keeps Ónix. Dismiss the selector without choosing to keep your current icon. The home screen may take a moment to update.
- **Audio.** Detect and Voice use the phone microphone by default, including with headphones connected. Select a different available input or let Android choose for your next recording. If the selected external input disconnects, the phone microphone serves as a fallback. A brief notice shows when an audio device connects or disconnects. Tap **Detect audio devices** to refresh the list of inputs and outputs available on your phone.

[Detect](images/0.40.4/en/home.png) · [Settings](images/0.40.4/en/settings.png)

## Start

| Tool | Duration | File size | Source |
| --- | --- | --- | --- |
| Detect | Up to 15 min | 160 MB | Microphone, demo, audio file or saved mix |
| Multitrack | Shared project memory | 160 MB per file | Microphone, audio input or file |
| Voice | Up to 5 min | 120 MB | Microphone, audio file or current detector take |
| Split | Depends on available storage | 160 MB | One mono or stereo file at a time |

The file picker accepts WAV, MP3, M4A, FLAC and OGG. The recorder also lists AAC. Decoding depends on the device and Android System WebView. If a file fails to open, try PCM WAV or MP3. Check the duration as well as the file size for Detect and Voice. Longer songs can be separated and mixed beyond five minutes.

## Multitrack

### Record guitar first, then vocals

1. Connect wired headphones. Open **Record → Multitrack**. Tap the input control to choose **Audio input**. Leave the phone microphone selected if you want to sing into the phone.
2. Select an empty track. **R** arms a track for recording. Leave only that track armed. Tap the red button, allow microphone access and play your guitar. Tap again to stop. The session saves automatically.
3. Tap **+** to add a new track. Check that **R** is active on the empty track only. Leave the guitar audible. Turn off **M** on the guitar and clear any **S** selections.
4. Tap **Return to start** and record your vocal. Kopetunes plays the earlier take as you record. Leave **Monitor** set to **Off** to hear the guitar without feeding the live microphone into your headphones.
5. Stop, return to the start and press play. Adjust **Volume** and **Pan** for each track. Use **Export mix** to save the result.

### Input and monitor

**Monitor** feeds the live input to a wired, line or USB output. Start at low volume. **Dry** plays the unprocessed input. **With effects** lets you hear the filter and compression while the recorded take stays dry. Use **Off** if you hear an echo or use direct monitoring on an interface. If a new take lands late, try a negative **Take offset (ms)** before making another recording. The range is −500 to +500 ms.

For simultaneous recording, select a multichannel input and assign a different **Input channel** to each armed, empty track. The available channels depend on what Android exposes at 48 kHz, up to eight. If a channel is unavailable, check the connection and assignments or record one take at a time.

### Edit a project

- **Horizontal · Rows** moves time from left to right. **Vertical · Columns** moves time down the screen. Switch while playing to keep the same position. Tap the timeline to seek.
- Open a track’s settings to rename it, change **Volume** (0–125%) and **Pan**, or use **Filter & compression** before applying track effects. **M** mutes a track. **S** isolates the selected tracks.
- Use **Position (s)** to move a take. Set **Trim start** and **Trim end** to shorten it. **Duplicate** makes a copy. Place the playhead inside a take and choose **Split here** to put its second part on a new track. Use **Delete track** to remove a track.
- **Undo** and **Redo** cover up to 20 edits in the open project. Reopening a project clears this history. Keep Kopetunes in the foreground while recording. Leaving the app stops capture.
- Open **Project** (⋯) to name your work, choose **New project** or **Import audio**. Open the folder to resume a saved project. Wait for saving to finish before leaving.
- **Export mix** uses the audible tracks. **Export track** renders the selected track with its position and settings, even if muted or excluded by a solo. Both save 48 kHz, 16-bit stereo WAV files. The renderer lowers excessive peaks to avoid clipping.

**Project limits.** Each mono or stereo import can be up to 160 MB. Tracks and undo history share a budget of 33,554,432 channel samples, about 11 minutes 39 seconds for a single mono stream at 48 kHz. Originals, processed copies, stereo takes and undo history all count toward that limit. The rendered timeline can span up to 700 seconds.

### Zoom and track controls

- Spread two fingers on the waveform to zoom in. Pinch to zoom out. Move both fingers together to pan. Tap the zoom factor beside the clock to see the full session again. On a keyboard, focus the timeline and press **+**, **−** or **0**.
- Select the track by name. Tap **−** beside **+** to remove it. An empty track disappears immediately. If it contains audio, check the name and choose **Delete track** or **Cancel**. Removing the last track leaves one empty track. **Undo** brings back the previous state while the session is open.
- If recording does not start, tap **+** or choose an empty track, turn on **R** and press the red button again. Tracks with audio are protected from recording over them.

## Track effects

1. **Start in Voice or Multitrack.** After recording with the microphone in **Voice**, switch to **Multitrack**. The latest new take appears once at the start of the open session, using the initial empty track or a new track. If **Processed** is selected and ready, the original comes along too. Files opened in Voice and saved takes reopened from the library do not transfer automatically. Use **Project → Import audio** for a file.
2. Stop playback and turn **Monitor** off. Select a track with audio and tap **EQ & effects**. Check the name and color in the header. These controls apply to the recorded audio. The live monitor has its own settings.
3. Choose a **Profile** and **Duration**. **Sync** keeps the timing of the other parts. **Reel** shortens pauses on this track only, so later phrases may shift. In **Parametric EQ**, tap **Unlock** to change the [preset or individual bands](#choose-and-lock-an-eq-curve). The EQ and **Voice processing** switches operate independently.
4. Adjust **Noise**, **Breaths**, **De-esser**, **Compression** and **Hum**. Set **Reduce clicks** and **Reduce mic handling noise and plosives** as needed. To sample noise, place the playhead in half a second of room tone before opening the panel, then tap **Use this pause**. **Reset profile** restores the profile settings.
5. Tap **Apply changes** and wait for the panel to close, or tap **Cancel** to keep the previous settings. Each edit starts from the original recording. The full effect chain replaces the quick **Filter & compression** setting.
6. Tap the track name beside its volume slider. Switch between **Original** and **Processed**, then press play. Both WAV export options use the selected version. If you run out of memory, export the mix and start another project. Find **Shape each track** under **Settings → Help → Visual guide → Index**.

[Channel EQ](images/0.40.4/en/eq.png) · [Processing](images/0.40.4/en/fx.png) · [Compare versions](images/0.40.4/en/compare.png) · [Zoom](images/0.40.4/en/zoom.png)

## Custom time signatures

Open **BPM → Time signature** in Multitrack. The rhythm view and practice metronome also let you edit the meter.

1. Set the tempo from 40 to 220 BPM in steps of 0.1. Choose 1–64 units per bar and a denominator of 1, 2, 4, 8, 16, 32 or 64. Use **Tempo unit** to set the note that represents one beat, including dotted values.
2. For a seven-eighths pattern, choose **7/8** and group it as **2+2+3**. The groups must add up to the numerator. Choose one to four clicks per beat, including triplets.
3. Set strong, medium, normal or muted accents, or reset the pattern. Use **Listen** to check it and **Apply** to keep it. **Cancel** discards your edits.
4. In Multitrack, enable **Metronome** and **Count in · 1 bar** for a full bar before recording. One meter applies to the project.

## Chords

Open **Detect**. When you play an analysis, the playback controls move up and the chart follows the current chord. Pause to inspect a passage.

**Try the workflow.** Tap **Analyze demo** to turn the 18-second example into an editable chart. Tap a chord card to jump to its start. Use the pencil beside the session title to name the analysis. Adjust the chart, wait for the green indicator on the folder, then reopen it from the library.

**Bring in your own audio.** Tap the red record button, allow microphone access and choose **Stop and analyze** when finished. **Cancel** discards the take in progress. **Import audio** opens Android’s picker. To replace the current analysis, use the plus button for a new take or import another file. Review any unsaved-change warning before continuing.

### Choose an analysis

| Mode | When to use it |
| --- | --- |
| **Quick · mix** | Analyze the original audio directly. Microphone takes use this mode. |
| **Enhanced · reduce vocals** | If a lead vocal masks the harmony, Open-Unmix reduces it on a working copy. The original stays available for playback and export. |
| **Advanced · stems** | Open **My mixes** for an existing separation or **Separate audio** to make one. Use the separated tracks together to analyze the song. |

To analyze four or six saved stems directly, see [Chords from a mix](#chords-from-a-mix). **Notation** switches between letters and fixed-do syllables without transposing playback.

### Navigate the waveform

| Control | What changes |
| --- | --- |
| Track header | Play or pause with the small button. Collapse the panel to give the chart more room. |
| Waveform and time ruler | Seek through the take. The highlighted region follows the selected chord. Zoom from 1× to 16×, then fit the full take back into view. |
| Start, play, pause and stop | Return to the beginning, pause in place or stop and reset playback. Stop also clears the selection loop. |
| Loop | Repeat the selected chord segment. For a whole measure, use the separate loop in **Rhythm**. |
| Playback speed | Choose 0.6×, 0.8×, 1× or 1.25×. Slower playback helps locate a boundary without changing the chart timestamps. |
| Speaker and volume | Mute or adjust the player. Use the stem mixer when you want those level changes in an exported mix. |

### Correct a chord and its timing

1. **Basic** simplifies the chart for playing along. **Detailed** shows the fuller detected or edited symbols. An amber dot marks a segment to review. Green marks a correction.
2. Select a card and open the pencil. Check the segment number, start, end and original reading. Use the speaker to audition that segment once. Try a suggested alternative or enter a symbol, including accidentals and slash bass notes, then choose **Apply**. **Restore** returns to the detected symbol.
3. Expand **Adjust changes**. Move the start in 0.1-second steps. A shared boundary moves the previous chord’s end too. An existing gap stays separate.
4. For a missed change, pause inside a segment at least 0.1 seconds from both edges. Choose **Split here** and enter the second symbol. **Join previous** keeps the preceding symbol and start time. It is unavailable for the first chord and will not bridge a gap longer than 0.3 seconds.
5. When available, **Group arpeggios** combines likely false changes caused by notes ringing out. Audition the marked results. **Undo adjustment** restores the last structural edit while that undo is available.

Finish or cancel lyric editing and transcription before changing boundaries. If the sheet has manually placed chord markers, undo that sheet edit first. This keeps the text attached to the intended segments.

## Fingering

Select an instrument at the top of the detector. **Show fingering** adds a miniature diagram to each card. The diagram button opens the full guide for that chord. You can change instruments without importing the song again.

- **Guitar.** Standard tuning, string names, fret positions, sounding notes and fingers 1–4. An open circle means play the open string. A cross means skip it. The panel identifies a barre or omitted fifth when relevant. **Another fingering** cycles through available positions.
- **Inversions.** **Invert** changes the suggested bass. Inspect the new shape and bass note before applying the inversion to this segment. Closing the diagram leaves the chart unchanged. A slash symbol specifies the bass explicitly.
- **Piano.** Highlighted keys show the chord, with suggested finger numbers from thumb to little finger. The guide distinguishes left- and right-hand notes when a voicing needs both hands.
- **Ukulele.** The four strings use high-G tuning, G–C–E–A. The diagram shows open strings, frets, notes, fingers and a barre when needed.

Some symbols have no playable diagram in the guide. Check the detailed symbol and its bass note in the editor.

## Live chords

Choose **Live chords** for a standard-tuned guitar and allow microphone use. The panel shows input level, elapsed time, the current chord, bass note, detected pitches and a stability or review indicator.

- Set **Capo** from fret 0 to 12 before a listening pass. The symbol describes the sounding harmony. The suggested fingering accounts for the capo.
- Open a history entry to inspect start, end, duration, notes in hertz, possible strum or arpeggio direction and a suggested position from the sixth string to the first when enough notes are available.
- Select an alternative or type a correction. The event retains the original reading alongside the edit. **Show earlier chords** expands the displayed history.
- Stop listening before clearing the history. **Export JSON** saves event data, tuning, elapsed time and corrections. The history holds up to 4,096 events during the current session. Export it before closing the app.

Live listening discards the microphone audio. For a replayable recording, use the red record button. Starting playback or the metronome ends live listening. Sending the app to the background releases the microphone.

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

## Rhythm

The **Rhythm** tab estimates tempo and accents. The grid separates highs, mids and lows. Brighter cells indicate stronger accents. Each column represents a subdivision. Tap it to play from that time.

1. Check the estimated tempo against the recording. Enter a value from 40 to 220 BPM in 0.1 BPM steps, or use **½** and **2×** to correct a half-time or double-time interpretation.
2. Choose the time signature. Pause on a downbeat and select **Mark beat 1** to align the grid.
3. Step through bars, check their time ranges and loop one bar at a time. **Set metronome** transfers the tempo and meter.

## Practice

**Metronome.** Tap **BPM** to set the tempo and time signature. Start the pulse and turn **Click** off for a visual count. Use headphones to keep the click out of a microphone recording.

**Tuner.** The polyphonic tuner uses A = 440 Hz and standard guitar tuning, E2–A2–D3–G3–B3–E4. Pluck a string or strum the open strings. Check the input meter and each string’s direction and deviation in cents. Green means within ±5 cents. Try high sensitivity for a weak signal or low sensitivity when other sounds trigger readings.

## Voice

Open **Record → Voice**. Choose **Record voice**, **Import audio** or **Use current take** to bring in audio already open in the chord detector. Leave a short pause before speaking if you plan to sample the background. The input meter shows the signal in dB and warns about high peaks. Stop to process the take or cancel to discard it.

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
| Eight-band parametric EQ | Select a band and adjust frequency, gain and Q with the rotary controls. The response graph shows the combined curve. |
| Hum | Automatic detection, off, 50 Hz or 60 Hz. The fixed settings also target the second and third harmonics. |
| Clicks and handling | Separate switches reduce short clicks and low-frequency bumps from mic handling or plosives. |

### Choose and lock an EQ curve

The EQ starts locked. A bubble points to **Unlock** when you try to move a locked control. Turning off the EQ dims the colored dots. The dimmed knobs indicate that you can scroll safely. Tap **Unlock** before making changes.

1. Start with **Studio** or **Flat**. For speech, choose **Podcast**, **Voice-over** or **Interview**. For tone, try **Warm voice**, **Clear voice**, **Softer S sounds** or **Less bass**. **Phone mic** and **Outdoors** address recording conditions. For music, choose **Singing**, **Acoustic guitar** or **Piano**.
2. Drag a colored point or use the knobs and numeric fields. Frequency spans 20 Hz to 20 kHz. Gain runs from −12 to +12 dB on bands with gain. Q ranges from 0.2 to 10. A higher Q narrows the affected range.
3. Tap **Lock** so you can scroll across the graph without moving a band. Kopetunes remembers the lock. Tap **Unlock** to edit again, change presets or reset the EQ. **Reset** returns the EQ to **Studio**. Choose **Flat** for a neutral curve.
4. Tap **Apply changes** and switch between **Original** and **Processed** to hear the result.

[Recorder and EQ](images/0.40.4/en/recorder.png)

## Stems

Open **Split** and expand the engine row. If you see a resource warning, the combination may take longer on a less powerful phone. Try a lighter engine or a shorter file first.

Open **Split**. Tap the engine row to reveal the settings before importing a file. Tap it again to fold the controls away.

| Engine | Output | Processing |
| --- | --- | --- |
| Demucs mobile | Vocals, drums, bass, guitar, piano and other | 3.9-second windows |
| Demucs full | The same six parts | 7.8-second windows, with more memory required |
| Open-Unmix | Vocals, drums, bass and other | Four tracks to process and store |

**CPU.** Eco, Normal and Turbo request two, three and five threads respectively. Normal is the default. Actual CPU use depends on the phone and its temperature. For Demucs full, **Automatic** starts with ONNX and uses timing information for the options you have run. Depending on the device, you can also select ONNX or C++ on the CPU, or Vulkan for CPU and GPU processing. Vulkan can fall back to the CPU.

**Quality options.** With Demucs full, center the last window, shift the starting point by up to half a second, normalize the signal or overlap adjacent windows by 25%. Overlap blends transitions and requires additional processing.

Import the song. Android reads the audio and writes the separated tracks progressively. Check [storage requirements](#library) before starting a long song. Wait for **Saved to library** before closing the session.

[Engine and CPU settings](images/0.40.4/en/stems.png) · [Six-stem mixer](images/0.40.4/en/mixer.png)

Each track has a waveform and a matching level slider. Vocals are blue, drums violet, bass mint, guitar pink, piano cyan and other instruments orange. “Other” can include several instruments.

**How to use the mixer**

1. All waveforms share a time ruler and playhead. Seek once to move the entire mix. Adjust each track from 0 to 100%.
2. Tap the speaker to mute or the headphones to solo. Multiple solo buttons can be active. Soloing a muted track clears its mute and vice versa. With any solo active, only the soloed tracks are heard.
3. For an instrumental practice track, mute the vocals, adjust the rhythm section and choose **Save WAV mix**. For just the unmodified bass stem, use the download arrow on the bass row. Under **Settings → Mix and stem export**, choose 16-bit or 24-bit PCM for both WAV exports at 44.1 kHz.
4. **Reset** in the mixer pauses playback, returns to the start, restores all levels to 100% and clears mute and solo. Closing the song with × leaves the saved session in the library.

Individual exports use the signal before the mixer. If the peak level would clip, the app applies common attenuation across individual stem exports to preserve their relative levels. It calculates attenuation for the mixed export separately. The mixer reports any reduction in dB.

### Chords from a mix

Open a saved mix and tap **Detect chords from stems**. This uses the separated audio regardless of mute, solo or slider positions. Keep the levels you use for practice. The detector considers the accompaniment and original mix, uses bass and vocal information to compare chord readings, and uses drums for pulse and accents. It can show an estimated key when the evidence is clear.

The chart is a separate session. The original mix stays in the library. The 15-minute limit for chord analysis still applies.

## Library

Reopen a saved multitrack project from the folder to continue working on its tracks and mix.

Tap the folder next to Settings. Choose a session by name, type, duration and date. The library inside **Split** narrows the list to saved mixes and shows their storage use. Kopetunes opens in Record. Reopen saved work from the folder.

| Session | What comes back |
| --- | --- |
| Chords | Audio, waveform, original and corrected chords, boundaries, notation, detail level, playhead, lyrics, draft text and transcription language. The demo becomes a saved session when edited. |
| Voice | Source audio, processing profile, custom parameters, reference pause, duration mode, comparison selection and playhead. The app processes the source again with the saved settings. |
| Stems | Four or six stems plus levels, mutes, solos and position. The mixer reopens paused without repeating separation. Each new separation creates a separate entry. |

**Before closing.** Look for the green folder indicator after editing a take or chart. The mixer has its own save status. It records position on seek, pause and about every three seconds during playback. Pause at the exact point where you want to resume.

**Storage.** At 44.1 kHz, ten minutes of stereo stems take about 847 MB for four tracks or 1.27 GB for six. Allow roughly 1.19 GB or 1.62 GB respectively to start processing that length, plus room for WAV exports. If saving fails, free space and tap **Retry** while the song is open. Export the tracks before closing if you still cannot save.

**Remove a session.** The trash button asks for confirmation. Deleting a mix removes its saved stems and settings. Export files you need before deleting a session, uninstalling the app or clearing its data. The library is stored in the app on this device. There is no cloud restore.

## Export

Open **Downloads** below the analysis. Android asks for a destination. Canceling the picker leaves the session available.

| File | Contents and use |
| --- | --- |
| PDF | Printable chart with session name, duration, chord times, selected notation and detail level, plus lyrics when present. |
| WAV | Audio from the detector session. Voice and stem tools provide their own exports with the settings described above. |
| TXT | Plain-text chord sheet, with lyrics when available. |
| CSV | A row per segment with start and end in seconds, detected and edited symbols, basic form, review status and alternatives. |
| JSON | Structured session analysis with timing and edits. Live listening has a separate event JSON. Neither file contains the stem waveforms. |

Use the library to resume editing. A JSON download is not a complete audio backup. Finish or cancel lyric edits before exporting PDF or session JSON.

## Contributions

**Help us improve** is optional. After analyzing at least three seconds of authorized audio, choose what to review.

- **Review clip** plays a mono excerpt up to 30 seconds long. Takes of 10 seconds or less use the entire available audio. This option excludes chord annotations.
- **Review correction** appears for an eligible edited chord. Review the detected and corrected symbols, the excerpt, the timing and the optional instrument.
- **Review full take** includes mono audio, the detected chart, segment timing and your edits. Review changes before deciding whether to share.

Only contribute recordings you have permission to share. Confirm consent to enable **Share WAV**, then select a recipient in Android. The app prepares an 11,025 Hz mono WAV with a KOPT metadata block for consent and the selected annotations. The original filename, session title and lyrics are excluded. Share the WAV as a file to preserve the metadata.

Editing or opening a review does not send audio. The Android chooser handles delivery. Kopetunes cannot confirm receipt or retract a recipient’s copy. Temporary sharing files expire after 24 hours and are cleaned up on a subsequent launch or contribution. Review and training are separate from the app.

## Updates

**Updating from an earlier version?** Download [Kopetunes-0.40.4.apk](https://github.com/pavillavic/Kopetunes/releases/download/v0.40.4/Kopetunes-0.40.4.apk) manually this time. Earlier versions look for the previous filename and may report that you are up to date. Open the file and choose **Update** to keep your library. After this update, Kopetunes recognizes the new filename format.

Kopetunes runs on ARM64 Android devices with Android 8 or later. Keep Android System WebView current. Kopetunes checks GitHub for release information at startup.

Choose **Open GitHub** to see the release or **Later** to receive the reminder again at the next launch. Tap **Settings → Check for updates** for a manual check. Only this check and opening external links require a connection. The info button in **Detect** opens **About Kopetunes**. Read **App license** and **Third-party notices** offline.

## Troubleshooting

- **Recording will not start.** Check microphone permission and the selected input. If you disconnected a headset, select the phone microphone. In Multitrack, arm an empty track and check the input channel.
- **The guitar is silent during the vocal take.** Make sure the guitar track is audible, clear solo selections and return to the start before recording.
- **Chords appear without lyrics.** Use a recording with vocals and run lyric detection in **Lyrics & chords**. Instrumental audio has no words to transcribe.
- **The update is missing.** Connect to the internet and try the manual check. If needed, download the APK from the release page. If Android rejects the update, keep your installation and export your work before considering any change to app data.
