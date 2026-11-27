# Investigación: F17 Aula en vivo

Lo que esta feature tiene de nuevo. El stack, `fetch` propio, Context, CSS Modules, la
validación manual y el almacenamiento de archivos en PostgreSQL ya están decididos
(`docs/decisiones/`); aquí solo va lo que el aula en vivo agrega: tiempo real, estado de una
sala, presentaciones en PDF y calificar en vivo.

Las decisiones de producto se tomaron con el usuario el 2026-11-27, una por una; cada punto
dice cuál se eligió y qué se descartó. El resumen queda en la decisión
[0021](../../../docs/decisiones/0021-aula-en-vivo-tiempo-real-y-presentador.md).

## Lo que ya hay y cambia el diseño

1. **Hoy las actividades se califican en el cliente.** Cada componente recibe la actividad
   completa, con la respuesta (`correcta`, `aceptadas`, `comandos`, el orden de
   `elementos`…), y llama a `alTerminar("acierto" | "fallo")`. El servidor no recalifica:
   `registrarProgreso` solo comprueba que `preguntas` cuadre con la lección (research de F04,
   punto 1). En vivo, lo que se compara entre alumnos (tabla, podio, resultados) no puede
   depender de lo que diga cada cliente (punto 4).
2. **La API de producción corre en Vercel como función** (`api/index.ts`, Neon como base) y la
   web le reenvía `/api/*` con un `rewrite` (diario de decisiones de la web, 2026-11-22). En una
   función no hay un proceso que viva toda la clase ni memoria compartida entre instancias
   (punto 8).
3. **El móvil corre en Expo Go (SDK 58)**: solo puede usar lo que trae Expo Go. React Native
   trae `WebSocket`, pero no `EventSource`; `react-native-webview` y `expo-camera` sí vienen en
   Expo Go.
4. **El móvil exige sesión para todo** (`Stack.Protected` en `NavegacionRaiz`). Como en vivo
   siempre se entra con cuenta (punto 6), las pantallas nuevas van dentro de la zona con sesión.

## 1. Transporte en tiempo real

Lo que hay que mover: el docente da una orden (siguiente, revelar, pausar) y **todos** los
participantes deben enterarse en menos de medio segundo; cada participante manda su respuesta
(una por pregunta) y el docente ve el conteo subir. Es un patrón **uno-a-muchos** con pocas
subidas.

| | SSE + POST | WebSocket (`ws`) | Sondeo adaptativo |
|---|---|---|---|
| **Servidor (Express 5)** | Sin paquete: `res.write()` con `text/event-stream` | Paquete `ws` y manejar el `upgrade` del servidor HTTP a mano (sesión, validación y límites fuera de Express) | Sin paquete: un `GET` más |
| **Web** | `EventSource` nativo, con reconexión y `Last-Event-ID`; la cookie viaja con `withCredentials` | `WebSocket` nativo, sin reconexión: hay que escribirla | `fetch` normal |
| **Móvil (Expo Go)** | Sin `EventSource`: se lee el cuerpo con `fetch` de `expo/fetch` (con *streaming* desde el SDK 52) y se separan los eventos a mano (~40 líneas) | `WebSocket` nativo y probado; admite cabeceras (Bearer) | `fetch` normal |
| **Del cliente al servidor** | `POST` REST normales: misma validación, `ErrorApi`, `RespuestaError` y `contracts/api.md` | Mensajes propios por el socket: un segundo protocolo que validar y documentar | `POST` normales |
| **Reconexión** | El navegador reconecta solo; el primer evento es la foto completa de la sala | A mano: latido, reintento y pedir la foto | Natural |
| **Proxies y redes escolares** | HTTPS normal; pide `X-Accel-Buffering: no`, sin compresión y un latido cada 20 s | Algunas redes escolares o corporativas bloquean el `Upgrade` | Pasa por cualquier proxy |
| **Latencia** | < 100 ms en la misma red | < 100 ms | La del intervalo (1 a 2 s): injusta para puntos por rapidez |
| **Costo con 100 participantes** | 100 conexiones abiertas en un proceso de Node: trivial | Igual | 50 a 100 peticiones por segundo solo para preguntar si hay algo nuevo |
| **En Vercel** | Hasta la duración máxima de la función (5 min por defecto), y cada conexión puede caer en otra instancia sin memoria compartida | Vercel ya admite WebSocket en funciones (beta pública; en octubre de 2026 se reportó disponible para todos), con el mismo límite y la misma falta de memoria compartida: Vercel recomienda guardar salas y presencia en un almacén externo (Redis) | Funciona si el estado vive en la base |

- **Decisión**: **SSE para lo que baja y `POST` para lo que sube**, con **sondeo de
  respaldo** al mismo `GET` de la foto de la sala cuando el *stream* falla tres veces seguidas
  (cada 1 s con una pregunta abierta y cada 2 s en lo demás).
- **Por qué**: el tráfico es uno-a-muchos, así que la ventaja bidireccional del WebSocket casi
  no se usa; SSE no agrega paquetes, toda entrada sigue siendo una ruta REST validada
  (principio III), la web reconecta sola y el respaldo reutiliza el `GET` que ya hace falta para
  recuperar la sala.
- **Descartadas**: WebSocket (un paquete y un segundo protocolo por un beneficio que este
  patrón casi no aprovecha) y solo sondeo (latencia injusta para el modo juego).
- **Riesgo**: el SSE del móvil con `expo/fetch` no está documentado para `text/event-stream`;
  se prueba en el iPhone al principio de la etapa D. Si falla, el móvil usa el sondeo sin que
  cambie nada del servidor.

Fuentes: [Vercel, WebSockets en funciones](https://vercel.com/docs/functions/websockets),
[Vercel, tiempo real](https://vercel.com/docs/solutions/realtime),
[Vercel, ¿las funciones admiten WebSocket?](https://vercel.com/kb/guide/do-vercel-serverless-functions-support-websocket-connections),
[prueba independiente del límite de 5 min](https://dev.classmethod.jp/en/articles/vercel-functions-websocket-public-beta-verification/),
[Expo SDK 52 y `expo/fetch` con streaming](https://tech.fusic.co.jp/posts/expo-streaming-fetch-api).

## 2. Estado de la sala

- **Decisión**: **PostgreSQL es la fuente de verdad durable; el motor en memoria es el único
  que escribe**, en una sola instancia.
  - Todo lo que debe sobrevivir a un reinicio va a la base **antes** de anunciarse: la sala
    (modo, configuración, línea de tiempo congelada), el paso actual con su fase y sus marcas de
    tiempo absolutas (`abiertoEn`, `terminaEn`, `pausadaEn`), los participantes y cada respuesta
    con su resultado y sus puntos.
  - El motor guarda en memoria una copia de cada sala activa, sus conexiones abiertas y los
    conteos que ve el docente. Atiende las órdenes de cada sala **una por una** (una cola por
    sala): escribe en la base, actualiza la memoria y avisa. Una respuesta es una fila con
    llave única (sala, participante, paso): mandarla dos veces no crea dos.
  - Al arrancar no carga nada: la primera petición a una sala la trae de la base
    (*rehidratar*) y reprograma su temporizador con lo que le quede.
- **El tiempo se deriva de marcas absolutas**: una pregunta está abierta si
  `ahora < terminaEn`. El `setTimeout` del motor solo sirve para **anunciar** el cierre a
  tiempo; si el proceso se reinicia, la pregunta igual cerró a su hora y las respuestas tardías
  se rechazan comparando con `terminaEn`. Pausar guarda `pausadaEn`; reanudar recorre
  `terminaEn` lo que duró la pausa.
- **Lo que viaja es la foto, no el cambio**: cada evento lleva la vista completa de la sala
  para quien la recibe (docente, proyector o participante, con su propia respuesta y sus
  puntos), con una `version` que sube en cada cambio. Así no hay cambios que se pierdan:
  - **Reconexión**: el primer evento al volver es la foto actual, con la posición, la respuesta
    del paso actual (si ya contestó) y el puntaje. No se reenvía historia.
  - **Respuesta en vuelo**: el cliente la guarda en memoria con un id propio y la reintenta
    hasta que el servidor confirme; el servidor devuelve lo mismo si ya la tenía (idempotente).
    Si la pregunta cerró mientras tanto, el rechazo lo dice.
  - Al docente, los conteos que cambian con cada respuesta se le mandan como mucho 4 veces por
    segundo; al alumno, solo cuando cambia algo suyo o de la fase.
- **Varias instancias** quedan fuera de F17 (punto 8).

## 3. Presentación en PDF

| | (a) PDF con pdf.js en cada cliente | (b) PPTX con LibreOffice en el servidor | (c) Solo PDF + instrucciones | (d) Imágenes por diapositiva en PostgreSQL |
|---|---|---|---|---|
| **Web** | `pdfjs-dist`, cargado solo en las pantallas en vivo | Como (d) ya convertido | — | `ImagenCurso` de siempre |
| **Móvil (Expo Go)** | pdf.js no corre en React Native: va dentro de `react-native-webview` (viene en Expo Go) | Como (d) | — | `expo-image` y el `VisorImagen` de F13 |
| **Seguridad** | Cada dispositivo interpreta un PDF ajeno: pdf.js tuvo ejecución de código por un PDF malicioso (CVE-2024-4367, arreglado en 4.2.67; mitigación `isEvalSupported: false`) | Un proceso grande que interpreta archivos ajenos, con historial de fallas; hay que aislarlo | — | El servidor no interpreta el PDF; valida imágenes como en F13 |
| **Self-hosting** | Nada extra | Cientos de MB y CPU por conversión; no cabe en Vercel | Nada | Nada |
| **Fidelidad** | Exacta, y el texto del PDF se puede leer con lector de pantalla | Fuentes y animaciones cambian | — | La de la página; el texto va aparte |

- **Decisión (del usuario)**: **(a) + (c)**: el docente sube un **PDF**, se guarda tal cual y
  **cada cliente lo dibuja con pdf.js**. Para PowerPoint, Keynote y Google Slides, la pantalla
  explica cómo exportar a PDF (Archivo › Exportar › PDF; Archivo › Exportar a › PDF; Archivo ›
  Descargar › PDF). Se descartó (d), que convertía el PDF a imágenes en el navegador del
  docente, y (b), por pesado e inseguro.
- **Dónde se guarda**: en PostgreSQL, en una tabla `presentacion` con los bytes, como las
  imágenes y los audios (decisiones 0016 y 0017). Ninguna consulta de metadatos trae los bytes.
- **Al subirlo, el servidor valida sin interpretar**: que empiece con `%PDF-`, que traiga
  `%%EOF` en su último KB, que no pase de **25 MB** (el mismo tope que el peso de una lección:
  cada alumno lo baja entero al entrar) y que el número de páginas que declara la web, que lo
  contó con pdf.js, esté entre 1 y 200. Si el archivo miente sobre sus páginas, lo único que
  pasa es que una página fuera de rango se ve como "No se pudo mostrar esta diapositiva".
- **Se sirve como datos, no como documento**: `application/octet-stream`, `nosniff`, la CSP
  `sandbox` de F13 y `Content-Disposition: attachment`, para que el navegador nunca lo abra
  como página. Solo lo pueden bajar su docente y los participantes de una sala que lo use.
- **pdf.js endurecido** en los dos clientes: la misma versión fija (≥ 4.2.67),
  `isEvalSupported: false`, sin capa de anotaciones ni formularios (los enlaces del PDF no se
  pueden pulsar) y sin ejecutar el JavaScript del PDF. Solo se dibuja la página en un `canvas`
  y se saca su texto para el lector de pantalla.
- **Móvil**: un `VisorDiapositiva` con `react-native-webview`. La página de la `WebView` es un
  HTML corto con `baseUrl` = la API, así que pide el PDF a su mismo origen, con el token
  Bearer y sin CORS. Los dos archivos de pdf.js (`pdf.min.mjs` y `pdf.worker.min.mjs`) los sirve
  la API desde su propio `pdfjs-dist`, con caché larga. Así una instalación propia sin
  internet funciona igual, y no se depende de una CDN. La app y la `WebView` hablan con
  mensajes: la app manda la página y la `WebView` avisa "listo", cuántas páginas hay, el texto
  de la página y los errores.
- **Se baja al entrar**: el PDF se pide al unirse a la sala, no al llegar la primera
  diapositiva, para que 30 teléfonos no lo pidan en el mismo segundo.

Fuentes: [GHSA-wgrm-67xf-hhpq (CVE-2024-4367)](https://github.com/advisories/GHSA-wgrm-67xf-hhpq),
[Snyk, pdfjs-dist < 4.2.67](https://security.snyk.io/vuln/SNYK-JS-PDFJSDIST-6810403),
[LibreOffice en Docker para convertir documentos](https://oneuptime.com/blog/post/2026-02-08-how-to-run-libreoffice-in-docker-for-document-conversion/view).

## 4. Quién califica: el cliente al instante, el servidor al comparar

- **Decisión (del usuario)**: **el cliente califica siempre, en todos los modos (también el
  examen)**, con las reglas de cada componente; el **servidor recalifica** con la respuesta
  que recibe, y su resultado es el que cuenta para todo lo que se compara: la tabla de
  posiciones, el podio, los resultados del docente, el CSV y el registro en F04/F08.
- **La solución viaja ofuscada**: el alumno recibe cada actividad como un texto ofuscado que
  su cliente desofusca para dibujarla y calificarla. La clave es de cada participante (sale
  del secreto de la sala y su id de usuario), así que el texto de un alumno no le sirve a otro.
  La ofuscación es un XOR con una secuencia pseudoaleatoria sembrada con la clave: en
  TypeScript puro, igual en los tres repos, porque Hermes no tiene `crypto.subtle`.
- **Lo que esto protege y lo que no**, para que quede escrito: la respuesta no se ve a simple
  vista en la pestaña de red ni se puede copiar de un compañero, pero quien sepa leer el código
  del cliente puede desofuscarla (la clave está en su teléfono). Es la decisión del usuario,
  que planea ofuscar el código de los clientes más adelante. Los puntajes **no** se pueden
  falsificar: los calcula otra vez el servidor.
- **Carga del servidor**: la respuesta del alumno tiene que llegarle al servidor de todos modos
  (conteo, distribución, tabla, CSV); recalificarla al recibirla son microsegundos. El costo
  real son las conexiones y los `POST`, y eso es igual en cualquier diseño.
- **Componentes**: como el cliente desofusca la actividad completa, en vivo se usan **los mismos
  componentes de F03 a F12** con una prop nueva y opcional, `enVivo`, que sin ella se portan
  como hoy. Lleva `alResponder(respuesta)` (manda la respuesta al comprobar), `revelada`,
  `bloqueada`, `respuestaInicial` (para volver a la sala ya contestada) y `retroalimentacion`
  (`"inmediata"` a ritmo propio, `"alRevelar"` en clase guiada y juego, `"alTerminar"` en el
  examen: cuándo se ve "¡Correcto!"). La vista en vivo los envuelve y no duplica su lógica de
  arrastre, teclado y accesibilidad.
- **Calificar en el servidor** usa una copia nueva de las reglas de los clientes
  (`normalizarRespuesta`, `fichaCorrecta`, `comandoAceptado`…), probada caso por caso contra
  los mismos ejemplos (punto 7) para que una respuesta valga lo mismo en vivo y en una lección.

## 5. Qué actividades sirven en vivo

| Tipo | En vivo | Qué manda el alumno | Cómo recalifica el servidor |
|---|---|---|---|
| `teoria` | **Contenido** sincronizado | Nada | No califica |
| `tarjeta` | **Contenido**: en clase y juego la voltea el docente; a ritmo propio, el alumno | Nada | No califica |
| `opcionMultiple` | **Sí** | El índice elegido | `elegida === correcta` |
| `completarEspacios` | **Sí** | Un texto por espacio | `normalizarRespuesta` contra cada `aceptadas` |
| `emparejar` | **Sí** | Las parejas (índices originales) | Cada izquierda con su derecha |
| `clasificar` | **Sí** | La categoría de cada elemento | Todos en su categoría |
| `ordenar` | **Sí** | El orden (índices originales) | Igual al original |
| `bancoPalabras` | **Sí** | La ficha de cada espacio | La regla de `fichaCorrecta` de F11 |
| `grafoCommits` | **Sí** | El índice del commit | `elegido === respuesta` |
| `terminalSimulada` | **Sí** | El comando | `comandoAceptado` de F12 |
| `preguntaAbierta` | **No** | — | El alumno se autoevalúa: no hay nada que el servidor compare. Su versión en vivo llega con F18 |
| `retoCodigo` | **No** | — | Autoevaluación y respuestas largas |
| `escucharRepetir` | **No** | — | Autoevaluación, y 30 teléfonos hablando a la vez en un salón |

- **Decisión (del usuario)**: las **8 autocorregibles** y, como contenido, teoría y tarjeta.
  `grafoCommits` y `terminalSimulada` sí son autocorregibles (corrige al prompt, que las ponía
  del lado de "no"). Las tres de autoevaluación se muestran al armar la sala como "No
  disponible en vivo" y se saltan.
- **Principio IV**: como `CALIFICA_ACTIVIDAD`, el contrato agrega
  `EN_VIVO_ACTIVIDAD: Record<TipoActividad, "pregunta" | "contenido" | "no">`, que obliga a
  decidir por cada tipo nuevo si sirve en vivo. Agregar un tipo en vivo es: su variante de
  `RespuestaActividad` en el contrato, recalificarla en el backend y que su componente llame a
  `alResponder` y respete `retroalimentacion` en la web y en el móvil.

## 6. Acceso, identidad y seguridad

- **Decisión (del usuario)**: **solo con cuenta**, en todos los modos. Cada participante se ve
  **con el nombre de su cuenta** (sin apodos). Como no hay invitados, no hace falta una
  credencial aparte: la web usa su cookie y el móvil su token Bearer, como en todo Brote.
- **Código de sala**: 6 dígitos (se dictan y se escriben fácil), únicos entre las salas no
  terminadas, que dejan de servir al terminar la sala. Con 10 intentos por minuto por usuario,
  adivinar uno es impráctico.
- **Autorización**: solo el docente que creó la sala da órdenes y ve el proyector (en otra
  ventana, con su misma sesión); un participante solo manda su respuesta al paso abierto o, a
  ritmo propio, avanza el suyo.
- **Moderación**: el docente puede **ocultar un nombre** en el proyector y en la tabla (se ve
  "Participante 12"), **expulsar** (no puede volver a entrar a esa sala) y **bloquear la
  entrada** de la sala.
- **Límites**: por participante, 5 `POST` por segundo con ráfaga de 10; por sala, 300
  participantes; un *stream* por participante y vista (el nuevo cierra el anterior).
- **Validación de cada mensaje**: cada cuerpo se valida en su ruta con su forma exacta, y una
  respuesta, además, contra el paso abierto (índices en rango, tantos textos como espacios).
- **Imágenes de las actividades**: un participante sin permiso sobre el curso (por ejemplo, de
  un curso de otra organización que el docente puede ver) las pide por una ruta de la sala que
  solo sirve las imágenes que usa su línea de tiempo y solo a sus participantes.

## 7. Pruebas y carga

- La decisión 0012 no pide pruebas automáticas, pero deja agregarlas justificándolas en el
  plan. El motor en vivo lo justifica: tiempos, puntaje, idempotencia, ofuscación y la
  recalificación no se pueden validar a mano con 100 personas.
- **Decisión**: `node:test` de Node 24 (ya ejecuta TypeScript): **sin paquete nuevo**,
  `npm run pruebas` en el backend. El motor recibe un reloj inyectable. Se prueban: ofuscar y
  desofuscar, que la foto del alumno no traiga ninguna solución en claro, recalificar cada tipo
  contra los mismos casos que el cliente, puntos y racha, respuestas tardías, idempotencia,
  pausa y reanudación, esperar a todos, el examen con tiempo extra y rehidratar una sala.
- **Prueba de carga y humo**: `npm run carga:en-vivo -- --participantes 100`. Crea (o reutiliza)
  N cuentas de prueba, crea una sala como docente, abre N *streams* SSE reales con el `fetch`
  de Node, recorre una línea de tiempo y mide. **Objetivo**: 100 participantes en una sala, en
  una instancia, con p95 de propagación de una orden < 500 ms, p95 de confirmación de una
  respuesta < 300 ms, cero respuestas perdidas o duplicadas y cero errores. Se corre también
  con 300 para conocer el margen.

## 8. Despliegue

- **Decisión (del usuario)**: el aula en vivo **requiere un proceso de Node persistente**
  (local, servidor propio, contenedor o un servicio con procesos largos). `GET /configuracion`
  dice si la instancia la tiene (`AULA_EN_VIVO=1` en el entorno; sin ella, apagada) y los
  clientes esconden todo lo de en vivo si no. En la API de Vercel queda apagada: sus
  conexiones se cortan a los 5 minutos y cada petición puede caer en otra instancia sin la
  memoria de la sala. Mover la API de producción a un host persistente es una decisión aparte.
- Sin el aula en vivo, cursos, lecciones, aulas y organizaciones funcionan exactamente igual.

## 9. Alcance

- **Decisión (del usuario)**: **F17** = sala, los cuatro modos, control del docente, pregunta
  cronometrada, presentador PDF, proyector, vista del alumno (web y móvil, con escáner de QR en
  la app), resultados y CSV, registro opcional en F04/F08 e integración con F16. **F18** =
  interacciones solo en vivo (encuesta, nube de palabras, pregunta abierta con votación y
  preguntas de la audiencia moderadas), que se suman a la línea de tiempo de F17 como un tipo
  de paso más.
- **Los cuatro modos son dos ritmos**: *ritmo del docente* (clase guiada y juego: un paso actual
  para todos) y *ritmo propio* (práctica y examen: cada quien en su paso, y el docente ve el
  avance). El examen con orden aleatorio por alumno ya es de ritmo propio.
- **Registrar en F04/F08 (del usuario)**: si el docente marca "Contar como avance del curso", al
  terminar la sala a cada participante se le registran las lecciones que la sala tuvo
  completas (todas sus preguntas, recalificadas por el servidor; una sin responder cuenta como
  fallo), y la insignia se da con la regla de F08. Las lecciones con alguna actividad que no
  sirve en vivo no se registran, y el armado de la sala lo avisa.
- **Escáner de QR (del usuario)**: la app escanea el QR del proyector con `expo-camera` (viene
  en Expo Go), además de aceptar el código de 6 dígitos. El QR lleva el enlace a la web
  (`/vivo/123456`), así que cualquier cámara lo abre también.

## 10. Puntos del modo juego

- **Decisión (del usuario)**: **acierto + rapidez + racha**. Un acierto vale
  `round(1000 − 500 × t / T)`, donde `t` es el tiempo desde que se abrió la pregunta hasta que la
  respuesta **llegó al servidor** (entre 0 y `T`) y `T` el tiempo de la pregunta: 1000 al abrirse
  y 500 al cerrarse. El bono de racha es `min(100 × aciertos seguidos anteriores, 500)`. Un fallo
  o no contestar da 0 y la racha vuelve a cero; los pasos de contenido no la tocan. En el
  examen, en la clase guiada y a ritmo propio no hay puntos, solo aciertos.
- El cliente calcula los mismos puntos al instante con la hora del servidor estimada (su
  desfase); el servidor los recalcula con la hora real de llegada y los suyos son los que cuentan
  en la tabla y el podio. Pueden diferir por la latencia de la red (decenas de puntos).
- **Descartadas**: solo aciertos (más calmado, sin la tensión de un concurso) y configurable por
  sala (más opciones que explicar y validar).
