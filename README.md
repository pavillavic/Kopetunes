# Kopetunes

**Android 8+ · Preview 0.39.2 · English and Spanish / Inglés y español**

[Download the APK / Descargar la APK](https://github.com/pavillavic/Kopetunes/releases/download/v0.39.2-pruebas/Kopetunes-pruebas.apk) · [SHA-256](https://github.com/pavillavic/Kopetunes/releases/download/v0.39.2-pruebas/SHA256SUMS.txt)

[English](#english) · [Español](#español)

## English

Kopetunes is an Android music workstation for harmonic analysis, lyric transcription, voice recording, and stem mixing. The APK includes the audio models and processes audio on the device.

**New in 0.39.2.** Kopetunes now follows the Android language setting. The interface opens in Spanish when Spanish is selected and in English otherwise. Each session keeps its own transcription language. This preview also introduces a new app icon, a consistent waveform layout before and after analysis, and a single library for chord charts, voice takes, and mixes.

- **Harmonic analysis.** Detect chords in recorded or imported audio. Edit chord symbols and boundaries on the waveform, split or merge segments, and group arpeggios. Loop a passage, change playback speed, and view guitar, piano, and ukulele fingerings with letter or solfège notation.
- **Live chord detection.** Use the microphone to analyze a guitar in standard tuning. Review chord candidates and bass notes, set the capo position for fingering suggestions, and edit or export events as JSON. Live listening discards the input audio.
- **Lyrics and rhythm.** Transcribe with Whisper and optional vocal isolation. Align pasted lyrics to detected words or mark line starts manually. Move chords on the lyric sheet. The rhythm analyzer estimates tempo and accents, with manual controls for BPM, time signature, and downbeat. Includes a metronome and a guitar tuner.
- **Voice recording and processing.** Record or import a take and compare the original and processed signals. Adjust noise reduction, breath attenuation, de-essing, compression, and EQ.
- **Stem separation.** Open-Unmix UMX-HQ separates vocals, drums, bass, and other instruments at 44.1 kHz. It accepts mono or stereo files up to five minutes and 160 MB. Each stem has volume, mute, and solo controls.
- **Session library.** Tap the folder icon to reopen a chord chart with its edits and lyrics, a voice take with its processing settings, or a mix with all four stems, levels, mute and solo states, and playback position. Saved mixes open paused without running separation again.
- **Export.** Save chords as PDF, CSV, or JSON, lyric sheets as TXT, and individual stems or the rendered mix as WAV. Choose the destination in Android’s file picker.

**Updating from 0.38.1.** Install the APK over the existing app to keep the local library. Android reports this build as `0.39.2-dev` (42). The app uses internet access to check GitHub for new releases. Audio and sessions stay on the device unless you choose to share them.

Both interface languages, microphone capture, stem separation, transcription, and session recovery were tested on a Galaxy S21+ running Android 15. The update preserved an existing mix. Live chord accuracy and latency with a real guitar still need field testing. This preview uses a test signing key and requires an up-to-date Android System WebView.

## Español

Kopetunes es una herramienta musical para Android que integra análisis armónico, transcripción de letras, grabación de voz y mezcla por pistas. Los modelos de audio vienen incluidos en la APK y el procesamiento se realiza en el dispositivo.

**Novedades de la versión 0.39.2.** La interfaz cambia automáticamente entre español e inglés según el idioma de Android. Si el teléfono usa otro idioma, Kopetunes se abre en inglés. Cada sesión conserva el idioma elegido para transcribir la letra. La app estrena ícono y la forma de onda conserva su tamaño al pasar al editor. La biblioteca ahora reúne los análisis, las tomas de voz y las mezclas.

- **Análisis armónico.** Detecta acordes en grabaciones o archivos importados. Sobre la forma de onda puedes corregir el cifrado, ajustar los puntos de cambio, dividir o unir tramos y agrupar arpegios. También puedes repetir un pasaje, cambiar la velocidad y consultar digitaciones para guitarra, piano y ukelele con cifrado latino o anglosajón.
- **Detección en vivo.** El micrófono capta la guitarra en afinación estándar y el detector muestra los posibles acordes y la nota del bajo. Puedes indicar la posición del capo para ajustar las digitaciones, corregir el historial y exportarlo en JSON. Al terminar la escucha, se descarta el audio.
- **Letra y ritmo.** Whisper transcribe la letra con la opción de aislar primero la voz. Puedes sincronizar una letra existente con las palabras detectadas o marcar a mano el inicio de cada verso. Puedes mover los acordes sobre la letra. El análisis rítmico estima el tempo y los acentos, con ajustes manuales de BPM, compás y primer tiempo. Incluye metrónomo y afinador de guitarra.
- **Grabación y procesamiento de voz.** Graba o importa una toma y compara la señal original con la procesada. Puedes ajustar la reducción de ruido, la atenuación de respiraciones, el control de sibilancia, la compresión y la ecualización.
- **Separación de pistas.** Open-Unmix UMX-HQ separa voz, batería, bajo y otros instrumentos a 44,1 kHz. Admite archivos mono o estéreo de hasta cinco minutos y 160 MB. Cada pista tiene controles de volumen, silencio y solo.
- **Biblioteca de sesiones.** Desde el ícono de carpeta puedes recuperar un análisis con sus correcciones y su letra, una toma de voz con sus ajustes de procesamiento o una mezcla con las cuatro pistas. La mezcla se abre en pausa, en el punto donde la dejaste, con los niveles, silencios y solos guardados. No hace falta volver a separar la canción.
- **Exportación.** Guarda acordes en PDF, CSV o JSON, hojas de letra y acordes en TXT, y pistas individuales o la mezcla en WAV. El destino se elige con el selector de archivos de Android.

**Actualización desde la versión 0.38.1.** Instala la APK sobre la versión anterior para conservar la biblioteca local. Android identifica esta compilación como `0.39.2-dev` (42). Kopetunes usa el acceso a internet para consultar si hay nuevas versiones en GitHub. El audio y las sesiones se quedan en el dispositivo, salvo lo que decidas compartir.

En un Galaxy S21+ con Android 15 se probaron ambos idiomas de la interfaz, la captura con micrófono, la separación de pistas, la transcripción y la recuperación de sesiones. La actualización conservó una mezcla existente. Queda pendiente medir la precisión y la latencia del detector en vivo con una guitarra real. La APK usa una firma de pruebas y requiere Android System WebView actualizado.

[Third-party notices / Avisos de terceros](https://github.com/pavillavic/Kopetunes/releases/download/v0.39.2-pruebas/THIRD-PARTY-NOTICES.txt)
