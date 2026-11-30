# Plan técnico: F17 Aula en vivo

**Spec**: [spec.md](./spec.md) | **Fecha**: 2026-11-27 | **Rama**: `feature/F17-aula-en-vivo`
(desde `main` en los cuatro repos: `main` es `dev` más F16, que F17 necesita; decidido con el
usuario el 2026-11-27)

## Resumen

Un **motor de salas en memoria** en la API (una sola instancia), que escribe cada cambio en
PostgreSQL antes de anunciarlo y se rehidrata de ahí tras un reinicio. Lo que baja va por **SSE**
(`GET /vivo/salas/:id/eventos`), con la foto completa de la sala para cada quien y una
`version`; lo que sube son **`POST` REST** validados como el resto de la API, y si el *stream*
falla, el cliente **sondea** la misma foto. El participante recibe cada actividad **ofuscada**,
la desofusca, la dibuja con **los mismos componentes de F03 a F12** (con una prop nueva y
opcional, `enVivo`) y la califica al instante; el servidor **recalifica** cada respuesta al recibirla y
su resultado es el que cuenta. Las presentaciones son **PDF guardados en PostgreSQL** que cada
cliente dibuja con **pdf.js** (en el móvil, dentro de una `WebView`). Todo se enciende con
`AULA_EN_VIVO=1`; sin ella, nada de en vivo existe. Detalle de cada elección en
[research.md](./research.md) y la decisión [0021](../../../docs/decisiones/0021-aula-en-vivo-tiempo-real-y-presentador.md).

## Revisión contra la constitución

| Principio | Cumple | Nota |
|---|---|---|
| I. La spec manda | sí | spec.md sin librerías, tablas ni endpoints; las decisiones de producto, en research.md |
| II. Un producto, cuatro repos | sí | Contrato 0.15.0 con los tipos de la sala; copia a los tres repos |
| III. El backend es la autoridad | sí | El cliente califica para mostrar al momento; el servidor recalifica cada respuesta y calcula puntos, tiempo y estado. Ver la nota de la ofuscación en "Excepciones" |
| IV. Actividades extensibles | sí, amplía | `EN_VIVO_ACTIVIDAD: Record<TipoActividad, UsoEnVivo>` obliga a decidir por tipo, como `CALIFICA_ACTIVIDAD`. Un tipo nuevo que sea pregunta en vivo suma su variante de `RespuestaActividad` y su recalificación en el backend. Escrito en la constitución 1.1.0 |
| V. Estados explícitos | sí | Cada pantalla con cargando, con datos, vacío, error, **reconectando** y, en el móvil, sin conexión |
| VI. Dependencias justificadas | sí | Cinco paquetes, en "Dependencias nuevas" |
| VII. Estilo propio | sí | Identificadores en español, `function`, sin `enum` |
| VIII. Terminado = validado | sí | Los criterios se validan a mano con quickstart.md; además, pruebas automáticas del motor, justificadas abajo |

## Cambios al contrato

Versión **0.15.0** (menor: tipos nuevos y un campo nuevo en `ConfiguracionInstancia`). El diff
propuesto está en [contracts/contrato.md](./contracts/contrato.md):

- `ConfiguracionInstancia.aulaEnVivo: boolean`.
- `UsoEnVivo` y `EN_VIVO_ACTIVIDAD`.
- `RespuestaActividad`: unión por `tipo` de lo que manda el participante en cada pregunta.
- La sala: `ModoSala`, `EstadoSala`, `FasePaso`, `ConfiguracionSala`, `PasoArmado`,
  `CuerpoCrearSala`, `PasoSala`, `ResumenSala`, `OrdenDocente`, `CuerpoOrden`,
  `CuerpoAccionParticipante`, `CuerpoRespuestaEnVivo`, `CuerpoAvanzar`, `CuerpoUnirse`.
- Las vistas: `VistaDocente`, `VistaParticipante` (con `actividadOfuscada` y `clave`), sus
  partes y `ResultadosSala`.
- Presentaciones: `Presentacion`, `RespuestaPresentacion`, `RespuestaPresentaciones`.
- `LIMITES_VIVO`, `PUNTOS_JUEGO`, `MENSAJES_VIVO`, `RUTA_PDFJS`.

## Cambios al modelo de datos

Cuatro tablas nuevas (detalle en [data-model.md](./data-model.md)):

- `presentacion`: el PDF de un docente, con sus bytes (como `imagen` y `audio`).
- `sala_en_vivo`: la sala, su configuración, su línea de tiempo congelada (JSONB), el paso actual
  con su fase y sus horas, su `version` y su secreto de ofuscación. Código único entre las salas
  no terminadas (índice parcial en la migración).
- `participante_sala`: un usuario en una sala, con su moderación, su tiempo extra y su recorrido a
  ritmo propio.
- `respuesta_en_vivo`: una respuesta, única por (sala, usuario, paso), con su resultado
  recalificado, sus puntos y su hora de llegada.

## API

Todo bajo `/vivo` y detrás de `AULA_EN_VIVO`: sin ella, `404` (detalle en
[contracts/api.md](./contracts/api.md)).

| Método | Ruta | Quién puede | Qué hace |
|---|---|---|---|
| GET | `/configuracion` | cualquiera | Agrega `aulaEnVivo` |
| POST | `/vivo/presentaciones?titulo=&paginas=` | con sesión | Sube un PDF (cuerpo crudo, hasta 25 MB) |
| GET | `/vivo/presentaciones` | con sesión | Las del docente |
| DELETE | `/vivo/presentaciones/:id` | su docente | La borra (409 si la usa una sala sin terminar) |
| GET | `/vivo/presentaciones/:id/archivo` | su docente o participante de una sala no terminada que la use | Los bytes del PDF |
| GET | `/vivo/pdfjs/:archivo` | cualquiera | `pdf.min.mjs` y `pdf.worker.min.mjs`, para la `WebView` del móvil |
| POST | `/vivo/salas` | con sesión | Crea una sala y congela su línea de tiempo |
| GET | `/vivo/salas` | con sesión | Las salas del docente |
| DELETE | `/vivo/salas/:id` | su docente | Borra una sala en espera o terminada |
| POST | `/vivo/unirse` | con sesión | Entra a una sala por su código |
| GET | `/vivo/salas/:id/vista` | su docente o participante | La foto de la sala (sondeo y primera carga) |
| GET | `/vivo/salas/:id/eventos` | su docente o participante | SSE con la foto en cada cambio |
| POST | `/vivo/salas/:id/ordenes` | su docente | Una orden (empezar, siguiente, revelar, …) |
| POST | `/vivo/salas/:id/participantes/:idUsuario` | su docente | Ocultar o mostrar nombre, expulsar, tiempo extra |
| POST | `/vivo/salas/:id/respuestas` | participante | Su respuesta al paso abierto |
| POST | `/vivo/salas/:id/avanzar` | participante (ritmo propio y examen) | Pasa de su paso al siguiente; el último entrega |
| GET | `/vivo/salas/:id/resultados` | su docente | Por participante y por pregunta |
| GET | `/vivo/salas/:id/imagenes/:idImagen` | su docente o participante | Una imagen que usa la línea de tiempo |

## Por repo

### brote_backend_express

- **Archivos**:
  - `prisma/schema.prisma` y la migración `f17_aula_en_vivo` (con sus `CHECK` y el índice
    parcial del código).
  - `src/config/entorno.ts`: `aulaEnVivo` (`AULA_EN_VIVO === "1"`). `.env.example` la trae en 1.
  - `src/rutas/configuracion.ts`: `aulaEnVivo`.
  - `src/rutas/vivo.ts` (monta lo de abajo y devuelve 404 si está apagado),
    `src/rutas/vivo/salas.ts`, `src/rutas/vivo/presentaciones.ts`, `src/rutas/vivo/pdfjs.ts`.
  - `src/middleware/archivos.ts`: `lectorDeArchivo` de F13, que antes vivía en
    `src/rutas/editor.ts`, para usarlo también con el PDF.
  - `src/middleware/eventos.ts`: abrir un *stream* SSE (cabeceras, latido de 20 s, `retry`,
    cerrar al irse el cliente).
  - `src/middleware/limites.ts`: cubeta de fichas en memoria por (usuario, sala) y por usuario
    para unirse.
  - `src/servicios/vivo/motor.ts`: salas activas en memoria, cola de órdenes por sala,
    rehidratar, temporizadores, suscriptores y avisos (al docente, como mucho 4 por segundo).
  - `src/servicios/vivo/reglas.ts`: las reglas de cada modo como funciones puras (órdenes, relojes
    a ritmo propio, momento de una respuesta, racha y posiciones); el motor las aplica.
  - `src/servicios/vivo/tipos.ts`: cómo vive una sala dentro del motor (`Sala`, `PasoGuardado`,
    `Participante`, `RespuestaGuardada`).
  - `src/servicios/vivo/almacen.ts`: la interfaz `Almacen` del motor y su versión con Prisma;
    `almacenEnMemoria.ts` y `salaDePrueba.ts`, solo para las pruebas.
  - `src/servicios/vivo/vistas.ts`: arma `VistaDocente` y `VistaParticipante`, los resultados y el
    avance por lección (funciones puras).
  - `src/servicios/vivo/calificar.ts`: recalificar cada tipo y los puntos (puras).
  - `src/servicios/vivo/ofuscacion.ts`: `claveParticipante`, `ofuscar`, `desofuscar` (puras).
  - `src/servicios/vivo/reloj.ts`: `ahora()` que las pruebas reemplazan.
  - `src/servicios/vivo/salas.ts`: crear (congela las actividades), listar, borrar, resultados,
    terminar y registrar el avance.
  - `src/servicios/vivo/presentaciones.ts`: subir, listar, borrar y traer bytes con permisos.
  - `src/servicios/progreso.ts`: separa `guardarProgreso(idUsuario, idCurso, idLeccion,
    resultado)` de `registrarProgreso`, para usarlo al terminar una sala sin pasar por el
    cuerpo del cliente (la insignia sigue con `darInsigniaSiCompleto`).
  - `src/validacion/vivo.ts`: cada cuerpo de `/vivo` y la forma de cada `RespuestaActividad`.
  - Pruebas: `src/servicios/vivo/*.prueba.ts` y `"pruebas": "node --test \"src/**/*.prueba.ts\""`.
  - `scripts/carga-en-vivo.ts` (`npm run carga:en-vivo`), `scripts/presentaciones-prueba.ts`
    (`npm run presentaciones:prueba`: genera los PDF de prueba sin paquetes, en una carpeta que git
    ignora) y los cursos "Clase en vivo de prueba" e "Insignia en vivo" en `scripts/datos-prueba.ts`.
- **Validación de entrada**: cada cuerpo con su forma exacta (claves conocidas, tipos, largos con
  `Array.from(texto).length`); una respuesta, además, contra la actividad del paso (índices en
  rango, tantos textos o fichas como espacios, una categoría por elemento, una permutación en
  ordenar y emparejar). Un PDF: `Content-Type: application/pdf`, `express.raw` con `limit` de
  25 MB solo en esa ruta, `%PDF-` al inicio, `%%EOF` en el último KB y `paginas` entre 1 y 200.
  Errores con `ErrorApi` y los textos de `MENSAJES_VIVO`.
- **Notas**:
  - **Orden de escritura**: una orden del docente pasa por la cola de su sala: valida contra la
    memoria, escribe en la base (con `version` + 1), actualiza la memoria y avisa. Si la base
    falla, la memoria no cambia y el docente recibe el error.
  - **Respuestas fuera de la cola**: para que 100 respuestas en dos segundos no esperen en fila,
    una respuesta se valida contra la memoria con su **hora de llegada** (paso abierto y
    `llegada ≤ terminaEn + 500 ms`), se recalifica y se inserta en paralelo; la llave única
    (sala, usuario, paso) evita duplicados. "Cerrar respuestas" fija `terminaEn = ahora`, así que
    lo que llegó antes vale aunque se inserte después.
  - **Órdenes idempotentes**: cada orden lleva la `version` que veía el docente; si ya no es la
    actual, `409` ("La sala cambió. Revisa antes de seguir."). Un doble clic en "Siguiente" no
    salta dos pasos. La versión **solo sube con las órdenes del docente**: lo que cambia solo (el
    cierre por tiempo o porque contestaron todos) no la sube, para que un "Revelar" pulsado justo
    cuando la pregunta se cerró sola siga valiendo.
  - **Orden de las comprobaciones de una respuesta**: la forma contra su actividad (`400`); si ya
    estaba guardada, lo mismo que la primera vez aunque la pregunta ya cerró (el reintento de una
    confirmación que se perdió) o `409` "Ya contestaste esta pregunta." si es otra; y al final el
    momento (`409` "Se acabó el tiempo…", "La sala está en pausa.").
  - **Tiempo**: `terminaEn` absoluto; el `setTimeout` solo anuncia. Pausar guarda `pausadaEn`;
    reanudar suma la pausa a `terminaEn` (y a los relojes de cada participante a ritmo propio).
    A ritmo propio, un reloj de 1 s por sala revisa los tiempos de los conectados; los
    desconectados se ponen al día al volver (su pregunta vencida cuenta sin contestar y se abre
    la siguiente).
  - **Ofuscación**: `clave = sha256(secretoSala + ":" + idUsuario)`; la actividad del paso se
    serializa, se pasa a UTF-8 y se hace XOR con una secuencia `mulberry32` sembrada con la
    clave, en base64. La foto del participante nunca lleva la actividad en claro.
  - **Proyector** = la misma `VistaDocente`: es la ventana del docente con su sesión; elige qué
    mostrar (la consigna, y las opciones en opción múltiple, hasta revelar).
  - **Terminar**: marca la sala, entrega a quien no entregó, calcula resultados y, con
    `contarComoAvance`, llama a `guardarProgreso` por participante y lección completa, en lotes.
  - **Limpieza**: el intervalo de `servidor.ts` también termina las salas vencidas (supuestos de
    la spec) y saca de la memoria las terminadas sin nadie conectado. `servidor.ts` también revisa
    el error de `listen` (Express 5 llama al callback aunque no pudo abrir el puerto).
  - **Avance**: solo cuentan las lecciones de cursos publicados, porque F04 solo registra esas.
  - `pdfjs-dist` en el backend solo se usa como **archivos estáticos** para la `WebView`: el
    servidor nunca lo importa ni interpreta un PDF.

### brote_web_react

- **Páginas y rutas**:
  - `/vivo` → `src/paginas/UnirseSala/UnirseSala.tsx` (en el marco, con sesión).
  - `/vivo/:codigo` → la misma página: se une sola y reemplaza la entrada por la sala.
  - `/vivo/sala/:idSala` → `src/paginas/SalaParticipante/SalaParticipante.tsx` (fuera del marco).
  - `/estudio?pestana=vivo` → `src/paginas/Estudio/SeccionEnVivo.tsx`: salas y presentaciones.
  - `/estudio/vivo/nueva` (con `?aula=` opcional) → `src/paginas/ArmarSala/ArmarSala.tsx`.
  - `/estudio/vivo/:idSala` → `src/paginas/PanelSala/PanelSala.tsx` (fuera del marco).
  - `/estudio/vivo/:idSala/proyector` → `src/paginas/Proyector/Proyector.tsx` (fuera del marco).
  - `/estudio/vivo/:idSala/resultados` → `src/paginas/ResultadosSala/ResultadosSala.tsx`.
  - Encabezado: enlace "En vivo" (`Radio`) a `/vivo` si la instancia tiene el aula en vivo.
- **Componentes**: los nuevos de `docs/diseno.md` (tabla de "Interfaz"), `ActividadEnVivo` (desofusca
  y monta el componente del registro con `enVivo`) y la prop opcional `enVivo`
  (`src/actividades/tipos.ts`) en los ocho componentes de pregunta, la teoría y la tarjeta.
- **Estado**: `useSalaEnVivo(idSala)` (hook): abre el `EventSource` con `withCredentials`,
  guarda la última foto, calcula el desfase del reloj, cambia a sondeo tras tres fallos seguidos y
  expone `{ vista, conexion, desfase, recargar }`. Las respuestas en vuelo viven en un
  `useReducer` de la página de la sala (se reintentan hasta que el servidor confirme). Sin
  contexto global: el estado es de una pantalla. `src/servicios/vivo.ts` lleva las funciones de
  la API sobre `pedir`.
- **Notas**:
  - `pdfjs-dist` se carga con `import()` solo en `VisorDiapositiva` y al subir una presentación;
    el *worker* lo resuelve Vite (`src/utilidades/pdf.ts`). Solo `canvas` y el texto de la página
    para el lector de pantalla, sin capa de texto, formularios, enlaces ni XFA. La opción
    `isEvalSupported` ya no existe en pdf.js 6 (esa versión no evalúa código para las fuentes).
    Los bytes del PDF los trae `traerArchivoPresentacion` con la cookie; pdf.js no hace la petición.
  - El CSV de F16 (`escaparCsv` y la descarga en `Estudio.tsx`) pasa a `src/utilidades/csv.ts`
    y lo usan las aulas y los resultados de la sala. Ahora un texto que empieza con `=`, `+`, `-`
    o `@` lleva un apóstrofo delante, para que la hoja de cálculo no lo lea como fórmula (los
    nombres de cuenta los escribe cualquiera).
  - Un curso publicado se arma con sus rutas públicas (`/cursos/:id` y sus lecciones); uno sin
    publicar del docente, con las del editor (el editor no abre un curso publicado).
  - En el examen, enviar pasa solo a la siguiente pregunta (lo hace el servidor), así que
    "Respuesta guardada" queda 2,5 s como banda (`EstadoSala` `guardada`) encima de la siguiente.
  - `src/utilidades/ofuscacion.ts` y `src/utilidades/reloj.ts` (desfase y tiempo restante).
  - El QR se dibuja como SVG con `uqr`.

### brote_mobile_expo

- **Pantallas y rutas (expo-router)**:
  - `src/app/vivo/unirse.tsx`: código de 6 dígitos y "Escanear QR" (en el `Stack` raíz, encima
    de las pestañas, dentro de `Stack.Protected` con sesión).
  - `src/app/vivo/[idSala].tsx`: la vista del participante, sin pestañas.
  - "Unirse a una clase" (`QrCode`) arriba de "Explorar" (`src/app/(tabs)/index.tsx`), si la
    instancia tiene el aula en vivo.
- **Componentes**: `Temporizador`, `EstadoSala`, `PosicionPropia`, `CampoCodigoSala`,
  `VisorDiapositiva` (`WebView` con pdf.js), `EscanerQR` (`expo-camera`) y `ActividadEnVivo`, y
  la prop `enVivo` en los ocho componentes de pregunta, la teoría y la tarjeta.
- **Almacenamiento local**: ninguno nuevo. La sala se recupera del servidor al volver.
- **Notas**:
  - `src/servicios/eventosSala.ts`: lee el SSE con `fetch` de `expo/fetch` (cabeceras
    `Authorization` y `X-Cliente`), separa los eventos, reconecta con espera creciente (1, 2, 4
    y 8 s) y pasa a sondeo tras tres fallos. Con `AppState` en segundo plano cierra el
    *stream*; al volver, pide la foto y lo abre otra vez. **Se prueba primero en el iPhone** (riesgo
    del research, punto 1).
  - `VisorDiapositiva`: `WebView` con `source={{ html, baseUrl: URL_API }}`; el HTML carga
    `RUTA_PDFJS` de la API, pide el PDF con el token y habla con la app por mensajes
    (`pagina`, `listo`, `paginas`, `texto`, `error`). Gestos para pasar de diapositiva en la app,
    no dentro de la `WebView`.
  - `useSalaEnVivo` y `src/utilidades/ofuscacion.ts` y `reloj.ts`, iguales a los de la web.
  - El escáner acepta un QR con la URL `…/vivo/123456` o con los 6 dígitos solos.

## Interfaz

Lo nuevo se agrega primero a `docs/diseno.md` (tarea T004) y después a los clientes con el mismo
nombre.

| Pantalla | Usa | Nuevo |
|---|---|---|
| En vivo del Estudio (web) | `Superficie`, `Boton`, `Insignia`, `EstadoVacio`, `ErrorCarga`, `IndicadorCarga`, `Dialogo` | `TarjetaSala`, `TarjetaPresentacion`, `CampoPdf` |
| Armar una sala (web) | `CampoTexto`, `CampoSelector`, `CampoCasilla`, `BotonesOrden`, `Aviso`, `Insignia` | `PasoLinea` |
| Panel del docente (web) | `Superficie`, `Boton`, `Aviso`, `Dialogo`, `Insignia` | `CodigoSala`, `ListaParticipantes`, `BarraControlesDocente`, `DistribucionRespuestas`, `Temporizador`, `TablaPosiciones` |
| Proyector (web) | `FondoAmbiental`, `Superficie` `solido`, `Marca` | Patrón "Proyector", tokens `proyector*`, `CodigoSala` `proyector`, `Podio`, `VisorDiapositiva` |
| Unirse (web, móvil) | `CampoTexto`, `Boton`, `Aviso` | `CampoCodigoSala`, `EscanerQR` (móvil) |
| Vista del participante (web, móvil) | `BarraProgreso`, `ResultadoLeccion`, componentes de actividad | `EstadoSala`, `Temporizador`, `VisorDiapositiva`, `PosicionPropia`, `ActividadEnVivo` |
| Resultados (web) | `Superficie`, `Boton`, `Insignia`, `EstadoVacio` | `TablaResultados` |

- Iconos (Lucide): `Radio` (en vivo), `QrCode`, `ScanLine`, `Presentation`, `MonitorPlay` (abrir
  proyector), `Timer` y `AlarmClock` (últimos 10 s), `Pause`, `Play`, `SkipForward`,
  `ChevronLeft`/`ChevronRight`, `Eye` (revelar), `ChartBar` (respuestas), `Trophy`, `Repeat`,
  `RotateCw`, `Users`, `Lock`/`LockOpen`, `EyeOff` (ocultar nombre), `UserX` (expulsar),
  `Clock` (tiempo extra), `Flag` (terminar), `Download` (CSV).
- **Proyector**: `Superficie` `solido` siempre (sin transparencia), tokens de letra `proyector1`
  (64/72, 800), `proyector2` (40/48, 700) y `proyectorCuerpo` (28/36, 500), contraste ≥ 7:1, sin
  encabezado. Las dos variantes (vidrio y editorial) se ven iguales aquí, porque el proyector no
  usa vidrio.

## Pruebas automáticas (decisión 0012: se justifican aquí)

El motor tiene reglas que no se pueden validar a mano con 100 personas: tiempos, puntos, racha,
idempotencia, que ninguna solución viaje en claro y que la recalificación coincida con el
cliente. Se prueban con `node:test` (Node 24, sin paquete) y un reloj inyectable. No cambian la
regla de la constitución: los criterios se siguen validando a mano.

## Cambios a la navegación

- Web: `/vivo`, `/vivo/:codigo`, `/vivo/sala/:idSala`, `/estudio?pestana=vivo`,
  `/estudio/vivo/nueva`, `/estudio/vivo/:idSala`, `/estudio/vivo/:idSala/proyector` y
  `/estudio/vivo/:idSala/resultados`. Sin sesión, `/vivo/:codigo` lleva a "Entrar" con
  `state.desde` y vuelve.
- Móvil: `vivo/unirse` y `vivo/[idSala]` en el `Stack` raíz, con sesión.
- Salir de la vista del participante (X) pide confirmación durante un examen ("¿Salir del
  examen?", "El tiempo sigue corriendo.", "Seguir aquí", "Salir"); en los otros modos, no.

## Dependencias nuevas

| Paquete | Repo | Para qué | Alternativa descartada |
|---|---|---|---|
| `pdfjs-dist` (≥ 4.2.67, versión fija) | web | Dibujar el PDF y sacar su texto | Convertir a imágenes en el servidor (LibreOffice): pesado e inseguro; imágenes desde el navegador: el usuario eligió el PDF en cada cliente |
| `pdfjs-dist` (la misma versión) | back | Solo servir sus dos archivos a la `WebView` del móvil | CDN: necesita internet y un tercero ve cada clase |
| `uqr` | web | Dibujar el QR como SVG, sin dependencias | Escribir un codificador de QR: cientos de líneas de corrección de errores |
| `react-native-webview` | móvil | Correr pdf.js en el móvil (viene en Expo Go) | `react-native-pdf`: nativo, no corre en Expo Go |
| `expo-camera` | móvil | Escanear el QR (viene en Expo Go) | Solo el código: el usuario eligió el escáner |

## Excepciones a la constitución

| Qué | Por qué hace falta | Por qué no sirve la opción simple |
|---|---|---|
| La solución de cada actividad llega al cliente, ofuscada, también en el examen | Decisión del usuario: el cliente calcula siempre al instante | No se rompe un principio (el servidor recalifica todo lo que cuenta), pero queda escrito: quien sepa leer el código del cliente puede ver las respuestas. Se mitiga con la clave por participante y, más adelante, ofuscando el código de los clientes |
| La API sirve dos archivos de JavaScript (pdf.js) | La `WebView` del móvil necesita pdf.js de un origen que funcione sin internet | La API ya sirve bytes (imágenes, audios); servirlos desde la web acoplaría el móvil al despliegue de la web |
