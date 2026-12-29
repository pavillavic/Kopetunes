# Kopetunes · Guía de funciones para Android

[English](GUIDE.md) · [Galería](GALERIA.md) · [Descargar APK](https://github.com/pavillavic/Kopetunes/releases/download/v0.39.5-pruebas/Kopetunes-pruebas.apk)

## Configuración y arranque

Al abrir Kopetunes aparece el logotipo animado. Una instalación nueva usa el tema Negro. Desde el engrane puedes elegir Negro, Oscuro o Claro, seguir el idioma del sistema o elegir inglés o español, y configurar la calidad y la entrada y salida de audio. Las rutas disponibles dependen del dispositivo Android y de los accesorios conectados.

[Home / Inicio](images/0.39.5/en/home.png) · [Settings / Configuración](images/0.39.5/en/settings.png) · [Voice recorder / Grabadora](images/0.39.5/en/recorder.png) · [Mixer / Mezclador](images/0.39.5/en/mixer.png)

## Inicio y captura
Abre **Detector armónico** para estudiar una canción, **Grabadora de voz** para procesar una locución o **Separar pistas** para mezclar. El ícono de carpeta reúne las sesiones. Puedes cambiar entre tema claro y oscuro. La interfaz usa español si Android está en español e inglés en los demás casos. El cifrado y el idioma de la letra se eligen por separado.

| Módulo | Duración | Tamaño | Fuente |
| --- | --- | --- | --- |
| Detector armónico | 15 min | 160 MB | Micrófono, archivo o ejemplo |
| Grabadora de voz | 5 min | 120 MB | Micrófono, archivo o toma del detector |
| Separar pistas | 5 min | 160 MB | Un archivo mono o estéreo |

El selector acepta WAV, MP3, M4A, FLAC y OGG. La grabadora también ofrece AAC. La compatibilidad depende de la decodificación en Android. Si un archivo falla, prueba con WAV PCM o MP3.

[Inicio](images/0.39.2/en/home.png) · [Grabación](images/0.39.2/en/record.png)

## Acordes y reproducción
Pulsa **Analizar ejemplo** para abrir una toma instrumental de 12 segundos. También puedes grabar con el botón rojo y elegir **Detener y analizar**, o abrir un archivo con **Importar audio**. **Cancelar** descarta la grabación en curso. El lápiz junto al título permite renombrar la sesión.

**Reducir voz al detectar acordes** aplica Open-Unmix a una copia para analizar el acompañamiento. La reproducción y la descarga conservan la fuente. Puedes omitir esa etapa con **Usar audio original**. Si la separación falla o el acompañamiento no produce acordes, se analiza la mezcla original.

- Toca la onda o una tarjeta para ir a ese tiempo. La selección señala el tramo del acorde. El botón del encabezado reproduce o pausa, y la flecha pliega la onda.
- El transporte permite ir al inicio, pausar, detener y reiniciar, silenciar, ajustar volumen y repetir el tramo seleccionado. El zoom va de 1× a 16×. Puedes volver a encajar la toma completa.
- La velocidad se puede cambiar a 0,6×, 0,8×, 1× o 1,25×. Los tiempos de los acordes corresponden al audio original.
- **Básico** simplifica el cifrado. **Detallado** muestra los símbolos completos. El punto ámbar marca un acorde para revisar y el verde indica una corrección.
- Abre el editor para escuchar un tramo, comparar las otras lecturas, escribir un símbolo con alteraciones o bajo explícito y aplicarlo. **Restaurar** recupera la lectura original.
- En **Ajustar cambios**, mueve la entrada en pasos de 0,1 s. Si comparte límite con el acorde anterior, también cambia su salida. Para dividir, sitúa el cursor al menos a 0,1 s de los extremos. **Unir al anterior** conserva el primer acorde y requiere un hueco de 0,3 s o menos.
- **Agrupar arpegios** reúne cambios que podrían provenir de notas que siguen sonando. Escucha el resultado. **Deshacer ajuste** revierte la última edición estructural disponible. Termina la edición de letra antes de ajustar tiempos. Si la letra tiene marcas de acordes colocadas manualmente, deshaz esa edición primero.

[Reproducción](images/0.39.2/en/timeline.png) · [Editor de acordes](images/0.39.2/en/editor.png) · [Ajuste de tiempos](images/0.39.2/en/timing.png)

## Digitaciones
Alterna entre guitarra, piano y ukelele sin volver a importar. **Mostrar digitación** añade diagramas pequeños a las tarjetas. Abre el diagrama individual para ver el detalle.

- **Guitarra.** Cuerdas, trastes, notas y dedos 1–4. El círculo indica cuerda al aire y la cruz indica que se omite. **Otra digitación** recorre las posiciones disponibles. **Invertir** propone otro bajo y permite aplicarlo al tramo. El panel indica una cejilla o una quinta omitida cuando corresponde.
- **Piano.** Muestra las teclas y dedos sugeridos, con indicaciones para ambas manos cuando la posición lo requiere.
- **Ukelele.** Usa afinación con sol agudo, G–C–E–A. Indica cuerdas al aire, trastes, dedos y cejilla cuando corresponde.

[Guitarra](images/0.39.2/en/guitar.png) · [Piano](images/0.39.2/en/piano.png) · [Ukelele](images/0.39.2/en/ukulele.png)

## Escucha en vivo
Usa una guitarra en afinación estándar y concede acceso al micrófono. El panel muestra el acorde, el bajo, las notas, el tiempo y un indicador de estabilidad. Selecciona el capo de 0 a 12 antes de escuchar. El símbolo representa el acorde que suena y la postura sugerida tiene en cuenta el capo.

Cada evento permite consultar inicio, fin, duración, frecuencias, gesto estimado y posición sugerida cuando hay información suficiente. Puedes elegir una alternativa o escribir una corrección. El JSON incluye la lectura original y la corrección. El historial dura lo que dure la sesión y admite hasta 4096 eventos. El audio de escucha se descarta. Detener, iniciar la reproducción o mandar la app al fondo libera la entrada.

[Escucha en vivo](images/0.39.2/en/live.png) · [Detalle de un evento](images/0.39.2/en/live-detail.png)

## Letra y ritmo
En **Letra y acordes**, elige español, inglés, portugués, francés, italiano o alemán. **Detectar letra** usa Whisper local con tiempos por palabra. **Aislar voz** usa Open-Unmix primero. **Canto sostenido** analiza una copia acelerada sin cambiar la reproducción de la canción.

- **Pegar letra** permite pegar los versos en orden, incluidas las repeticiones. Si ya hay palabras detectadas, sincroniza el texto con sus tiempos.
- **Marcar versos** permite fijar manualmente cada entrada mientras escuchas. Puedes pausar, buscar, reducir la velocidad y deshacer la última marca. La posición de cada palabra es aproximada.
- **Editar letra** permite mover las marcas de acordes entre corchetes a la sílaba correspondiente. Aplica o cancela los cambios. **Deshacer letra** recupera la versión previa.
- **Ritmo** estima el tempo y muestra la intensidad por subdivisión en agudos, medios y graves. Puedes tocar una columna para escuchar desde ese punto, ajustar de 40 a 220 BPM en pasos de 0,1, corregir a mitad o doble tempo, cambiar el compás y marcar el primer tiempo. Navega por compases, repite uno o envía el tempo y compás al metrónomo.

[Transcripción local](images/0.39.2/en/lyrics.png) · [Editor de letra](images/0.39.2/en/edit-lyrics.png) · [Pulso y acentos](images/0.39.2/en/rhythm.png)

## Metrónomo y afinador
Ajusta el metrónomo de 40 a 220 BPM con el campo, el deslizador o los botones. Tiene compases de 2/4, 3/4, 4/4 y 6/8, pulsos visuales y clic opcional. El primer pulso va acentuado y 6/8 tiene un acento secundario. Usa audífonos si vas a grabar mientras suena el clic.

El afinador polifónico usa A = 440 Hz y las seis cuerdas E2–A2–D3–G3–B3–E4. Toca una cuerda o rasguea al aire. El panel muestra nivel, sentido del ajuste y desviación en cents. El verde indica ±5 cents. Elige sensibilidad automática, alta o baja.

[Metrónomo](images/0.39.2/en/metronome.png) · [Afinador de guitarra](images/0.39.2/en/tuner.png)

## Grabadora de voz
Graba, importa un archivo o usa la toma que ya tienes en el detector. La grabadora muestra nivel de entrada y avisa si hay picos altos. Puedes comparar **Original** y **Procesada** desde la forma de onda. La voz se procesa en mono a 48 kHz.

- **Voz de estudio**, **Locución**, **Natural** y **Limpieza intensa** ajustan ruido, respiraciones, sibilancia y compresión. Cada control va de 0 a 100 %. Puedes personalizar y restablecer el perfil.
- **Sincronía** conserva los tiempos para video. **Reel** acorta pausas detectadas de más de unos 0,7 s a alrededor de 0,4 s. El cursor tiene en cuenta estos recortes al comparar.
- Usa una pausa de medio segundo como muestra de ruido o vuelve a automático. Si la pausa contiene voz, el procesador puede volver a la estimación automática.
- El ecualizador paramétrico tiene ocho bandas. Selecciona una banda y ajusta frecuencia, ganancia y factor Q con las perillas. El gráfico muestra la curva combinada. Para el zumbido puedes elegir detección automática, apagado, 50 o 60 Hz.
- Los controles de chasquidos y roces atenúan clics, golpes de micrófono y oclusivas graves. Aplica los cambios para escuchar el resultado. **Guardar original** conserva la fuente. **Exportar WAV** genera PCM mono de 24 bits a 48 kHz.

[Grabadora de voz](images/0.39.2/en/voice.png) · [Limpieza de voz](images/0.39.2/en/filters.png) · [Ecualizador y filtros](images/0.39.2/en/eq.png)

## Separación y mezcla
Abre **Separar pistas**, elige el motor e importa una canción. Demucs ONNX separa voz, batería, bajo, guitarra, piano y otros instrumentos. Open-Unmix UMX-HQ ofrece cuatro pistas y consume menos recursos. Espera a que aparezca **Guardado en la biblioteca**. El encabezado compacto muestra el nombre y permite cambiar el archivo.

- Las pistas de voz, batería, bajo y otros comparten el cursor. Cada una tiene volumen de 0 a 100 %, silencio, solo y descarga individual. Puedes activar varios solos. Silencio y solo se excluyen dentro de cada pista.
- Para ensayar sin voz, silénciala, ajusta la base y descarga la mezcla. Para guardar el bajo original, usa la flecha de su fila. Las descargas individuales salen antes del mezclador. Ambas salidas son WAV PCM de 16 bits a 44,1 kHz.
- Cuando hace falta evitar saturación, la app usa una atenuación común en las pistas individuales y calcula otra para la mezcla. La interfaz indica esa reducción en dB.
- **Restablecer** pausa, vuelve al inicio, sube todo a 100 % y borra silencios y solos. La X cierra la canción y conserva lo guardado.

[Separación de pistas](images/0.39.2/en/stems.png) · [Mezclador con Open-Unmix](images/0.39.2/en/mix.png)

## Biblioteca
Desde el ícono de carpeta puedes recuperar un análisis con audio, onda, acordes originales y corregidos, tiempos, cifrado, letra y borrador. La toma de voz vuelve a procesarse con su perfil, filtros, pausa de referencia y modo de duración. Las mezclas recuperan las pistas guardadas, volumen, silencio, solo y cursor. Se abren en pausa sin separar de nuevo.

Espera el indicador verde antes de cerrar. El mezclador guarda el cursor al buscar, al pausar y aproximadamente cada tres segundos durante la reproducción. Pausa en el punto al que quieras volver. Cuatro pistas estéreo Float32 ocupan aproximadamente 85 MB por minuto. Reserva espacio adicional para el procesamiento y las exportaciones. Si falla el guardado, libera espacio y pulsa **Reintentar**. La papelera pide confirmación. Exporta lo que necesites antes de borrar una sesión o los datos de la app. La biblioteca es local.

[Biblioteca de sesiones](images/0.39.2/en/library.png)

## Exportación
El selector de Android permite elegir dónde guardar cada archivo. Si cancelas, puedes volver a intentarlo.

| Formato | Contenido |
| --- | --- |
| PDF | Hoja con título, duración, acordes por tiempo, cifrado, detalle y letra cuando está disponible |
| WAV | Audio del análisis, voz procesada, pista individual o mezcla según el módulo |
| TXT | Cifrado y letra en texto plano |
| CSV | Inicio, fin, lectura detectada, corrección, forma básica, estado de revisión y alternativas |
| JSON | Análisis estructurado con tiempos y correcciones, o historial independiente de escucha en vivo |

Para recuperar la edición usa la biblioteca. El JSON no incluye las ondas de audio. Aplica o cancela el borrador de letra antes de exportar PDF o JSON.

[Descargas](images/0.39.2/en/exports.png)

## Aportaciones voluntarias
Con una toma autorizada de al menos tres segundos, **Ayúdanos a mejorar** permite revisar un fragmento, una corrección o una toma completa. El fragmento dura hasta 30 segundos y excluye acordes. Las tomas de hasta 10 segundos se seleccionan enteras. Con una corrección puedes revisar el acorde original, el corregido, el tiempo y el instrumento opcional. La toma completa incluye audio, acordes y cambios.

Tras revisar y consentir, **Compartir WAV** prepara un archivo mono a 11 025 Hz con un bloque KOPT de consentimiento y anotaciones. El nombre original, el título de sesión y la letra quedan fuera. Android abre el selector de destinatario. Las copias temporales caducan tras 24 horas. La app no envía audio al corregir ni al abrir la vista previa.

[Revisión de un fragmento](images/0.39.2/en/clip.png) · [Revisión de una toma](images/0.39.2/en/consent.png) · [Revisión de una corrección](images/0.39.2/en/correction.png)

## Instalación, actualizaciones y pruebas
Requiere Android 8 o posterior y Android System WebView actualizado. Instala la APK sobre la versión anterior para mantener la biblioteca. Android identifica esta versión como 0.39.5-dev, compilación 45. Usa la firma de pruebas del proyecto. El análisis se ejecuta con los modelos incluidos.

Al iniciar, Kopetunes consulta los metadatos de versiones de GitHub. Si encuentra una nueva con la APK esperada, puedes abrir su publicación. Android pide confirmar la instalación. **Más tarde** descarta el aviso para esa versión.

En el Galaxy S21+ se probaron los gestos del ecualizador de la compilación 45. Las pruebas automatizadas en inglés y español recuperaron la sesión de voz y reprodujeron el WAV editado byte por byte. El mezclador de seis pistas se probó con señales de ejemplo, incluido el solo y la exportación WAV.
