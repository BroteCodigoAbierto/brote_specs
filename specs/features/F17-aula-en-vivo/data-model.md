# Modelo de datos: F17 Aula en vivo

Cuatro tablas nuevas. Nombres en español, tablas y columnas en `snake_case` (`@@map`/`@map`).
Se integran a `specs/02-modelo-datos.md` al cerrar la feature. Lo que Prisma no sabe declarar
(los `CHECK` y el índice parcial) va en la migración `f17_aula_en_vivo`, como en F06, F13 y F14.

## Presentacion (`presentacion`)

Un PDF de un docente. Nunca cambia: otro archivo es otra presentación. Ninguna consulta de
metadatos trae `datos` (como `imagen` y `audio`, decisiones 0016 y 0017).

| Campo | Tipo | Obligatorio | Notas |
|---|---|---|---|
| `id` | uuid v7 | sí | |
| `idDocente` (`id_docente`) | texto → `User.id` | sí | Se borra con su usuario (`Cascade`) |
| `titulo` | texto | sí | 1 a 100 caracteres |
| `paginas` | entero | sí | 1 a 200 (`CHECK`); lo declara la web al subirlo |
| `peso` | entero | sí | Bytes, igual a la longitud de `datos`; hasta 25 MB (`CHECK`) |
| `huella` | texto | sí | SHA-256 de `datos`; el mismo PDF subido dos veces por el mismo docente es la misma presentación (`@@unique([idDocente, huella])`) |
| `datos` | bytes | sí | El PDF tal cual |
| `subidaEn` (`subida_en`) | fecha y hora | sí | |

Índice: `idDocente`.

## SalaEnVivo (`sala_en_vivo`)

| Campo | Tipo | Obligatorio | Notas |
|---|---|---|---|
| `id` | uuid v7 | sí | |
| `codigo` | texto | sí | 6 dígitos (`CHECK codigo ~ '^[0-9]{6}$'`). **Único entre las salas no terminadas**: índice único parcial `WHERE estado <> 'terminada'` |
| `titulo` | texto | sí | 1 a 100 caracteres |
| `modo` | texto | sí | `claseGuiada`, `juego`, `ritmoPropio`, `examen` (`MODOS_SALA`, `CHECK`) |
| `estado` | texto | sí | `espera`, `enCurso`, `pausada`, `terminada` (`CHECK`); por defecto `espera` |
| `idDocente` (`id_docente`) | texto → `User.id` | sí | `Cascade` |
| `idGrupo` (`id_grupo`) | texto → `Grupo.id` | no | El aula de F16; `SetNull` |
| `idOrganizacion` (`id_organizacion`) | texto → `Organizacion.id` | no | `SetNull` |
| `idPresentacion` (`id_presentacion`) | texto → `Presentacion.id` | no | `SetNull`: una presentación solo se borra si sus salas terminaron (lo comprueba el servicio) |
| `configuracion` | JSONB | sí | `ConfiguracionSala` del contrato |
| `pasos` | JSONB | sí | `PasoGuardado[]`: la línea de tiempo congelada, con cada actividad completa (1 a 150) |
| `lecciones` | JSONB | sí | `LeccionQueCuenta[]`: las lecciones de cursos publicados con todas sus preguntas en la sala, por índice de actividad (no de paso: "Repetir pregunta" recorre los pasos) |
| `imagenes` | texto[] | sí | Los ids de las imágenes de sus actividades: las únicas que sirve la sala |
| `saltados` | enteros[] | sí | Pasos saltados; no cuentan en ningún resultado. Por defecto `[]` |
| `secreto` | texto | sí | 32 bytes aleatorios en hex; de él salen las claves de ofuscación |
| `entradaBloqueada` (`entrada_bloqueada`) | booleano | sí | Por defecto `false` |
| `pasoActual` (`paso_actual`) | entero | no | Ritmo del docente: el paso de todos. Null en espera y a ritmo propio |
| `fase` | texto | no | `abierta`, `cerrada`, `revelada`, `posiciones` (`CHECK`); null en un paso de contenido |
| `abiertoEn` (`abierto_en`) | fecha y hora | no | Cuándo se abrió la pregunta actual |
| `terminaEn` (`termina_en`) | fecha y hora | no | Su cierre; null sin límite |
| `pausadaEn` (`pausada_en`) | fecha y hora | no | Cuándo se pausó; al reanudar se suma la pausa a los relojes |
| `volteada` | booleano | sí | La tarjeta actual; por defecto `false` |
| `mostrarRespuestas` (`mostrar_respuestas`) | booleano | sí | La distribución en el proyector antes de revelar |
| `paginaMaxima` (`pagina_maxima`) | entero | no | La diapositiva más avanzada que mostró el docente |
| `version` | entero | sí | Sube con cada orden del docente (no con lo que cambia solo); va en cada foto y en cada orden |
| `creadaEn`, `empezadaEn`, `terminadaEn`, `ultimaOrdenEn` | fecha y hora | `creadaEn` sí | `ultimaOrdenEn` decide cuándo una sala abandonada termina sola |

Índices: `idDocente`; único parcial de `codigo`; `estado` (para la limpieza).

### PasoGuardado (dentro de `pasos`)

- `{ tipo: "diapositiva", pagina }`.
- `{ tipo: "actividad", actividad, idCurso, idLeccion, tituloLeccion, indiceActividad, tiempo,
  uso, repeticionDe }`: `actividad` es la `Actividad` del contrato tal como estaba al crear la
  sala; `tiempo`, en segundos o null; `uso`, `pregunta` o `contenido` (`EN_VIVO_ACTIVIDAD`);
  `repeticionDe`, el paso que repite (solo "Repetir pregunta").

## ParticipanteSala (`participante_sala`)

| Campo | Tipo | Obligatorio | Notas |
|---|---|---|---|
| `idSala` (`id_sala`) | texto → `SalaEnVivo.id` | sí | `Cascade` |
| `idUsuario` (`id_usuario`) | texto → `User.id` | sí | `Cascade` |
| `numero` | entero | sí | El de "Participante N", en el orden de entrada |
| `unidoEn` (`unido_en`) | fecha y hora | sí | |
| `expulsado` | booleano | sí | No puede volver a entrar a esta sala |
| `nombreOculto` (`nombre_oculto`) | booleano | sí | El proyector y la tabla dicen "Participante N" |
| `tiempoExtra` (`tiempo_extra`) | entero | sí | 0, 25, 50 o 100 (%) (`CHECK`) |
| `orden` | enteros[] | sí | Ritmo propio: los índices de los pasos en su orden (mezclado con "Orden aleatorio") |
| `posicion` | entero | no | Ritmo propio: en qué lugar de `orden` va |
| `abiertoEn` (`abierto_en`) | fecha y hora | no | Ritmo propio: cuándo se abrió su paso actual |
| `empezoEn` (`empezo_en`), `entregadoEn` (`entregado_en`) | fecha y hora | no | Examen: su reloj total sale de `empezoEn` y su tiempo extra |
Llave: (`idSala`, `idUsuario`). Único: (`idSala`, `numero`). Índice: `idUsuario`. Los puntos y la
racha no se guardan: se rehacen de las respuestas en el orden de la línea de tiempo, así siguen
igual tras un reinicio o un "Saltar".

## RespuestaEnVivo (`respuesta_en_vivo`)

| Campo | Tipo | Obligatorio | Notas |
|---|---|---|---|
| `id` | uuid v7 | sí | |
| `idSala`, `idUsuario` | texto | sí | → `ParticipanteSala` (llave compuesta, `Cascade`) |
| `indicePaso` (`indice_paso`) | entero | sí | En `pasos` |
| `respuesta` | JSONB | sí | `RespuestaActividad` del contrato |
| `acierto` | booleano | sí | Lo que recalificó el servidor |
| `puntos` | entero | sí | 0 fuera del juego |
| `tiempoMs` (`tiempo_ms`) | entero | sí | De `abiertoEn` a la llegada |
| `recibidaEn` (`recibida_en`) | fecha y hora | sí | La hora del servidor al llegar |

Único: (`idSala`, `idUsuario`, `indicePaso`): una respuesta por pregunta, y mandarla otra vez no
crea otra.

## Relaciones con lo que ya existe

- `User` agrega `presentaciones`, `salasDocente` y `participacionesSala` (no crean columnas).
- `Grupo` y `Organizacion` agregan `salas` (no crean columnas).
- Al terminar una sala con `contarComoAvance`, se escriben `Progreso` (F04) e `Insignia` (F08)
  como si cada participante hubiera completado la lección.
- Las actividades de la sala se copian de `Leccion.actividades`; la sala no apunta a la lección
  con una llave foránea, porque la lección puede cambiar o borrarse después.
