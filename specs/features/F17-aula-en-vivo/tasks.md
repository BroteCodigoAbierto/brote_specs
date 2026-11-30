---
description: "Lista de tareas de F17 Aula en vivo"
---

# Tareas: F17 Aula en vivo

**Entrada**: [spec.md](./spec.md), [plan.md](./plan.md), [data-model.md](./data-model.md),
[contracts/api.md](./contracts/api.md), [contracts/contrato.md](./contracts/contrato.md),
[research.md](./research.md), [quickstart.md](./quickstart.md)
**Rama**: `feature/F17-aula-en-vivo` en los cuatro repos, creada desde `main` (que es `dev` más
F16; decidido con el usuario el 2026-11-27)

## Formato: `[ID] [P?] [repo] Descripción`

- **[P]**: se puede hacer en paralelo (otros archivos, sin dependencias pendientes).
- **[repo]**: `specs`, `back`, `web` o `movil`.
- Cada tarea dice el archivo exacto que toca, relativo a la raíz de su repo.
- Las **etapas** del prompt: A = fase 1, B = fase 2, C = fase 3, D = fase 4. Al terminar cada una:
  su verificación, commit, resumen al usuario y esperar su OK.
- Límites, mensajes, puntos y rutas **siempre** salen del contrato (`LIMITES_VIVO`,
  `PUNTOS_JUEGO`, `MENSAJES_VIVO`, `EN_VIVO_ACTIVIDAD`, `RUTA_PDFJS`, `TIEMPOS_EXTRA`).
- Nombres de cuenta y textos de los cursos siempre como texto (principio III).
- Las pruebas automáticas son solo del motor del backend (plan.md, "Pruebas automáticas").
- En Windows (`core.autocrlf=true`) la copia de trabajo tiene CRLF y `prettier --check` falla
  en cualquier archivo; se revisa con `npx prettier --check --end-of-line auto`, que compara el
  contenido que guarda git.

---

## Fase 1 (etapa A): specs y contrato

- [x] T001 [specs] Crear `feature/F17-aula-en-vivo` desde `main` y commitear spec, plan, research,
  data-model, contracts, quickstart, tasks y checklist
- [x] T002 [specs] `docs/decisiones/0021-aula-en-vivo-tiempo-real-y-presentador.md` a "Aceptada"
  y su fila en `docs/decisiones/README.md`
- [x] T003 [specs] `.specify/memory/constitution.md` 1.1.0: el principio IV suma
  `EN_VIVO_ACTIVIDAD` y, para un tipo que es pregunta en vivo, su `RespuestaActividad` y su
  recalificación (aprobado por el usuario en el punto de control 1)
- [x] T004 [specs] `docs/diseno.md` sección 4: los componentes nuevos de la tabla "Interfaz" del
  plan (`Temporizador`, `EstadoSala`, `CampoCodigoSala`, `CodigoSala`, `ListaParticipantes`,
  `BarraControlesDocente`, `DistribucionRespuestas`, `TablaPosiciones`, `Podio`,
  `PosicionPropia`, `VisorDiapositiva`, `EscanerQR`, `ActividadEnVivo`) y las props nuevas de los
  componentes de actividad (`enVivo`)
- [x] T005 [specs] `docs/diseno.md` sección 4, "Editor (solo web)": `TarjetaSala`,
  `TarjetaPresentacion`, `CampoPdf`, `PasoLinea`, `TablaResultados`
- [x] T006 [specs] `docs/diseno.md` secciones 2 y 5: tokens `proyector1`, `proyector2` y
  `proyectorCuerpo`; patrones "Sala en vivo del docente", "Proyector", "Vista del participante",
  "Unirse" y "Armar una sala"; iconos de en vivo
- [x] T007 [specs] `docs/arquitectura.md`: sección "Tiempo real (F17)" con el diagrama SSE +
  `POST`, el motor de una instancia, `AULA_EN_VIVO`, presentaciones en PostgreSQL y la fila "Aula
  en vivo" en "Reparto de funciones"
- [x] T008 [specs] `contrato/contrato.ts` según `contracts/contrato.md` y `contrato/VERSION` a
  0.15.0
- [x] T009 [P] [back] Crear `feature/F17-aula-en-vivo` desde `main`
- [x] T010 [P] [web] Crear `feature/F17-aula-en-vivo` desde `main`
- [x] T011 [P] [movil] Crear `feature/F17-aula-en-vivo` desde `main`
- [x] T012 [specs] `npm run contrato:copiar` y `npm run contrato:revisar`; commit `F17: contrato
  0.15.0` en cada repo de código

**Verificación A**: `npm run contrato:revisar`; `npx prettier --check` sobre lo cambiado; en cada
repo de código, `npx tsc --noEmit` (o `npm run build` en la web) sigue pasando con el contrato
nuevo.

---

## Fase 2 (etapa B): Backend (brote_backend_express)

- [x] T013 [back] `src/config/entorno.ts` (`aulaEnVivo`), `.env.example` (`AULA_EN_VIVO=1`) y
  `src/rutas/configuracion.ts` (`aulaEnVivo`)
- [x] T014 [back] `prisma/schema.prisma`: `Presentacion`, `SalaEnVivo`, `ParticipanteSala`,
  `RespuestaEnVivo` y sus relaciones en `User`, `Grupo` y `Organizacion` (data-model.md)
- [x] T015 [back] `prisma/migrations/*_f17_aula_en_vivo/migration.sql` con `npx prisma migrate
  dev --name f17_aula_en_vivo`, más los `CHECK` y el índice único parcial del código; `npm run
  bd:generar`
- [x] T016 [P] [back] `src/servicios/vivo/reloj.ts` (`ahora()` reemplazable) y
  `src/servicios/vivo/ofuscacion.ts` (`claveParticipante`, `ofuscar`, `desofuscar`)
- [x] T017 [P] [back] `src/servicios/vivo/calificar.ts`: recalificar los 8 tipos (con
  `normalizarRespuesta`, `normalizarComando`/`comandoAceptado` y `fichaCorrecta` copiadas de la
  web) y `puntosJuego` con `PUNTOS_JUEGO`
- [x] T018 [back] `package.json` (`"pruebas"`) y `src/servicios/vivo/ofuscacion.prueba.ts` y
  `src/servicios/vivo/calificar.prueba.ts` (los casos de cada tipo, iguales a los del cliente)
- [x] T019 [P] [back] `src/validacion/vivo.ts`: `CuerpoCrearSala`, `CuerpoUnirse`, `CuerpoOrden`,
  `CuerpoAccionParticipante`, `CuerpoAvanzar` y la presentación (`titulo`, `paginas`)
- [x] T020 [back] `src/validacion/vivo.ts`: `validarRespuesta(respuesta, actividad)` para los 8
  tipos (forma exacta, rangos, permutaciones, largos)
- [x] T021 [P] [back] `src/servicios/progreso.ts`: separar `guardarProgreso` de
  `registrarProgreso` sin cambiar su comportamiento
- [x] T022 [back] `src/servicios/vivo/presentaciones.ts`: subir (bytes, `%PDF-`/`%%EOF`, huella,
  tope de 30), listar, borrar (409 en uso) y traer bytes con permisos
- [x] T023 [back] `src/rutas/vivo/presentaciones.ts` con `express.raw` de 25 MB solo en el `POST`
  y las cabeceras de `GET …/archivo`
- [x] T024 [P] [back] `package.json`: `pdfjs-dist` (versión fija) y `src/rutas/vivo/pdfjs.ts`
  (solo `pdf.min.mjs` y `pdf.worker.min.mjs`)
- [x] T025 [back] `src/servicios/vivo/salas.ts`: crear (permisos de curso, aula y organización;
  congelar actividades; código libre; secreto), listar y borrar
- [x] T026 [back] `src/servicios/vivo/vistas.ts`: `vistaDocente` y `vistaParticipante` (puras,
  con la actividad ofuscada y sin soluciones en claro)
- [x] T027 [back] `src/servicios/vivo/motor.ts`: salas activas, rehidratar, cola por sala,
  suscriptores y avisos (docente a lo sumo 4 por segundo)
- [x] T028 [back] `src/servicios/vivo/motor.ts`: órdenes del ritmo del docente, pausa y
  temporizador de cierre
- [x] T029 [back] `src/servicios/vivo/motor.ts`: unirse (todas las reglas de la spec) y acciones
  sobre participantes
- [x] T030 [back] `src/servicios/vivo/motor.ts`: respuestas fuera de la cola (hora de llegada,
  gracia, idempotencia, recalificar, puntos, racha, cerrar al responder todos)
- [x] T031 [back] `src/servicios/vivo/motor.ts`: ritmo propio y examen (orden, avanzar, relojes
  con tiempo extra, revisión de 1 s, entrega)
- [x] T032 [back] `src/servicios/vivo/salas.ts`: terminar (entregar, resultados y
  `contarComoAvance` con `guardarProgreso`) y `traerResultados`
- [x] T033 [P] [back] `src/middleware/eventos.ts` (SSE: cabeceras, `retry`, latido, cierre) y
  `src/middleware/limites.ts` (cubetas de fichas)
- [x] T034 [back] `src/rutas/vivo/salas.ts`: unirse, salas, vista, eventos, órdenes,
  participantes, respuestas, avanzar y resultados
- [x] T035 [back] `src/rutas/vivo/salas.ts`: `GET …/imagenes/:idImagen` (solo imágenes de su línea
  de tiempo, con las cabeceras de F13)
- [x] T036 [back] `src/rutas/vivo.ts` (404 apagado, sesión) y `src/rutas/index.ts`
- [x] T037 [back] `src/servidor.ts`: terminar salas vencidas en el intervalo de limpieza
- [x] T038 [back] `src/servicios/vivo/motor.prueba.ts`: tiempos, tardías, idempotencia, pausa,
  esperar a todos, examen con tiempo extra, rehidratar
- [x] T039 [back] `src/servicios/vivo/vistas.prueba.ts`: la foto del participante no trae
  ninguna solución en claro, con cada tipo
- [x] T040 [P] [back] `scripts/presentaciones-prueba.ts`: los cuatro PDF de prueba, sin paquetes
- [x] T041 [P] [back] `scripts/datos-prueba.ts` y `scripts/sembrar-cursos.ts`: el curso "Clase en
  vivo de prueba"
- [x] T042 [back] `scripts/carga-en-vivo.ts` y `"carga:en-vivo"` en `package.json`
- [x] T043 [back] `README.md`: `AULA_EN_VIVO`, `npm run pruebas`, `npm run carga:en-vivo` y los PDF
  de prueba

**Verificación B**: `npx tsc --noEmit && npm run lint`, `npx prettier --check` sobre lo
cambiado, `npm run pruebas`, `npm run carga:en-vivo -- --participantes 100` (y 300), y los curl de
quickstart.md (secciones 2, 6, 9 y 12) con dos clientes de prueba.

**Hecho (2026-11-27)**: 50 pruebas en verde; prueba de humo HTTP de 43 comprobaciones (PDF,
crear, unirse, SSE, órdenes, respuestas, límite, expulsar, terminar, resultados); carga con 100
participantes: propagación p95 36 ms, confirmación p95 23 ms, 500 de 500 respuestas y 0 errores;
con 300: 37 ms, 53 ms, 1500 de 1500 y 0 errores (cliente y API en la misma computadora).

---

## Fase 3 (etapa C): Web (brote_web_react)

- [x] T044 [web] `package.json`: `pdfjs-dist` (la misma versión) y `uqr`
- [x] T045 [P] [web] `src/servicios/vivo.ts` (todas las rutas de `/vivo`) y `aulaEnVivo` de
  `src/servicios/configuracion.ts` disponible donde ya se lee la configuración
- [x] T046 [P] [web] `src/utilidades/ofuscacion.ts` y `src/utilidades/reloj.ts` (desfase y tiempo
  restante), con los ejemplos de las pruebas del backend
- [x] T047 [P] [web] `src/utilidades/csv.ts` con lo de `src/paginas/Estudio/Estudio.tsx`, que pasa
  a usarlo
- [x] T048 [web] `src/hooks/useSalaEnVivo.ts`: `EventSource` con `withCredentials`, sondeo tras
  tres fallos, desfase y `conexion`
- [x] T049 [web] `src/actividades/tipos.ts`: la prop opcional `enVivo` (`PropsEnVivo`)
- [x] T050 [P] [web] `src/actividades/OpcionMultiple/OpcionMultiple.tsx` con `enVivo`
- [x] T051 [P] [web] `src/actividades/CompletarEspacios/CompletarEspacios.tsx`
- [x] T052 [P] [web] `src/actividades/Emparejar/Emparejar.tsx`
- [x] T053 [P] [web] `src/actividades/Clasificar/Clasificar.tsx`
- [x] T054 [P] [web] `src/actividades/Ordenar/Ordenar.tsx`
- [x] T055 [P] [web] `src/actividades/BancoPalabras/BancoPalabras.tsx`
- [x] T056 [P] [web] `src/actividades/GrafoCommits/GrafoCommits.tsx`
- [x] T057 [P] [web] `src/actividades/TerminalSimulada/TerminalSimulada.tsx`
- [x] T058 [P] [web] `src/actividades/Teoria/Teoria.tsx` y
  `src/actividades/TarjetaMemoria/TarjetaMemoria.tsx`: `enVivo` (sin barra a ritmo del docente;
  la tarjeta obedece a `volteada`)
- [x] T059 [web] `src/contextos/ContextoImagenes.ts` y `src/componentes/ImagenCurso/ImagenCurso.tsx`:
  la ruta de las imágenes de una sala
- [x] T060 [web] `src/actividades/ActividadEnVivo/ActividadEnVivo.tsx` (diseno.md, sección 4)
- [x] T061 [P] [web] `src/componentes/Temporizador/` (sección 4; anuncios y reducir movimiento)
- [x] T062 [P] [web] `src/componentes/EstadoSala/` y `src/componentes/PosicionPropia/`
- [x] T063 [P] [web] `src/componentes/CampoCodigoSala/` y `src/componentes/CodigoSala/` (QR con
  `uqr`)
- [x] T064 [P] [web] `src/componentes/VisorDiapositiva/` (pdf.js con `import()`, endurecido, texto
  para el lector de pantalla)
- [x] T065 [P] [web] `src/componentes/ListaParticipantes/` y
  `src/componentes/BarraControlesDocente/`
- [x] T066 [P] [web] `src/componentes/DistribucionRespuestas/`, `src/componentes/TablaPosiciones/`
  y `src/componentes/Podio/`
- [x] T067 [P] [web] `src/componentes/TarjetaSala/`, `src/componentes/TarjetaPresentacion/` y
  `src/componentes/CampoPdf/`
- [x] T068 [P] [web] `src/componentes/PasoLinea/` y `src/componentes/TablaResultados/`
- [x] T069 [web] `src/paginas/Estudio/SeccionEnVivo.tsx` y la pestaña "En vivo" en
  `src/paginas/Estudio/Estudio.tsx`, con subir presentación (diseno.md, "Sala en vivo del docente")
- [x] T070 [web] `src/paginas/Estudio/Estudio.tsx`: "Clase en vivo" en la tarjeta de cada aula
- [x] T071 [web] `src/paginas/ArmarSala/ArmarSala.tsx` (diseno.md, "Armar una sala")
- [x] T072 [web] `src/paginas/PanelSala/PanelSala.tsx` (diseno.md, "Sala en vivo del docente")
- [x] T073 [web] `src/paginas/Proyector/Proyector.tsx` (diseno.md, "Proyector")
- [x] T074 [web] `src/paginas/UnirseSala/UnirseSala.tsx` (diseno.md, "Unirse")
- [x] T075 [web] `src/paginas/SalaParticipante/SalaParticipante.tsx` (diseno.md, "Vista del
  participante"), con las respuestas en vuelo en un `useReducer`
- [x] T076 [web] `src/paginas/ResultadosSala/ResultadosSala.tsx` con los dos CSV
- [x] T077 [web] `src/rutas.tsx` y el enlace "En vivo" de `src/componentes/Layout/Layout.tsx`

**Verificación C**: `npm run build && npm run lint`, `npx prettier --check` sobre lo cambiado, y
quickstart.md con el docente, el proyector y dos participantes web.

**Hecho (2026-11-30)**: build, lint y Prettier en verde. Prueba manual en Chrome con el docente y
el proyector en `127.0.0.1:5174`, un participante web en `localhost:5173` (dos sesiones) y un
segundo participante por script que contesta mal: subir PDF (no es PDF, 201 páginas, el bueno),
armar una clase guiada con diapositivas y la lección "Todo en vivo" (con "Contar como avance"),
seguir al presentador, voltear, las 8 preguntas (enviada, cerrar al responder todos, mostrar
respuestas, revelar, repetir, cerrar respuestas sin contestar, pausa), resultados y los dos CSV;
juego (tiempo, últimos segundos, puntos, racha, posiciones, cierre por tiempo, podio); examen
(tiempo total con +50 %, enviar, salir con confirmación, recargar a la mitad, entrega, resultados
por pregunta); ritmo propio (diapositiva con "Continuar", pregunta vencida, resultado al momento);
unirse (enlace, docente de la sala, código que no existe); reiniciar la API a mitad de la sala;
tema claro y variante editorial del panel.

---

## Fase 4 (etapa D): Móvil (brote_mobile_expo)

- [ ] T078 [movil] `npx expo install react-native-webview expo-camera` y, en `app.json`, el
  plugin de `expo-camera` con el texto del permiso
- [ ] T079 [movil] `src/servicios/eventosSala.ts` (`expo/fetch`, eventos, reconexión, sondeo) y
  probarlo **primero** en el iPhone contra la API local
- [ ] T080 [P] [movil] `src/servicios/vivo.ts` y `src/utilidades/ofuscacion.ts` y
  `src/utilidades/reloj.ts`, iguales a los de la web
- [ ] T081 [movil] `src/hooks/useSalaEnVivo.ts` (con `AppState`)
- [ ] T082 [movil] `src/actividades/tipos.ts`: la prop opcional `enVivo` (`PropsEnVivo`)
- [ ] T083 [P] [movil] `src/actividades/OpcionMultiple.tsx` con `enVivo`
- [ ] T084 [P] [movil] `src/actividades/CompletarEspacios.tsx`
- [ ] T085 [P] [movil] `src/actividades/Emparejar.tsx`
- [ ] T086 [P] [movil] `src/actividades/Clasificar.tsx`
- [ ] T087 [P] [movil] `src/actividades/Ordenar.tsx`
- [ ] T088 [P] [movil] `src/actividades/BancoPalabras.tsx`
- [ ] T089 [P] [movil] `src/actividades/GrafoCommits.tsx`
- [ ] T090 [P] [movil] `src/actividades/TerminalSimulada.tsx`
- [ ] T091 [P] [movil] `src/actividades/Teoria.tsx` y `src/actividades/TarjetaMemoria.tsx`: `enVivo`
- [ ] T092 [movil] `src/contextos/ContextoImagenes.ts` y `src/componentes/ImagenCurso.tsx`: la ruta
  de las imágenes de una sala
- [ ] T093 [movil] `src/componentes/ActividadEnVivo.tsx`
- [ ] T094 [P] [movil] `src/componentes/Temporizador.tsx` (anuncios con
  `announceForAccessibility`, reducir movimiento)
- [ ] T095 [P] [movil] `src/componentes/EstadoSala.tsx` y `src/componentes/PosicionPropia.tsx`
- [ ] T096 [P] [movil] `src/componentes/CampoCodigoSala.tsx` y `src/componentes/EscanerQR.tsx`
- [ ] T097 [movil] `src/componentes/VisorDiapositiva.tsx` (`WebView` con `baseUrl`, pdf.js de
  `RUTA_PDFJS`, mensajes, gestos)
- [ ] T098 [movil] `src/app/vivo/unirse.tsx` (diseno.md, "Unirse")
- [ ] T099 [movil] `src/app/vivo/[idSala].tsx` (diseno.md, "Vista del participante")
- [ ] T100 [movil] `src/componentes/NavegacionRaiz.tsx` (las dos pantallas con sesión) y "Unirse a
  una clase" en `src/app/(tabs)/index.tsx`

**Verificación D**: `npx tsc --noEmit && npm run lint`, `npx prettier --check` sobre lo cambiado,
y quickstart.md en el iPhone con un docente web y otro participante web.

---

## Fase 5: Cierre

- [ ] T101 [specs] Integrar `data-model.md` a `specs/02-modelo-datos.md`
- [ ] T102 [specs] Integrar las pantallas a `specs/01-navegacion.md`
- [ ] T103 [specs] `specs/00-proyecto.md`: F17 y F18
- [ ] T104 [specs] `npm run contrato:revisar`
- [ ] T105 [specs] Revisar que `spec.md`, `plan.md` y `quickstart.md` coinciden con lo construido

---

## Fase 6: Validación manual

Una por criterio de spec.md, con su plataforma. Se marcan aquí y en spec.md.

### Presentaciones

- [ ] V01 [web] Al subir el PDF de prueba veo su primera página, "5 páginas" y su peso; al guardarlo
  aparece en "Presentaciones" de "En vivo".
- [ ] V02 [web] Un PNG renombrado a `.pdf`, un PDF de más de 25 MB y un PDF de 201 páginas se
  rechazan con su mensaje y no aparecen en la lista.
- [ ] V03 [web] La pantalla de subir explica cómo exportar a PDF desde PowerPoint, Keynote y Google
  Slides.
- [x] V04 [backend] Pedir los bytes de una presentación sin ser su docente ni participante de una
  sala que la use se rechaza.

### Crear una sala

- [ ] V05 [web] Al agregar la lección con la pregunta abierta, esa actividad aparece como "No
  disponible en vivo" y no entra a la línea de tiempo; las demás de la lección sí.
- [ ] V06 [web] Puedo intercalar diapositivas y actividades, reordenarlas y quitarlas, y el número
  de cada paso se actualiza.
- [ ] V07 [web] En "Juego" no puedo crear la sala con una pregunta sin tiempo; en "Examen", sin
  tiempo total ni por pregunta. El mensaje dice qué falta y no se pierde lo armado.
- [ ] V08 [web] Con "Contar como avance del curso", el armado dice qué lecciones contarán y que la
  de la pregunta abierta no.
- [ ] V09 [web] Si edito el curso después de crear la sala, la sala sigue con las actividades como
  estaban.
- [ ] V10 [web] Desde la tarjeta de un aula, "Clase en vivo" abre el armado con el aula y su curso
  ya elegidos.

### Unirse

- [ ] V11 [web] Con la cuenta A, al abrir el enlace de la sala sin sesión, entro y llego a su sala
  de espera.
- [ ] V12 [web] En "En vivo" del encabezado, con el código de 6 dígitos, llego a la sala de espera;
  "Entrar" está deshabilitado con menos de 6 dígitos.
- [ ] V13 [móvil] En "Unirse a una clase" escribo el código y llego a la sala de espera.
- [ ] V14 [móvil] Con "Escanear QR" apunto al QR del proyector y llego a la sala de espera; un QR
  de otra cosa dice "Este QR no es de una sala de Brote.".
- [ ] V15 [móvil] Si niego el permiso de la cámara, veo el aviso con "Abrir ajustes" y puedo
  escribir el código.
- [ ] V16 [web, móvil] Al entrar, aparezco con el nombre de mi cuenta al momento en el panel del
  docente y en el proyector.
- [ ] V17 [web, móvil] Con la entrada bloqueada, la cuenta B ve "La entrada a esta sala está
  cerrada."; la cuenta A, que ya estaba, puede salir y volver a entrar.
- [ ] V18 [web, móvil] Si el docente expulsa a la cuenta B, ve "El docente te sacó de esta sala." y
  no puede volver a entrar con el código.
- [ ] V19 [web, móvil] Si el docente oculta el nombre de la cuenta A, el proyector y la tabla
  muestran "Participante N" y el panel del docente sigue mostrando su nombre.
- [ ] V20 [web, móvil] En una sala de un aula, una cuenta que no es alumno del aula ve "Esta sala
  es solo para los alumnos de su aula.".
- [ ] V21 [web, móvil] Un código que no existe dice "No hay ninguna sala abierta con ese código.".

### Clase guiada

- [ ] V22 [web, móvil] Al pulsar "Empezar" y "Siguiente", el proyector y los dos participantes ven
  el mismo paso en menos de un segundo.
- [ ] V23 [web, móvil] En una diapositiva, como participante paso a la anterior, veo "El
  presentador va en la diapositiva {n}" y "Seguir al presentador" me regresa; no puedo pasar a una
  que el docente no ha mostrado.
- [ ] V24 [web, móvil] En una opción múltiple, al comprobar veo "Respuesta enviada" sin saber si
  acerté; el panel del docente ve subir el conteo y la distribución.
- [ ] V25 [web, móvil] Al pulsar "Revelar respuesta", el proyector muestra la respuesta correcta y
  la distribución, y cada participante ve si acertó como en una lección.
- [ ] V26 [web, móvil] Con "Cerrar cuando respondan todos", la pregunta se cierra sola cuando
  contestan los dos participantes.
- [ ] V27 [web] "Repetir pregunta" vuelve a abrir la pregunta para todos, y los resultados la
  cuentan como dos preguntas.
- [ ] V28 [web, móvil] Las 8 actividades en vivo (opción múltiple, completar espacios, emparejar,
  clasificar, ordenar, banco de palabras, grafo de commits y terminal simulada) se contestan en
  los dos clientes y se califican igual que en una lección.
- [ ] V29 [web, móvil] En una tarjeta, al pulsar "Voltear" en el panel, se voltea en el proyector y
  en los participantes.

### Juego

- [ ] V30 [web, móvil] Al cerrarse la pregunta por tiempo, cada participante ve si acertó y sus
  puntos, y el proyector la respuesta correcta y la distribución.
- [ ] V31 [web, móvil] Un acierto en el primer segundo vale cerca de 1000 y uno al final cerca de
  500; un fallo vale 0 y la racha vuelve a cero.
- [ ] V32 [web, móvil] Con tres aciertos seguidos, el tercero suma 200 de racha.
- [ ] V33 [web, móvil] "Ver posiciones" muestra en el proyector a los 5 primeros y a cada
  participante su lugar y sus puntos; al terminar, el proyector muestra el podio.
- [x] V34 [backend] Mandar una respuesta con un resultado o unos puntos inventados no cambia los
  puntos que da el servidor.

### Ritmo propio

- [ ] V35 [web, móvil] Cada participante avanza por su cuenta, ve al momento si acertó y el panel
  del docente muestra en qué paso va cada uno y sus aciertos.
- [ ] V36 [web, móvil] Con "Orden aleatorio", los dos participantes ven las preguntas en distinto
  orden.
- [ ] V37 [web, móvil] Al terminar su línea de tiempo, el participante ve "Acertaste {a} de {p}".

### Examen

- [ ] V38 [web, móvil] Al enviar una respuesta veo "Respuesta guardada" sin saber si acerté y paso
  a la siguiente; no puedo volver a la anterior.
- [ ] V39 [web, móvil] El tiempo total que me queda se ve siempre, y al acabarse el examen se
  entrega solo.
- [ ] V40 [web, móvil] Si cierro la app (o la pestaña) a mitad y vuelvo a entrar, sigo en la misma
  pregunta, con lo que ya envié guardado y el tiempo descontado.
- [ ] V41 [web, móvil] Con 50 % de tiempo extra para la cuenta A, su tiempo total es 1.5 veces el
  de la cuenta B, también si se lo doy a mitad del examen.
- [ ] V42 [web, móvil] Después de entregar, al volver a entrar veo "Ya entregaste este examen.".
- [ ] V43 [web, móvil] Con "Mostrar resultados al terminar", al terminar la sala veo mis aciertos y,
  por pregunta, si acerté y la respuesta correcta; sin esa opción, "Tu examen se entregó".

### Control del docente y tiempo

- [ ] V44 [web, móvil] Con "Pausar", los relojes se detienen, todos ven "En pausa" y no se puede
  contestar; al reanudar siguen con el tiempo que les quedaba.
- [ ] V45 [web, móvil] Con la hora del teléfono adelantada 5 minutos, el tiempo restante que veo es
  el mismo que en el proyector.
- [ ] V46 [web, móvil] Una respuesta que llega después del cierre se rechaza con "Se acabó el
  tiempo de esta pregunta." y no cuenta.
- [ ] V47 [web] "Saltar" en una pregunta abierta la cierra y no aparece en ningún resultado.
- [ ] V48 [web] "Terminar sala" pide confirmación; al confirmar, todos pasan a su pantalla final y
  el código deja de servir.

### Resiliencia

- [ ] V49 [web, móvil] Si apago el wifi del participante a mitad de una pregunta y lo enciendo,
  vuelvo al mismo paso con mi respuesta (si ya la había mandado) y mis puntos.
- [ ] V50 [web, móvil] Si mando una respuesta sin conexión y la conexión vuelve antes del cierre,
  la respuesta se envía sola una vez y cuenta una vez.
- [ ] V51 [web, móvil] Si reinicio la API a mitad de una pregunta, todos ven "Reconectando…" y
  vuelven a la sala en el mismo paso; la pregunta cierra a su hora y las respuestas ya enviadas
  siguen.
- [ ] V52 [web] Si cierro el panel del docente y lo abro otra vez, la sala sigue como estaba.

### Resultados y avance

- [ ] V53 [web] Al terminar, los resultados por participante y por pregunta coinciden con lo que
  pasó, y las preguntas van de la más fallada a la menos.
- [ ] V54 [web] "Exportar por participante" y "Exportar por pregunta" bajan un CSV que abre bien en
  una hoja de cálculo, con acentos.
- [ ] V55 [web, móvil] Con "Contar como avance del curso", al terminar, la cuenta A ve como
  completadas en "Mis cursos" / "Mi panel" las lecciones completas de la sala, con sus aciertos;
  la de la pregunta abierta no.
- [ ] V56 [web, móvil] Si con eso la cuenta A completó un curso que da insignia, la ve en "Mis
  insignias".
- [ ] V57 [web, móvil] Sin "Contar como avance del curso", el avance de los participantes no
  cambia.

### Accesibilidad

- [ ] V58 [web, móvil] El tiempo restante siempre se dice con número y texto ("Quedan 12
  segundos"), nunca solo con color; en los últimos 10 segundos también cambia su icono.
- [ ] V59 [web, móvil] Con lector de pantalla se anuncian el cambio de paso ("Pregunta 3 de 10"),
  el tiempo restante (a los 60, 30, 10 y 5 segundos de una pregunta, y a los 30, 10, 5 y 1 minutos
  del total de un examen), la pausa, el cierre y el resultado.
- [ ] V60 [web, móvil] Con "reducir movimiento", el reloj, el podio y los cambios de paso no se
  animan.
- [ ] V61 [web, móvil] Todo lo que se pulsa en la vista del participante mide al menos 44 pt.
- [ ] V62 [web] El proyector usa letra grande y superficies opacas, cumple el contraste en modo
  claro y oscuro y se puede manejar desde el panel con teclado (Siguiente, Revelar, Pausar).
- [ ] V63 [web, móvil] La diapositiva tiene su texto disponible para el lector de pantalla.

### Seguridad

- [x] V64 [backend] Un participante que manda una orden del docente, o un usuario que pide el panel
  o los resultados de una sala que no es suya, recibe un rechazo y la sala no cambia.
- [x] V65 [backend] La foto que recibe un participante no trae ninguna solución en claro (la prueba
  automática lo comprueba con cada tipo).
- [x] V66 [backend] Un participante que manda más de 5 mensajes por segundo recibe "Espera un
  momento." en los de más y la sala sigue normal.
- [x] V67 [backend] Una respuesta con forma inválida (índices fuera de rango, más textos que
  espacios, textos más largos que el límite) se rechaza sin guardar nada.
- [ ] V68 [web, móvil] Un nombre o un texto de curso con HTML se ve como texto en el panel, el
  proyector y la vista del participante.

### Carga

- [x] V69 [backend] La prueba de carga con 100 participantes en una sala, en una instancia, termina
  con p95 de propagación de una orden por debajo de 500 ms, p95 de confirmación de una respuesta
  por debajo de 300 ms, cero respuestas perdidas o duplicadas y cero errores.

### Opcional y diseño

- [ ] V70 [web, móvil] Con el aula en vivo apagada en la instancia, no aparece nada de en vivo en
  ningún cliente, y cursar, crear cursos y las aulas funcionan como antes.
- [ ] V71 [web, móvil] El panel, el proyector y la vista del participante se ven bien con el
  aspecto "vidrio" y con "editorial", en modo claro y oscuro.

---

## Dependencias

- La fase 1 va antes que todo; T012 necesita T008 a T011.
- En el backend: T014 → T015 → todo lo que usa la base. T016 y T017 → T018, T026 y T030. T025 a
  T032 → T034. T036 al final de las rutas.
- La web y el móvil necesitan el backend de la fase 2. El móvil va después de la web (etapa D),
  aunque sus tareas no dependen de las de la web.
- T079 (el SSE en el iPhone) va primero en la fase 4: si falla, se sigue con el sondeo y se avisa.
- Cierre y validación al final.
