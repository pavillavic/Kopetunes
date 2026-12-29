# Kopetunes

**Android 8+ · Preview 0.39.5 · English and Spanish / Inglés y español**

[**Download the 0.39.5 APK / Descargar la APK 0.39.5**](https://github.com/pavillavic/Kopetunes/releases/download/v0.39.5-pruebas/Kopetunes-pruebas.apk) · [Release / Versión](https://github.com/pavillavic/Kopetunes/releases/tag/v0.39.5-pruebas)

[English](#english) · [Español](#español)



## English

### Changelog · 0.39.2 → 0.39.5

- **Voice recorder.** The effects rack is visible in the recorder. The eight-band parametric EQ lets you tune frequency, gain and Q with rotary controls. The other effects use compact knobs to leave more room for the waveform.
- **Stem separation.** Choose Demucs ONNX for six outputs (vocals, drums, bass, guitar, piano and other instruments) or Open-Unmix for lighter processing. Once a track is separated, its filename and file-change control share a compact header above the mixer.
- **Settings and appearance.** The gear opens audio input and output selection, quality, language and theme. Black is the default on a fresh installation. The animated startup screen introduces the new Kopetunes wordmark.

### New screenshots

<p><img src="images/0.39.5/en/home.png" width="230" alt="Kopetunes home in English"> <img src="images/0.39.5/en/settings.png" width="230" alt="Audio and appearance settings in English"> <img src="images/0.39.5/en/recorder.png" width="230" alt="Voice recorder effects in English"></p>

Kopetunes is an Android music workstation for harmonic analysis, lyric transcription, voice recording, and stem mixing. The APK includes the audio models and processes audio on the device.

[**Complete feature guide**](GUIDE.md) · [**28 screenshots**](GALLERY.md)

<a href="https://raw.githubusercontent.com/pavillavic/Kopetunes/5253b77b10a48bf4667842609c77f0f85cc546d8/images/0.39.2/en/home.png"><img src="https://raw.githubusercontent.com/pavillavic/Kopetunes/5253b77b10a48bf4667842609c77f0f85cc546d8/images/0.39.2/en/home.png" width="290" alt="The chord detector and demo waveform on a Galaxy S21+"></a>

*Home captured on a Galaxy S21+ running Android 15. The other views show the APK interface in a mobile test environment with sample sessions and inputs.*

| **Waveform and playback**<br><a href="https://raw.githubusercontent.com/pavillavic/Kopetunes/5253b77b10a48bf4667842609c77f0f85cc546d8/images/0.39.2/en/timeline.png"><img src="https://raw.githubusercontent.com/pavillavic/Kopetunes/5253b77b10a48bf4667842609c77f0f85cc546d8/images/0.39.2/en/timeline.png" width="240" alt="Demo with playback, loop, speed, volume and zoom controls"></a> | **Stem separation**<br><a href="https://raw.githubusercontent.com/pavillavic/Kopetunes/5253b77b10a48bf4667842609c77f0f85cc546d8/images/0.39.2/en/stems.png"><img src="https://raw.githubusercontent.com/pavillavic/Kopetunes/5253b77b10a48bf4667842609c77f0f85cc546d8/images/0.39.2/en/stems.png" width="240" alt="Four stereo waveforms from the same rehearsal file"></a> |
| :---: | :---: |
| **Live chords**<br><a href="https://raw.githubusercontent.com/pavillavic/Kopetunes/5253b77b10a48bf4667842609c77f0f85cc546d8/images/0.39.2/en/live.png"><img src="https://raw.githubusercontent.com/pavillavic/Kopetunes/5253b77b10a48bf4667842609c77f0f85cc546d8/images/0.39.2/en/live.png" width="240" alt="Current chord, bass, notes, capo and recent events with test input"></a> | **Voice recorder**<br><a href="https://raw.githubusercontent.com/pavillavic/Kopetunes/5253b77b10a48bf4667842609c77f0f85cc546d8/images/0.39.2/en/voice.png"><img src="https://raw.githubusercontent.com/pavillavic/Kopetunes/5253b77b10a48bf4667842609c77f0f85cc546d8/images/0.39.2/en/voice.png" width="240" alt="Voice waveform and original versus processed playback"></a> |

### Quick start

1. Open the APK. If Kopetunes is already installed, choose **Update** to keep your library.
2. Tap **Analyze demo**, import audio, or record a take.
3. Open the folder to resume your chord charts, voice takes, and mixes.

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

### Historial de cambios · 0.39.2 → 0.39.5

- **Grabadora.** Los efectos quedan a la vista. El ecualizador paramétrico tiene ocho bandas y perillas para ajustar la frecuencia, la ganancia y el factor Q. Los demás efectos también usan perillas para dejarle más espacio a la forma de onda.
- **Separación de pistas.** Puedes elegir Demucs ONNX para obtener seis pistas (voz, batería, bajo, guitarra, piano y otros instrumentos) u Open-Unmix si prefieres un motor más ligero. Al terminar la separación, el nombre de la canción y el botón para cambiar de archivo ocupan una sola franja sobre el mezclador.
- **Configuración y apariencia.** Desde el engrane puedes elegir la entrada y salida de audio, la calidad, el idioma y el tema. Una instalación nueva arranca con el tema negro y muestra el nuevo logotipo animado de Kopetunes.

### Capturas nuevas

<p><img src="images/0.39.5/en/home.png" width="230" alt="Kopetunes home in English"> <img src="images/0.39.5/en/settings.png" width="230" alt="Audio and appearance settings in English"> <img src="images/0.39.5/en/recorder.png" width="230" alt="Voice recorder effects in English"></p>

Kopetunes es una herramienta musical para Android que integra análisis armónico, transcripción de letras, grabación de voz y mezcla por pistas. Los modelos de audio vienen incluidos en la APK y el procesamiento se realiza en el dispositivo.

[**Guía completa de funciones**](GUIA.md) · [**28 capturas**](GALERIA.md)

<a href="https://raw.githubusercontent.com/pavillavic/Kopetunes/5253b77b10a48bf4667842609c77f0f85cc546d8/images/0.39.2/es/home.png"><img src="https://raw.githubusercontent.com/pavillavic/Kopetunes/5253b77b10a48bf4667842609c77f0f85cc546d8/images/0.39.2/es/home.png" width="290" alt="Detector armónico y pista de ejemplo en un Galaxy S21+"></a>

*Inicio capturado en el Galaxy S21+ con Android 15. Las demás vistas se capturaron con la interfaz de la APK en un entorno de prueba móvil, con sesiones y señales de ejemplo.*

| **Reproducción**<br><a href="https://raw.githubusercontent.com/pavillavic/Kopetunes/5253b77b10a48bf4667842609c77f0f85cc546d8/images/0.39.2/es/timeline.png"><img src="https://raw.githubusercontent.com/pavillavic/Kopetunes/5253b77b10a48bf4667842609c77f0f85cc546d8/images/0.39.2/es/timeline.png" width="240" alt="Ejemplo con controles de reproducción, repetición, velocidad, volumen y zoom"></a> | **Separación de pistas**<br><a href="https://raw.githubusercontent.com/pavillavic/Kopetunes/5253b77b10a48bf4667842609c77f0f85cc546d8/images/0.39.2/es/stems.png"><img src="https://raw.githubusercontent.com/pavillavic/Kopetunes/5253b77b10a48bf4667842609c77f0f85cc546d8/images/0.39.2/es/stems.png" width="240" alt="Cuatro pistas estéreo obtenidas del mismo archivo de ensayo"></a> |
| :---: | :---: |
| **Escucha en vivo**<br><a href="https://raw.githubusercontent.com/pavillavic/Kopetunes/5253b77b10a48bf4667842609c77f0f85cc546d8/images/0.39.2/es/live.png"><img src="https://raw.githubusercontent.com/pavillavic/Kopetunes/5253b77b10a48bf4667842609c77f0f85cc546d8/images/0.39.2/es/live.png" width="240" alt="Acorde actual, bajo, notas, capo e historial con una señal de prueba"></a> | **Grabadora de voz**<br><a href="https://raw.githubusercontent.com/pavillavic/Kopetunes/5253b77b10a48bf4667842609c77f0f85cc546d8/images/0.39.2/es/voice.png"><img src="https://raw.githubusercontent.com/pavillavic/Kopetunes/5253b77b10a48bf4667842609c77f0f85cc546d8/images/0.39.2/es/voice.png" width="240" alt="Forma de onda y selector entre voz original y procesada"></a> |

### Inicio rápido

1. Descarga y abre la APK. Si ya tienes Kopetunes, elige **Actualizar** para conservar la biblioteca.
2. Pulsa **Analizar ejemplo**, importa audio o graba una toma.
3. Abre la carpeta para recuperar tus análisis, tomas y mezclas.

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

Designed and developed by Pablo Villavicencio

[Third-party notices / Avisos de terceros](https://github.com/pavillavic/Kopetunes/releases/download/v0.39.2-pruebas/THIRD-PARTY-NOTICES.txt)
