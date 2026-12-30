# Kopetunes · Guía de funciones para Android

**0.40.0** · [Kopetunes](README.md#español) · [English](GUIDE.md) · [Galería](GALERIA.md) · [Descargar la APK](https://github.com/pavillavic/Kopetunes/releases)

[Configuración](#configuración-y-arranque) · [Inicio](#inicio-y-captura) · [Acordes](#acordes-y-reproducción) · [Digitaciones](#digitaciones) · [Escucha en vivo](#escucha-en-vivo) · [Letra y ritmo](#letra-y-ritmo) · [Metrónomo y afinador](#metrónomo-y-afinador) · [Grabadora](#grabadora-de-voz) · [Separación](#separación-y-mezcla) · [Biblioteca](#biblioteca) · [Exportación](#exportación) · [Aportaciones](#aportaciones-voluntarias) · [Actualizaciones](#instalación-y-actualizaciones)

## Configuración y arranque

Después de la animación de la K, se abre **Detectar**. Toca una opción o desliza el dedo entre **Detectar**, **Grabar** y **Separar**. Al arrastrar la lente de cristal, sus bordes curvan las letras y los íconos a su paso. Usa el mismo gesto para cambiar entre **Acordes**, **Letra y acordes** y **Ritmo** dentro de un análisis. La carpeta junto al engrane abre tu biblioteca.

- **Apariencia.** Toca el engrane para elegir el tema negro, oscuro (azul profundo) o claro. Puedes seguir el idioma del teléfono o elegir español o inglés. El cifrado y el idioma de la letra se eligen por separado. Activa **Panel sólido** si prefieres un fondo opaco en Configuración.
- **Ícono de la aplicación.** En **Apariencia → Ícono de la aplicación**, toca una opción para aplicarla. **Automático** sigue el modo claro u oscuro del teléfono aunque el tema de Kopetunes sea distinto. **Claro** mantiene Ópalo y **Oscuro** mantiene Ónix. Cierra el selector sin elegir para conservar el ícono actual. La pantalla de inicio puede tardar unos momentos en actualizarse.
- **Audio.** Detectar y Grabar usan de forma predeterminada el micrófono del teléfono, incluso con audífonos conectados. Puedes seleccionar otra entrada para la siguiente toma o dejar que Android la elija. Si desconectas la entrada externa seleccionada, la app recurre al micrófono del teléfono. Un aviso breve indica cuándo conectas o desconectas un dispositivo. Toca **Detectar entradas y salidas** para actualizar la lista de dispositivos disponibles en el teléfono.

[Inicio](images/0.40.0/es/home.png) · [Configuración](images/0.40.0/es/settings.png)

## Inicio y captura

| Herramienta | Duración | Tamaño de archivo | Fuente |
| --- | --- | --- | --- |
| Detectar | Hasta 15 min | 160 MB | Micrófono, ejemplo, archivo o mezcla guardada |
| Grabar | Hasta 5 min | 120 MB | Micrófono, archivo o toma del detector |
| Separar | Según el espacio disponible | 160 MB | Un archivo mono o estéreo a la vez |

El selector acepta WAV, MP3, M4A, FLAC y OGG. La grabadora también ofrece AAC. La compatibilidad depende de Android y de Android System WebView. Si un archivo falla, intenta abrir una copia en WAV PCM o MP3. Para Detectar y Grabar revisa tanto el tamaño como la duración. En Separar ya puedes trabajar con canciones de más de cinco minutos.

## Acordes y reproducción
Pulsa **Analizar ejemplo** para abrir una toma instrumental de 12 segundos. También puedes grabar con el botón rojo y elegir **Detener y analizar**, o abrir un archivo con **Importar audio**. **Cancelar** descarta la grabación en curso. El lápiz junto al título permite renombrar la sesión. Cuando vuelvas al análisis, toca el botón **+** para iniciar otra toma.

### Elige el análisis

| Modo | Cuándo usarlo |
| --- | --- |
| **Rápida · mezcla** | Para analizar directamente el audio original. Las tomas de micrófono usan este modo. |
| **Mejorada · reducir voz** | Si la voz tapa la armonía, Open-Unmix la atenúa en una copia. La reproducción y la exportación conservan el original. |
| **Avanzada · pistas** | Abre **Mis mezclas** para recuperar una separación o **Separar audio** para crearla. El detector analiza las pistas en conjunto. |

También puedes partir de una [mezcla de cuatro o seis pistas](#acordes-desde-una-mezcla). Cambiar el cifrado entre letras y sílabas de solfeo conserva la altura del audio.

### Reproduce y corrige los acordes

- Toca la onda o una tarjeta para ir a ese tiempo. La selección señala el tramo del acorde. El botón del encabezado reproduce o pausa, y la flecha pliega la onda.
- El transporte permite ir al inicio, pausar, detener y reiniciar, silenciar, ajustar volumen y repetir el tramo seleccionado. El zoom va de 1× a 16×. Puedes volver a encajar la toma completa.
- La velocidad se puede cambiar a 0,6×, 0,8×, 1× o 1,25×. Los tiempos de los acordes corresponden al audio original.
- **Básico** simplifica el cifrado. **Detallado** muestra los símbolos completos. El punto ámbar marca un acorde para revisar y el verde indica una corrección.
- Abre el editor para escuchar un tramo, comparar las otras lecturas, escribir un símbolo con alteraciones o bajo explícito y aplicarlo. **Restaurar** recupera la lectura original.
- En **Ajustar cambios**, mueve la entrada en pasos de 0,1 s. Si comparte límite con el acorde anterior, también cambia su salida. Para dividir, sitúa el cursor al menos a 0,1 s de los extremos. **Unir al anterior** conserva el primer acorde y requiere un hueco de 0,3 s o menos.
- **Agrupar arpegios** reúne cambios que podrían provenir de notas que siguen sonando. Escucha el resultado. **Deshacer ajuste** revierte la última edición estructural disponible. Termina la edición de letra antes de ajustar tiempos. Si la letra tiene marcas de acordes colocadas manualmente, deshaz esa edición primero.

[Reproducción](https://raw.githubusercontent.com/pavillavic/Kopetunes/7bfeae552504b94d005e0e135a6217c908940187/images/0.39.2/es/timeline.png) · [Editor de acordes](https://raw.githubusercontent.com/pavillavic/Kopetunes/7bfeae552504b94d005e0e135a6217c908940187/images/0.39.2/es/editor.png) · [Ajuste de tiempos](https://raw.githubusercontent.com/pavillavic/Kopetunes/7bfeae552504b94d005e0e135a6217c908940187/images/0.39.2/es/timing.png)

## Digitaciones
Alterna entre guitarra, piano y ukelele sin volver a importar. **Mostrar digitación** añade diagramas pequeños a las tarjetas. Abre el diagrama individual para ver el detalle.

- **Guitarra.** Cuerdas, trastes, notas y dedos 1–4. El círculo indica cuerda al aire y la cruz indica que se omite. **Otra digitación** recorre las posiciones disponibles. **Invertir** propone otro bajo y permite aplicarlo al tramo. El panel indica una cejilla o una quinta omitida cuando corresponde.
- **Piano.** Muestra las teclas y dedos sugeridos, con indicaciones para ambas manos cuando la posición lo requiere.
- **Ukelele.** Usa afinación con sol agudo, G–C–E–A. Indica cuerdas al aire, trastes, dedos y cejilla cuando corresponde.

[Guitarra](https://raw.githubusercontent.com/pavillavic/Kopetunes/7bfeae552504b94d005e0e135a6217c908940187/images/0.39.2/es/guitar.png) · [Piano](https://raw.githubusercontent.com/pavillavic/Kopetunes/7bfeae552504b94d005e0e135a6217c908940187/images/0.39.2/es/piano.png) · [Ukelele](https://raw.githubusercontent.com/pavillavic/Kopetunes/7bfeae552504b94d005e0e135a6217c908940187/images/0.39.2/es/ukulele.png)

## Escucha en vivo
Usa una guitarra en afinación estándar y concede acceso al micrófono. El panel muestra el acorde, el bajo, las notas, el tiempo y un indicador de estabilidad. Selecciona el capo de 0 a 12 antes de escuchar. El símbolo representa el acorde que suena y la postura sugerida tiene en cuenta el capo.

Cada evento permite consultar inicio, fin, duración, frecuencias, gesto estimado y posición sugerida cuando hay información suficiente. Puedes elegir una alternativa o escribir una corrección. El JSON incluye la lectura original y la corrección. El historial dura lo que dure la sesión y admite hasta 4096 eventos. El audio de escucha se descarta. Detener, iniciar la reproducción o mandar la app al fondo libera la entrada.

[Escucha en vivo](https://raw.githubusercontent.com/pavillavic/Kopetunes/7bfeae552504b94d005e0e135a6217c908940187/images/0.39.2/es/live.png) · [Detalle de un evento](https://raw.githubusercontent.com/pavillavic/Kopetunes/7bfeae552504b94d005e0e135a6217c908940187/images/0.39.2/es/live-detail.png)

## Letra y ritmo
En **Letra y acordes**, elige español, inglés, portugués, francés, italiano o alemán. **Detectar letra** usa Whisper local con tiempos por palabra. **Aislar voz** usa Open-Unmix primero. **Canto sostenido** analiza una copia acelerada sin cambiar la reproducción de la canción.

- **Pegar letra** permite pegar los versos en orden, incluidas las repeticiones. Si ya hay palabras detectadas, sincroniza el texto con sus tiempos.
- **Marcar versos** permite fijar manualmente cada entrada mientras escuchas. Puedes pausar, buscar, reducir la velocidad y deshacer la última marca. La posición de cada palabra es aproximada.
- **Editar letra** permite mover las marcas de acordes entre corchetes a la sílaba correspondiente. Aplica o cancela los cambios. **Deshacer letra** recupera la versión previa.
- **Ritmo** estima el tempo y muestra la intensidad por subdivisión en agudos, medios y graves. Puedes tocar una columna para escuchar desde ese punto, ajustar de 40 a 220 BPM en pasos de 0,1, corregir a mitad o doble tempo, cambiar el compás y marcar el primer tiempo. Navega por compases, repite uno o envía el tempo y compás al metrónomo.

[Transcripción local](https://raw.githubusercontent.com/pavillavic/Kopetunes/7bfeae552504b94d005e0e135a6217c908940187/images/0.39.2/es/lyrics.png) · [Editor de letra](https://raw.githubusercontent.com/pavillavic/Kopetunes/7bfeae552504b94d005e0e135a6217c908940187/images/0.39.2/es/edit-lyrics.png) · [Pulso y acentos](https://raw.githubusercontent.com/pavillavic/Kopetunes/7bfeae552504b94d005e0e135a6217c908940187/images/0.39.2/es/rhythm.png)

## Metrónomo y afinador
Ajusta el metrónomo de 40 a 220 BPM con el campo, el deslizador o los botones. Tiene compases de 2/4, 3/4, 4/4 y 6/8, pulsos visuales y clic opcional. El primer pulso va acentuado y 6/8 tiene un acento secundario. Usa audífonos si vas a grabar mientras suena el clic.

El afinador polifónico usa A = 440 Hz y las seis cuerdas E2–A2–D3–G3–B3–E4. Toca una cuerda o rasguea al aire. El panel muestra nivel, sentido del ajuste y desviación en cents. El verde indica ±5 cents. Elige sensibilidad automática, alta o baja.

[Metrónomo](https://raw.githubusercontent.com/pavillavic/Kopetunes/7bfeae552504b94d005e0e135a6217c908940187/images/0.39.2/es/metronome.png) · [Afinador de guitarra](https://raw.githubusercontent.com/pavillavic/Kopetunes/7bfeae552504b94d005e0e135a6217c908940187/images/0.39.2/es/tuner.png)

## Grabadora de voz
Graba, importa un archivo o usa la toma que ya tienes en el detector. La grabadora muestra nivel de entrada y avisa si hay picos altos. Puedes comparar **Original** y **Procesada** desde la forma de onda. La voz se procesa en mono a 48 kHz.

- **Voz de estudio**, **Locución**, **Natural** y **Limpieza intensa** ajustan ruido, respiraciones, sibilancia y compresión. Cada control va de 0 a 100 %. Puedes personalizar y restablecer el perfil.
- **Sincronía** conserva los tiempos para video. **Reel** acorta pausas detectadas de más de unos 0,7 s a alrededor de 0,4 s. El cursor tiene en cuenta estos recortes al comparar.
- Usa una pausa de medio segundo como muestra de ruido o vuelve a automático. Si la pausa contiene voz, el procesador puede volver a la estimación automática.
- El ecualizador paramétrico tiene ocho bandas. Selecciona una banda y ajusta frecuencia, ganancia y factor Q con las perillas. El gráfico muestra la curva combinada. Para el zumbido puedes elegir detección automática, apagado, 50 o 60 Hz.
- Los controles de chasquidos y roces atenúan clics, golpes de micrófono y oclusivas graves. Aplica los cambios para escuchar el resultado. **Guardar original** conserva la fuente. **Exportar WAV** genera PCM mono de 24 bits a 48 kHz.

### Elige y bloquea la curva de ecualización

1. Empieza con **Estudio** o **Plano**. Para voz hablada elige **Podcast**, **Locución** o **Entrevista**. Para modificar el timbre tienes **Voz cálida**, **Voz clara**, **Menos sibilancia** y **Menos graves**. Según el entorno puedes usar **Micrófono móvil** o **Exterior**. Para música elige **Canto**, **Guitarra acústica** o **Piano**.
2. Arrastra un punto de color o ajusta los valores con las perillas y los campos numéricos. La frecuencia va de 20 Hz a 20 kHz. En las bandas con ganancia puedes ajustar de −12 a +12 dB. El factor Q va de 0,2 a 10. Al subirlo, se estrecha el intervalo de frecuencias afectado.
3. Toca **Bloquear** para desplazarte sobre la gráfica sin mover las bandas. Kopetunes recuerda el bloqueo. Toca **Desbloquear** para volver a editar, cambiar de ajuste o restablecer la curva. **Reset** recupera el ajuste **Estudio**. Si quieres una curva neutra, elige **Plano**.
4. Toca **Aplicar cambios** y alterna entre **Original** y **Procesada** para comparar.

[Grabadora y ecualizador](images/0.40.0/es/recorder.png)

## Separación y mezcla

Entra en **Separar** y toca la fila del motor para ver la configuración antes de importar una canción. Tócala de nuevo para ocultar los controles.

| Motor | Pistas | Procesamiento |
| --- | --- | --- |
| Demucs móvil | Voz, batería, bajo, guitarra, piano y otros | Ventanas de 3,9 segundos |
| Demucs completo | Las mismas seis pistas | Ventanas de 7,8 segundos y mayor uso de memoria |
| Open-Unmix | Voz, batería, bajo y otros | Cuatro pistas que procesar y almacenar |

**CPU.** Eco, Normal y Turbo solicitan dos, tres y cinco hilos respectivamente. Normal es la opción inicial. El uso efectivo depende del teléfono y su temperatura. En Demucs completo, **Automático** empieza con ONNX y compara los tiempos de los modos que uses. Según el dispositivo, puedes elegir ONNX o C++ en CPU, o Vulkan para combinar CPU y GPU. Si Vulkan no está disponible, el procesamiento puede continuar en CPU.

**Opciones de calidad.** Con Demucs completo puedes centrar la última ventana, desplazar el inicio hasta medio segundo, normalizar la señal o superponer un 25 % de las ventanas contiguas. La superposición mezcla las transiciones y requiere más procesamiento.

Toca **Elegir archivo**. Android lee el audio y guarda progresivamente las pistas en disco. Antes de separar una canción larga, revisa [cuánto espacio necesitas](#biblioteca). Espera a ver **Guardado en la biblioteca** antes de cerrar la sesión.

[Motor y CPU](images/0.40.0/es/stems.png) · [Mezclador de seis pistas](images/0.40.0/es/mixer.png)

Cada pista tiene su forma de onda y un control de volumen del mismo color. La voz usa azul, la batería violeta, el bajo verde menta, la guitarra rosa, el piano cian y los demás instrumentos naranja. La pista **Otros** puede reunir varios instrumentos.

1. Las pistas comparten regla de tiempo y cursor. Toca la onda para desplazarte en toda la mezcla. Ajusta cada volumen de 0 a 100 %.
2. El altavoz silencia la pista y los audífonos activan el solo. Puedes activar varios solos a la vez. Silencio y solo se excluyen dentro de cada pista.
3. Para ensayar sin voz, silénciala, ajusta la base y guarda la mezcla. Para guardar el bajo por separado, usa la flecha de su fila. La descarga individual toma la señal antes del mezclador. En **Configuración → Exportación de mezcla y pistas** elige WAV PCM de 16 o 24 bits a 44,1 kHz.
4. **Restablecer** pausa la reproducción, vuelve al inicio, sube todo a 100 % y borra silencios y solos. La × cierra la canción y conserva lo guardado.

Para evitar saturación, la app puede atenuar todas las pistas individuales por igual y calcular otra reducción para la mezcla. El mezclador indica esa reducción en dB.

### Acordes desde una mezcla

Abre una mezcla guardada y toca **Detectar acordes con pistas**. El análisis usa el audio separado sin depender del volumen, los silencios o los solos. Puedes mantener la mezcla que usas para ensayar. El detector analiza el acompañamiento y la mezcla original, compara lecturas con información del bajo y la voz, y usa la batería para el pulso y los acentos. Cuando hay suficiente información, muestra una estimación de la tonalidad.

El análisis se guarda en una sesión aparte y la mezcla permanece en la biblioteca. El detector mantiene su límite de 15 minutos.

## Biblioteca

Desde el ícono de carpeta puedes recuperar un análisis con audio, onda, acordes originales y corregidos, tiempos, cifrado, letra y borrador. La toma de voz vuelve a procesarse con su perfil, filtros, pausa de referencia y modo de duración. Las mezclas recuperan las pistas guardadas, volumen, silencio, solo y cursor. Se abren en pausa sin separar de nuevo.

Espera el indicador verde antes de cerrar. El mezclador guarda el cursor al buscar, al pausar y aproximadamente cada tres segundos durante la reproducción. Pausa en el punto al que quieras volver.

**Espacio.** Diez minutos de audio estéreo a 44,1 kHz ocupan unos 847 MB con cuatro pistas o 1,27 GB con seis. Para iniciar ese procesamiento reserva alrededor de 1,19 GB o 1,62 GB respectivamente, además del espacio para exportar WAV. Si falla el guardado, libera espacio y pulsa **Reintentar** con la canción abierta. Si el problema continúa, exporta las pistas antes de cerrar.

**Eliminar sesiones.** La papelera pide confirmación. La biblioteca es local. Exporta lo que necesites antes de borrar una sesión, eliminar los datos de la app o desinstalarla.

[Biblioteca de sesiones](https://raw.githubusercontent.com/pavillavic/Kopetunes/7bfeae552504b94d005e0e135a6217c908940187/images/0.39.2/es/library.png)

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

[Descargas](https://raw.githubusercontent.com/pavillavic/Kopetunes/7bfeae552504b94d005e0e135a6217c908940187/images/0.39.2/es/exports.png)

## Aportaciones voluntarias
Con una toma autorizada de al menos tres segundos, **Ayúdanos a mejorar** permite revisar un fragmento, una corrección o una toma completa. El fragmento dura hasta 30 segundos y excluye acordes. Las tomas de hasta 10 segundos se seleccionan enteras. Con una corrección puedes revisar el acorde original, el corregido, el tiempo y el instrumento opcional. La toma completa incluye audio, acordes y cambios.

Tras revisar y consentir, **Compartir WAV** prepara un archivo mono a 11 025 Hz con un bloque KOPT de consentimiento y anotaciones. El nombre original, el título de sesión y la letra quedan fuera. Android abre el selector de destinatario. Las copias temporales caducan tras 24 horas. La app no envía audio al corregir ni al abrir la vista previa.

[Revisión de un fragmento](https://raw.githubusercontent.com/pavillavic/Kopetunes/7bfeae552504b94d005e0e135a6217c908940187/images/0.39.2/es/clip.png) · [Revisión de una toma](https://raw.githubusercontent.com/pavillavic/Kopetunes/7bfeae552504b94d005e0e135a6217c908940187/images/0.39.2/es/consent.png) · [Revisión de una corrección](https://raw.githubusercontent.com/pavillavic/Kopetunes/7bfeae552504b94d005e0e135a6217c908940187/images/0.39.2/es/correction.png)

## Instalación y actualizaciones

Kopetunes funciona en dispositivos ARM64 con Android 8 o posterior. Mantén Android System WebView al día. Abre [Releases](https://github.com/pavillavic/Kopetunes/releases) y descarga la APK en **Assets**. Para conservar la biblioteca, instala sobre la versión anterior y elige **Actualizar**. Al abrirse, Kopetunes consulta en GitHub la información de versiones.
