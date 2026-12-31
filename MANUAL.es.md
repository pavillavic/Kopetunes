<p align="center"><a href="MANUAL.md">English</a> · <strong>Español</strong></p>

[Kopetunes](README.es.md) · [Capturas](GALLERY.es.md) · [Historial](CHANGELOG.es.md) · [Notas de la versión](https://github.com/pavillavic/Kopetunes/releases/tag/v0.40.4)

# Manual de Kopetunes 0.40.4

[Configuración y arranque](#configuración-y-arranque) · [Inicio y captura](#inicio-y-captura) · [Multipista](#multipista) · [Efectos por pista](#efectos-por-pista) · [Compases personalizados](#compases-personalizados) · [Acordes y reproducción](#acordes-y-reproducción) · [Digitaciones](#digitaciones) · [Escucha en vivo](#escucha-en-vivo) · [Letra y ritmo](#letra-y-ritmo) · [Metrónomo y afinador](#metrónomo-y-afinador) · [Grabadora de voz](#grabadora-de-voz) · [Separación y mezcla](#separación-y-mezcla) · [Biblioteca](#biblioteca) · [Exportación](#exportación) · [Aportaciones voluntarias](#aportaciones-voluntarias) · [Instalación y actualizaciones](#instalación-y-actualizaciones) · [Solución de problemas](#solución-de-problemas)

## Configuración y arranque

Kopetunes abre en **Grabar → Voz**. Toca o desliza el dedo entre **Grabar**, **Detectar** y **Separar**. En Grabar elige **Voz** para trabajar con una toma o **Multipista** para combinar varias. La carpeta abre la biblioteca y el engrane abre **Configuración**.

Al abrir por primera vez, sigue el **Recorrido visual**. Usa **Siguiente**, **Anterior** y **Más detalles** o salta a un capítulo desde **Índice**. Toca **Omitir** para salir antes o **Listo** para terminar. Puedes volver desde **Configuración → Ayuda → Recorrido visual**.

- **Apariencia.** Toca el engrane para elegir el tema negro, oscuro (azul profundo) o claro. Puedes seguir el idioma del teléfono o elegir español o inglés. El cifrado y el idioma de la letra se eligen por separado. Activa **Panel sólido** si prefieres un fondo opaco en Configuración.
- **Ícono de la aplicación.** En **Apariencia → Ícono de la aplicación**, toca una opción para aplicarla. **Automático** sigue el modo claro u oscuro del teléfono aunque el tema de Kopetunes sea distinto. **Claro** mantiene Ópalo y **Oscuro** mantiene Ónix. Cierra el selector sin elegir para conservar el ícono actual. La pantalla de inicio puede tardar unos momentos en actualizarse.
- **Audio.** Detectar y Voz usan de forma predeterminada el micrófono del teléfono, incluso con audífonos conectados. Puedes seleccionar otra entrada para la siguiente toma o dejar que Android la elija. Si desconectas la entrada externa seleccionada, la app recurre al micrófono del teléfono. Un aviso breve indica cuándo conectas o desconectas un dispositivo. Toca **Detectar entradas y salidas** para actualizar la lista de dispositivos disponibles en el teléfono.

[Detectar](images/0.40.4/en/home.png) · [Configuración](images/0.40.4/en/settings.png)

## Inicio y captura

| Herramienta | Duración | Tamaño de archivo | Fuente |
| --- | --- | --- | --- |
| Detectar | Hasta 15 min | 160 MB | Micrófono, ejemplo, archivo o mezcla guardada |
| Multipista | Memoria compartida del proyecto | 160 MB por archivo | Micrófono, entrada de audio o archivo |
| Voz | Hasta 5 min | 120 MB | Micrófono, archivo o toma del detector |
| Separar | Según el espacio disponible | 160 MB | Un archivo mono o estéreo a la vez |

El selector acepta WAV, MP3, M4A, FLAC y OGG. La grabadora también ofrece AAC. La compatibilidad depende de Android y de Android System WebView. Si un archivo falla, intenta abrir una copia en WAV PCM o MP3. Para Detectar y Voz revisa tanto el tamaño como la duración. En Separar ya puedes trabajar con canciones de más de cinco minutos.

## Multipista

### Graba la guitarra y después la voz

1. Conecta audífonos con cable. Entra a **Grabar → Multipista**. Toca el control de entrada y revisa **Entrada de audio**. Deja seleccionado el micrófono del teléfono si vas a cantar frente al celular.
2. Elige una pista vacía. La **R** indica qué pista va a grabar. Actívala solo en esa pista. Toca el botón rojo, permite el acceso al micrófono y toca la guitarra. Vuelve a presionar el botón para detener la grabación. La sesión se guarda automáticamente.
3. Toca **+** para agregar otra pista. Deja la **R** activa solo en la nueva. Desactiva la **M** de la guitarra y cualquier **S** para que se escuche la primera toma.
4. Toca **Volver al inicio** y graba la voz. La guitarra suena mientras cantas. Deja **Monitor** en **Apagado** para escuchar la guitarra sin oír tu propia voz a través del micrófono.
5. Detén la grabación, regresa al inicio y reproduce las dos pistas. Ajusta **Volumen** y **Paneo** en cada una. Toca **Exportar mezcla** para guardar el resultado.

### Entrada y monitoreo

**Monitor** envía la entrada en vivo a una salida con cable, de línea o USB. Empieza con el volumen bajo. **Limpio** reproduce la entrada sin procesar. **Con efectos** te permite escuchar el filtro y la compresión mientras la toma se graba limpia. Elige **Apagado** si escuchas eco o si tu interfaz tiene monitoreo directo. Si la toma queda retrasada, prueba un valor negativo en **Ajuste de toma (ms)** antes de volver a grabar. El intervalo va de −500 a +500 ms.

Para grabar varias fuentes al mismo tiempo, selecciona una entrada multicanal y asigna un **Canal de entrada** distinto a cada pista vacía con la **R** activa. Puedes usar hasta ocho canales, según los que Android ofrezca a 48 kHz. Si falta alguno, revisa la conexión y la asignación o graba por turnos.

### Edita un proyecto

- **Horizontal · Filas** muestra el avance de izquierda a derecha. **Vertical · Columnas** lo muestra de arriba abajo. Puedes cambiar de vista sin perder la posición durante la reproducción. Toca la línea de tiempo para saltar a otro punto.
- Abre los ajustes de una pista para cambiar el nombre, el **Volumen** (0–125 %) y el **Paneo**, o activar **Filtro y compresión** antes de aplicar efectos a la pista. **M** silencia la pista. **S** deja sonar solo las pistas que elegiste.
- Usa **Posición (s)** para mover la toma. Ajusta **Recortar inicio** y **Recortar final** para acortarla. **Duplicar** crea una copia. Coloca el cursor dentro de la toma y toca **Dividir aquí** para pasar la segunda parte a otra pista. **Eliminar pista** la quita del proyecto.
- **Deshacer** y **Rehacer** permiten recuperar hasta 20 cambios del proyecto abierto. El historial se borra al volver a abrirlo. Mantén Kopetunes en primer plano mientras grabas. Si sales de la app, se detiene la captura.
- En **Proyecto** (⋯) puedes cambiar el nombre, elegir **Nuevo proyecto** o **Importar audio**. Abre la carpeta para retomar un proyecto guardado. Espera a que termine de guardarse antes de salir.
- **Exportar mezcla** incluye las pistas que se escuchan. **Exportar pista** guarda la seleccionada con su posición y ajustes, aunque esté silenciada o haya otra en solo. Ambas opciones generan WAV estéreo a 48 kHz y 16 bits. La app reduce los picos excesivos para evitar saturación.

**Límites del proyecto.** Cada archivo mono o estéreo que importes puede pesar hasta 160 MB. Las pistas y el historial de cambios comparten un máximo de 33 554 432 muestras de canal. Equivale a unos 11 minutos y 39 segundos de audio mono a 48 kHz. Los originales, las copias procesadas, las tomas en estéreo y el historial de cambios consumen ese espacio. La mezcla puede durar hasta 700 segundos.

### Zoom y controles de pista

- Separa dos dedos sobre la onda para acercarte y júntalos para alejarte. Muévelos juntos para recorrer la toma. Toca el indicador de aumento junto al reloj para ver toda la sesión. Si usas teclado, enfoca la línea de tiempo y pulsa **+**, **−** o **0**.
- Selecciona la pista por su nombre. Toca **−** junto a **+** para quitarla. Una pista vacía se elimina de inmediato. Si contiene audio, revisa el nombre y elige **Eliminar pista** o **Cancelar**. Si quitas la última, queda una pista vacía. **Deshacer** recupera el estado anterior mientras tengas abierta la sesión.
- Si la grabación no inicia, toca **+** o elige una pista vacía, activa la **R** y vuelve a tocar el botón rojo. Las pistas que ya tienen audio quedan protegidas contra grabaciones encima.

## Efectos por pista

1. **Empieza en Voz o en Multipista.** Después de grabar con el micrófono en **Voz**, cambia a **Multipista**. La última toma nueva aparece una sola vez al inicio de la sesión actual, en la primera pista vacía sin modificar o en una nueva. Si elegiste **Procesada** y ya está lista, también se conserva la original. Los archivos abiertos en Voz y las tomas que recuperas de la biblioteca quedan fuera de este traspaso automático. Para agregar un archivo, usa **Proyecto → Importar audio**.
2. Detén la reproducción y elige **Monitor → Apagado**. Selecciona una pista con audio y toca **EQ y efectos**. Confirma el nombre y el color en el encabezado. Estos ajustes se aplican a lo que ya grabaste. El monitoreo en vivo tiene sus propios controles.
3. Elige el **Perfil** y la **Duración**. **Sincronía** mantiene el tiempo de las demás pistas. **Reel** acorta las pausas solo en esta pista y puede adelantar las frases siguientes. En **Ecualizador paramétrico**, toca **Desbloquear** para cambiar el [ajuste predefinido o las bandas](#elige-y-bloquea-la-curva-de-ecualización). El EQ y el **Procesamiento de voz** se encienden por separado.
4. Ajusta **Ruido**, **Respiración**, **De-esser**, **Compresión** y **Zumbido**. Activa **Suavizar chasquidos** y **Reducir roces y golpes de aire graves** si hacen falta. Para tomar una muestra de ruido, coloca el cursor en medio segundo de ambiente sin voz antes de abrir el panel. Después toca **Usar esta pausa**. **Restablecer perfil** recupera los valores del perfil.
5. Toca **Aplicar cambios** y espera a que se cierre el panel o elige **Cancelar** para conservar los ajustes anteriores. Cada edición parte de la grabación original. Al aplicar los efectos se sustituye el ajuste rápido **Filtro y compresión**.
6. Toca el nombre de la pista junto al deslizador de volumen. Alterna entre **Original** y **Procesada** y reproduce la mezcla. Las dos opciones de exportación WAV usan la versión seleccionada. Si falta memoria, exporta la mezcla y abre otro proyecto. En **Configuración → Ayuda → Recorrido visual → Índice** encontrarás **Ajusta cada pista**.

[Ecualizador de pista](images/0.40.4/en/eq.png) · [Procesamiento](images/0.40.4/en/fx.png) · [Comparación](images/0.40.4/en/compare.png) · [Zoom](images/0.40.4/en/zoom.png)

## Compases personalizados

En Multipista, toca **BPM → Compás**. También puedes cambiar el compás desde Ritmo y el metrónomo de práctica.

1. Elige de 40 a 220 BPM en pasos de 0.1. El numerador admite de 1 a 64 y el denominador puede ser 1, 2, 4, 8, 16, 32 o 64. En **Figura del BPM** elige la duración de cada pulso, incluidas las figuras con puntillo.
2. Para practicar en **7/8**, agrupa las corcheas en **2+2+3**. La suma debe coincidir con el numerador. Puedes elegir de uno a cuatro clics por pulso, incluidos los tresillos.
3. Marca acentos fuertes, medios, normales o en silencio. Puedes restablecer el patrón. Toca **Escuchar** para revisarlo, **Aplicar** para conservarlo o **Cancelar** para descartar los cambios.
4. En Multipista activa **Metrónomo** y **Entrada · 1 compás** para escuchar un compás completo antes de grabar. El compás se aplica a todo el proyecto.

## Acordes y reproducción

Abre **Detectar**. Al reproducir un análisis, los controles suben para dejar más espacio y la vista sigue el acorde que suena. Pausa para revisar un pasaje.

Pulsa **Analizar ejemplo** para abrir una toma instrumental de 18 segundos. También puedes grabar con el botón rojo y elegir **Detener y analizar**, o abrir un archivo con **Importar audio**. **Cancelar** descarta la grabación en curso. El lápiz junto al título permite renombrar la sesión. Cuando vuelvas al análisis, toca el botón **+** para iniciar otra toma.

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

## Digitaciones
Alterna entre guitarra, piano y ukelele sin volver a importar. **Mostrar digitación** añade diagramas pequeños a las tarjetas. Abre el diagrama individual para ver el detalle.

- **Guitarra.** Cuerdas, trastes, notas y dedos 1–4. El círculo indica cuerda al aire y la cruz indica que se omite. **Otra digitación** recorre las posiciones disponibles. **Invertir** propone otro bajo y permite aplicarlo al tramo. El panel indica una cejilla o una quinta omitida cuando corresponde.
- **Piano.** Muestra las teclas y dedos sugeridos, con indicaciones para ambas manos cuando la posición lo requiere.
- **Ukelele.** Usa afinación con sol agudo, G–C–E–A. Indica cuerdas al aire, trastes, dedos y cejilla cuando corresponde.

## Escucha en vivo
Usa una guitarra en afinación estándar y concede acceso al micrófono. El panel muestra el acorde, el bajo, las notas, el tiempo y un indicador de estabilidad. Selecciona el capo de 0 a 12 antes de escuchar. El símbolo representa el acorde que suena y la postura sugerida tiene en cuenta el capo.

Cada evento permite consultar inicio, fin, duración, frecuencias, gesto estimado y posición sugerida cuando hay información suficiente. Puedes elegir una alternativa o escribir una corrección. El JSON incluye la lectura original y la corrección. El historial dura lo que dure la sesión y admite hasta 4096 eventos. El audio de escucha se descarta. Detener, iniciar la reproducción o mandar la app al fondo libera la entrada.

## Letra y ritmo
En **Letra y acordes**, elige español, inglés, portugués, francés, italiano o alemán. **Detectar letra** usa Whisper local con tiempos por palabra. **Aislar voz** usa Open-Unmix primero. **Canto sostenido** analiza una copia acelerada sin cambiar la reproducción de la canción.

- **Pegar letra** permite pegar los versos en orden, incluidas las repeticiones. Si ya hay palabras detectadas, sincroniza el texto con sus tiempos.
- **Marcar versos** permite fijar manualmente cada entrada mientras escuchas. Puedes pausar, buscar, reducir la velocidad y deshacer la última marca. La posición de cada palabra es aproximada.
- **Editar letra** permite mover las marcas de acordes entre corchetes a la sílaba correspondiente. Aplica o cancela los cambios. **Deshacer letra** recupera la versión previa.
- **Ritmo** estima el tempo y muestra la intensidad por subdivisión en agudos, medios y graves. Puedes tocar una columna para escuchar desde ese punto, ajustar de 40 a 220 BPM en pasos de 0,1, corregir a mitad o doble tempo, cambiar el compás y marcar el primer tiempo. Navega por compases, repite uno o envía el tempo y compás al metrónomo.

## Metrónomo y afinador
Toca **BPM** para ajustar el tempo y el compás del metrónomo. Inicia el pulso y desactiva el clic si prefieres la cuenta visual. Usa audífonos para evitar que el micrófono capte el clic.

El afinador polifónico usa A = 440 Hz y las seis cuerdas E2–A2–D3–G3–B3–E4. Toca una cuerda o rasguea al aire. El panel muestra nivel, sentido del ajuste y desviación en cents. El verde indica ±5 cents. Elige sensibilidad automática, alta o baja.

## Grabadora de voz
Graba, importa un archivo o usa la toma que ya tienes en el detector. La grabadora muestra nivel de entrada y avisa si hay picos altos. Puedes comparar **Original** y **Procesada** desde la forma de onda. La voz se procesa en mono a 48 kHz.

- **Voz de estudio**, **Locución**, **Natural** y **Limpieza intensa** ajustan ruido, respiraciones, sibilancia y compresión. Cada control va de 0 a 100 %. Puedes personalizar y restablecer el perfil.
- **Sincronía** conserva los tiempos para video. **Reel** acorta pausas detectadas de más de unos 0,7 s a alrededor de 0,4 s. El cursor tiene en cuenta estos recortes al comparar.
- Usa una pausa de medio segundo como muestra de ruido o vuelve a automático. Si la pausa contiene voz, el procesador puede volver a la estimación automática.
- El ecualizador paramétrico tiene ocho bandas. Selecciona una banda y ajusta frecuencia, ganancia y factor Q con las perillas. El gráfico muestra la curva combinada. Para el zumbido puedes elegir detección automática, apagado, 50 o 60 Hz.
- Los controles de chasquidos y roces atenúan clics, golpes de micrófono y oclusivas graves. Aplica los cambios para escuchar el resultado. **Guardar original** conserva la fuente. **Exportar WAV** genera PCM mono de 24 bits a 48 kHz.

### Elige y bloquea la curva de ecualización

El ecualizador viene bloqueado. Una burbuja señala **Desbloquear** si intentas mover un control bloqueado. Cuando apagas el EQ, los puntos de color se atenúan. Las perillas atenuadas indican que puedes desplazarte sin mover las bandas. Toca **Desbloquear** antes de editar.

1. Empieza con **Estudio** o **Plano**. Para voz hablada elige **Podcast**, **Locución** o **Entrevista**. Para modificar el timbre tienes **Voz cálida**, **Voz clara**, **Menos sibilancia** y **Menos graves**. Según el entorno puedes usar **Micrófono móvil** o **Exterior**. Para música elige **Canto**, **Guitarra acústica** o **Piano**.
2. Arrastra un punto de color o ajusta los valores con las perillas y los campos numéricos. La frecuencia va de 20 Hz a 20 kHz. En las bandas con ganancia puedes ajustar de −12 a +12 dB. El factor Q va de 0,2 a 10. Al subirlo, se estrecha el intervalo de frecuencias afectado.
3. Toca **Bloquear** para desplazarte sobre la gráfica sin mover las bandas. Kopetunes recuerda el bloqueo. Toca **Desbloquear** para volver a editar, cambiar de ajuste o restablecer la curva. **Reset** recupera el ajuste **Estudio**. Si quieres una curva neutra, elige **Plano**.
4. Toca **Aplicar cambios** y alterna entre **Original** y **Procesada** para comparar.

[Grabadora y ecualizador](images/0.40.4/en/recorder.png)

## Separación y mezcla

Abre **Separar** y despliega la fila del motor. Si ves un aviso de consumo de recursos, esa combinación puede tardar más en un teléfono de menor potencia. Prueba primero con un motor más ligero o un archivo corto.

Entra en **Separar** y toca la fila del motor para ver la configuración antes de importar una canción. Tócala de nuevo para ocultar los controles.

| Motor | Pistas | Procesamiento |
| --- | --- | --- |
| Demucs móvil | Voz, batería, bajo, guitarra, piano y otros | Ventanas de 3,9 segundos |
| Demucs completo | Las mismas seis pistas | Ventanas de 7,8 segundos y mayor uso de memoria |
| Open-Unmix | Voz, batería, bajo y otros | Cuatro pistas que procesar y almacenar |

**CPU.** Eco, Normal y Turbo solicitan dos, tres y cinco hilos respectivamente. Normal es la opción inicial. El uso efectivo depende del teléfono y su temperatura. En Demucs completo, **Automático** empieza con ONNX y compara los tiempos de los modos que uses. Según el dispositivo, puedes elegir ONNX o C++ en CPU, o Vulkan para combinar CPU y GPU. Si Vulkan no está disponible, el procesamiento puede continuar en CPU.

**Opciones de calidad.** Con Demucs completo puedes centrar la última ventana, desplazar el inicio hasta medio segundo, normalizar la señal o superponer un 25 % de las ventanas contiguas. La superposición mezcla las transiciones y requiere más procesamiento.

Toca **Elegir archivo**. Android lee el audio y guarda progresivamente las pistas en disco. Antes de separar una canción larga, revisa [cuánto espacio necesitas](#biblioteca). Espera a ver **Guardado en la biblioteca** antes de cerrar la sesión.

[Motor y CPU](images/0.40.4/en/stems.png) · [Mezclador de seis pistas](images/0.40.4/en/mixer.png)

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

Desde la carpeta puedes volver a un proyecto de Multipista para seguir trabajando con sus pistas y su mezcla.

Desde el ícono de carpeta puedes recuperar un análisis con audio, onda, acordes originales y corregidos, tiempos, cifrado, letra y borrador. La toma de voz vuelve a procesarse con su perfil, filtros, pausa de referencia y modo de duración. Las mezclas recuperan las pistas guardadas, volumen, silencio, solo y cursor. Se abren en pausa sin separar de nuevo.

Espera el indicador verde antes de cerrar. El mezclador guarda el cursor al buscar, al pausar y aproximadamente cada tres segundos durante la reproducción. Pausa en el punto al que quieras volver.

**Espacio.** Diez minutos de audio estéreo a 44,1 kHz ocupan unos 847 MB con cuatro pistas o 1,27 GB con seis. Para iniciar ese procesamiento reserva alrededor de 1,19 GB o 1,62 GB respectivamente, además del espacio para exportar WAV. Si falla el guardado, libera espacio y pulsa **Reintentar** con la canción abierta. Si el problema continúa, exporta las pistas antes de cerrar.

**Eliminar sesiones.** La papelera pide confirmación. La biblioteca es local. Exporta lo que necesites antes de borrar una sesión, eliminar los datos de la app o desinstalarla.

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

## Aportaciones voluntarias
Con una toma autorizada de al menos tres segundos, **Ayúdanos a mejorar** permite revisar un fragmento, una corrección o una toma completa. El fragmento dura hasta 30 segundos y excluye acordes. Las tomas de hasta 10 segundos se seleccionan enteras. Con una corrección puedes revisar el acorde original, el corregido, el tiempo y el instrumento opcional. La toma completa incluye audio, acordes y cambios.

Tras revisar y consentir, **Compartir WAV** prepara un archivo mono a 11 025 Hz con un bloque KOPT de consentimiento y anotaciones. El nombre original, el título de sesión y la letra quedan fuera. Android abre el selector de destinatario. Las copias temporales caducan tras 24 horas. La app no envía audio al corregir ni al abrir la vista previa.

## Instalación y actualizaciones

**¿Vienes de una versión anterior?** Esta vez descarga [Kopetunes-0.40.4.apk](https://github.com/pavillavic/Kopetunes/releases/download/v0.40.4/Kopetunes-0.40.4.apk) manualmente. El actualizador instalado busca el nombre anterior y puede indicar que ya tienes la última versión. Abre el archivo y elige **Actualizar** para conservar tu biblioteca. A partir de esta versión, Kopetunes reconoce el nuevo formato del nombre.

Kopetunes funciona en dispositivos ARM64 con Android 8 o posterior. Mantén Android System WebView al día. Al abrirse, Kopetunes consulta en GitHub la información de versiones.

Elige **Abrir GitHub** para ver la versión o **Más tarde** para que el aviso vuelva la próxima vez que abras la app. Toca **Configuración → Buscar actualizaciones** para hacer la consulta manual. Necesitas conexión para consultar GitHub y abrir enlaces externos. El botón de información de **Detectar** abre **Acerca de Kopetunes**. Ahí puedes consultar **Licencia de uso** y **Avisos de terceros** sin conexión.

## Solución de problemas

- **No inicia la grabación.** Revisa el permiso del micrófono y la entrada seleccionada. Si desconectaste los audífonos, elige el micrófono del teléfono. En Multipista activa la R en una pista vacía y revisa el canal de entrada.
- **No escuchas la guitarra al grabar la voz.** Comprueba que la guitarra tenga volumen, desactiva los botones M y S y vuelve al inicio antes de grabar.
- **Aparecen acordes sin letra.** Usa una grabación con voz y toca **Detectar letra** en **Letra y acordes**. El ejemplo instrumental no tiene letra que transcribir.
- **No aparece la actualización.** Conéctate a internet y haz una búsqueda manual. También puedes descargar la APK desde la página de la versión. Si Android rechaza la actualización, conserva la instalación y exporta tus trabajos antes de considerar borrar datos.
