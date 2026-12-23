# Kopetunes

**Android 8+ · Preview 0.38.1 · Spanish interface / Interfaz en español**

[Download the APK / Descargar la APK](https://github.com/pavillavic/Kopetunes/releases/download/v0.38.1-pruebas/Kopetunes-pruebas.apk) · [SHA-256](https://github.com/pavillavic/Kopetunes/releases/download/v0.38.1-pruebas/SHA256SUMS.txt)

[English](#english) · [Español](#español)

## English

Kopetunes is an Android music workstation for harmonic analysis, lyric transcription, voice recording, and stem mixing. The APK bundles the audio models and runs inference locally.

- **Harmonic analysis.** Detect chords in recorded or imported audio. Edit chord symbols and boundaries on the waveform, split or merge segments, and group arpeggios. Loop regions, adjust playback speed, and view guitar, piano, and ukulele fingerings with letter or solfège notation.
- **Live chord detection.** Analyze standard-tuned guitar through the microphone. Review chord candidates and bass notes, set the capo position for fingering suggestions, and edit or export events as JSON. Live listening discards the input audio.
- **Lyrics and rhythm.** Transcribe with Whisper and optional vocal isolation. Align pasted lyrics to the detected words or mark line starts manually. Edit chord placement on the lyric sheet. Estimate tempo and accents, then adjust BPM, time signature, and downbeat. Includes a metronome and a standard guitar tuner.
- **Voice recording and processing.** Record or import a take and compare the original and processed signals. Adjust noise reduction, breath attenuation, de-essing, compression, and EQ.
- **Stem separation and session library.** Open-Unmix UMX-HQ separates vocals, drums, bass, and other instruments at 44.1 kHz. Input can be mono or stereo, up to five minutes and 160 MB. Each stem has volume, mute, and solo controls. The library stores the four stems, mix settings, and playback position. Restored sessions open paused.
- **Export.** Save chords as PDF, CSV, or JSON, lyric sheets as TXT, and individual stems or the rendered mix as WAV. Android supplies the destination picker.

Stem separation, session recovery after relaunch, and microphone capture were verified on a Galaxy S21+ running Android 15. Live detection accuracy and latency with a real guitar are pending. The APK uses a test signing key and requires an up-to-date Android System WebView.

## Español

Kopetunes es una herramienta musical para Android que integra análisis armónico, transcripción de letras, grabación de voz y mezcla por pistas. Los modelos de audio vienen incluidos en la APK y la inferencia se ejecuta en el dispositivo.

- **Análisis armónico.** Detecta acordes en grabaciones o archivos importados. Sobre la forma de onda puedes corregir el cifrado, ajustar los puntos de cambio, dividir o unir tramos y agrupar arpegios. También puedes repetir un pasaje, ajustar la velocidad y consultar digitaciones para guitarra, piano y ukelele con cifrado latino o anglosajón.
- **Detección en vivo.** Analiza una guitarra en afinación estándar por el micrófono. Muestra acordes candidatos y la nota del bajo. La posición del capo se usa para sugerir digitaciones. Puedes corregir los eventos del historial y exportarlos en JSON. El audio capturado durante la escucha se descarta.
- **Letra y ritmo.** Transcribe con Whisper y permite aislar la voz antes del análisis. Puedes sincronizar una letra existente con las palabras detectadas, marcar a mano el inicio de cada verso y ajustar la posición de los acordes sobre el texto. El análisis rítmico estima el tempo y los acentos, con ajuste manual de BPM, compás y primer tiempo. Incluye metrónomo y afinador de guitarra.
- **Grabación y procesamiento de voz.** Graba o importa una toma y compara la señal original con la procesada. Puedes ajustar la reducción de ruido y respiraciones, el control de sibilancia, la compresión y la ecualización.
- **Separación y biblioteca.** Open-Unmix UMX-HQ separa voz, batería, bajo y otros instrumentos a 44,1 kHz. Admite audio mono o estéreo de hasta cinco minutos y 160 MB. Cada pista tiene controles de volumen, silencio y solo. La biblioteca guarda las cuatro pistas, los ajustes de mezcla y la posición. Al recuperar una sesión, la reproducción queda en pausa.
- **Exportación.** Guarda acordes en PDF, CSV o JSON, hojas de letra y acordes en TXT, y pistas individuales o la mezcla en WAV. El destino se elige con el selector de archivos de Android.

En un Galaxy S21+ con Android 15 se verificaron la separación, la recuperación de sesiones tras volver a abrir la app y la captura del micrófono. Queda pendiente medir la precisión y el retardo de la detección en vivo con guitarra real. La APK usa una firma de pruebas y requiere Android System WebView actualizado.

[Third-party notices / Avisos de terceros](https://github.com/pavillavic/Kopetunes/releases/download/v0.38.1-pruebas/THIRD-PARTY-NOTICES.txt)
