# API: F17 Aula en vivo

Tipos del [contrato](./contrato.md). Errores con `RespuestaError` (`{ error, campos? }`) y los
textos de `MENSAJES_VIVO`. Todas las rutas de `/vivo` responden `404` con
`MENSAJES_VIVO.noDisponible` si la instancia no tiene `AULA_EN_VIVO=1`, y exigen sesión (`401`
con `MENSAJES_CUENTA.sesionTerminada`) salvo `GET /vivo/pdfjs/:archivo`. La web manda su cookie;
el móvil, `X-Cliente: movil` y `Authorization: Bearer`.

Orden de las comprobaciones en cada ruta: encendido (404), sesión (401), límite de mensajes
(429), forma del cuerpo (400), la sala (404 si no existe o no es visible para quien pregunta),
el permiso (403) y el estado (409).

## Configuración

### `GET /configuracion`

Igual que en F16, con `configuracion.aulaEnVivo: boolean`.

## Presentaciones

### `POST /vivo/presentaciones?titulo={titulo}&paginas={n}`

- **Quién**: con sesión.
- **Cuerpo**: el PDF crudo, `Content-Type: application/pdf`, hasta 25 MB. `titulo` (1 a 100
  caracteres, recortado) y `paginas` (entero de 1 a 200, contado por la web con pdf.js).
- **201** `RespuestaPresentacion`. Si el mismo docente ya subió ese mismo PDF (misma huella),
  **200** con la que ya existía.
- **400**: `noEsPdf` (otro `Content-Type`, o los bytes no empiezan con `%PDF-` ni terminan con
  `%%EOF` en su último KB), `pdfSinPaginas`, `pdfDemasiadasPaginas`, `tituloVacio`, `tituloLargo`,
  `demasiadasPresentaciones`.
- **413**: `pdfPesado`.

### `GET /vivo/presentaciones`

- **200** `RespuestaPresentaciones`, de la más reciente a la más antigua.

### `DELETE /vivo/presentaciones/:idPresentacion`

- **Quién**: su docente. **204**.
- **404** `presentacionNoDisponible` (no existe o es de otro). **409** `presentacionEnUso`.

### `GET /vivo/presentaciones/:idPresentacion/archivo`

- **Quién**: su docente, o un participante (no expulsado) de una sala no terminada que la use.
- **200**: los bytes, `Content-Type: application/octet-stream`, `Content-Disposition:
  attachment`, `X-Content-Type-Options: nosniff`, `Content-Security-Policy: default-src 'none';
  sandbox`, `Cache-Control: private, max-age=31536000, immutable` y `ETag` con la huella (`304` si
  coincide).
- **404** `presentacionNoDisponible` (mismo mensaje si no existe o no puede verla).

### `GET /vivo/pdfjs/:archivo`

- **Quién**: cualquiera (es una biblioteca pública), con el aula en vivo encendida.
- `:archivo` es `pdf.min.mjs` o `pdf.worker.min.mjs`; cualquier otro, **404**.
- **200**: el archivo de `pdfjs-dist` de la API, `Content-Type: text/javascript`, `nosniff` y
  `Cache-Control: public, max-age=31536000, immutable` (la URL lleva la versión en `?v=`).

## Salas

### `POST /vivo/salas`

- **Quién**: con sesión.
- **Cuerpo**: `CuerpoCrearSala`.
- **Valida**: título; modo; de 1 a 150 pasos; cada actividad, de un curso que el docente puede
  ver (suyo, o publicado y visible, F02/F16), con `EN_VIVO_ACTIVIDAD` distinto de `"no"`, y su
  `tiempo` null o entre 10 y 300; cada diapositiva, con `idPresentacion` del docente y `pagina`
  entre 1 y sus páginas; en `juego`, tiempo en todas las preguntas; en `examen`, `tiempoTotal`
  (1 a 240) o tiempo en alguna pregunta; `idGrupo`, un aula donde es docente (y entonces
  `idOrganizacion` es la del aula); `idOrganizacion`, una donde su rol es `docente`, `admin` o
  `dueno`.
- **201** `RespuestaSala`. Congela las actividades y genera un código libre y el secreto.
- **400** `datosInvalidos` con `campos` (`titulo`, `modo`, `pasos`, `pasos.{i}`,
  `configuracion.tiempoTotal`, …), `juegoSinTiempo`, `examenSinTiempo`,
  `actividadNoDisponible`, `paginaFueraDeRango`. **404** `cursoNoDisponible`,
  `presentacionNoDisponible`, `MENSAJES_GRUPO.noEncontrado`, `MENSAJES_ORGANIZACION.noEncontrada`.

### `GET /vivo/salas`

- **200** `RespuestaSalas`: las del docente.

### `DELETE /vivo/salas/:idSala`

- **Quién**: su docente. **204**. **409** `ordenNoValida` si está en curso o en pausa (primero se
  termina).

### `POST /vivo/unirse`

- **Quién**: con sesión. Límite: 10 intentos por minuto por usuario (**429**
  `demasiadosMensajes`).
- **Cuerpo**: `CuerpoUnirse` (`codigo`: exactamente 6 dígitos).
- **200** `RespuestaUnirse`. Crea el participante si no existía (con su `numero` y, a ritmo
  propio, su `orden`) o lo reconecta si ya estaba.
- **400** `codigoInvalido`. **404** `salaNoExiste` (no hay una sala no terminada con ese
  código). **403** `expulsado`, `entradaCerrada` (solo a quien no estaba), `salaLlena`,
  `soloAula`, `soloOrganizacion`, `esDocente`.
- Quien ya entregó un examen entra igual (200): su vista trae `yo.entregado` y su pantalla final,
  y el cliente muestra `examenEntregado`.

### `GET /vivo/salas/:idSala/vista`

- **Quién**: su docente (`VistaDocente`) o un participante no expulsado (`VistaParticipante`).
- **200** `VistaSala`. Es la misma foto que manda el *stream*; los clientes la usan al entrar y
  para el sondeo de respaldo. `Cache-Control: no-store`.
- **404** `salaNoDisponible`. **403** `expulsado`.

### `GET /vivo/salas/:idSala/eventos`

- **Quién**: como la vista.
- **200** `text/event-stream`, `Cache-Control: no-cache, no-transform`, `X-Accel-Buffering: no`.
  - Al abrir: `retry: 2000` y un evento `vista` con la foto actual.
  - En cada cambio: `event: vista` y `data: {VistaSala en JSON}`, sin `id`: al volver no se
    repite historia, el primer evento ya es la foto completa. Al docente, como mucho 4 por segundo
    mientras llegan respuestas.
  - `?canal=proyector`: el docente abre dos *streams*, el del panel y el del proyector.
  - Cada 20 s, un comentario `: latido`.
  - `event: fin` y se cierra si lo expulsan (`data: {"error": "…"}`) o si la sala se borra.
  - Un *stream* nuevo del mismo usuario y vista cierra el anterior.
- **404** / **403** como la vista, antes de abrir el *stream*.

### `POST /vivo/salas/:idSala/ordenes`

- **Quién**: su docente. **403** `soloDocente`.
- **Cuerpo**: `CuerpoOrden`.
- **200** `{ version }`: la nueva versión de la sala. Solo las órdenes la suben; el cierre por
  tiempo o porque contestaron todos no.
- **409** `salaCambio` (`version` no es la actual) u `ordenNoValida` (la orden no aplica en ese
  modo, estado o fase; p. ej. `revelar` en un juego, `anterior` hacia una pregunta o `repetir`
  fuera de la clase guiada).
- Qué hace cada orden: la tabla "Controles del docente" de la spec. `terminar` también registra
  el avance (con `contarComoAvance`) antes de responder.

### `POST /vivo/salas/:idSala/participantes/:idUsuario`

- **Quién**: su docente. **Cuerpo**: `CuerpoAccionParticipante`.
- **200** `{ version }`. **404** si el usuario no es participante. **409** `ordenNoValida`
  (`tiempoExtra` fuera de ritmo propio y examen).
- `expulsar` cierra sus *streams* con `event: fin`.

### `POST /vivo/salas/:idSala/respuestas`

- **Quién**: un participante no expulsado. Límite: 5 por segundo con ráfaga de 10 (**429**
  `demasiadosMensajes`).
- **Cuerpo**: `CuerpoRespuestaEnVivo`. La forma de `respuesta` debe ser la del tipo de la
  actividad del paso (índices en rango, tantos textos o fichas como espacios, una categoría por
  elemento, permutaciones completas, textos hasta su límite).
- **200** `RespuestaRespuestaEnVivo`. El servidor recalifica y guarda; si ya tenía esa misma
  respuesta, devuelve lo mismo sin cambiar nada, también si la pregunta ya cerró (es el reintento
  de una confirmación que se perdió).
- En orden: **400** `respuestaInvalida`; **409** `yaContestaste` (otra respuesta a un paso que ya
  contestó); **409** `enPausa`, `tiempoAgotado` (llegó después de `terminaEn` + 500 ms, o el paso ya
  pasó) u `ordenNoValida` (el paso no es el suyo, o no es una pregunta). En el examen, enviar pasa
  a la siguiente pregunta.

### `POST /vivo/salas/:idSala/avanzar`

- **Quién**: un participante, a ritmo propio o en examen.
- **Cuerpo**: `CuerpoAvanzar` (`indicePaso`: el paso en que estaba).
- **200** `{ version }`. Si ya había pasado de ese paso, lo mismo sin cambiar nada (idempotente).
  Desde el último, entrega.
- **409** `ordenNoValida` (otro modo, o `indicePaso` no es el suyo ni uno anterior).

### `GET /vivo/salas/:idSala/resultados`

- **Quién**: su docente. **200** `ResultadosSala` (también con la sala en curso: lo que va).

### `GET /vivo/salas/:idSala/imagenes/:idImagen`

- **Quién**: su docente o un participante no expulsado.
- **200**: como `GET /imagenes/:idImagen` de F13 (mismas cabeceras), si la imagen está en alguna
  actividad de la línea de tiempo de la sala. **404** `MENSAJES_IMAGENES.imagenNoDisponible` si
  no.
