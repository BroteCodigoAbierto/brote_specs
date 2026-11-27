# Arquitectura de Brote

Este documento describe **cómo está armado el sistema completo**. Qué hace cada
feature está en `specs/`; por qué se eligió cada pieza está en
`docs/decisiones/`.

## Vista general

```text
                ┌──────────────────────┐        ┌──────────────────────┐
  Alumno /      │   brote_web_react    │        │  brote_mobile_expo   │   Alumno
  Autor   ────▶ │  SPA (Vite + React)  │        │ App (Expo + RN)      │ ◀────
                │  cursar + crear      │        │ cursar (con offline) │
                └──────────┬───────────┘        └──────────┬───────────┘
                           │      HTTPS + JSON (REST)      │
                           └───────────────┬───────────────┘
                                           ▼
                           ┌──────────────────────────────┐
                           │    brote_backend_express     │
                           │  API REST (Express 5 + TS)   │
                           │  Better Auth · validación ·  │
                           │  reglas de negocio · Prisma  │
                           └───────────────┬──────────────┘
                                           ▼
                           ┌──────────────────────────────┐
                           │          PostgreSQL          │
                           │ relacional + JSONB (lecciones)│
                           └──────────────────────────────┘

  brote_specs: specs, modelo de datos, contrato (tipos) ──copia──▶ los 3 repos
```

## Los cuatro repos

| Repo | Responsabilidad | Stack |
|---|---|---|
| `brote_specs` | Fuente de verdad: visión, specs, modelo de datos, navegación, contrato, decisiones | Markdown + Spec Kit |
| `brote_backend_express` | API REST, autenticación, reglas de negocio, validación, persistencia | Node 24, Express 5, TypeScript, Prisma, PostgreSQL, Better Auth |
| `brote_web_react` | Cursar y **crear/editar** cursos (editor) | Vite, React, TypeScript, React Router, CSS Modules |
| `brote_mobile_expo` | **Cursar**, incluso sin conexión | Expo, React Native, TypeScript, expo-router |

## Reparto de funciones

| Función | Web | Móvil |
|---|---|---|
| Crear cuenta, iniciar sesión | sí | sí |
| Explorar catálogo, cursar lecciones, progreso | sí | sí |
| Gamificación (puntos, insignias) y glosario | sí | sí |
| Crear y editar cursos, enviar a revisión | sí | no |
| Importar y exportar cursos en JSON | sí | no |
| Descargar cursos y cursar sin conexión | no | sí |
| Crear y manejar salas en vivo, proyector y presentaciones (F17) | sí | no |
| Unirse a una sala en vivo y participar (F17) | sí | sí (también con QR) |

## Reglas de comunicación

- Los clientes solo hablan con la API; nunca con la base de datos.
- La API es REST con JSON. Las rutas, cuerpos y errores de cada endpoint se
  documentan en el `contracts/api.md` de la feature que lo crea.
- La única conexión que se queda abierta es la de una sala en vivo (F17): baja por SSE
  y todo lo que sube sigue siendo REST (ver "Tiempo real").
- Los errores se responden con un formato único: `RespuestaError`
  (`{ error, campos? }`) del contrato, definido en F01.
- La autenticación la maneja Better Auth dentro del backend, detrás de rutas
  propias (`/cuentas`, `/sesiones`, `/usuarios/yo`); su handler no se expone.
  La web usa una cookie de sesión `httpOnly`; el móvil manda `X-Cliente:
  movil` y un token Bearer guardado en almacenamiento seguro (detalle en el
  plan de F01).

## Contenido de los cursos

El prototipo guardaba cada curso como una carpeta de archivos JSON. En Brote:

- **Curso, lección, usuario, progreso, puntos**: tablas relacionales. Cada **curso** tiene
  un idioma (F14), uno de `IDIOMAS_CURSO`: el de la voz que lee las frases de escuchar y
  repetir, y con el que se marcan para los lectores de pantalla.
- **Actividades de una lección**: una columna JSONB con la lista de
  actividades, porque hay muchos tipos con formas distintas. El backend valida
  cada actividad contra su tipo del contrato antes de guardarla.
- **Imágenes** (F13): sus bytes van en PostgreSQL, en la tabla `imagen`, una por archivo
  subido a un curso (decisión 0016). La API las recibe en
  `POST /editor/cursos/:idCurso/imagenes` y las sirve en `GET /imagenes/:idImagen`, con los
  permisos del curso: las de un borrador, solo a su autor. Las actividades y la portada las
  apuntan por su id.
- **Audios** (F14): como las imágenes, sus bytes van en PostgreSQL, en la tabla `audio`
  (decisión 0017), y se guardan sin sus datos ocultos (título, artista, carátula, el lugar
  de una nota de voz): el servidor los quita al recibirlos, sin volver a comprimir el
  sonido. La API los recibe en `POST /editor/cursos/:idCurso/audios` y los sirve en
  `GET /audios/:idAudio`, con los permisos del curso. Imágenes y audios comparten el
  espacio del curso (200 MB) y el peso de la lección (25 MB).
- **Importar/exportar**: el formato JSON de un curso completo es parte del
  contrato, para poder moverlo entre instancias de Brote (y para migrar los
  cursos del prototipo, que están en `referencia/cursos-prototipo/`).

## Publicación de cursos

`borrador → en revisión → publicado`. El autor envía su curso a revisión desde la web,
y puede retirarlo de revisión o, ya publicado, retirarlo del catálogo: vuelve a ser
borrador y, para publicarlo otra vez, pasa de nuevo por revisión. Sus alumnos conservan
el progreso. Un administrador (su correo en `CORREOS_ADMINISTRADORES` de la API) ve los
cursos en revisión en "Mi panel", prueba sus lecciones y los aprueba o no ahí (decisión
0018). Retirar sigue directamente en la base de datos, y aprobar y rechazar también se
pueden hacer ahí:

```sql
UPDATE curso SET publicado = true  WHERE id = '…';   -- aprobar
UPDATE curso SET publicado = false WHERE id = '…';   -- retirar
UPDATE curso SET revision = 'rechazada', motivo_rechazo = '…'
  WHERE id = '…' AND revision = 'pendiente';         -- rechazar; el motivo es opcional
```

Un trigger limpia la revisión cuando cambia `publicado`, y un `CHECK` rechaza lo que se
escriba mal. Son reglas en la base porque ese camino no pasa por el backend: es la
excepción al principio III del plan de F06.

## Tiempo real (F17)

El aula en vivo es opcional: se enciende con `AULA_EN_VIVO=1` en la API, y `GET /configuracion`
lo dice en `aulaEnVivo`. Sin ella, ninguna ruta de `/vivo` existe y los clientes no muestran
nada de en vivo (decisión [0021](decisiones/0021-aula-en-vivo-tiempo-real-y-presentador.md)).

```text
 Docente (web)          Proyector (web)             Participantes (web, móvil)
  panel ── POST órdenes ──┐    ▲                       │  POST respuestas / avanzar
                          │    │ SSE: foto + version   │  ▲ SSE (o sondeo del GET de la foto)
                          ▼    │                       ▼  │
                ┌────────────────────────────────────────────────┐
                │ brote_backend_express, UNA instancia            │
                │ motor de salas en memoria: cola de órdenes por  │
                │ sala, relojes, suscriptores, recalificar         │
                └───────────────────────┬────────────────────────┘
                                        │ escribe antes de anunciar
                                        ▼
                 PostgreSQL: sala_en_vivo · participante_sala · respuesta_en_vivo · presentacion
```

- **Lo que baja**: `GET /vivo/salas/:id/eventos` (SSE). Cada evento es la foto completa de la
  sala para quien la recibe (docente o participante), con una `version`; al reconectar, el primer
  evento es la foto actual. Si el *stream* falla tres veces, el cliente sondea
  `GET /vivo/salas/:id/vista`. La web usa `EventSource`; el móvil, `fetch` de `expo/fetch`.
- **Lo que sube**: `POST` REST normales (órdenes, respuestas, avanzar), con la validación,
  `ErrorApi` y `RespuestaError` de siempre. Las órdenes llevan la `version` que veía el docente y
  las respuestas son únicas por (sala, participante, paso): repetirlas no duplica nada.
- **Estado**: PostgreSQL es la fuente de verdad; el motor en memoria es el único que escribe y se
  rehidrata de la base tras un reinicio. El tiempo se guarda como horas absolutas del servidor
  (`terminaEn`); cada foto lleva `ahora` para que los clientes corrijan el desfase de su reloj.
- **Una sola instancia**: necesita un proceso de Node persistente (local, servidor propio o
  contenedor). En la API de Vercel queda apagada: sus funciones cortan las conexiones a los 5
  minutos y no comparten memoria. Varias instancias pedirían un canal entre ellas (decisión nueva).
- **Calificar**: el participante recibe cada actividad ofuscada con una clave suya, la califica
  al instante con los componentes de siempre, y el servidor la recalifica al recibirla; lo que
  cuenta (puntos, tabla, resultados, F04/F08) es lo del servidor.
- **Presentaciones**: el PDF del docente va en PostgreSQL (tabla `presentacion`, como `imagen` y
  `audio`) y se sirve como datos, sin que el servidor lo interprete. Cada cliente lo dibuja con
  pdf.js endurecido; el móvil, dentro de una `WebView`, con pdf.js servido por la propia API
  (`RUTA_PDFJS`), así funciona también en una red sin internet.

## Contrato compartido

```text
brote_specs/contrato/*.ts  (copia oficial, con contrato/VERSION)
        │  npm run contrato:copiar
        ├──▶ brote_backend_express/src/tipos/contrato.ts
        ├──▶ brote_web_react/src/tipos/contrato.ts
        └──▶ brote_mobile_expo/src/tipos/contrato.ts
```

Las copias llevan un encabezado con la versión y la advertencia de no
editarlas. `npm run contrato:revisar` compara cada copia con la oficial.

## Desarrollo local

```text
podman compose up -d   (o docker compose)  → PostgreSQL en localhost:5432
brote_backend_express: npm run dev          → API en http://localhost:3000
brote_web_react:       npm run dev          → web en http://localhost:5173
brote_mobile_expo:     npx expo start       → app en Expo Go / emulador
```

El móvil en un teléfono físico no puede usar `localhost`: usa la IP de la
computadora en la red local (se configura en su `.env`).

El aula en vivo (F17) necesita `AULA_EN_VIVO=1` en el `.env` de la API (ya viene en
`.env.example`). Las pruebas del motor se corren con `npm run pruebas` y la prueba de carga
con `npm run carga:en-vivo` en el backend.
