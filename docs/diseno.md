# Sistema de diseño de Brote

Este documento es la **fuente única** del aspecto y del comportamiento de la
interfaz de Brote. La web (`brote_web_react`) y el móvil (`brote_mobile_expo`)
lo implementan con los mismos valores; ninguna pantalla nueva se diseña desde
cero. Por qué se eligió así está en
[la decisión 0015](decisiones/0015-sistema-de-diseno-vidrio.md).

> **Para agentes**: antes de crear o cambiar una pantalla, lee este documento
> completo. Usa solo los tokens y componentes de aquí. Si una pantalla
> necesita algo que no existe, agrégalo **primero aquí** (token, componente o
> patrón), luego en los dos clientes, y después úsalo. Nunca escribas un color,
> una sombra o un tamaño de letra suelto en un componente.

## 1. Principios

1. **Vidrio sobre luz.** Las superficies son paneles translúcidos (vidrio
   esmerilado) sobre un fondo ambiental suave. El vidrio agrupa; el fondo
   respira. Nunca vidrio sobre vidrio más de dos niveles.
2. **Una acción principal por pantalla.** Un solo botón primario (índigo). El
   resto son secundarios, fantasmas o enlaces.
3. **El progreso es verde brote.** El lima se reserva para avance, aciertos y
   logros. No se usa para acciones ni para decorar.
4. **Calma y foco.** Mucho aire, poca tinta. Jerarquía con tamaño y peso, no
   con colores extra. Máximo dos colores fuertes visibles a la vez.
5. **Respuesta inmediata.** Todo lo que se toca responde: hover en web, presión
   (escala 0.98) en los dos, foco visible con teclado. Ninguna acción queda
   sin estado de "enviando".
6. **Accesible por defecto.** Texto con contraste ≥ 4.5:1 (3:1 en textos
   ≥ 18 px seminegritas), áreas táctiles ≥ 44 px, se respetan "reducir
   transparencia", "reducir movimiento" y el modo oscuro del sistema.

## 2. Tokens

Los nombres son los mismos en los dos clientes. Si cambias un valor, cámbialo
en los dos y en estas tablas.

| Tipo | Web (`src/estilos/tokens.css`) | Móvil (`src/constantes/tema.ts`) |
|---|---|---|
| Color | `var(--color-primario-suave)` | `useColores().primarioSuave` |
| Espacio | `var(--espacio-5)` | `espacio[5]` |
| Radio | `var(--radio-grande)` | `radio.grande` |
| Tipografía | `font: var(--texto-titulo1); letter-spacing: var(--espaciado-titulo1)` | `tipografia.titulo1` |
| Sombra | `var(--sombra-suave)` | `useSombras().suave` |
| Movimiento | `var(--duracion-rapida) var(--curva)` | `movimiento.rapido` |

### 2.1 Color

| Token | Claro | Oscuro | Uso |
|---|---|---|---|
| `primario` | `#4F46E5` | `#8B85FF` | Botón principal, enlaces, foco, selección |
| `primarioHover` | `#4338CA` | `#A29DFF` | Hover / presión del primario |
| `primarioSuave` | `#EEF0FF` | `rgba(139,133,255,0.16)` | Fondo de chips, opción seleccionada, resaltes |
| `sobrePrimario` | `#FFFFFF` | `#12103A` | Texto e iconos sobre `primario` |
| `brote` | `#65A30D` | `#A3E635` | Barras de progreso, iconos de acierto (no texto pequeño en claro) |
| `broteFuerte` | `#4D7C0F` | `#A3E635` | Texto de acierto/logro; fondo de insignias con texto blanco |
| `broteSuave` | `#ECFCCB` | `rgba(163,230,53,0.14)` | Fondo de "correcto", tarjetas de logro |
| `sobreBrote` | `#FFFFFF` | `#1A2E05` | Texto sobre `broteFuerte` |
| `progresoFin` | `#84CC16` | `#84CC16` | Final del degradado de la barra de progreso (empieza en `brote`) |
| `acento` | `#F97362` | `#FF8A7A` | Detalles cálidos: rachas, novedad, ilustración. Solo decorativo |
| `acentoSuave` | `#FFEDEA` | `rgba(255,138,122,0.14)` | Fondo de avisos cálidos |
| `error` | `#DC2650` | `#FF6B85` | Errores de campo y de envío, respuesta incorrecta |
| `errorSuave` | `#FDECEF` | `rgba(255,107,133,0.14)` | Fondo de campo con error y de avisos de error |
| `texto` | `#1E1B3A` | `#ECEBFA` | Texto principal |
| `textoSuave` | `#5B5878` | `#A9A6C9` | Texto secundario, etiquetas, metadatos |
| `textoTenue` | `#8784A3` | `#6E6B8F` | Solo marcadores de posición, iconos inactivos y, en el grafo de commits (F12), las líneas y el borde de los commits (3.5:1 sobre el vidrio, en los dos modos) |
| `borde` | `#E4E2F3` | `rgba(255,255,255,0.10)` | Separadores, bordes de campos |
| `bordeFuerte` | `#CFCCE8` | `rgba(255,255,255,0.18)` | Borde de botón secundario, campo en hover |
| `fondo` | `#F6F5FD` | `#0F0E1F` | Color base debajo del fondo ambiental |
| `vidrio` | `rgba(255,255,255,0.72)` | `rgba(30,28,58,0.62)` | Superficie de vidrio normal |
| `vidrioSuave` | `rgba(238,240,255,0.66)` | `rgba(46,42,92,0.55)` | Vidrio teñido (campos, zonas secundarias) |
| `vidrioOpaco` | `#FCFCFF` | `#1B1A33` | Sustituto del vidrio sin transparencia |
| `vidrioBorde` | `rgba(255,255,255,0.90)` | `rgba(255,255,255,0.10)` | Borde luminoso del vidrio |
| `fondoVisor` | `rgba(10,9,26,0.94)` | `rgba(10,9,26,0.94)` | Fondo del visor de una imagen (F13), igual en los dos modos |

**Código** (F03): el panel de código es oscuro también en modo claro, así que
estos tokens valen lo mismo en los dos modos. Contraste comprobado contra su
fondo: texto 15.2:1, agregado 9.6:1, eliminado 7.5:1, encabezado 7.5:1, tenue
7.6:1 (5.8:1 sobre la etiqueta del lenguaje) y cursor 11.9:1.

| Token | Valor | Uso |
|---|---|---|
| `codigoFondo` | `#16142E` | Fondo de `BloqueCodigo`, `CampoCodigo` y `PanelTerminal` |
| `codigoTexto` | `#ECEBFA` | Texto normal del código |
| `codigoAgregado` | `#BEF264` | Texto de una línea de diff que empieza con `+` |
| `codigoAgregadoFondo` | `rgba(163,230,53,0.16)` | Fondo de esa línea |
| `codigoEliminado` | `#FDA4AF` | Texto de una línea de diff que empieza con `-` |
| `codigoEliminadoFondo` | `rgba(255,107,133,0.16)` | Fondo de esa línea |
| `codigoEncabezado` | `#A29DFF` | Línea de diff que empieza con `@@` |
| `codigoTenue` | `#A9A6C9` | La carpeta antes del `$`, la etiqueta del lenguaje y el código de solo lectura (F12). 7.6:1 |
| `codigoCursor` | `#A3E635` | El cursor del campo de código y de la terminal, y el `$` ("cursor brote", F12). 11.9:1 |
| `codigoEtiquetaFondo` | `rgba(255,255,255,0.10)` | Fondo de la etiqueta del lenguaje (F12) |

**Fondo ambiental** (`fondoAmbiental`): debajo de todo, nunca detrás de texto
sin vidrio.

- Claro: `radial-gradient(ellipse at 0% 0%, rgba(167,160,255,0.38), transparent 55%), radial-gradient(ellipse at 100% 100%, rgba(163,230,53,0.22), transparent 50%), radial-gradient(ellipse at 100% 0%, rgba(249,115,98,0.12), transparent 45%), linear-gradient(160deg, #F7F6FE, #F2F6F8)`
- Oscuro: `radial-gradient(ellipse at 0% 0%, rgba(79,70,229,0.35), transparent 55%), radial-gradient(ellipse at 100% 100%, rgba(101,163,13,0.14), transparent 50%), linear-gradient(160deg, #12112A, #0D0C1A)`

**Portadas de curso** (`portada1` a `portada8`): degradado diagonal del color al
mismo color 18 % más claro, con la inicial en blanco. Todas con contraste
≥ 4.5:1 con el blanco. Se elige por el `id` del curso
(`indiceColorPortada`), igual en web y móvil.

| `portada1` | `portada2` | `portada3` | `portada4` | `portada5` | `portada6` | `portada7` | `portada8` |
|---|---|---|---|---|---|---|---|
| `#4F46E5` índigo | `#7C3AED` violeta | `#4D7C0F` brote | `#C2410C` coral | `#1D4ED8` azul | `#0F766E` turquesa | `#BE185D` frambuesa | `#475569` pizarra |

### 2.2 Tipografía

**Plus Jakarta Sans** (400, 500, 600, 700, 800). Web: Google Fonts en
`index.html`. Móvil: `@expo-google-fonts/plus-jakarta-sans`, cargada en el
layout raíz antes de ocultar el splash. Código: `--fuente-codigo` en la web
(`ui-monospace`, `Menlo`, ...) y `fuentes.codigo` en el móvil (Menlo en iOS,
`monospace` en Android).

| Token | Tamaño / interlínea | Peso | Espaciado | Uso |
|---|---|---|---|---|
| `display` | 34 / 40 | 800 | -1.2 | Título de bienvenida, resultado de lección |
| `titulo1` | 28 / 34 | 700 | -0.9 | Título de pantalla |
| `titulo2` | 22 / 28 | 700 | -0.5 | Título de sección, de tarjeta grande |
| `titulo3` | 18 / 24 | 600 | -0.2 | Título de tarjeta, de lección |
| `cuerpo` | 16 / 24 | 400 | -0.1 | Texto normal, campos |
| `cuerpoChico` | 14 / 20 | 400 | 0 | Descripciones en tarjetas |
| `nota` | 13 / 18 | 500 | 0 | Metadatos, ayudas, errores de campo |
| `etiqueta` | 13 / 18 | 600 | 0 | Etiquetas de campo |
| `boton` | 15 / 20 | 600 | -0.1 | Texto de botones |
| `seccion` | 11 / 14 | 700 | 1.4, mayúsculas | Encabezados pequeños ("LECCIONES") |
| `codigo` | 14 / 22 | 400 | 0 | Código, en la fuente monoespaciada |

En la web los tamaños van en `rem` (16 px = 1 rem).

**Proyector** (F17, solo web): la vista del proyector se lee a varios metros, así que tiene sus
propios tamaños. Contraste ≥ 7:1 en los dos modos; el proyector no usa vidrio.

| Token | Tamaño / interlínea | Peso | Espaciado | Uso |
|---|---|---|---|---|
| `proyector1` | 64 / 72 | 800 | -2 | El código de la sala, el tiempo, el lugar en el podio |
| `proyector2` | 40 / 48 | 700 | -1 | La consigna de una pregunta, el título de la sala |
| `proyectorCuerpo` | 28 / 36 | 500 | -0.3 | Opciones, texto de la teoría, nombres, conteos |

### 2.3 Espacio, radios y medidas

| Espacio | `1` | `2` | `3` | `4` | `5` | `6` | `7` | `8` | `9` |
|---|---|---|---|---|---|---|---|---|---|
| px | 2 | 4 | 8 | 12 | 16 | 20 | 24 | 32 | 48 |

| Radio | `chico` | `medio` | `grande` | `enorme` | `pildora` |
|---|---|---|---|---|---|
| px | 12 | 18 | 26 | 34 | 999 |

- Botones y chips: `pildora`. Campos: `medio`. Tarjetas y paneles: `grande`.
  Hojas y paneles de pantalla completa: `enorme`.
- Área táctil mínima: **44 px**. Botón normal: 52 px de alto; chico: 44 px.
- Ancho de lectura en la web: `anchoContenido` 1040 px; formularios: 420 px;
  reproductor de lecciones: `anchoLeccion` 680 px.
- Editor (solo web): `anchoPaleta` 240 px y `anchoInspector` 440 px. Por debajo
  de 1024 px, el lienzo apila sus tres zonas.
- En el móvil, margen lateral de pantalla: espacio `6` (20 px).
- Imágenes (F13): `mosaicoOpcion` 144 px, el mínimo de un mosaico de opción (en la web,
  rejilla de `minmax(144px, 1fr)`; en el móvil, tantas columnas de al menos 144 px como
  quepan y nunca menos de dos: en un teléfono de 360 px, dos de 154); `mosaicoElemento`
  88 px, los mosaicos de clasificar y ordenar y los lugares de ordenar con imagen;
  `miniatura` 48 px, las imágenes de la barra inferior; y `altoImagenMax`, la mitad del
  alto de la pantalla, el máximo de una imagen de la teoría o de la pregunta.

### 2.4 Sombras y desenfoque

| Token | Claro | Oscuro |
|---|---|---|
| `sombraSuave` | `0 8px 28px rgba(49,46,129,0.08)` | `0 8px 28px rgba(0,0,0,0.35)` |
| `sombraElevada` | `0 16px 44px rgba(49,46,129,0.14), 0 2px 6px rgba(49,46,129,0.05)` | `0 16px 44px rgba(0,0,0,0.5)` |
| `sombraBoton` | `0 8px 18px rgba(79,70,229,0.28)` | `0 8px 18px rgba(0,0,0,0.4)` |
| `brilloVidrio` | `inset 0 1px 0 rgba(255,255,255,0.9)` | `inset 0 1px 0 rgba(255,255,255,0.08)` |
| `desenfoque` | `blur(24px) saturate(160%)` | igual |

### 2.5 Movimiento

| Token | Valor | Uso |
|---|---|---|
| `rapido` | 140 ms | Hover, presión, color |
| `medio` | 220 ms | Aparecer avisos, cambiar de estado |
| `lento` | 360 ms | Entrada de pantallas, celebraciones |
| `curva` | `cubic-bezier(0.2, 0.8, 0.2, 1)` | Todas las transiciones |

- Presión: escala 0.98 y opacidad 0.9. Hover (web): sube 1 px y sombra
  elevada en tarjetas; opacidad 0.94 en botones.
- Con "reducir movimiento" se quitan escalas, desplazamientos y animaciones;
  quedan solo cambios de color.

## 3. Superficie de vidrio

`Superficie` es la base de tarjetas, paneles, barras y campos. Tiene tres
tonos:

| Tono | Claro | Uso |
|---|---|---|
| `normal` | `vidrio` + `vidrioBorde` + `brilloVidrio` + `sombraSuave` | Tarjetas, paneles, formularios |
| `suave` | `vidrioSuave` | Zonas secundarias dentro de un panel |
| `solido` | `vidrioOpaco` | Encima de contenido que se mueve (menús) |

Cómo se logra en cada plataforma:

- **Web**: `background: var(--color-vidrio)` + `backdrop-filter: var(--desenfoque)`.
  Con `@media (prefers-reduced-transparency: reduce)` o sin soporte de
  `backdrop-filter`, usa `--color-vidrio-opaco`.
- **iOS**: `GlassView` de `expo-glass-effect` (Liquid Glass nativo) cuando
  `isLiquidGlassAvailable()` y la persona no activó "Reducir transparencia".
- **Android y resto**: vista opaca con `vidrioOpaco`, mismo borde y sombra.

Las pantallas nunca deciden esto: usan `Superficie` y el componente resuelve.

## 4. Componentes

Existen con el mismo nombre y las mismas props en los dos clientes (web en
`src/componentes/<Nombre>/`, móvil en `src/componentes/<Nombre>.tsx`).

| Componente | Props clave | Notas |
|---|---|---|
| `Texto` (móvil) | `variante` (nombre de la tabla 2.2), `color` (nombre de color) | Todo texto del móvil; aplica Plus Jakarta Sans. En la web lo resuelven las variables `--texto-*` |
| `FondoAmbiental` | — | Web: en `body`. Móvil: envuelve cada pantalla (vista con `experimental_backgroundImage`) |
| `Superficie` | `tono`, `elevada` | Ver sección 3 |
| `Boton` | `variante` (`primario`, `secundario`, `fantasma`, `peligro`, `enlace`), `tamano` (`normal`, `chico`), `icono`, `iconoFinal`, `enviando`, `anchoCompleto`, `etiqueta` | Píldora. `enviando`: deshabilita y muestra indicador sin cambiar de ancho. Un texto que no cabe se corta con "…" en una línea (F04). `etiqueta` (F14): el nombre accesible cuando el texto visible no basta ("Escuchar" se anuncia "Escuchar la frase"); empieza con el texto visible |
| `CampoTexto` | `etiqueta`, `error`, `ayuda`, `icono` | Fondo `vidrioSuave`; foco: borde `primario` + halo de 3 px `primarioSuave`; error: borde y fondo de error, mensaje con icono debajo |
| `CampoContrasena` | igual que `CampoTexto` | Botón de ojo de 44 px dentro del campo |
| `Buscador` | `valor`, `buscando` | Icono de lupa, botón para limpiar, indicador a la derecha mientras busca |
| `Aviso` | `tono` (`info`, `exito`, `error`, `calido`), `titulo`, `accion` (móvil) | Banda con icono para mensajes generales de formulario y estados. El texto respeta los saltos de línea en los dos clientes (F14: el aviso de sin permiso lleva su segunda línea). `accion` (F14, en el móvil): lo que va debajo del texto, como el `Boton` `secundario` chico "Abrir ajustes" del aviso de sin permiso |
| `IndicadorCarga` | `etiqueta` | Anillo índigo; nunca un texto "Cargando…" solo |
| `EstadoVacio` | `icono`, `titulo`, `texto`, `accion` | Icono en círculo de vidrio, título y texto centrados |
| `ErrorCarga` | `mensaje`, `alReintentar` | `EstadoVacio` con icono de nube tachada y botón "Reintentar" |
| `Insignia` | `tono` (`neutro`, `primario`, `brote`, `acento`), `icono` | Píldora chica con icono para metadatos ("6 lecciones") |
| `PortadaCurso` | `idCurso`, `titulo`, `tamano` (`tarjeta`, `detalle`) | Degradado + inicial; brillo superior. `idPortada` (F13): con una imagen, `ImagenCurso` `cubrir` que llena la portada; mientras carga, el color de la generada sin la inicial; si no carga, la generada completa |
| `InsigniaCurso` | `insignia`, `tamano` (`lista`, `grande`) | La insignia de un curso completado (F08). La `PortadaCurso` del curso recortada en círculo (radio `pildora`) con borde de 3 px `acento`, de 64 px en `lista` y 96 px en `grande`; abajo a la derecha, un círculo `acento` del 40 % del tamaño con `Medal` en `sobrePrimario`. Si la portada no carga, la generada (como `PortadaCurso`). Nombre accesible: "Insignia de {título}". En `lista` va en una fila con el título (`cuerpo` seminegrita, 2 líneas) y "Ganada el {fecha}" (`nota` `textoSuave`); en `grande` va sola, centrada |
| `TarjetaCurso` | `curso`, `avance` | `Superficie` con portada, título (2 líneas), autor, descripción (3 líneas) e `Insignia` de lecciones. Web: portada arriba (16:9) en rejilla; móvil: portada cuadrada a la izquierda. Con `avance` (`{ completadas, total }`, F04), en lugar de la descripción y la insignia muestra `AvanceCurso`: es la tarjeta de "Mis cursos" y "Sigue aprendiendo" |
| `Marca` | `tamano` (`normal`, `grande`) | Ver "Marca" abajo |
| Encabezado (web, en `Layout`) | — | Píldora de vidrio pegajosa: `Marca` a la izquierda, `MenuCuenta` (avatar, nombre y menú) a la derecha. Entre los dos (F04), el enlace "Mi panel" con `LayoutDashboard`: tiene el aspecto del `Boton` `fantasma` chico (es un enlace, con estilos propios y los mismos tokens); la página activa lo pone en `primario`. En pantallas angostas queda solo el icono, con su nombre accesible |
| Barra de pestañas (móvil) | — | Fondo `Superficie` sólida con esquinas superiores `grande`, iconos Lucide (`Compass` Explorar, `BookMarked` Mis cursos, `UserRound` Cuenta), activa en `primario` |
| Volver (detalle) | — | `Boton` `enlace` chico con `ArrowLeft` y "Cursos"; regresa a la pantalla anterior con su estado |
| `BarraProgreso` | `actual`, `total`, `etiqueta`, `textoValor` | Barra de la lección (sección 6) y del avance de un curso. Web: `role="progressbar"` con `aria-label={etiqueta}` y `aria-valuetext={textoValor}`; móvil: `accessibilityRole="progressbar"` con las mismas etiquetas. Las dos props son opcionales (F04): sin ellas, "Progreso de la lección" y "Actividad {n} de {total}" (o "Lección completada") |
| `AvanceCurso` | `completadas`, `total` | Avance de un curso (F04): "{c} de {t} lecciones" (con `t = 1`, "lección") en `cuerpoChico` seminegrita y debajo `BarraProgreso` con `etiqueta` "Avance del curso" y `textoValor` "{c} de {t} lecciones completadas". Con el curso terminado, además una `Insignia` `brote` con `CircleCheck` "Curso terminado" |
| `BarraRespuesta` | `estado` (`neutro`, `correcto`, `incorrecto`), `titulo`, `detalle`, `textoBoton`, `deshabilitado`, `alPulsar`, `puntos` | Barra inferior fija de cada actividad, con el `Boton` primario a ancho completo. F17: sin `textoBoton` ni `alPulsar` no hay botón ("Respuesta enviada" en vivo) y Enter no hace nada; `puntos` (`{ ganados, racha }`, el juego al revelar) va debajo del título: "+{ganados} puntos" en `broteFuerte` ("+0" en `textoSuave`) y " · +{racha} de racha" en `textoSuave`. `correcto`: fondo `broteSuave`, título en `broteFuerte` con `CircleCheck`; `incorrecto`: fondo `errorSuave`, título en `error` con `CircleX`. Anuncia el cambio (`aria-live` / `accessibilityLiveRegion`) y, al dejar de ser `neutro`, pasa el foco al botón. El `detalle` se desplaza a partir de 11rem en la web y del 35 % del alto de la pantalla en el móvil; el título y el botón quedan fijos (F11). `enfocar` (F11, solo en la web, porque en el móvil no hay teclado): al ponerse en `true`, pasa el foco al botón. `codigo` (F12): un comando o el nombre de un commit, entre el título y el detalle, en `codigo` y sin panel (la barra ya tiene su color), respetando sus espacios y partiendo las líneas largas; va en la misma zona que el `detalle` y se desplaza con él. En el móvil, el anuncio lo lee entre el título y el detalle. `lineas` (F13): una lista de líneas cuyas partes son un texto o una imagen; cada imagen es una `MiniaturaImagen` seguida de su texto alternativo, en una fila. Va en la zona que se desplaza, como el `detalle`, y el anuncio lee el texto alternativo (o "Imagen") |
| `OpcionRespuesta` | `estado` (`normal`, `seleccionada`, `correcta`, `incorrecta`), `texto` o `simbolo`, `numero` (solo web), `deshabilitada`, `alElegir` | Opción de la sección 6 (radio). Con `simbolo`, mosaico cuadrado con el símbolo en `display`. `imagen` (F13): mosaico cuadrado (al menos `mosaicoOpcion`) con `MosaicoImagen` y los bordes y colores de siempre; el número (web) es una insignia de 22 px arriba a la izquierda y el icono de correcta o incorrecta, otra arriba a la derecha. Con un GIF, el `BotonPausa` es hermano del botón, no va dentro |
| `BloqueCodigo` | `codigo`, `lenguaje`, `diff` | Panel `codigoFondo`, radio `medio`, `codigo` 14/22. Una fila por línea; las de diff (`+`, `-`, `@@`) con sus colores. Se desplaza hacia los lados en vez de cortar líneas. `lenguaje` (F12): la etiqueta del lenguaje de `CampoCodigo`, arriba a la derecha (sin ella con `otro`). `diff` (F12, por defecto `true`): con `false`, todas las líneas se ven normales, sin colores de diff |
| `CampoCodigo` | `valor`, `alCambiar`, `lenguaje`, `soloLectura`, `etiqueta` (nombre accesible) | Campo de código del reto (F12). Panel `codigoFondo`, radio `medio`, con la etiqueta del lenguaje arriba a la derecha: píldora `codigoEtiquetaFondo` con el nombre en `nota` `codigoTenue` (sin ella con `otro`). El texto en `codigo` 14/22, `codigoTexto`, con el cursor `codigoCursor`; en solo lectura, `codigoTenue`. Sin corrector, autocorrección ni mayúsculas automáticas, y todo cambio pasa por `textoTecleado`, así que las comillas, `--` y `...` quedan como se escribieron. Nombre accesible: `etiqueta` y el lenguaje (si no es `otro`). **Web**: un `textarea` sin ajuste de línea (las líneas largas se desplazan hacia los lados), de al menos 6 filas y que crece con el código, con Tab, Mayús+Tab y Esc (sección 6, "Teclado"); debajo, "Tab agrega dos espacios. Para salir del campo, pulsa Esc y luego Tab." en `nota` `textoSuave`, enlazado como descripción del campo, que desaparece en solo lectura. Foco: anillo `primario` en el panel. **Móvil**: de 6 a 12 líneas y, con más, se desplaza por dentro |
| `PanelTerminal` | `salidaPrevia`, `carpeta`, `comando`, `alCambiar`, `alEnviar`, `soloLectura`, `salida` | Terminal simulada (F12). Panel `codigoFondo`, radio `medio`, `codigo` 14/22. Arriba, la salida previa en `codigoTexto`; luego la línea del comando: la carpeta en `codigoTenue`, `$` en `codigoCursor` y el comando, con el cursor `codigoCursor`, que pasa a la línea siguiente si no cabe; y debajo, `salida`. La salida previa y `salida` respetan sus saltos de línea, sangría y tabulaciones, y parten las líneas largas. Pulsar en cualquier parte del panel enfoca la línea (en el móvil, abre el teclado). Enter (la tecla de enviar en el móvil) llama a `alEnviar` solo con algo escrito. Nombre accesible: "Comando", con la carpeta como descripción. Foco: anillo `primario` en el panel |
| `DiagramaCommits` | `actividad`, `elegido`, `comprobado`, `alElegir` | Grafo de commits (F12), dentro de una `Superficie`, de izquierda a derecha con el acomodo de `acomodarGrafo`. Líneas de 2 px en `textoTenue`: rectas en la misma fila y con una curva al cambiar de fila. Cada commit es un botón de 44 px con un círculo de 40 y el nombre en `codigo`: normal, fondo `vidrioOpaco` y borde de 2 px `textoTenue`; elegido, borde `primario` y fondo `primarioSuave`; correcto e incorrecto, como las opciones (sección 6), con `CircleCheck` o `CircleX` de 16 px en la esquina. Las etiquetas van encima de su commit: cada rama, una píldora `primarioSuave` con el nombre en `codigo` `primario` ("HEAD → {rama}" si HEAD apunta a ella); HEAD suelto, una píldora `primario` "HEAD" en `sobrePrimario`. Si dos etiquetas de una fila se enciman, una sube un nivel. Cabe en el ancho disponible sin estirarse de más (separación entre columnas de 48 a 96 px); con letra grande, si no cabe, se desplaza hacia los lados. El nombre accesible de cada commit dice su nombre, sus padres, sus ramas y HEAD y su estado ("Commit c2, padre c1, elegido") |
| `TarjetaVolteable` | `frente`, `reverso`, `volteada`, `alVoltear` | Dos caras de `Superficie` elevada (mínimo 200 px), texto `titulo2` centrado; gira sobre el eje vertical en `lento` |
| `CampoEspacio` | `valor`, `alCambiar`, `estado` (`normal`, `correcto`, `incorrecto`), `esperada`, `etiqueta`, `deshabilitado` | Campo en línea con el texto, de radio `chico`; bordes y fondos como las opciones. `esperada` va a su lado en `nota` `broteFuerte` |
| `Dialogo` (web) | `abierto`, `titulo`, `texto`, `textoConfirmar`, `textoCancelar`, `alConfirmar`, `alCancelar` | `<dialog>` modal: `Superficie` sólida, radio `enorme`, título `titulo2`, botones `secundario` (cancelar, con el foco) y `peligro` (confirmar). Esc cancela. En el móvil, la misma confirmación es `Alert.alert` nativo, con cancelar como `cancel` y confirmar como `destructive` |
| `ResultadoLeccion` | `titulo`, `aciertos`, `preguntas`, `alVolver`, `guardado`, `alReintentar` | Fin de lección (sección 6). `guardado` (F04) es el estado del progreso, en una zona entre los aciertos y el botón que anuncia sus cambios (`aria-live="polite"` / `accessibilityLiveRegion="polite"`): `"guardando"` ("Guardando tu progreso…" en `nota` `textoSuave` con un indicador chico, y "Volver al curso" con `enviando`); `"guardado"` (`CircleCheck` y "Progreso guardado" en `nota` `broteFuerte`); `"error"` y `"sinConexion"` (`Aviso` `error` con su texto y `Boton` `secundario` chico "Reintentar" → `alReintentar`); `"noDisponible"` (`Aviso` `error` sin "Reintentar"). `insignia` (F08): la `InsigniaCurso` ganada con esta lección; entre los aciertos y la zona del guardado, `InsigniaCurso` `grande` y "¡Ganaste la insignia de {título}!" en `titulo3`, centrados, dentro de la zona que anuncia sus cambios |
| `ElementoRespuesta` | `texto`, `estado` (como `OpcionRespuesta`), `forma` (`tarjeta`, `compacta`), `marca`, `atenuada`, `resaltada`, `deshabilitada`, `etiqueta`, `alPulsar` | Elemento que se mueve o se une (F11). Los colores de `OpcionRespuesta`, con icono al comprobar. `tarjeta`: 56 px de alto, radio `medio`. `compacta`: 44 px, radio `medio` y no `pildora`, porque el texto puede ocupar varias líneas. `marca`: número en un círculo `primarioSuave`. En el móvil, con `marca`, el icono de correcto o incorrecto va chico (14 px) como insignia en la esquina superior derecha del círculo, sobre un círculo `vidrioOpaco`, y no al borde: en las columnas de emparejar no le quita ancho al texto. `atenuada`: opacidad 0.4. `resaltada`: borde `primario` y fondo `primarioSuave`, sin sombra. Respeta la sangría. En la web acepta `propsOrigen` y `propsDestino`; en el móvil se envuelve en `Arrastrable` y `DestinoArrastre`. `imagen` y `forma` `mosaico` (F13): cuadrado de `mosaicoElemento`, o del ancho de su columna en emparejar, con `MosaicoImagen`; la `marca` arriba a la izquierda y el icono arriba a la derecha. Con un GIF, el `BotonPausa` es hermano del elemento y no empieza el arrastre |
| `LugarElemento` | `numero`, `enLinea`, `estado` (`normal`, `correcto`, `incorrecto`), `esperada`, `resaltado`, `etiqueta`, `children` | Donde se coloca un `ElementoRespuesta` (F11). Vacío: borde punteado de 2 px en `bordeFuerte`. `numero`: lugar de ordenar, a la izquierda. `enLinea`: espacio del banco, dentro del texto. `esperada` va al lado en `nota` `broteFuerte`, como en `CampoEspacio`. En la web acepta `propsDestino`; en el móvil se envuelve en `DestinoArrastre`. `mosaico` (F13): vacío, mide `mosaicoElemento`, con su borde punteado |
| `ZonaElementos` | `titulo`, `resaltada`, `etiqueta`, `alPulsar`, `children` | `Superficie` `suave` que agrupa elementos: los sin colocar, el banco o una categoría (F11). Sigue visible aunque esté vacía. Con `titulo`, es una categoría: el título es el botón y toda la zona se puede pulsar. En la web acepta `propsDestino`; en el móvil se envuelve en `DestinoArrastre` |
| `TextoConEspacios` (móvil) | `texto`, `dibujarEspacio` | Dibuja las líneas de un texto con espacios, porque en el móvil no se puede poner una vista dentro de un `Text`. Lo usan completar espacios y banco de palabras (F11). En la web no hace falta: los espacios van dentro del texto |
| `CapaArrastre` (móvil) | `arrastre` | La copia flotante que sigue al dedo, con `pointerEvents="none"` y `sombraElevada`. La dibuja `MarcoActividad` fuera de su `ScrollView` (F11). En la web, esa copia la dibuja el navegador |
| `ImagenCurso` | `imagen`, `ajuste` (`contener`, `cubrir`), `quieta`, `pausada`, `etiqueta` | La base de toda imagen de un curso (F13): la trae con la sesión y reserva su lugar con la proporción de `ancho` y `alto`. Cargando: fondo `vidrioSuave`. No cargó: `ImageOff` de 24 px en `textoTenue` y la `etiqueta` (el texto alternativo) o "No se pudo cargar la imagen" en `nota` `textoSuave`, centrados. Un GIF anima salvo con `quieta` o `pausada`. Se vuelve a pedir sola (web: al cambiar de actividad; móvil: al volver la conexión) |
| `BotonPausa` | `pausada`, `alPulsar` | El de un GIF (F13): círculo de 44 px `vidrioOpaco` con `sombraSuave` e icono `Pause` o `Play` de 20 px en `texto`, en la esquina inferior izquierda, a espacio 3 del borde. Nombre: "Pausar animación" o "Reanudar animación". Nunca va dentro de otro botón |
| `ImagenAmpliable` | `imagen` | La imagen de la teoría y de la pregunta (F13): un botón con `ImagenCurso` `contener`, radio `medio`, tan ancho como la actividad o como la imagen (lo menor), sin pasar de `altoImagenMax`, centrado. Abre `VisorImagen`. Nombre: el texto alternativo o "Imagen", y que se puede ampliar. Con un GIF, su `BotonPausa`; con "reducir movimiento", empieza en pausa |
| `VisorImagen` | `imagen`, `abierto`, `alCerrar` | La imagen a pantalla completa (F13), sobre `fondoVisor`, `contener` con margen espacio 5, y "Cerrar" (`X`) arriba a la derecha con el aspecto de `BotonPausa`. Un GIF lleva su `BotonPausa`, en el estado que tenía. Se anuncia como "Imagen ampliada". Web: `<dialog>` modal; Esc y pulsar el fondo lo cierran y el foco vuelve a la imagen. Móvil: `Modal` con pellizcar (de 1 a 4 veces) y arrastrar; el botón de volver de Android lo cierra |
| `MosaicoImagen` | `imagen`, `quieta` | Cuadro con fondo `vidrioSuave` y `ImagenCurso` `contener` con relleno espacio 2 (F13). Llena el cuadro que le dé quien lo usa: lo que sobra se ve con su fondo, también detrás de un PNG transparente |
| `MiniaturaImagen` | `imagen` | `miniatura` (48 px), radio `chico`, fondo `vidrioOpaco`, `ImagenCurso` `contener` `quieta` (F13). Decorativa: el texto alternativo va a su lado |
| `BotonEscuchar` | `velocidad` (`normal`, `lenta`), `sonando`, `cargando`, `deshabilitado`, `alPulsar`, `etiqueta`, `tamano` | Escuchar y repetir (F14). `Boton` `secundario` con `Volume2` "Escuchar" o `Snail` "Más lento". Sonando: `Square` y "Detener". Cargando: un `IndicadorCarga` chico en lugar del icono, sin poder pulsarse. Nombre: "Escuchar la frase", "Escuchar la frase más lento" o "Detener". Con `etiqueta` (para "Escuchar mi grabación" y el audio del editor), ese texto y ese nombre, con `Volume2`. `tamano` como en `Boton` |
| `BotonGrabar` | `estado` (`listo`, `grabando`, `conGrabacion`), `segundos`, `deshabilitado`, `alPulsar` | F14. `Boton` `secundario` con `Mic` "Grabarme" (o "Volver a grabarme" con grabación); grabando, `Square` "Detener" y al lado "Grabando… 0:05 de 0:30" en `nota` `textoSuave`, con un punto de 8 px en `error` que late (`lento`); con "reducir movimiento", quieto. Nombre: "Grabarme", "Detener la grabación" o "Volver a grabarme". "Grabando" (al empezar) y "Grabación lista" (al terminar) se anuncian (`aria-live="polite"` / `accessibilityLiveRegion`, y en iOS `announceForAccessibility`) |
| `FraseEscuchar` | `frase`, `idioma`, `oculta` | La frase de escuchar y repetir (F14), en `titulo2`, centrada, partida en renglones sin cortarse (`overflow-wrap: anywhere` en la web). Marcada con `ETIQUETA_VOZ[idioma]` (web `lang`, iOS `accessibilityLanguage`) para que el lector de pantalla la lea con su voz de ese idioma. Oculta: "El texto aparece al comprobar." en `cuerpo` `textoSuave`, y la frase no se dibuja (tampoco está en el árbol de accesibilidad). Siempre como texto |
| `EstadoAudio` | `estado` (`noCargo`) | El audio que no cargó (F14): `VolumeX` de 20 px en `textoTenue` y "No se pudo cargar el audio" en `nota` `textoSuave`, en una fila, debajo de los botones. Se anuncia (`role="status"` / `accessibilityLiveRegion="polite"`) |
| Componentes de actividad (cambian, F17) | `enVivo` | Opcional; sin ella, cada actividad se porta como siempre. `enVivo` = `{ retroalimentacion, revelada, bloqueada, respuestaInicial, alResponder, volteada, puntos }`. **Preguntas** (las de `EN_VIVO_ACTIVIDAD` en `"pregunta"`): al pulsar "Comprobar" (en el examen, "Enviar respuesta") llaman a `alResponder` con la `RespuestaActividad` del contrato. `retroalimentacion` `"inmediata"` (ritmo propio): como en una lección, con "Continuar". `"alRevelar"` (clase guiada y juego): al comprobar, la actividad queda de solo lectura con su selección en `seleccionada` y la barra inferior `neutro` dice "Respuesta enviada", sin botón; con `revelada`, muestra el resultado como al comprobar en una lección, sin "Continuar" (y, en el juego, `puntos` en la barra); revelada sin haberla contestado, la respuesta correcta con "Respuesta correcta:", nunca "¡Correcto!". `"alTerminar"` (examen): como `"alRevelar"` con "Respuesta guardada", y nunca muestra el resultado. `bloqueada` (pausa o tiempo agotado): no se puede elegir, escribir ni mover nada, y "Comprobar" se deshabilita. `respuestaInicial`: ya la contestó (al volver a la sala): empieza en el estado de "enviada" (o de "revelada") con esa respuesta. **Contenido** (teoría y tarjeta): con `retroalimentacion` distinta de `"inmediata"` no tienen barra inferior (avanza el docente); la tarjeta obedece a `volteada` y no se voltea al pulsarla |
| `Temporizador` | `terminaEn`, `desfase`, `total`, `pausadaEn`, `examen`, `tamano` (`normal`, `proyector`) | El tiempo restante de una pregunta o de un examen (F17), con la hora del servidor: `terminaEn` en ms y `desfase` = hora del servidor − hora del dispositivo. Píldora `Superficie` con `Timer` de 20 px y el tiempo en `titulo3` (`0:12`; `12:30` en un examen) y, debajo, "Quedan 12 segundos" (o "Quedan 12 minutos") en `nota` `textoSuave`, que también es su nombre accesible. Bajo la píldora, una barra de 6 px, radio `pildora`, en `primario`, que se vacía (`total` es el tiempo completo, para calcularla). En los últimos 10 s: `AlarmClock`, número y barra en `error` y la nota "Últimos segundos": el color nunca es la única pista. `pausadaEn` (la hora de la pausa, del servidor; null sin pausa): `Pause`, "En pausa" y la barra quieta, con el tiempo que quedaba al pausar. Se anuncia (`aria-live="polite"` / `accessibilityLiveRegion` y en iOS `announceForAccessibility`) al aparecer y a los 60, 30, 10 y 5 s; con `examen` (el tiempo total), a los 30, 10, 5 y 1 min. Con "reducir movimiento", la barra cambia a saltos, sin transición. Sin `terminaEn` no se dibuja. `proyector` (solo web): el número en `proyector1` y la barra de 12 px |
| `EstadoSala` | `estado` (`espera`, `enviada`, `guardada`, `pausa`, `cerrada`, `reconectando`, `sinConexion`, `entregado`) | La banda de la vista del participante (F17): un `Aviso` `info` (en `sinConexion`, `calido`) con su icono y su texto: `Hourglass` "Esperando a que empiece…", `Send` "Respuesta enviada", `CircleCheck` "Respuesta guardada" (en `textoSuave`, nunca en `brote`: no dice si acertó), `Pause` "En pausa", `Lock` "Se acabó el tiempo de esta pregunta.", `RefreshCw` "Reconectando…" (gira en `lento`; quieto con "reducir movimiento"), `WifiOff` "Sin conexión. Seguiremos cuando vuelva." y `Flag` "Tu examen se entregó". Se anuncia al cambiar |
| `CampoCodigoSala` | `valor`, `alCambiar`, `alEnviar`, `error`, `deshabilitado` | El código de 6 dígitos (F17): `CampoTexto` (con su prop nueva `numerico`) con la etiqueta "Código de la clase", teclado numérico (`inputMode="numeric"` y `autoComplete="one-time-code"` en la web; `keyboardType="number-pad"` en el móvil), que quita al escribir lo que no sea dígito y no pasa de 6. El texto en `titulo2`, centrado y con espaciado de 4 px. Enter (o la tecla de enviar) con 6 dígitos llama a `alEnviar` |
| `PosicionPropia` | `lugar`, `total`, `puntos`, `racha`, `ultimos`, `tamano` (`normal`, `grande`) | El lugar del participante en un juego (F17): `Superficie` con `Trophy` en un círculo `primarioSuave`, "Lugar {lugar} de {total}" en `titulo2` (`display` en `grande`; sin `total`, a mitad del juego, "Lugar {lugar}"), "{puntos} puntos" en `cuerpo` y, con racha de 2 o más, `Insignia` `acento` con `Flame` "Racha de {racha}". `ultimos`: lo de la última pregunta, "+{n}" en `broteFuerte` o "+0" en `textoSuave`, con el bono de racha aparte ("+{b} de racha"). Se anuncia al cambiar |
| `VisorDiapositiva` | `idPresentacion`, `pagina`, `paginas`, `paginaMaxima`, `siguiendo`, `paginaPresentador`, `alCambiarPagina`, `alSeguir`, `tamano` (`normal`, `proyector`) | Una página del PDF de la sala (F17), con su proporción, radio `medio` y fondo `vidrioOpaco`. Cargando: el fondo con un `IndicadorCarga` chico. No cargó: `ImageOff` de 24 px y "No se pudo mostrar esta diapositiva" en `nota` `textoSuave`, con `Boton` `secundario` chico "Reintentar". Su nombre accesible es "Diapositiva {n} de {total}" seguido del texto de la página. Debajo, "{n} / {total}" en `nota` entre `ChevronLeft` y `ChevronRight` (botones `fantasma` de 44 px, hasta `paginaMaxima`). Sin `siguiendo`, arriba, un `Aviso` `info` "El presentador va en la diapositiva {n}" con `Boton` `secundario` chico "Seguir al presentador". Web: `canvas` con pdf.js y las flechas del teclado con el foco en el visor. Móvil: `WebView` con pdf.js y deslizar hacia los lados (el gesto es de la app, no de la `WebView`). `proyector` (solo web): la página llena la pantalla, sin controles |
| `ActividadEnVivo` | `paso`, `clave`, `enVivo`, `alContinuar` | Una actividad en una sala (F17): desofusca `paso.actividadOfuscada` con `clave` y monta el componente del registro (sección 6) con `enVivo`. Las imágenes se piden por la ruta de la sala (`ContextoImagenes`). Si no se puede desofuscar o el tipo no está en el registro: `ErrorCarga` "No se pudo mostrar esta actividad." sin "Reintentar" |
| `EscanerQR` (móvil) | `alLeer`, `alCancelar` | La cámara a pantalla completa (F17), con un marco cuadrado de 240 px de esquinas `vidrioBorde`, "Apunta al QR del proyector" en `cuerpo` sobre una `Superficie` `solido` arriba, y "Escribir el código" (`Boton` `secundario`) abajo. Lee solo QR: un enlace `…/vivo/{código}` o 6 dígitos solos. Uno que no es de una sala: `Aviso` `error` "Este QR no es de una sala de Brote." y sigue leyendo. Sin permiso: `Aviso` `info` "Brote no tiene permiso para usar la cámara. Puedes escribir el código." con `accion` "Abrir ajustes" |

### Editor (solo web)

El editor de cursos solo existe en la web (decisión 0003), así que estos
componentes, sus props y las medidas `anchoPaleta` y `anchoInspector` no tienen
par en el móvil. Es la única excepción a "el mismo nombre y las mismas props en
los dos clientes".

| Componente | Props clave | Notas |
|---|---|---|
| `CampoTexto` (cambia) | `maxLongitud`, `deshabilitado`, `invalido`, `codigo` | `invalido` (F11): marca el campo como inválido sin mensaje propio, cuando el error se muestra en otro lado. `codigo` (F12): en `--fuente-codigo` y sin corrector, como `CampoArea`. Solo en la web |
| `CampoArea` | `id`, `etiqueta`, `valor`, `alCambiar`, `error`, `ayuda`, `maxLongitud`, `filas`, `codigo`, `deshabilitado` | `CampoTexto` de varias líneas, con el mismo aspecto. Con `codigo`, en `--fuente-codigo`. Expone su `ref`, para escribir donde está el cursor |
| `CampoSelector` | `id`, `etiqueta`, `valor`, `opciones`, `textoVacio`, `alCambiar`, `error`, `ayuda`, `invalido`, `deshabilitado` | `<select>` nativo con el aspecto de `CampoTexto` (F11). `ayuda` e `invalido` (F12), como en `CampoTexto`: la ayuda va debajo, y `invalido` lo marca sin mensaje propio (el error de columnas del grafo va en un `Aviso`). `textoVacio` es opcional (F14): sin él no hay opción vacía, como en el "Idioma" del curso, que siempre tiene uno |
| `CampoConEspacios` | `id`, `valor`, `alCambiar`, `ayuda`, `error`, `maxLongitud`, `deshabilitado` | El campo de texto en letra de código con "Agregar espacio". Lo usan completar espacios y banco de palabras (F11) |
| `ListaEditable` | `filas`, `dibujarFila`, `alAgregar`, `alQuitar`, `textoAgregar`, `minimo`, `maximo`, `deshabilitada` | Filas con "Quitar" y un `Boton` `secundario` chico con `Plus` para agregar. La usan los puntos clave, las opciones y las respuestas aceptadas |
| `BotonesOrden` | `alSubir`, `alBajar`, `esPrimero`, `esUltimo`, `etiqueta` | "Subir" (`ChevronUp`) y "Bajar" (`ChevronDown`), de 44 px. En los extremos usan `aria-disabled`, no `disabled`, para no perder el foco |
| `TarjetaCursoAutor` | `curso` | `Superficie` con portada, título, `InsigniaEstadoCurso`, `Insignia` "Revisión no aprobada" si la hay, `Insignia` de lecciones y el texto de la acción: "Editar" en borrador y "Administrar" en los demás. Toda la tarjeta es un enlace al mapa |
| `TarjetaCursoRevision` | `curso` | Un curso en "Cursos en revisión" (decisión 0018). Como `TarjetaCursoAutor`: `Superficie` que es enlace a su revisión, con portada, título, autor en `primario`, descripción, `Insignia` de lecciones y de fecha de envío (`CalendarClock`), y abajo el texto de la acción "Revisar" |
| `InsigniaEstadoCurso` | `estado` | La `Insignia` de "Estado de un curso" (sección 5). La usan `TarjetaCursoAutor`, los datos del mapa y la pantalla de un curso que no se edita |
| `Aviso` (cambia) | `titulo`, `icono` | `titulo` en seminegrita sobre el texto. `icono` reemplaza al del tono. Solo en la web |
| `PaletaActividades` | `alAgregar`, `deshabilitada`, `arrastre` | Grupos en `seccion`, tipos como botones con icono. Sin registro: texto en `textoSuave`, icono en `textoTenue` e `Insignia` `neutro` "Próximamente" |
| `BloqueActividad` | `numero`, `etiqueta`, `icono`, `resumen`, `incompleta`, `seleccionado`, `alSeleccionar`, `alEliminar`, orden | `Superficie` con asa `GripVertical` y un `<button>` con número, tipo y resumen en una línea, hermano de los botones de orden y de "Eliminar". Seleccionado: borde `primario` y fondo `primarioSuave`. Incompleta: `Insignia` `acento` con `CircleAlert` |
| `VistaPrevia` | `actividad`, `idBloque`, `mensaje` | `Superficie` `suave` con "VISTA PREVIA" en `seccion` y "Reiniciar" (`RotateCcw`). Monta la actividad en `AmbitoActividad` |
| `Dialogo` (cambia) | `enviando` | Pone `enviando` en el botón de confirmar. Solo en la web |
| `Dialogo` (cambia, decisión 0018) | `varianteConfirmar`, `children` | `varianteConfirmar` `primario` cuando confirmar no pierde nada ("Aprobar"); por defecto `peligro`. `children` va entre el texto y los botones, para un campo (el motivo de "No aprobar") |
| `ResultadoLeccion` (cambia) | `textoVolver` | Por defecto, "Volver al curso". Solo en la web |
| `BarraRespuesta` (cambia) | — | Dentro de un `AmbitoActividad` va en línea, no fija. Solo en la web |
| `CampoImagen` | `id`, `etiqueta`, `valor`, `alCambiar`, `alElegirArchivo`, `error`, `soloFotos`, `conTextoAlternativo`, `deshabilitado` | El campo de una imagen (F13). Vacío: `Boton` `secundario` chico "Elegir imagen" con `ImagePlus` y la nota de formatos en `nota` `textoSuave`. Subiendo: un `IndicadorCarga` chico y "Subiendo imagen…". Con imagen: `ImagenCurso` de 96 px, "{ancho} × {alto} px · {peso}" en `nota`, "Cambiar" y "Quitar" (`fantasma` chico) y, con `conTextoAlternativo`, un `CampoTexto` "Texto alternativo" con su ayuda. El error, debajo, como en `CampoTexto`. El `<input type="file">` acepta `image/*` y está oculto |
| `VistaPortada` | `idCurso`, `titulo`, `portada` | La portada en el mapa (F13): dos `PortadaCurso` lado a lado, en tarjeta (16:9) y en detalle (cuadrada) |
| `PesoArchivos` | `peso`, `maximo`, `texto` | "{texto}: {x} de {máximo} MB" en `nota` `textoSuave` (F13, antes `PesoImagenes`); si pasa del máximo, en `error` con `CircleAlert`. Cuenta imágenes y audios (F14): "Archivos de esta lección" en el lienzo y "Archivos del curso" en el mapa |
| `CampoAudio` | `id`, `etiqueta`, `ayuda`, `valor`, `alCambiar`, `alElegirArchivo`, `error`, `mostrarErrores`, `deshabilitado` | El audio de la frase de escuchar y repetir (F14), como `CampoImagen`. Vacío: `Boton` `secundario` chico "Elegir audio" con `FileAudio` y la nota "MP3, M4A o WAV de hasta 30 segundos y 5 MB." en `nota` `textoSuave`. Subiendo: un `IndicadorCarga` chico y "Subiendo audio…". Con audio: un `BotonEscuchar` chico ("Escuchar", o "Detener" mientras suena), "0:04 · 86 KB" en `nota` y "Cambiar" y "Quitar" (`fantasma` chico; "Quitar" no pide confirmación). La ayuda va debajo, como en `CampoTexto`; el error, debajo de todo, con icono. El `<input type="file">` acepta `audio/*,.mp3,.m4a,.wav` y está oculto |
| `CampoCasilla` | `id`, `etiqueta`, `ayuda`, `valor`, `alCambiar`, `deshabilitado` | Una casilla (F14): `<input type="checkbox">` nativo de 20 px con `accent-color: primario`, la etiqueta a su derecha en `cuerpo`, la ayuda debajo como en `CampoTexto` (enlazada con `aria-describedby`) y el anillo de foco de la sección 7. Toda la fila mide al menos 44 px. "Mostrar el texto desde el inicio" |

### Aula en vivo del docente (solo web)

Crear y manejar salas, y el proyector, solo existen en la web (decisión 0003), así que estos
componentes no tienen par en el móvil, como los del editor.

| Componente | Props clave | Notas |
|---|---|---|
| `CodigoSala` | `codigo`, `enlace`, `tamano` (`panel`, `proyector`) | El código y el QR de una sala (F17). El código partido en dos grupos ("482 913") en `titulo1` (`proyector1` en `proyector`), con `Boton` `fantasma` chico `Copy` "Copiar enlace" en `panel`. El QR, SVG con `uqr`, en módulos `texto` sobre `vidrioOpaco` con margen de 4 módulos, de 160 px (`panel`) o 360 px (`proyector`), con nombre accesible "QR para entrar a la sala". El enlace, sin `https://`, en `nota` (`proyectorCuerpo` en `proyector`) |
| `ListaParticipantes` | `participantes`, `modo`, `alAccion` | Los participantes en el panel (F17). Una fila por cada uno, por número: punto de 8 px y "Conectado" o "Desconectado" en `nota` (el color no es la única pista), el nombre real en `cuerpo` y, si está oculto, `Insignia` `neutro` con `EyeOff` "Oculto como Participante {n}". Según el modo: `Check` "Contestó" (ritmo del docente), "Paso {n} de {t}" y "{a} de {p}" (ritmo propio), "Entregó" (examen), puntos (juego). A la derecha, `Boton` `fantasma` chico `Ellipsis` "Acciones para {nombre}" que abre un menú `Superficie` `solido`: "Ocultar nombre" / "Mostrar nombre", "Tiempo extra" (ritmo propio y examen: 0, 25, 50 o 100 %) y "Expulsar" (en `error`, con `Dialogo`). Vacía: "Todavía no entra nadie." en `textoSuave` |
| `BarraControlesDocente` | `vista`, `alOrden`, `enviando` | Los controles de la fase actual (F17), en una `Superficie` pegajosa abajo del panel. Un solo `Boton` primario, la acción que sigue: "Empezar" (`Play`), "Siguiente" (`ChevronRight`), "Revelar respuesta" (`Eye`), "Ver posiciones" (`Trophy`) o "Terminar sala" al final. Los demás, `secundario` chicos: "Anterior", "Saltar" (`SkipForward`), "Cerrar respuestas" (`Lock`), "Mostrar respuestas" (`ChartBar`), "Repetir pregunta" (`Repeat`), "Voltear" (`RotateCw`) y "Pausar"/"Reanudar" (`Pause`/`Play`). Solo aparecen los que valen en ese modo y fase (spec, "Controles del docente"). `enviando`: el botón pulsado con indicador y los demás deshabilitados. Al cambiar de fase, el foco pasa al primario |
| `DistribucionRespuestas` | `actividad`, `distribucion`, `revelada`, `tamano` (`panel`, `proyector`) | Cómo contestaron (F17). "{c} de {n} contestaron" con `Users`. En opción múltiple y grafo de commits, una barra por opción, en el orden del autor: el texto (o la miniatura) de la opción, una barra de 12 px (24 en `proyector`) en `primario` proporcional y "{n} · {p} %". Con `revelada`, la correcta en `broteFuerte` con `CircleCheck` y "Correcta", y las demás en `textoTenue`. En los demás tipos, una sola barra de aciertos ("{p} % acertó") y, con `revelada`, "Respuesta correcta:" y la respuesta en texto, como en `BarraRespuesta` |
| `TablaPosiciones` | `posiciones`, `maximo`, `tamano` (`panel`, `proyector`) | Los primeros lugares del juego (F17). Una fila por lugar: el número en un círculo (`primario` el 1.º, `primarioSuave` los demás), el nombre (ya con "Participante {n}" si está oculto), los puntos a la derecha y, con racha de 2 o más, `Flame` con el número. `maximo` filas (5 en el proyector; todas en el panel). Las filas entran de abajo hacia arriba en `medio`; con "reducir movimiento", sin animación |
| `Podio` | `posiciones` | El final del juego en el proyector (F17): los 3 primeros en columnas de vidrio opaco de alto 100 %, 72 % y 52 % (el 1.º al centro), con `Trophy`, el lugar en `proyector1`, el nombre en `proyector2` y los puntos. Aparecen del 3.º al 1.º en `lento`; con "reducir movimiento", todos a la vez y sin desplazamiento. Con menos de 3 participantes, solo los que hay |
| `TarjetaSala` | `sala` | Una sala en "En vivo" del Estudio (F17). `Superficie` que es enlace: el título en `titulo3`, `Insignia` del modo (`Radio` Clase guiada, `Gamepad2` Juego, `Footprints` Ritmo propio, `ClipboardCheck` Examen), `Insignia` del estado (`neutro` "En espera", `primario` "En curso", `acento` "En pausa", `neutro` `Flag` "Terminada"), el aula u organización si tiene, "{n} participantes" y la fecha en `nota`. Abre el panel; terminada, sus resultados |
| `TarjetaPresentacion` | `presentacion`, `alBorrar` | Una presentación (F17). `Superficie` con `Presentation` en un círculo `primarioSuave`, el título en `titulo3`, "{n} páginas · {peso}" en `nota` y `Boton` `fantasma` chico "Borrar" (con `Dialogo`; con `aria-disabled` y la nota "La usa una sala sin terminar" si está en uso) |
| `CampoPdf` | `id`, `valor`, `alElegir`, `estado` (`vacio`, `leyendo`, `listo`, `subiendo`), `error` | El PDF al subir una presentación (F17), como `CampoImagen`. Vacío: `Boton` `secundario` chico `FileUp` "Elegir PDF" y "PDF de hasta 25 MB y 200 páginas." en `nota`. Leyendo: `IndicadorCarga` chico "Leyendo el PDF…". Listo: la página 1 (160 px de ancho) con "{n} páginas · {peso}" y "Cambiar". Subiendo: "Subiendo…". El error debajo, como en `CampoTexto`. Debajo de todo, la ayuda de cómo exportar a PDF desde PowerPoint, Keynote y Google Slides en `nota` `textoSuave`. El `<input type="file">` acepta `application/pdf,.pdf` y está oculto |
| `PasoLinea` | `numero`, `paso`, `tiempo`, `alCambiarTiempo`, `alQuitar`, orden, `error` | Un paso de la línea de tiempo al armar una sala (F17), como `BloqueActividad`: `Superficie` con el número, el icono (`Presentation` diapositiva, o el de su tipo, sección 6), "Diapositiva {n}" o el tipo y el inicio de su texto, el título de la lección en `nota`, un `CampoSelector` chico de tiempo ("Sin límite", 10 s … 5 min) en las preguntas, `BotonesOrden` y "Quitar" (`fantasma` chico). Con `error`, borde `error` y el mensaje debajo |
| `TablaResultados` | `columnas`, `filas`, `orden` | Una tabla de resultados (F17): `<table>` dentro de una `Superficie`, encabezados en `seccion`, filas de 44 px separadas por `borde`, números a la derecha. Se desplaza hacia los lados en pantallas angostas. Los porcentajes van con número y una barra de 6 px |

**Iconos**: [Lucide](https://lucide.dev), `lucide-react` en la web y
`lucide-react-native` en el móvil. Trazo 2, tamaño 20 (16 en insignias, 24 en
pestañas). Los iconos acompañan texto; un icono solo lleva
`aria-label` / `accessibilityLabel`.

**Marca**: un brote de dos hojas (icono `Sprout` de Lucide) en un círculo con
degradado índigo → violeta, seguido de "Brote" en `titulo3` peso 800.

## 5. Patrones de pantalla

- **Estructura**: `FondoAmbiental` → contenido. En la web, `Encabezado` arriba y
  el contenido centrado a `anchoContenido`. En el móvil, área segura y margen
  espacio `6`.
- **Título de pantalla**: `titulo1`, con una línea de `textoSuave` debajo si
  hace falta explicar algo.
- **Formularios (Entrar, Crear cuenta)**: tarjeta `Superficie` centrada de
  420 px en la web; en el móvil, la marca arriba y la tarjeta ocupando el
  ancho. Campos con espacio `5` entre sí, botón principal a ancho completo, enlace
  secundario debajo.
- **Listas de tarjetas**: rejilla en la web (`repeat(auto-fill, minmax(300px, 1fr))`,
  separación espacio `6`); lista vertical en el móvil (espacio `5`).
- **Estados**: cada pantalla que pide datos tiene los cuatro: cargando
  (`IndicadorCarga` centrado), vacío (`EstadoVacio`), error (`ErrorCarga`) y
  con datos. Al recargar con datos en pantalla, los datos se quedan y se
  atenúan (opacidad 0.55); nunca se reemplazan por el indicador.
  - **Recarga al volver** (móvil, F04): al volver a una pantalla que quedó
    montada (el detalle del curso, "Mis cursos"), se pide otra vez sin
    indicador ni atenuación. Si falla, los datos se quedan y aparece encima
    el `Aviso` de error (o de sin conexión) con "Reintentar", igual que
    cuando falla deslizar hacia abajo.
- **Detalle del curso con progreso** (F04): si el curso tiene lecciones,
  debajo de la descripción y antes de "Lecciones" va una `Superficie` con
  `AvanceCurso` y, si queda alguna lección sin completar, el `Boton`
  primario "Empezar: 1. {título}" / "Continuar: {n}. {título}" con
  `iconoFinal` `ArrowRight` (en el móvil, a ancho completo). Abre la primera
  lección sin completar en el orden del curso. Con el curso terminado no hay
  botón.
- **Lección completada en la lista** (F04): el círculo del número pasa a
  `broteSuave` con el número en `broteFuerte`, y antes de la flecha van un
  `CircleCheck` `broteFuerte` y, si la lección tiene preguntas, "{a} de {p}
  aciertos" en `nota` `textoSuave`. El color no es la única pista: el icono
  y el nombre accesible, "{n}. {título}, completada" y, si hay, ", {a} de
  {p} aciertos".
- **Página personal** ("Mi panel", web, F04): título `titulo1` y una sección
  por bloque, con su título en `seccion` ("Sigue aprendiendo") y sus propios
  estados (cargando, vacío, error, con datos). Las tarjetas van en la
  rejilla de "Listas de tarjetas". Cada feature que agregue un bloque suma
  su sección. "Cursos que creé" (F05) lleva "Nuevo curso" (`Boton` primario
  chico con `Plus`) a la derecha de su título. "Cursos en revisión" (decisión
  0018) solo la ve un administrador y va primero; al volver de una revisión, lo
  que pasó se dice en un `Aviso` bajo su título (`exito` o `error`).
- **Revisión de un curso** (web, decisión 0018): el diseño del detalle del curso. Arriba,
  `Boton` `enlace` chico "Mi panel" con `ArrowLeft` y un `Aviso` `info` que dice que
  está en revisión y que probar no cuenta como progreso. El encabezado agrega
  `Insignia` "Da insignia" (`Medal`) si la da y la fecha de envío. Cada lección dice
  "Probar" en `primario` y abre `ProbarLeccion` a pantalla completa, con "Volver a la
  revisión". Al final, una `Superficie` "Decisión" con su ayuda y, a la derecha,
  "No aprobar" (`secundario`, `X`) y "Aprobar" (primario, `Check`), cada uno con su
  `Dialogo`; el de "No aprobar" lleva `CampoArea` "Motivo (opcional)".
- **Estado de un curso** (F05, F06): "Borrador" con `Insignia` `neutro` y
  `PencilLine`; "En revisión" con `Insignia` `acento` y `Hourglass`; "Publicado"
  con `Insignia` `primario` y `Globe`. Aparte del estado, "Revisión no aprobada"
  con `Insignia` `acento` y `MessageSquareWarning`. El lima no se usa aquí: no es
  un avance del alumno.
- **Mapa del curso** (web, F05): arriba, `Boton` `enlace` chico "Mi panel" con
  `ArrowLeft`. Una `Superficie` con los datos del curso y otra con las
  lecciones. "Guardar cambios" es el `Boton` primario de la pantalla; "Nueva
  lección" y "Agregar", `secundario`; el "Eliminar" de cada lección, `fantasma`
  chico. "Eliminar curso" al final, como `Boton` `peligro`. A su lado, "Enviar a
  revisión" (F06), `Boton` primario con `Send`; debajo, con cambios sin guardar, la
  nota en `nota` `textoSuave`. Una lección vacía marcada cambia "Sin actividades" por
  una `Insignia` `acento` con `CircleAlert`. El rechazo es un `Aviso` `calido` con
  `MessageSquareWarning`, arriba de los datos.
- **Curso que no se edita** (web, F06): el mapa de un curso en revisión o publicado.
  Arriba, `Boton` `enlace` chico "Mi panel" con `ArrowLeft`. Una `Superficie` con
  `PortadaCurso`, el título en `titulo1`, `InsigniaEstadoCurso`, el mensaje en
  `titulo3`, el texto en `textoSuave` y los botones en fila: "Retirar de revisión"
  (`secundario`, `Undo2`), "Ver curso" (primario, `Eye`) y "Retirar del catálogo"
  (`secundario`, `EyeOff`).
- **Lienzo de la lección** (web, F05): fuera del marco común. Barra superior
  `Superficie` pegajosa con "Volver al curso", el título, "Cambios sin guardar"
  o "Lección guardada" en `nota`, "Probar lección" (`secundario`, `Play`) y
  "Guardar lección" (primario). Debajo, una rejilla de `anchoPaleta`, el resto y
  `anchoInspector`.
- **En vivo del Estudio** (web, F17): la pestaña "En vivo" (`Radio`) del Estudio, con dos
  secciones con su título en `seccion` y sus propios estados: "Salas", con "Nueva sala" (`Boton`
  primario chico con `Plus`) a la derecha del título y `TarjetaSala` en la rejilla de "Listas de
  tarjetas", y "Presentaciones", con "Subir presentación" (`secundario` chico con `FileUp`) y
  `TarjetaPresentacion`. "Subir presentación" abre un `Dialogo` (`varianteConfirmar` `primario`,
  "Guardar") con `CampoPdf` y `CampoTexto` "Título". En la tarjeta de cada aula, "Clase en vivo"
  (`secundario` chico con `Radio`).
- **Armar una sala** (web, F17), en el marco: arriba, `Boton` `enlace` chico "Estudio" con
  `ArrowLeft`. Una `Superficie` "Datos" (título, modo como cuatro opciones de radio con su
  icono y una línea que lo explica, aula y organización); una "Contenido" con dos columnas (dos
  filas en pantallas angostas): "Del curso" (`CampoSelector` del curso y sus lecciones, cada una
  con "Agregar lección" y sus actividades con "Agregar"; las que no sirven, con `Insignia` `neutro`
  "No disponible en vivo" y sin botón) y "De la presentación" (`CampoSelector` y "Agregar
  diapositivas" de la N a la M); una "Línea de tiempo" con los `PasoLinea` y, con "Contar como
  avance del curso", un `Aviso` `info` con las lecciones que cuentan y las que no; y una
  "Opciones" con los tiempos y las casillas del modo (`CampoCasilla`). Al final, "Crear sala"
  (primario) con los errores generales en un `Aviso` encima.
- **Panel de la sala** (web, F17), fuera del marco, como el lienzo: barra superior `Superficie`
  pegajosa con "Estudio" (`enlace` chico, `ArrowLeft`), el título, las `Insignia` de modo y
  estado, el código en `titulo3`, "Abrir proyector" (`secundario` chico, `MonitorPlay`) y
  "Terminar sala" (`peligro` chico, `Flag`, con `Dialogo` "¿Terminar la sala?", "Todos pasarán a
  su pantalla final y el código dejará de servir."). Debajo, una rejilla del resto y
  `anchoInspector`: a la izquierda, el paso actual (como lo ve el proyector, en chico), con el
  `Temporizador` y `DistribucionRespuestas` (o `TablaPosiciones`), y `BarraControlesDocente`
  abajo; a la derecha, `ListaParticipantes`. En espera, a la izquierda `CodigoSala` `panel` y
  "Empezar". A ritmo propio, a la izquierda `ListaParticipantes` a todo el ancho con el avance de
  cada uno. Reconectando: `Aviso` "Reconectando…" bajo la barra y los controles deshabilitados.
- **Proyector** (web, F17), fuera del marco y a pantalla completa (`Boton` `fantasma` chico
  `Maximize` "Pantalla completa", que se esconde en ella): fondo `fondo` sin el ambiental,
  `Superficie` `solido` y los tokens `proyector*`. Arriba a la izquierda, `Marca` y el título;
  arriba a la derecha, siempre, el enlace y el código en `proyectorCuerpo`, para quien llega
  tarde. En el centro, según la fase: **espera**, "Entra con el código" en `proyector2`,
  `CodigoSala` `proyector` y "{n} participantes" con los nombres como `Insignia` grandes que
  aparecen al entrar (sin animación con "reducir movimiento"); **diapositiva**, `VisorDiapositiva`
  `proyector`; **teoría**, su título y texto en `proyectorCuerpo` (y su código en `BloqueCodigo`
  a 24 px); **tarjeta**, `TarjetaVolteable` grande; **pregunta**, "Pregunta {n} de {t}" en
  `seccion`, la consigna en `proyector2`, en opción múltiple sus opciones numeradas (como
  `OpcionRespuesta` sin interacción) y, a la derecha, `Temporizador` `proyector` y "{c} de {n}
  contestaron"; **revelada**, `DistribucionRespuestas` `proyector`; **posiciones**,
  `TablaPosiciones` `proyector`; **pausa**, encima de todo, `Pause` y "En pausa" en `proyector2`;
  **ritmo propio y examen**, el código y "{x} de {n} terminaron" con una `BarraProgreso` gruesa,
  sin preguntas; **terminada**, `Podio` (juego) o "¡Gracias por participar!" en `proyector1`.
  Nunca muestra la respuesta antes de revelar. Se anuncia cada cambio de fase.
- **Unirse** (web y móvil, F17): la tarjeta de "Formularios" con "Unirse a una clase" en
  `titulo1`, "Escribe el código que ves en el proyector." en `textoSuave`, `CampoCodigoSala` y
  "Entrar" (primario a ancho completo, deshabilitado hasta tener 6 dígitos). En el móvil, debajo,
  "Escanear QR" (`secundario` a ancho completo, `ScanLine`), que abre `EscanerQR`. En la web, el
  encabezado lleva "En vivo" (`Radio`) entre "Mi panel" y el menú de la cuenta, con el aspecto
  del enlace "Mi panel"; en el móvil, "Unirse a una clase" (`Boton` `secundario` chico con
  `QrCode`) va a la derecha del título de "Explorar". Los dos, solo si la instancia tiene el aula
  en vivo.
- **Vista del participante** (web y móvil, F17), fuera del marco, como la lección: barra superior
  con la X (`Boton` `fantasma` chico "Salir de la sala"), el título de la sala en `nota`, la
  `BarraProgreso` ("Paso {n} de {t}", o "Pregunta {n} de {t}" en las preguntas) y, en un examen,
  el `Temporizador` del tiempo total. Debajo, `EstadoSala` si aplica, el `Temporizador` de la
  pregunta y el paso: `VisorDiapositiva` o `ActividadEnVivo`. En el juego, al revelar, la barra
  inferior lleva también los puntos ganados, y en "posiciones" se ve `PosicionPropia`. Al final:
  `ResultadoLeccion` sin `guardado`, con el título de la sala y "Volver" (clase y ritmo propio),
  `PosicionPropia` `grande` (juego) o, en el examen, "Tu examen se entregó" o la lista de sus
  preguntas con su resultado (`CircleCheck` o `CircleX` y el texto de la respuesta correcta).
  Salir con la X durante un examen pide confirmación ("¿Salir del examen?", "El tiempo sigue
  corriendo.", "Seguir aquí", "Salir"); en los otros modos, no.
- **Resultados de una sala** (web, F17), en el marco: "Estudio" (`enlace` chico), el título en
  `titulo1` con sus `Insignia` de modo y fecha, y dos `Superficie` con `TablaResultados`: "Por
  participante" y "Por pregunta" (de la más fallada a la menos), cada una con "Exportar CSV"
  (`secundario` chico, `Download`) a la derecha de su título.
- **Errores de campo** debajo del campo, en `nota` color `error`, con icono.
  **Errores generales** en un `Aviso` arriba del botón principal.

## 6. Actividades interactivas (F03 en adelante)

El reproductor de lecciones es la parte más importante de Brote. Estas reglas
son la base para todas las actividades; cada spec de actividad las concreta.

- **Pantalla de lección**: barra superior con botón de cerrar (X) y una
  **barra de progreso** gruesa (10 px, radio `pildora`, relleno `brote` con
  degradado a `#84CC16`) que avanza con animación `medio`.
- **Consigna** en `titulo2`; el contenido de la actividad en `Superficie`.
- **Opciones** (opción múltiple, emparejar, ordenar): tarjetas de vidrio de
  al menos 56 px de alto con borde de 2 px. La opción múltiple usa
  `OpcionRespuesta`; emparejar y ordenar, `ElementoRespuesta`.
  - Normal: borde `borde`. Hover: borde `bordeFuerte`.
  - Seleccionada: borde `primario`, fondo `primarioSuave`, sombra elevada.
  - Correcta: borde `broteFuerte`, fondo `broteSuave`, icono de palomita.
  - Incorrecta: borde `error`, fondo `errorSuave`, icono de X y una sacudida
    horizontal de 6 px (sin ella con "reducir movimiento").
- **Comprobar**: botón primario a ancho completo, fijo abajo sobre una
  `Superficie` (barra inferior), deshabilitado hasta que haya respuesta.
- **Retroalimentación**: al comprobar, la barra inferior cambia a `broteSuave`
  ("¡Correcto!" en `broteFuerte` con icono) o `errorSuave` (la respuesta
  correcta en texto), y el botón pasa a "Continuar".
- **Terminal simulada y código**: panel oscuro fijo `codigoFondo` (`#16142E`)
  con texto `codigo` 14/22 (`ui-monospace`) y el cursor brote, `codigoCursor`,
  también en modo claro.
- **Fin de lección**: pantalla de resultado con `display`, insignias de logro
  en `broteSuave` y una celebración breve (`lento`), sin sonido por defecto.
  En F03 (`ResultadoLeccion`): icono `PartyPopper` en un círculo `broteSuave`
  que crece con un rebote, "¡Lección completada!" en `display`, el título de
  la lección en `titulo3`, una `Insignia` `brote` "Acertaste {a} de {p}" (si
  la lección tiene preguntas) y "Volver al curso" como botón primario.
- **Teoría**: título en `titulo2`, párrafos en `cuerpo`, `BloqueCodigo` y los
  puntos clave como lista con un `Check` `brote` por punto.
- **Tarjeta de memoria**: `TarjetaVolteable` y, debajo, "Toca la tarjeta para
  voltearla" en `nota` `textoSuave` con `RotateCw`, que desaparece al primer
  giro. "Continuar" se habilita al voltearla por primera vez.
- **Completar espacios**: el texto en una `Superficie`, respetando saltos de
  línea y sangría, con un `CampoEspacio` en cada espacio. Al comprobar, junto
  a cada espacio incorrecto aparece la respuesta esperada, y la barra inferior
  muestra el texto completo con las respuestas.
- **Pregunta abierta**: campo de varias líneas con el aspecto de
  `CampoTexto`. Al comprobar queda de solo lectura y aparece una `Superficie`
  `suave` con "SOLUCIÓN DE REFERENCIA" en `seccion` y la solución; luego
  "¿La tuviste bien?" con "La tuve bien" y "No la tuve" (`Boton`
  `secundario`). La barra inferior dice "¡Correcto!" o "A repasar".
- **Emparejar** (F11): dos columnas iguales de `ElementoRespuesta` `tarjeta`, lado a
  lado también en el móvil. La pareja se ve por su `marca`.
- **Clasificar** (F11): `ZonaElementos` con los elementos sin colocar y, debajo, una
  por categoría. Las categorías se acomodan solas: lado a lado si caben al menos
  14rem, una debajo de otra si no.
- **Ordenar** (F11): los `LugarElemento` numerados en columna y, debajo, una
  `ZonaElementos` con los `ElementoRespuesta` `tarjeta`.
- **Banco de palabras** (F11): el texto en una `Superficie`, con un `LugarElemento`
  `enLinea` en cada espacio y, debajo, una `ZonaElementos` con las fichas.
- **Reto de código** (F12): la consigna y `CampoCodigo`. Al comprobar, el campo queda
  de solo lectura y aparece una `Superficie` `suave` con "SOLUCIÓN DE REFERENCIA" en
  `seccion` y `BloqueCodigo` con `lenguaje` y `diff={false}`; luego la autoevaluación,
  como la pregunta abierta. La barra inferior dice "¡Correcto!" o "A repasar".
- **Terminal simulada** (F12): la consigna y `PanelTerminal`. Al comprobar, el comando
  queda fijo en su línea. Al acertar, la salida va en el panel, debajo del comando, y la
  barra dice "¡Correcto!"; al fallar, la barra lleva "Respuesta correcta:", el comando
  esperado en `codigo` y la pista en `detalle`.
- **Grafo de commits** (F12): la consigna y `DiagramaCommits`. Los commits se eligen como
  opciones; al comprobar se marcan como ellas. La barra inferior lleva el nombre del
  commit correcto en `codigo` (si falló) y la explicación en `detalle`.
- **Imágenes** (F13):
  - **Teoría**: cada `[imagen]` del texto es una `ImagenAmpliable`, sola entre párrafos;
    una marca a la mitad de un párrafo lo parte en dos.
  - **Opción múltiple**: la imagen de la pregunta, `ImagenAmpliable`, entre la pregunta y
    el código. Las opciones de imagen, en una rejilla de mosaicos de `mosaicoOpcion`.
  - **Relacionar**: emparejar con mosaicos del ancho de su columna, que siguen lado a lado;
    clasificar y ordenar con mosaicos de `mosaicoElemento`, en filas que se acomodan solas.
  - **Imagen que no carga**: el estado "no cargó" de `ImagenCurso`; la actividad se
    responde igual. **GIF**: se mueve solo, con `BotonPausa`; con "reducir movimiento",
    quieto en su primer cuadro. Pausar no cuenta como haber hecho algo.
  - **Al fallar**: las imágenes de la respuesta correcta, como `MiniaturaImagen` en las
    `lineas` de `BarraRespuesta`.
  - **Visor**: tocar una imagen de la teoría o de la pregunta abre `VisorImagen`; los
    mosaicos no se amplían, porque tocarlos los elige. Abrirlo no cuenta como haber hecho
    algo.
- **Escuchar y repetir** (F14), de arriba abajo: la consigna (`CONSIGNA_ESCUCHAR_REPETIR`)
  en `titulo2`; `FraseEscuchar`; una fila con los dos `BotonEscuchar` ("Escuchar" y "Más
  lento"); `EstadoAudio`, si el audio no cargó, o el `Aviso` `info` de sin voz, de no logró
  sonar, de sin permiso (con su segunda línea y, en el móvil, "Abrir ajustes" como
  `accion`) o de sin micrófono; y una fila con `BotonGrabar` y, con grabación, "Escuchar mi
  grabación" (`BotonEscuchar` con `etiqueta`). Al comprobar, la autoevaluación como en la
  pregunta abierta: "¿Lo dijiste bien?" con "Lo dije bien" y "No me salió" (`Boton`
  `secundario`). La barra inferior, como en el reto de código: "Comprobar" deshabilitado
  hasta que la frase suena (o se sabe que no se puede oír), y luego "¡Correcto!" o "A
  repasar" con "Continuar". Escuchar y grabarse no cuentan como haber hecho algo; comprobar,
  sí.
- **En vivo** (F17): las mismas actividades, con la prop `enVivo` (sección 4). A ritmo propio
  se ven como en una lección. En clase guiada y juego, después de comprobar no hay "Continuar":
  la actividad queda quieta con "Respuesta enviada" hasta que la sala revela; en el examen el
  botón dice "Enviar respuesta" y luego "Respuesta guardada", sin colores de correcto ni
  incorrecto. Las teclas de la sección "Teclado" siguen igual; Enter con "Respuesta enviada" no
  hace nada. Al cambiar de paso, el foco pasa al título del paso nuevo, que se anuncia ("Pregunta
  3 de 10" y la consigna).
- **Arrastrar** (F11): la copia que sigue al dedo lleva `sombraElevada`. El origen va
  `atenuada` y el destino, `resaltada`. Al soltar fuera no hay animación de regreso,
  con o sin "reducir movimiento": la copia desaparece y el elemento ya está en su
  lugar.
- **Salir de la lección**: la X es un `Boton` `fantasma` chico con la etiqueta
  "Salir de la lección". Si el alumno ya hizo algo, salir (con la X, el botón
  de volver o el gesto de atrás) pide confirmación con `Dialogo` en la web y
  `Alert.alert` en el móvil: "¿Salir de la lección?", "Perderás tu avance en
  esta lección.", "Seguir aquí" y "Salir".
- **Teclado** (web): las opciones se eligen con 1–9 (según su lugar en
  pantalla) y Enter pulsa el botón de la barra inferior, salvo con el foco en
  un `<textarea>`, un botón o un enlace. En completar espacios, Tab pasa al
  siguiente espacio y Enter comprueba. Al comprobar, el foco pasa a
  "Continuar"; al pasar de actividad, al título de la nueva. En las actividades de
  relacionar (F11), las teclas 1 a 9 no hacen nada, y todo se hace con Tab, Enter y
  la barra espaciadora. Después de colocar algo, el foco pasa al siguiente elemento
  sin colocar; después de formar una pareja, al siguiente sin pareja de la columna
  donde se empezó; con la respuesta completa, a "Comprobar"; y al devolver un
  elemento, a ese elemento.
  En las actividades de código y terminal (F12), las teclas 1 a 9 tampoco hacen nada:
  - `CampoCodigo`: Tab mete dos espacios donde está el cursor (con varias líneas
    seleccionadas, al inicio de cada una) y Mayús+Tab quita hasta dos del inicio de
    cada línea; los dos se deshacen con Ctrl+Z (Cmd+Z). Después de Esc, el siguiente
    Tab sale del campo hacia adelante y Mayús+Tab hacia atrás; cualquier otra tecla,
    salvo las modificadoras (Mayús, Control, Alt y Cmd), o salir del campo, devuelven
    Tab a meter espacios. Enter salta de línea. De solo lectura, Tab sale del campo.
  - Terminal: Enter, con el foco en la línea del comando, comprueba.
  - Grafo: Tab recorre los commits por columnas, de izquierda a derecha y, en cada
    una, de arriba abajo; Enter o la barra espaciadora eligen el commit con el foco.
  - Al comprobar la terminal o el grafo, el foco pasa a "Continuar"; en el reto, como
    en la pregunta abierta, a la autoevaluación y, al autoevaluarse, a "Continuar".
  Con imágenes (F13), Tab llega a cada `ImagenAmpliable` y a cada `BotonPausa`, y Enter o
  la barra espaciadora los pulsan; en la opción múltiple, las teclas 1 a 9 siguen eligiendo
  los mosaicos según su lugar en pantalla.
  En escuchar y repetir (F14), las teclas 1 a 9 no hacen nada; Tab recorre sus botones en
  orden ("Escuchar", "Más lento", "Grabarme", "Escuchar mi grabación") y Enter o la barra
  espaciadora los pulsan. Al comprobar, el foco pasa a "Lo dije bien" y, al autoevaluarse,
  a "Continuar", como en el reto de código.
- **Vista previa** (web, F05): la actividad real en un recuadro, dentro de
  `AmbitoActividad`. No toma el foco al actualizarse, sus teclas solo actúan con
  el foco dentro y su barra de respuesta va en línea.
- **Modo de prueba** (web, F05): el reproductor con un `Aviso` `info` "Modo de
  prueba: esto no cuenta como progreso." debajo del encabezado. Al terminar,
  `ResultadoLeccion` sin `guardado` y con "Volver al editor".
- **Iconos de los tipos** (F05): Teoría `BookOpen`, Tarjeta `Layers`, Opción
  múltiple `ListChecks`, Completar espacios `TextCursorInput`, Pregunta abierta
  `MessageSquareText`, Emparejar `Link2`, Clasificar `Columns3`, Ordenar
  `ArrowDownUp`, Banco de palabras `WholeWord`, Reto de código `Code`, Terminal
  simulada `SquareTerminal`, Grafo de commits `GitGraph`, Escuchar y repetir
  `Mic`. Imágenes (F13): `ImageOff` (no cargó), `Pause` y `Play` (GIF), `X` (cerrar el
  visor) e `ImagePlus` (elegir imagen). Escuchar y repetir (F14): `Volume2` (escuchar),
  `Snail` (más lento), `Square` (detener), `Mic` (grabar), `VolumeX` (el audio no cargó) y
  `FileAudio` (elegir audio). Aula en vivo (F17): `Radio` (en vivo, clase guiada), `Gamepad2`
  (juego), `Footprints` (ritmo propio), `ClipboardCheck` (examen), `QrCode` y `ScanLine`
  (unirse), `Presentation` (diapositiva), `FileUp` (subir PDF), `MonitorPlay` (proyector),
  `Maximize` (pantalla completa), `Timer` y `AlarmClock` (tiempo), `Pause` y `Play`,
  `ChevronLeft` y `ChevronRight`, `SkipForward` (saltar), `Lock` y `LockOpen` (entrada y
  respuestas), `Eye` (revelar), `ChartBar` (respuestas), `Repeat` (repetir), `RotateCw`
  (voltear), `Trophy` (posiciones), `Flame` (racha), `Users`, `EyeOff` (nombre oculto), `UserX`
  (expulsar), `Clock` (tiempo extra), `Flag` (terminar), `Download` (CSV), `Send` (enviada),
  `Hourglass` (espera), `RefreshCw` (reconectando) y `WifiOff`.

## 7. Accesibilidad (checklist de cada pantalla)

- [ ] Contraste de texto según la sección 1; nunca texto en `brote` o `acento`
      sobre blanco.
- [ ] Todo lo interactivo tiene foco visible (anillo de 2 px `primario` con
      separación de 3 px) y nombre accesible.
- [ ] Áreas táctiles de al menos 44 px.
- [ ] Funciona con "reducir transparencia" y "reducir movimiento".
- [ ] Se ve bien en modo oscuro y con texto al 200 % (web) o tamaño de letra
      grande (móvil).
- [ ] Los mensajes de error y de estado se anuncian (`role="alert"` /
      `aria-live` en la web, `accessibilityLiveRegion` en el móvil).

## 8. Cómo se extiende

1. Algo nuevo que se repite (un color, un componente, un patrón) se agrega
   primero en este documento.
2. Luego en `tokens.css` y `tema.ts`, con el mismo nombre.
3. Luego el componente en los dos clientes, con las mismas props.
4. El plan de cada feature (`/speckit-plan`) dice qué componentes usa y cuáles
   crea; las tareas de interfaz citan la sección de este documento que siguen.

## 9. Variante visual opcional (decisión 0020)

El diseño predeterminado y oficial de Brote sigue siendo **Liquid Glass (`vidrio`)**:
superficies translúcidas con desenfoque sobre fondo ambiental.

De forma opcional, la persona puede elegir desde el menú de cuenta (web) o desde
"Cuenta" (móvil) la variante **`editorial`** (guardada en `"pref.aspecto"`):

- Mantiene exactamente los mismos tokens y colores de marca (`primario`, `brote`,
  `acento`, `error`), pero reduce la transparencia y el desenfoque de las tarjetas
  (`vidrio` más sólido, borde nítido, radios ligeramente más estructurados y fondo
  ambiental más sereno), pensada para sesiones largas de lectura o estudio en
  escuelas y universidades.
- En la web se activa mediante `data-variante="editorial"` sobre `:root` en
  `src/estilos/tokens.css`. Sin el atributo (o con `"vidrio"`), la interfaz no
  cambia respecto al diseño Liquid Glass original.

