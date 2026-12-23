# Kopetunes para Android

**Versión de prueba 0.38.1 · Android 8 o posterior · Interfaz en español**

[Download the APK / Descargar la APK](https://github.com/pavillavic/Kopetunes/releases/download/v0.38.1-pruebas/Kopetunes-pruebas.apk) · [SHA-256](https://github.com/pavillavic/Kopetunes/releases/download/v0.38.1-pruebas/SHA256SUMS.txt)

[Español](#español) · [English](#english)

## Español

¿Quieres sacar los acordes de una canción, practicar un cambio que se te atora o escuchar con claridad qué hace el bajo? En Kopetunes puedes abrir la canción desde tu teléfono y trabajar con ella ahí mismo. También puedes grabar algo que estás tocando y sacar los acordes de tu propia toma. El análisis de audio se hace en el dispositivo y los modelos vienen incluidos en la APK.

### Saca los acordes y practícalos

Abre **Detector armónico** y graba una toma o importa un WAV o MP3. Al terminar el análisis, verás los acordes en la línea de tiempo. Toca uno para escuchar desde donde entra. Si el cambio quedó adelantado o atrasado, puedes moverlo. Si falta un acorde en medio de un tramo, divide el tramo y escribe el acorde que falta.

Puedes repetir un pasaje, bajar la velocidad y consultar cómo poner los dedos en guitarra, piano o ukelele. El cifrado se puede mostrar con nombres como **Do, Re, Mi** o **C, D, E**. Si quieres recorrer el flujo sin cargar un archivo, pulsa **Analizar ejemplo**.

### Ve qué acorde estás tocando

En **Escucha en vivo**, toca en una guitarra con afinación estándar y mira qué acorde reconoce el teléfono mientras tocas. Puedes indicar en qué traste tienes el capo, revisar el bajo sugerido y corregir un acorde si la lectura no coincide con lo que tocaste. Si quieres conservar la secuencia, exporta el historial a JSON antes de salir. En este modo se descarta el audio.

### Prepara una hoja con la letra y los acordes

Puedes pedirle a Kopetunes que transcriba la letra con Whisper. Si la voz se pierde entre los instrumentos, puedes aislarla antes de transcribir. Si ya tienes la letra correcta, pégala y sincronízala con la voz detectada o marca a mano el inicio de cada verso mientras escuchas. Después puedes ajustar dónde cae cada acorde para que quede sobre la sílaba que le corresponde.

También puedes revisar el pulso y los acentos de una toma, corregir el BPM y marcar dónde empieza el primer compás. Para practicar por separado tienes un metrónomo con compás ajustable y un afinador para guitarra estándar.

### Escucha cada instrumento por separado y retoma la mezcla otro día

En **Separar pistas**, abre una canción mono o estéreo de hasta cinco minutos y 160 MB. Kopetunes crea cuatro pistas: **voz, batería, bajo y otros instrumentos**. Puedes dejar solo el bajo para aprender su parte, silenciar la voz para cantar encima o bajar la batería sin quitarla del todo.

Espera a que aparezca **Guardado en la biblioteca**. Cuando vuelvas, abre la canción desde **Biblioteca** para recuperar las cuatro pistas, la posición y los ajustes de volumen, silencio y solo. La sesión abre en pausa. La biblioteca ocupa espacio en el teléfono y se borra si borras los datos de la app.

### Graba voz y compara el resultado

En **Grabadora de voz** puedes grabar directamente o importar una toma. Escucha el original y la versión procesada mientras ajustas la reducción de ruido, las respiraciones, la sibilancia, la compresión y la ecualización. Cuando te guste cómo suena, guarda el WAV.

### Guarda lo que trabajaste

Exporta los acordes en **PDF, CSV o JSON**, la hoja de letra y acordes en **TXT**, y el audio en **WAV**. En el mezclador puedes descargar una pista individual o un WAV con la mezcla y los ajustes que aplicaste. Android te deja elegir dónde guardar el archivo.

## English

Kopetunes is an on-device music studio for working out songs, practicing parts, and recording voice. The APK includes the audio models so you can process music on the phone without a network connection. This preview's interface is in Spanish.

- **Work out a song.** Record or import audio and see detected chords on the timeline. Correct a symbol, move a chord change, split or join segments, loop a passage, and slow playback. View guitar, piano, or ukulele fingerings. Choose letter names or Spanish note names.
- **Follow chords while you play.** Live listening detects chords from a standard-tuned guitar. Set the capo position, review the suggested bass note, and correct entries. Export the history as JSON. Live listening discards the audio.
- **Build a chord sheet.** Transcribe lyrics with Whisper and optionally isolate the vocals first. Paste your own lyrics, sync them to the detected words, or mark line starts as you listen. Edit where chords fall against the lyrics.
- **Find the beat and practice.** Review the beat and accents, adjust the BPM, and mark the downbeat. Use the adjustable metronome and standard guitar tuner for practice.
- **Separate and mix stems.** Import a mono or stereo song up to five minutes and 160 MB. The four stems are vocals, drums, bass, and other instruments. Adjust volume, mute or solo a stem, and return later to the same stems, playback position, and mix through the device library.
- **Record and process voice.** Record or import a take. Compare the original and processed audio as you adjust noise reduction, breath noise, sibilance, compression, and EQ.
- **Export your work.** Save chord charts as PDF, CSV, or JSON, lyric sheets as TXT, and audio, individual stems, or the mix as WAV.

## Instalación y pruebas · Installation and testing

Descarga **Kopetunes-pruebas.apk**. Esta edición usa una firma de pruebas y requiere Android System WebView actualizado. En un Galaxy S21+ con Android 15 se comprobó que la app separa una canción, recupera sus pistas y el estado de la mezcla al volver a abrirla, y puede capturar audio del micrófono. Queda pendiente medir la precisión y el retardo de la detección en vivo con una guitarra real.

Download **Kopetunes-pruebas.apk**. This build uses a test signing key and requires an up-to-date Android System WebView. On a Galaxy S21+ with Android 15, we verified stem separation, session recovery after relaunch, and microphone capture. Live chord accuracy and latency with a real guitar still need testing.

[Third-party notices / Avisos de terceros](https://github.com/pavillavic/Kopetunes/releases/download/v0.38.1-pruebas/THIRD-PARTY-NOTICES.txt)
