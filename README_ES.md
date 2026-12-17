# Super Robot Wars L — Traducción al inglés y al español latinoamericano

[English](README.md) | **Español (Latinoamérica)**

Traducción de fans no oficial y gratuita de **Super Robot Wars L** para Nintendo DS, presentada por **Gyasuke** (Gyasuke & Wakabayashy Workshop). Un solo parcheador sin conexión permite elegir entre las ediciones en inglés y español latinoamericano, con música de combate personalizada opcional.

**Proyecto asistido por IA:** Este proyecto utiliza inteligencia artificial (IA) para la traducción, la revisión editorial y terminológica, la modificación de la ROM y el desarrollo de herramientas. Se informa de su uso por transparencia. La traducción continúa bajo revisión; las pruebas y los reportes de la comunidad ayudan a identificar y corregir errores.

El [ZIP de la versión 0.9.1](https://github.com/gabalva98-hub/-Super-Robot-Wars-L-Nds-English-Translation-AI-Assisted/releases/download/v0.9.1/SRWL_0.9.1_EN_ES_P55_Vocal.zip) contiene **únicamente el parcheador HTML autónomo**. La documentación musical y el conversor opcional son archivos independientes de este repositorio. No se incluye la ROM del juego: debes proporcionar tu propio volcado japonés original.

**Importante — Compatibilidad con navegadores:** Usa una versión actualizada de **Google Chrome o Microsoft Edge** en PC o Android. Algunos navegadores, incluido Brave, pueden presentar problemas al parchear o decodificar MP3. Extrae el ZIP antes de abrir el parcheador HTML en el navegador. Mantén la pestaña abierta durante el procesamiento; si tu dispositivo se queda sin memoria, reduce las pistas o usa una computadora.

**Versión actual:** 0.9.1 (inglés / español latinoamericano) — [Descarga](https://github.com/gabalva98-hub/-Super-Robot-Wars-L-Nds-English-Translation-AI-Assisted/releases/tag/v0.9.1)  
**Compilación interna:** P55  
**Versión pública anterior:** 0.9.0  
**Estado:** Beta pública; continúan las pruebas de jugabilidad y visuales.  
**Edición compatible:** Lanzamiento japonés original para Nintendo DS  
**Traducción del juego:** Inglés o español latinoamericano (historia y diálogos de combate)  
**Interfaz del juego:** Inglés en ambas ediciones traducidas  
**Interfaz del parcheador:** Inglés o español (independiente del idioma del juego).

**Función opcional (experimental):** Música vocal o instrumental de combate personalizada, disponible con ambas traducciones o con la edición japonesa original. No se incluyen canciones.

## Contenido del parche

- Traducción al español de la historia y los diálogos de combate con cobertura textual completa según el inventario actual. Se realizó a partir del japonés original, con revisión contextual, terminológica y segundas revisiones editoriales.
- Traducción inglesa revisada de la historia y los diálogos de combate, recuperando significados y matices, mejorando la naturalidad, la coherencia terminológica, las voces de los personajes, la puntuación y la distribución de líneas.
- Guion de historia con **26.677 cajas de diálogo en 59 unidades narrativas internas** (incluidas las ramificaciones, no 59 escenarios jugables), y diálogos de combate distribuidos en **182 bancos internos**.
- Compatibilidad con letras acentuadas, ñ, ü y signos de apertura del español, mediante 16 glifos adicionales y sus métricas de ancho variable.
- Lectura nativa ASCII de un byte en las rutas correspondientes del motor, fuente de ancho variable (VWF), espaciado latino y renderizado de diálogos mejorados.
- Distribución de líneas de historia y combate mejorada, preservando nombres dinámicos, controles de diálogo y metadatos de hablantes. Almacenamiento de combate revisado para los bancos españoles extensos, pendiente de más pruebas en ejecución.
- Gráfico de título SUPER ROBOT WARS en inglés que conserva el emblema L original, así como menús, nombres de pilotos, unidades y armas, comandos Spirit, habilidades y numerosas etiquetas de terreno y ubicación en inglés.
- Nombres y descripciones ampliados y revisados, manteniendo formas abreviadas cuando el espacio de pantalla lo requiere.
- Un solo parcheador bilingüe sin conexión, con música personalizada opcional y selección independiente del idioma del juego y de su interfaz. Tus archivos se procesan localmente, sin subirlos a un servidor.

## Novedades desde la versión 0.9.0

- Incorporación de la traducción de historia y combate al español latinoamericano, conservando la interfaz del juego en inglés.
- Revisión de la traducción inglesa directamente frente al japonés: corrección de información omitida, interpretaciones erróneas, intenciones de los hablantes, relaciones, instrucciones tácticas, formas de hablar y terminología. Se preservaron los controles dinámicos y la estructura original de los diálogos.
- Incorporación de glifos españoles y sus métricas sin sustituir los caracteres válidos existentes.
- Corrección de la distribución de líneas de historia conforme a los límites medidos de los campos. Se reprodujo la corrupción de la última línea de determinadas cajas y se abordó mediante una redistribución conservadora, sin ampliar el búfer subyacente.
- Ampliación de los desplazamientos de bancos de combate en español de 32.767 a 65.535 mediante una modificación localizada de lectura sin signo. El cambio afecta a la edición española; las referencias largas todavía requieren pruebas de combate más amplias. Se revalidaron las sustituciones dinámicas de nombres de armas contra el inventario observado.
- Música de combate personalizada opcional para 20 temas, con importación directa de MP3/WAV, archivos KBGM o ZIP preparados, compatibilidad mono/estéreo y gestión automática de la capacidad de ROM hasta 256 MiB.
- P55 incorpora la recoloración experimental de dos paletas de combate en las ediciones inglesa y española. Su objetivo es mejorar el contraste; todavía no se ha confirmado que correspondan al indicador Critical ni el resultado visual en juego. La opción japonesa con música conserva los gráficos originales.

### Mejoras en la traducción inglesa

En comparación con la base inglesa de desarrollo anterior (**0.9.0, ASCII P13**), la actualización bilingüe modifica **3.657 intervenciones inglesas distintas**:

| Categoría | Intervenciones modificadas | Total del inventario | Porcentaje modificado |
| --- | ---: | ---: | ---: |
| Historia | 2.065 | 26.677 | 7,74 % |
| Combate | 1.592 | 23.564 | 6,76 % |
| **Total** | **3.657** | **50.241** | **7,28 %** |

Cada intervención se cuenta una sola vez, aunque haya recibido varias modificaciones. El recuento se obtuvo comparando las entradas inglesas finales aprobadas con sus equivalentes en P13, utilizando la normalización de texto del constructor, y sumando las correcciones integradas en P53 en los cuatro bancos restantes. Se excluyó una propuesta de historia cuyo texto resultó idéntico tras la normalización. P54 cerró el guion español sin modificar el inglés y P55 añade únicamente cambios gráficos. El total del inventario incluye registros que no requieren traducción; estas cifras no representan una tasa de errores ni incluyen todas las correcciones de versiones anteriores. Tampoco incluyen cambios de interfaz, gráficos, motor ni la nueva traducción española.

La revisión no se limita a cambiar palabras: distingue las intenciones de las acciones ya realizadas en las frases de combate, recupera sujetos e instrucciones omitidos, mejora la naturalidad y conserva la forma de hablar de cada personaje. Algunas propuestas inglesas todavía exceden el espacio disponible y quedaron documentadas para una futura revisión, en lugar de forzar su integración.

### Cobertura de la traducción española

Se contabilizaron las **26.677 cajas de historia** y los **23.564 registros del inventario de combate**. El contador histórico de inserciones alcanza 49.668/50.241 (98,86 %); los 573 registros restantes corresponden a signos, campos vacíos o invocaciones dinámicas preservadas sin traducir. Por tanto, el inventario actual tiene **100 % de cobertura textual**, lo que no equivale a una certificación visual o de jugabilidad del 100 %. Algunas frases finales se compactaron dentro de los límites de su equivalente inglés; sus alternativas completas se conservan en los registros del proyecto.

### Mejoras conservadas de las versiones inglesas anteriores

- Ampliación de nombres de pilotos, unidades y armas, descripciones de habilidades y comandos Spirit, y mayor coherencia en Jack Smith, Taurus, Gaia Gundam, Murasame y las variantes de unidades transformables.
- Mejor ubicación de los nombres en Unit Stats y alineación de etiquetas Spirit, con los ajustes posteriores de escala de P11–P12. Heartbreaker Full Throttle conserva su nombre completo con una presentación menos comprimida; los nombres largos de unidades mantienen un origen izquierdo común y un margen derecho adecuado.
- P13 corrigió el encabezado amarillo **Type** que aparecía corrupto en la lista de armas (sobre los iconos P/Pc), habilitando el lector ASCII nativo existente. El encabezado corregido se comprobó visualmente en melonDS 1.1.
- Correcciones anteriores de NUNS, variantes de VF-171, Strike Freedom, Dancouga Nova MAXGOD, el arma Tail Kingdom Max de Talisman y otros nombres reportados.
- Corrección FB95 de marcadores dinámicos en el banco de combate 176, redistribución FB96 de 547 intervenciones de combate en los bancos 0 y 174 (eliminación de 581 saltos de línea adicionales), y etiquetas Enemy PU, All Foes e Iczer C/S de FB97. Se conservan las acciones Combine y Separate de Iczer.

## Instalación

1. **Haz una copia de seguridad** de tu archivo `.nds` japonés original y de cualquier partida `.sav` existente.
2. Extrae el ZIP del parcheador en una carpeta y abre `Super_Robot_Wars_L_0.9.1_ES_EN_Vocal.html` en un navegador compatible.
3. Selecciona tu **ROM japonesa original de Super Robot Wars L, sin modificar** (`.nds`). No selecciones un ZIP ni una ROM previamente parcheada.
4. Elige **English (0.9.1)** o **Español latinoamericano (0.9.1)** en la selección del idioma del juego. El selector superior solo modifica el idioma del parcheador.
5. Deja vacía la selección de música para conservar la banda sonora original o configura tus canciones siguiendo el tutorial de abajo.
6. Pulsa **Generar ROM parcheada** (o **Build patched ROM** en inglés) y descarga la ROM al finalizar. Abre el archivo generado en un emulador compatible o en tu propio hardware.
7. Para continuar una partida existente, usa una copia de seguridad; si el emulador o flashcart lo requiere, haz coincidir el nombre base de los archivos `.nds` y `.sav`.

**Importante:** Todos los parcheadores son acumulativos. Empieza siempre con la ROM japonesa original. **Nunca apliques el parche sobre 0.9.0, P13, P54, P55 ni ninguna otra versión previamente parcheada.** El parcheador verifica la ROM japonesa limpia y nunca sobrescribe el archivo de entrada.

### ROM requerida

| Propiedad | Valor |
| --- | --- |
| Referencia | Super Robot Wars L (Japón) |
| Tamaño | `134.217.728` bytes (128 MiB) |
| CRC32 | `82804748` |
| SHA-256 | `1bc8e2e0c3bc93eb10bcc189c829ee028590aa48b7f2e7cdb3a5723ee071f37f` |

El nombre del archivo puede variar, pero su contenido debe coincidir con el volcado verificado.

### Resultados esperados de 0.9.1 (música original)

| Propiedad | Edición inglesa | Edición en español latinoamericano |
| --- | --- | --- |
| Nombre sugerido | `Super_Robot_Wars_L_EN_0.9.1.nds` | `Super_Robot_Wars_L_ES_0.9.1.nds` |
| Tamaño | 128 MiB | 128 MiB |
| SHA-256 | `0a573ec6481c6f180c7ee9d7b89c0ecf6712a49d85156b16a620acf72d67e84a` | `cc034759e8bcd7fddf4dce1579f840e588aac4df1c10f156793c8450d7fc2936` |

Estas sumas de verificación corresponden únicamente a las compilaciones con música original. La música personalizada cambia el hash y puede aumentar el tamaño de la ROM. La opción japonesa con música no incluye las traducciones ni los cambios de paletas de P55.

## Música vocal y personalizada opcional

Puedes reemplazar hasta **20 temas compatibles** con tus propias pistas vocales o instrumentales. Los temas no seleccionados conservan su música original. La función es independiente del idioma de traducción; elige la edición japonesa si solo deseas música personalizada. No se incluye ni se requiere ningún paquete de canciones. Consulta el [catálogo de los 20 temas](BGM_CATALOG.md) de este repositorio para conocer las canciones y sus ID.

### ZIP de publicación y herramientas opcionales

- [Descargar ZIP v0.9.1](https://github.com/gabalva98-hub/-Super-Robot-Wars-L-Nds-English-Translation-AI-Assisted/releases/download/v0.9.1/SRWL_0.9.1_EN_ES_P55_Vocal.zip) — contiene **solo** `Super_Robot_Wars_L_0.9.1_ES_EN_Vocal.html`, el parcheador de traducción y música sin conexión.
- [SRWL_Music_Converter_P4.html](SRWL_Music_Converter_P4.html) — conversor independiente opcional para preparar pistas o ZIP reutilizables; **no está incluido en el ZIP del release**.
- [BGM_CATALOG.md](BGM_CATALOG.md) — lista de los 20 temas compatibles y sus ID.

Descarga el conversor por separado desde este repositorio si lo necesitas. Ambos HTML procesan los archivos localmente, sin subir la ROM ni las canciones.

### Método 1: agregar música directamente en el parcheador

1. Abre el parcheador, selecciona tu ROM japonesa limpia y el idioma del juego.
2. En la sección de música personalizada opcional, usa el selector de archivos individuales para agregar pistas MP3, WAV o KBGM.
3. Asigna cada archivo a uno de los temas disponibles. No asignes dos canciones al mismo tema. Puedes quitar canciones individuales o borrar la selección para restaurar los temas originales.
4. Genera la ROM. Los MP3/WAV se convierten automáticamente; los archivos KBGM válidos se utilizan directamente. Mantén abierta la pestaña y descarga el resultado.

### Alternativa: preparar un ZIP de música reutilizable

1. Descarga [SRWL_Music_Converter_P4.html](SRWL_Music_Converter_P4.html) por separado desde el repositorio, ábrelo en un navegador compatible y selecciona tus archivos MP3 o WAV.
2. Elige **KBGM** (recomendado, conserva el estéreo), KBGM mono para ahorrar espacio o WAV (más grande).
3. Revisa la asignación de cada tema, convierte las canciones y descarga `SRWL_Custom_Music.zip` (o los archivos individuales).
4. En el parcheador de L, importa el ZIP del conversor sin descomprimirlo, confirma las asignaciones y genera la ROM. No des por hecho que un ZIP de música preparado para K usa los mismos IDs de temas.

### Estéreo, tamaño y compatibilidad

- El conversor prepara la música a 22.050 Hz. Las pistas originales en estéreo pueden conservarlo con el formato recomendado; las pistas mono no se convierten en estéreo real. KBGM mono ahorra espacio.
- El conversor admite hasta 20 canciones, 128 MiB por archivo de entrada, 512 MiB de entrada total y 128 MiB de salida ZIP. El parcheador admite una capacidad de ROM de hasta 256 MiB. Usa menos canciones, pistas más cortas, mono o lotes pequeños si alcanzas los límites de memoria o tamaño.
- **Interrupciones ocasionales de audio:** La música personalizada puede quedar en silencio durante aproximadamente un segundo. Es una medida de recuperación intencional para evitar que se repitan indefinidamente los últimos dos segundos de audio. La reproducción debería reanudarse automáticamente; reporta silencios persistentes, bucles o bloqueos.
- La música personalizada sigue siendo experimental. Si aparecen problemas, vuelve a generar la ROM desde la japonesa original sin canciones personalizadas y conserva una copia de tu partida.

## Compatibilidad y pruebas

**Tester que completó una partida: Harrier Du Bois.** Terminó una versión anterior siguiendo las rutas Rescue the Mobile Suits, Defend JUDA, Help the Minerva y Patrol Space. Probó repetidamente los ataques combinados contra el jefe final y no reprodujo en esas pruebas el problema reportado del retrato/nombre incorrecto de Heero Yuy. Esto no certifica todas las rutas ni revisiones posteriores.

- Las pruebas anteriores en melonDS 1.1 abarcaron Unit Stats, alineación de Spirit, nombres largos de unidades, escala de nombres de armas y el encabezado Type. Los glifos españoles y determinadas cajas de historia se probaron en compilaciones diagnósticas anteriores.
- P52 llegó al menú principal, cargó una partida del capítulo 37, entró a Intermission y avanzó al escenario siguiente en melonDS.
- El coordinador del proyecto informó que la música personalizada y el ataque combinado de Goh y Anna funcionaron en P54. Los demás ataques combinados/de apoyo y las rutas de nombres dinámicos requieren más pruebas.
- El núcleo de construcción del HTML P55 reprodujo ambas salidas esperadas desde la ROM japonesa limpia. La construcción diagnóstica con música personalizada pasó en ambos idiomas, conservando los 107 recursos FAT ajenos a SDAT respecto a P55 sin música. Se confirmó el rechazo de P54 como entrada.
- **Pruebas de la publicación 0.9.1:** Las ROM reconstruidas desde el HTML final, con música original, coincidieron con los SHA-256 documentados en inglés y español. La reconstrucción diagnóstica con una pista WAV en español fue satisfactoria. Se corrigió el logo de Workshop con el recurso funcional del parcheador de K y la interfaz EN/ES se mostró sin errores de JavaScript en Chromium.
- Quedan pendientes la confirmación visual de la recoloración y la reproducción musical de P55, una partida completa de la nueva edición bilingüe, la comprobación de rutas adicionales y las pruebas en hardware real. La verificación binaria no sustituye las pruebas de jugabilidad.

## Limitaciones conocidas y reportes de errores

- Algunos nombres cortos, habilidades y etiquetas de interfaz siguen abreviados para ajustarse a sus áreas de visualización.
- Los nombres dinámicos, desplazamientos largos de combate, eventos de desbloqueo de ataques, ataques combinados/de apoyo y diálogos comprimidos requieren más pruebas visuales. Las últimas frases españolas respetan el espacio de su referencia inglesa, pero eso no elimina las limitaciones originales del renderizado.
- Algunas mejoras inglesas siguen pendientes por restricciones de espacio; se agradecen las revisiones editoriales y terminológicas adicionales.
- La recoloración de paletas de P55 es experimental; aún debe comprobarse el gráfico Critical durante el combate.
- Los estados de guardado instantáneo pueden no ser compatibles entre compilaciones. Conserva copias de las partidas normales y no sobrescribas tu única partida funcional.

Al reportar un problema, incluye la versión o compilación, el emulador o consola, el capítulo, la ruta, los pilotos o unidades involucrados y los pasos para reproducirlo. Una captura, video corto, partida normal relevante o volcado de error puede ayudar. **No incluyas archivos ROM ni BIOS en los reportes de errores.**

## Créditos

**Presentación y coordinación del proyecto:** Gyasuke.

### Testers

- **Harrier Du Bois** — Completó una partida de una versión anterior por las rutas Rescue the Mobile Suits, Defend JUDA, Help the Minerva y Patrol Space; probó repetidamente ataques combinados contra el jefe final.
- **Theoldnile** — Tester que proporcionó reportes de Super Robot Wars L.

Muchas gracias a ambos testers y a todos los que han proporcionado capturas, reportes de errores, partidas y comentarios. Su ayuda ha sido fundamental para mejorar esta traducción.

## Distribución

Esta es una **traducción de fans no oficial y sin fines comerciales**. No está afiliada, patrocinada ni respaldada por Bandai Namco ni por los titulares de los derechos originales. Todo el contenido original del juego, las marcas registradas y los personajes pertenecen a sus respectivos propietarios.

**El parche es gratuito. No debe venderse ni quedar detrás de un muro de pago.** Si pagaste a alguien por este parche, ese pago no fue autorizado por el proyecto.

El parcheador no distribuye ROMs, BIOS, partidas ni archivos de música comercial. Es tu responsabilidad obtener y usar tus propios archivos del juego conforme a las leyes aplicables.

---

¡Gracias por jugar **Super Robot Wars L** en inglés o español!