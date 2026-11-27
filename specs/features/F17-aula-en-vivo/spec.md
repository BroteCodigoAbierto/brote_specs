# F17: Aula en vivo

**Estado**: Borrador
**Creada**: 2026-11-27
**Repos afectados**: backend | web | móvil
**Rama**: `feature/F17-aula-en-vivo` (en cada repo afectado)
**Descripción original**: "F17 Aula en vivo: que Brote sirva también para clase en vivo, juego
en línea y examen en vivo, no solo para estudio asíncrono. Debe ser opcional (un curso sigue
funcionando igual sin sesión en vivo) y reutilizar los cursos, las actividades, las aulas o
grupos y las organizaciones de F16. Sala con código corto, QR y enlace; sala de espera; cuatro
modos (clase guiada, juego, examen en vivo y ritmo propio con sala); control del docente;
pregunta cronometrada con el reloj del servidor; presentador de diapositivas intercaladas con
actividades; vista de proyector y vista del alumno; resultados con CSV y registro opcional del
avance y la insignia." (Resumen del prompt `brote_backend_express/prompts/01-F17-aula-en-vivo.md`;
las interacciones solo en vivo pasan a F18, ver "Fuera de alcance".)

## Objetivo

Que un docente pueda dar una clase, un juego o un examen **en vivo** con lo que ya existe en
Brote (cursos, lecciones, actividades, aulas y organizaciones) y con su propia presentación en
PDF, y que sus alumnos participen al mismo tiempo desde el teléfono o la computadora. Sin esto,
Brote solo sirve para estudiar cada quien por su cuenta. Es opcional: quien no abre una sala usa
Brote exactamente como antes.

## Actor

- **Docente**: cualquier usuario con sesión que crea una sala desde la web. No hace falta ser
  autor de un curso ni pertenecer a una organización.
- **Participante**: un usuario con sesión que entra a una sala desde la web o el móvil. Siempre
  con cuenta, en todos los modos; se ve con el nombre de su cuenta.
- **Proyector**: no es otra persona. Es una ventana de la web que el docente abre con su misma
  sesión para mostrarla en la pantalla del salón.

## Precondiciones

- La instancia de Brote tiene el aula en vivo encendida. Si no, nada de esta feature aparece en
  ningún cliente y cursos, lecciones, aulas y organizaciones funcionan como siempre.
- El docente y cada participante tienen sesión iniciada (F01). Sin sesión, abrir el enlace de
  una sala lleva a "Entrar" y, después de entrar, de vuelta a la sala.
- Para armar una sala con actividades, el docente puede ver al menos un curso con lecciones: uno
  suyo (en cualquier estado) o uno publicado que pueda ver (F02, F16).
- Crear y manejar salas y subir presentaciones solo se hace en la web (decisión 0003). Participar
  se hace en la web o en el móvil.

## Datos de entrada

### Presentación

- Archivo: PDF, obligatorio, de hasta 25 MB y de 1 a 200 páginas.
- Título: texto, obligatorio, de 1 a 100 caracteres. Al elegir el archivo se propone su nombre
  sin la extensión.

### Sala

- Título: texto, obligatorio, de 1 a 100 caracteres.
- Modo: obligatorio, uno de "Clase guiada", "Juego", "Ritmo propio" o "Examen".
- Línea de tiempo: obligatoria, de 1 a 150 pasos en orden. Cada paso es una **diapositiva** (una
  página de la presentación de la sala) o una **actividad** de una lección. Se arma agregando
  lecciones completas (sus actividades en su orden), actividades sueltas y diapositivas, y
  reordenando o quitando pasos.
- Presentación: opcional, a lo sumo una por sala, de las del docente. Sin ella no hay pasos de
  diapositiva.
- Tiempo por pregunta: en segundos, de 10 a 300, o "Sin límite". Hay un valor para toda la sala y
  cada pregunta puede tener el suyo. En "Juego" es obligatorio (por defecto, 20 s).
- Tiempo total: solo en "Examen", en minutos, de 1 a 240, opcional. Un examen necesita tiempo
  total, tiempo por pregunta o los dos.
- Cerrar cuando respondan todos: sí o no, solo en "Clase guiada" y "Juego". Por defecto, sí.
- Orden aleatorio: sí o no, solo en "Ritmo propio" y "Examen". Mezcla el orden de las preguntas
  para cada participante. Las opciones siempre se mezclan para cada participante, como en una
  lección.
- Mostrar resultados al terminar: sí o no, solo en "Examen". Por defecto, sí.
- Contar como avance del curso: sí o no. Por defecto, no.
- Aula: opcional, una de las aulas de F16 donde el usuario es docente.
- Organización: opcional, una de las organizaciones de F16 del docente donde su rol es docente,
  administrador o dueño. Si la sala es de un aula con organización, es la del aula.

### Unirse

- Código de la sala: 6 dígitos, obligatorio. Se escribe, se escanea del QR (en el móvil) o llega
  en el enlace.

### Respuesta de un participante

- La de la actividad del paso: el índice elegido (opción múltiple, grafo de commits), un texto
  por espacio (completar espacios, de hasta 100 caracteres cada uno), las parejas (emparejar), la
  categoría de cada elemento (clasificar), el orden (ordenar), la ficha de cada espacio (banco de
  palabras) o el comando (terminal simulada, de hasta 200 caracteres).

### Control del docente

- Tiempo extra de un participante: 25 %, 50 % o 100 % más, o ninguno; en "Ritmo propio" y
  "Examen".

## Flujo principal

### Preparar una presentación (web)

1. En el Estudio, en "En vivo", el docente pulsa "Subir presentación" y elige un PDF. La pantalla
   explica cómo exportar a PDF desde PowerPoint, Keynote o Google Slides.
2. El sistema revisa el archivo, cuenta sus páginas y muestra la primera como portada, con el
   título propuesto, las páginas y el peso.
3. El docente confirma el título y pulsa "Guardar". La presentación queda en su lista para usarla
   en cualquier sala.

### Crear una sala (web)

1. El docente pulsa "Nueva sala" en "En vivo" del Estudio, o "Clase en vivo" en la tarjeta de una
   de sus aulas (entonces el aula y su curso ya vienen elegidos).
2. Escribe el título y elige el modo.
3. Arma la línea de tiempo: elige un curso y agrega lecciones completas o actividades sueltas;
   elige una presentación y agrega diapositivas (todas, o desde la página N hasta la M); y
   reordena o quita pasos. Cada paso muestra su número, qué es (diapositiva N, o el tipo de
   actividad y el inicio de su texto) y su tiempo.
   - Las actividades que no se pueden hacer en vivo (pregunta abierta, reto de código y escuchar
     y repetir) se ven con "No disponible en vivo" y no se agregan.
4. Ajusta los tiempos y las opciones del modo.
5. Si marca "Contar como avance del curso", el armado avisa qué lecciones contarán (las que
   quedaron completas en la línea de tiempo) y cuáles no, y por qué.
6. Pulsa "Crear sala". La línea de tiempo queda congelada: si el curso cambia después, la sala no
   cambia.
7. Se abre el panel de la sala, en espera.

### Sala de espera

1. El panel del docente muestra el código de 6 dígitos, el QR, el enlace, la lista de
   participantes conectados (con su nombre y si están conectados) y "Abrir proyector".
2. "Abrir proyector" abre la vista del proyector en otra ventana. En espera, el proyector
   muestra el título, el código en grande, el QR, el enlace y cuántos participantes hay, con sus
   nombres.
3. Cada participante que entra aparece al momento en el panel y en el proyector.
4. El docente puede bloquear la entrada, ocultar el nombre de alguien en el proyector y en la
   tabla (se ve "Participante N"), y expulsar a alguien (sale de la sala y no puede volver a
   entrar a ella).
5. El docente pulsa "Empezar".

### Unirse (web y móvil)

1. El participante entra a la sala por una de tres vías:
   - **Enlace o QR con la cámara del teléfono**: abre la sala en la web.
   - **Web**: "En vivo" en el encabezado, escribe el código y pulsa "Entrar".
   - **Móvil**: "Unirse a una clase" en "Explorar"; escribe el código o pulsa "Escanear QR" y
     apunta al QR del proyector.
2. Si no tiene sesión, primero entra o crea su cuenta y vuelve a la sala.
3. Ve la sala de espera: el título, el nombre del docente, el modo y "Esperando a que empiece…".
   Si la sala ya empezó, entra al paso actual (o al primero suyo, a ritmo propio).

### Clase guiada

1. El docente lleva el ritmo: todos ven el mismo paso.
2. En una diapositiva, el proyector y los participantes la ven. El participante puede pasar a
   otras diapositivas que el docente ya mostró y volver con "Seguir al presentador".
3. En una teoría, el proyector y los participantes ven su texto. En una tarjeta, todos ven el
   frente y el docente la voltea para todos.
4. En una pregunta, la pregunta se abre para todos al llegar. Cada participante contesta en su
   dispositivo y pulsa "Comprobar"; su respuesta se envía y ve "Respuesta enviada". El panel del
   docente ve subir cuántos contestaron y la distribución de las respuestas. El proyector ve la
   consigna (en opción múltiple, también las opciones), el tiempo y cuántos contestaron.
5. La pregunta se cierra al vencer su tiempo, cuando contestaron todos los conectados (si está
   marcado "Cerrar cuando respondan todos") o cuando el docente pulsa "Cerrar respuestas".
6. El docente pulsa "Revelar respuesta": el proyector muestra la respuesta correcta y la
   distribución, y cada participante ve si acertó, como en una lección ("¡Correcto!" o la
   respuesta correcta). El docente puede mostrar la distribución en el proyector antes de revelar
   ("Mostrar respuestas") y repetir la pregunta ("Repetir pregunta"), que la vuelve a abrir para
   todos como una pregunta nueva.
7. El docente pulsa "Siguiente".

### Juego

Como la clase guiada, con estas diferencias:

1. Cada pregunta tiene tiempo. Al cerrarse se revela sola: el proyector muestra la respuesta
   correcta y la distribución, y cada participante ve si acertó y cuántos puntos ganó.
2. Puntos: un acierto vale entre 500 y 1000 puntos, según qué tan pronto llegó la respuesta al
   servidor (1000 al abrirse la pregunta y bajando parejo hasta 500 al cerrarse). Cada acierto
   seguido suma un bono de racha de 100 por cada acierto anterior de la racha, hasta 500. Un fallo
   o no contestar da 0 y la racha vuelve a cero. Las diapositivas, la teoría y las tarjetas no
   cuentan para la racha.
3. Después de revelar, el docente pulsa "Ver posiciones": el proyector muestra a los 5 primeros
   con sus puntos y cada participante ve su lugar, sus puntos y su racha.
4. Al terminar, el proyector muestra el podio (los 3 primeros) y cada participante ve su lugar y
   sus puntos.
5. No hay "Repetir pregunta".

### Ritmo propio

1. Cada participante avanza solo por la línea de tiempo (en el orden de la sala o mezclada para
   él, si se marcó "Orden aleatorio"), como en una lección: contesta, ve al momento si acertó y
   pulsa "Continuar". Cada pregunta se contesta una vez.
2. Si la pregunta tiene tiempo, al vencerse cuenta como no contestada y pasa a la siguiente.
3. El panel del docente muestra a cada participante con el paso en que va, sus aciertos y si
   terminó. El proyector muestra el código, cuántos van y cuántos terminaron, sin las preguntas.
4. Al terminar su línea de tiempo, el participante ve su resultado ("Acertaste {a} de {p}") y
   espera a que el docente termine la sala.

### Examen

Como el ritmo propio, con estas diferencias:

1. Al empezar corre el tiempo total de cada participante (más su tiempo extra, si tiene), y
   cada pregunta con tiempo tiene el suyo (alargado igual).
2. Al pulsar "Enviar respuesta" ve "Respuesta guardada", sin saber si acertó, y pasa a la
   siguiente. No se puede volver a una pregunta ya enviada.
3. El tiempo que le queda se ve siempre. Al acabarse el total, el examen se entrega solo; lo no
   contestado cuenta como no contestado.
4. Si se desconecta, el tiempo sigue corriendo; al volver sigue en la misma pregunta con lo que
   le quede, y lo que ya envió sigue guardado.
5. El examen se hace una sola vez: quien ya lo entregó no puede volver a empezarlo.
6. Al terminar la sala, si se marcó "Mostrar resultados al terminar", cada participante ve sus
   aciertos y, por pregunta, si acertó y la respuesta correcta. Si no, ve "Tu examen se entregó".

### Controles del docente

| Control | Dónde | Qué hace |
|---|---|---|
| Empezar | En espera | Lleva a todos al primer paso (a ritmo propio, cada quien al suyo) |
| Pausar / Reanudar | En curso | Detiene todos los relojes y los participantes ven "En pausa". Al reanudar siguen con el tiempo que les quedaba. En pausa no se aceptan respuestas |
| Siguiente / Anterior | Clase guiada y juego | Cambian de paso. "Anterior" solo vuelve a diapositivas, teoría y tarjetas, no a preguntas |
| Saltar | Clase guiada y juego | Pasa al siguiente sin contar la pregunta actual: no cuenta para nadie, en ningún resultado |
| Cerrar respuestas | Pregunta abierta | Deja de aceptar respuestas |
| Revelar respuesta | Clase guiada | Cierra si está abierta y muestra la respuesta correcta |
| Mostrar respuestas | Clase guiada | Muestra la distribución en el proyector sin revelar |
| Repetir pregunta | Clase guiada, después de cerrar | Abre la misma pregunta otra vez como pregunta nueva |
| Ver posiciones | Juego, después de revelar | Muestra la tabla de posiciones |
| Voltear | Tarjeta, clase guiada y juego | Voltea la tarjeta para todos |
| Bloquear / Desbloquear entrada | Siempre | Nadie nuevo entra; los que ya estaban pueden volver |
| Ocultar nombre / Expulsar | Lista de participantes | Ver "Sala de espera" |
| Dar tiempo extra | Ritmo propio y examen | Alarga el tiempo total y por pregunta de un participante, también a mitad del examen |
| Terminar sala | Siempre | Pide confirmación. Todos pasan a su pantalla final y se guardan los resultados |

### Diapositivas sincronizadas

1. Cuando el paso actual es una diapositiva, cada participante que **sigue al presentador** ve
   esa página, y cambia sola cuando el docente avanza.
2. El participante puede pasar a otra diapositiva que el docente ya mostró (deslizando en el
   móvil, con flechas en la web). Entonces deja de seguir al presentador y ve "El presentador va
   en la diapositiva {n}" con "Seguir al presentador", que lo regresa.
3. Cuando el paso actual es una pregunta, la pregunta ocupa la pantalla y no se navega por las
   diapositivas.

### Terminar y resultados

1. Al pulsar "Terminar sala" y confirmar, la sala termina para todos y su código deja de servir.
2. Cada participante ve su pantalla final según el modo (ver cada modo).
3. El docente ve los resultados:
   - **Por participante**: nombre, aciertos de preguntas, puntos (en juego), preguntas sin
     contestar y, en examen, si entregó.
   - **Por pregunta**: el porcentaje de aciertos y la distribución, ordenadas de la que más se
     falló a la que menos.
   - "Exportar por participante" y "Exportar por pregunta" bajan un CSV de cada uno.
4. Las salas terminadas quedan en "En vivo" del Estudio con sus resultados, hasta que el docente
   las borre.

### Contar como avance del curso

1. Si la sala lo tiene marcado, al terminar, a cada participante se le registra como completada
   cada lección de un curso publicado cuyas preguntas estuvieron **todas** en la sala, con sus
   aciertos (una pregunta sin contestar cuenta como fallo; una saltada, o una que el docente no
   alcanzó a mostrar, hace que la lección no cuente). Las lecciones de un curso en borrador no
   cuentan, porque el avance solo existe en cursos publicados (F04).
2. La lección aparece completada en "Mis cursos" y "Mi panel" del participante, como si la
   hubiera hecho solo (F04), y si con eso completó un curso que da insignia, la gana (F08).
3. Si el participante ya tenía la lección completada, queda el resultado más reciente, como al
   repetir una lección (F04).

## Validaciones

- **Calificar**: el resultado que cuenta para la tabla, el podio, los resultados, el CSV y el
  avance lo calcula el servidor con la respuesta que recibió, con las mismas reglas que una
  lección (F03, F11, F12). Lo que muestra el dispositivo al momento es su propio cálculo.
- **Tiempo**: el tiempo lo lleva el servidor. Todos los dispositivos muestran el mismo tiempo
  restante aunque su reloj esté mal puesto. Una respuesta que llega al servidor más de medio
  segundo después de cerrarse la pregunta se rechaza con "Se acabó el tiempo de esta pregunta."
  y no cuenta.
- **Una respuesta por pregunta**: mandar la misma respuesta otra vez (por una reconexión) no la
  duplica ni cambia su resultado; mandar otra respuesta a una pregunta ya contestada se rechaza.
- **Autorización**: solo el docente que creó la sala da órdenes, ve el panel, ve el proyector y
  ve los resultados. Un participante solo puede mandar su respuesta al paso abierto (o, a ritmo
  propio, al suyo) y avanzar el suyo.
- **Quién entra**: una sala de un aula solo admite a los alumnos de esa aula; una de una
  organización, solo a sus miembros; una sin aula ni organización, a cualquiera con cuenta y el
  código. Nunca a alguien expulsado de esa sala, ni con la entrada bloqueada (salvo quien ya
  había entrado), ni a una sala terminada. El docente no entra como participante a su propia
  sala.
- **Contenido**: el docente solo puede usar cursos que puede ver (suyos o publicados que puede
  ver, F02, F16) y sus propias presentaciones. Los textos de los cursos y los nombres se muestran
  como texto, nunca como HTML.
- **Presentación**: un archivo que no es PDF, pesa más de 25 MB o tiene 0 o más de 200 páginas se
  rechaza sin guardar nada.
- **Juego** necesita tiempo por pregunta en todas sus preguntas. **Examen** necesita tiempo total,
  tiempo por pregunta o los dos.
- **Abuso**: cada participante puede mandar a lo sumo 5 mensajes por segundo; los demás se
  rechazan sin afectar a la sala. Una sala admite hasta 300 participantes. Unirse admite 10
  intentos por minuto por usuario.

## Estados de la pantalla

### En vivo del Estudio (web)

- Cargando: `IndicadorCarga` en las secciones "Salas" y "Presentaciones".
- Con datos: las salas (en espera, en curso y terminadas, de la más reciente a la más antigua)
  y las presentaciones.
- Vacío: "Todavía no tienes salas" con "Nueva sala"; "Todavía no subes presentaciones" con "Subir
  presentación".
- Error: `ErrorCarga` con "Reintentar", por sección.

### Armar una sala (web)

- Cargando: al elegir un curso, su lista de lecciones se carga con un indicador.
- Guardando: "Crear sala" con indicador y sin poder pulsarse dos veces.
- Error al crear: un `Aviso` de error arriba del botón; la línea de tiempo y las opciones no se
  pierden.

### Subir una presentación (web)

- Leyendo el PDF: indicador "Leyendo el PDF…".
- Subiendo: barra o indicador "Subiendo…", sin poder pulsar "Guardar" dos veces.
- Error: el mensaje debajo del campo (no es PDF, muy pesado, sin páginas o con más de 200, no se
  pudo leer) y el archivo no se guarda.

### Panel del docente y proyector (web)

- Cargando: `IndicadorCarga` centrado.
- Con datos: según la fase (espera, paso de contenido, pregunta abierta, cerrada, revelada,
  posiciones, en pausa, terminada).
- Reconectando: un `Aviso` "Reconectando…" arriba, sin quitar lo que se ve; los controles se
  deshabilitan hasta volver.
- Error: sala que no existe, que no es suya o terminada: `EstadoVacio` con el mensaje y "Volver
  al Estudio".

### Vista del participante (web y móvil)

- Uniéndose: indicador "Entrando a la sala…".
- En espera: título, docente, modo y "Esperando a que empiece…".
- Paso: la diapositiva, la teoría, la tarjeta o la actividad, con el tiempo si tiene.
- Respuesta enviada / guardada: la actividad queda de solo lectura con "Respuesta enviada"
  (clase y juego) o "Respuesta guardada" (examen) hasta que el paso cambie o se revele.
- En pausa: "En pausa" encima del paso, sin poder contestar.
- Reconectando: `Aviso` "Reconectando…" sin perder la pantalla ni lo que estaba contestando.
- Sin conexión (móvil): `Aviso` de sin conexión; al volver, sigue donde estaba.
- Final: según el modo.
- Error: código que no existe o sala terminada, sala bloqueada, expulsado, sin permiso (aula u
  organización): `EstadoVacio` con su mensaje y "Volver".

### Unirse (web y móvil)

- Escribiendo: el campo de 6 dígitos, con "Entrar" deshabilitado hasta tener 6.
- Escáner (móvil): la cámara con un marco; sin permiso, el `Aviso` "Brote no tiene permiso para
  usar la cámara. Puedes escribir el código." con "Abrir ajustes".
- Un QR que no es de una sala de Brote: "Este QR no es de una sala de Brote."

### Resultados (web)

- Cargando, con datos, vacío ("Nadie participó en esta sala") y error con "Reintentar".

## Resultado esperado

- La sala, su línea de tiempo, sus participantes y cada respuesta con su resultado quedan
  guardados y siguen ahí si el servidor se reinicia a la mitad de la clase: la sala sigue en el
  mismo paso, con el tiempo que le quedaba según su hora de cierre.
- Al terminar, los resultados se ven en "En vivo" del Estudio y se pueden exportar a CSV.
- Si se marcó "Contar como avance del curso", las lecciones completas en la sala aparecen
  completadas en "Mis cursos" y "Mi panel" de cada participante, y las insignias ganadas, en "Mis
  insignias".
- Los cursos, las lecciones, las aulas y las organizaciones no cambian por usarse en una sala.

## Casos de error

- **El participante pierde la conexión**: ve "Reconectando…"; al volver, ve el paso actual, su
  respuesta si ya la había mandado, sus puntos y su tiempo. Una respuesta que no se confirmó se
  vuelve a mandar sola; si la pregunta ya cerró, ve "Se acabó el tiempo de esta pregunta.".
- **El docente pierde la conexión**: la sala sigue (los relojes siguen, las preguntas cierran a su
  hora); al volver, su panel muestra la sala como está.
- **El servidor se reinicia**: todos ven "Reconectando…" y vuelven a la sala como estaba.
- **Respuesta tardía**: se rechaza con "Se acabó el tiempo de esta pregunta." y cuenta como no
  contestada.
- **Código que no existe o de una sala terminada**: "No hay ninguna sala abierta con ese código.".
- **Entrada bloqueada**: "La entrada a esta sala está cerrada.".
- **Expulsado**: sale de la sala con "El docente te sacó de esta sala." y no puede volver a entrar a
  ella.
- **Sala llena**: "Esta sala ya está llena.".
- **Sala de un aula o una organización a la que no pertenece**: "Esta sala es solo para los
  alumnos de su aula." o "Esta sala es solo para los miembros de su organización.".
- **Examen ya entregado**: al volver a entrar ve "Ya entregaste este examen." y su pantalla final.
- **El docente intenta entrar como participante a su sala**: "Eres el docente de esta sala." con
  "Abrir el panel".
- **Demasiados mensajes**: el mensaje de más se rechaza con "Espera un momento." y la sala sigue
  normal.
- **El PDF no carga en un dispositivo**: la diapositiva muestra "No se pudo mostrar esta
  diapositiva" con "Reintentar"; las preguntas siguen funcionando.
- **Una imagen de una actividad no carga**: el estado "no cargó" de F13; la pregunta se contesta
  igual.
- **La instancia no tiene el aula en vivo**: un enlace de sala muestra "Esta instancia de Brote no
  tiene clases en vivo." y no aparece nada de en vivo en los clientes.
- **La sesión vence a mitad de la sala**: "Tu sesión terminó. Vuelve a entrar." (F01) y, al entrar,
  vuelve a la sala.

## Fuera de alcance

- Encuesta, nube de palabras, pregunta abierta con votación y preguntas de la audiencia (Q&A)
  moderadas: **F18**.
- Pregunta abierta, reto de código y escuchar y repetir en vivo (se autoevalúan).
- Entrar sin cuenta, con código y apodo. Apodos.
- Subir PowerPoint, Keynote u otro formato que no sea PDF; animaciones y videos de las
  diapositivas; anotar o dibujar sobre ellas.
- Crear o manejar una sala desde el móvil (decisión 0003). El proyector en el móvil.
- Abrir el proyector en otra computadora sin la sesión del docente.
- Varias instancias de la API atendiendo la misma sala, y el aula en vivo en la API de Vercel
  (research, punto 8).
- Audio o video en vivo, chat entre participantes.
- Ver los resultados de una sala desde la organización (administradores que no son el docente).
- Copiar una sala, plantillas de salas.

## Criterios de aceptación

<!--
  Datos de prueba: la API con el aula en vivo encendida; el curso sembrado "Clase en vivo de
  prueba" (una lección por cada tipo en vivo, una teoría, una tarjeta y una lección con una
  pregunta abierta) y la presentación de prueba de 5 páginas; el docente autor@brote.test y los
  participantes "Cuenta A" y "Cuenta B". Cómo prepararlos lo dice quickstart.md.
-->

### Presentaciones

- [ ] [web] Al subir el PDF de prueba veo su primera página, "5 páginas" y su peso; al guardarlo
  aparece en "Presentaciones" de "En vivo".
- [ ] [web] Un PNG renombrado a `.pdf`, un PDF de más de 25 MB y un PDF de 201 páginas se
  rechazan con su mensaje y no aparecen en la lista.
- [ ] [web] La pantalla de subir explica cómo exportar a PDF desde PowerPoint, Keynote y Google
  Slides.
- [x] [backend] Pedir los bytes de una presentación sin ser su docente ni participante de una sala
  que la use se rechaza.

### Crear una sala

- [ ] [web] Al agregar la lección con la pregunta abierta, esa actividad aparece como "No
  disponible en vivo" y no entra a la línea de tiempo; las demás de la lección sí.
- [ ] [web] Puedo intercalar diapositivas y actividades, reordenarlas y quitarlas, y el número de
  cada paso se actualiza.
- [ ] [web] En "Juego" no puedo crear la sala con una pregunta sin tiempo; en "Examen", sin tiempo
  total ni por pregunta. El mensaje dice qué falta y no se pierde lo armado.
- [ ] [web] Con "Contar como avance del curso", el armado dice qué lecciones contarán y que la de
  la pregunta abierta no.
- [ ] [web] Si edito el curso después de crear la sala, la sala sigue con las actividades como
  estaban.
- [ ] [web] Desde la tarjeta de un aula, "Clase en vivo" abre el armado con el aula y su curso ya
  elegidos.

### Unirse

- [ ] [web] Con la cuenta A, al abrir el enlace de la sala sin sesión, entro y llego a su sala de
  espera.
- [ ] [web] En "En vivo" del encabezado, con el código de 6 dígitos, llego a la sala de espera;
  "Entrar" está deshabilitado con menos de 6 dígitos.
- [ ] [móvil] En "Unirse a una clase" escribo el código y llego a la sala de espera.
- [ ] [móvil] Con "Escanear QR" apunto al QR del proyector y llego a la sala de espera; un QR de
  otra cosa dice "Este QR no es de una sala de Brote.".
- [ ] [móvil] Si niego el permiso de la cámara, veo el aviso con "Abrir ajustes" y puedo escribir
  el código.
- [ ] [web, móvil] Al entrar, aparezco con el nombre de mi cuenta al momento en el panel del
  docente y en el proyector.
- [ ] [web, móvil] Con la entrada bloqueada, la cuenta B ve "La entrada a esta sala está
  cerrada."; la cuenta A, que ya estaba, puede salir y volver a entrar.
- [ ] [web, móvil] Si el docente expulsa a la cuenta B, ve "El docente te sacó de esta sala." y no
  puede volver a entrar con el código.
- [ ] [web, móvil] Si el docente oculta el nombre de la cuenta A, el proyector y la tabla muestran
  "Participante N" y el panel del docente sigue mostrando su nombre.
- [ ] [web, móvil] En una sala de un aula, una cuenta que no es alumno del aula ve "Esta sala es
  solo para los alumnos de su aula.".
- [ ] [web, móvil] Un código que no existe dice "No hay ninguna sala abierta con ese código.".

### Clase guiada

- [ ] [web, móvil] Al pulsar "Empezar" y "Siguiente", el proyector y los dos participantes ven el
  mismo paso en menos de un segundo.
- [ ] [web, móvil] En una diapositiva, como participante paso a la anterior, veo "El presentador va
  en la diapositiva {n}" y "Seguir al presentador" me regresa; no puedo pasar a una que el
  docente no ha mostrado.
- [ ] [web, móvil] En una opción múltiple, al comprobar veo "Respuesta enviada" sin saber si
  acerté; el panel del docente ve subir el conteo y la distribución.
- [ ] [web, móvil] Al pulsar "Revelar respuesta", el proyector muestra la respuesta correcta y la
  distribución, y cada participante ve si acertó como en una lección.
- [ ] [web, móvil] Con "Cerrar cuando respondan todos", la pregunta se cierra sola cuando
  contestan los dos participantes.
- [ ] [web] "Repetir pregunta" vuelve a abrir la pregunta para todos, y los resultados la cuentan
  como dos preguntas.
- [ ] [web, móvil] Las 8 actividades en vivo (opción múltiple, completar espacios, emparejar,
  clasificar, ordenar, banco de palabras, grafo de commits y terminal simulada) se contestan en
  los dos clientes y se califican igual que en una lección.
- [ ] [web, móvil] En una tarjeta, al pulsar "Voltear" en el panel, se voltea en el proyector y en
  los participantes.

### Juego

- [ ] [web, móvil] Al cerrarse la pregunta por tiempo, cada participante ve si acertó y sus puntos,
  y el proyector la respuesta correcta y la distribución.
- [ ] [web, móvil] Un acierto en el primer segundo vale cerca de 1000 y uno al final cerca de 500;
  un fallo vale 0 y la racha vuelve a cero.
- [ ] [web, móvil] Con tres aciertos seguidos, el tercero suma 200 de racha.
- [ ] [web, móvil] "Ver posiciones" muestra en el proyector a los 5 primeros y a cada participante
  su lugar y sus puntos; al terminar, el proyector muestra el podio.
- [x] [backend] Mandar una respuesta con un resultado o unos puntos inventados no cambia los
  puntos que da el servidor.

### Ritmo propio

- [ ] [web, móvil] Cada participante avanza por su cuenta, ve al momento si acertó y el panel del
  docente muestra en qué paso va cada uno y sus aciertos.
- [ ] [web, móvil] Con "Orden aleatorio", los dos participantes ven las preguntas en distinto
  orden.
- [ ] [web, móvil] Al terminar su línea de tiempo, el participante ve "Acertaste {a} de {p}".

### Examen

- [ ] [web, móvil] Al enviar una respuesta veo "Respuesta guardada" sin saber si acerté y paso a la
  siguiente; no puedo volver a la anterior.
- [ ] [web, móvil] El tiempo total que me queda se ve siempre, y al acabarse el examen se entrega
  solo.
- [ ] [web, móvil] Si cierro la app (o la pestaña) a mitad y vuelvo a entrar, sigo en la misma
  pregunta, con lo que ya envié guardado y el tiempo descontado.
- [ ] [web, móvil] Con 50 % de tiempo extra para la cuenta A, su tiempo total es 1.5 veces el de la
  cuenta B, también si se lo doy a mitad del examen.
- [ ] [web, móvil] Después de entregar, al volver a entrar veo "Ya entregaste este examen.".
- [ ] [web, móvil] Con "Mostrar resultados al terminar", al terminar la sala veo mis aciertos y,
  por pregunta, si acerté y la respuesta correcta; sin esa opción, "Tu examen se entregó".

### Control del docente y tiempo

- [ ] [web, móvil] Con "Pausar", los relojes se detienen, todos ven "En pausa" y no se puede
  contestar; al reanudar siguen con el tiempo que les quedaba.
- [ ] [web, móvil] Con la hora del teléfono adelantada 5 minutos, el tiempo restante que veo es el
  mismo que en el proyector.
- [ ] [web, móvil] Una respuesta que llega después del cierre se rechaza con "Se acabó el tiempo
  de esta pregunta." y no cuenta.
- [ ] [web] "Saltar" en una pregunta abierta la cierra y no aparece en ningún resultado.
- [ ] [web] "Terminar sala" pide confirmación; al confirmar, todos pasan a su pantalla final y el
  código deja de servir.

### Resiliencia

- [ ] [web, móvil] Si apago el wifi del participante a mitad de una pregunta y lo enciendo,
  vuelvo al mismo paso con mi respuesta (si ya la había mandado) y mis puntos.
- [ ] [web, móvil] Si mando una respuesta sin conexión y la conexión vuelve antes del cierre, la
  respuesta se envía sola una vez y cuenta una vez.
- [ ] [web, móvil] Si reinicio la API a mitad de una pregunta, todos ven "Reconectando…" y vuelven
  a la sala en el mismo paso; la pregunta cierra a su hora y las respuestas ya enviadas siguen.
- [ ] [web] Si cierro el panel del docente y lo abro otra vez, la sala sigue como estaba.

### Resultados y avance

- [ ] [web] Al terminar, los resultados por participante y por pregunta coinciden con lo que pasó,
  y las preguntas van de la más fallada a la menos.
- [ ] [web] "Exportar por participante" y "Exportar por pregunta" bajan un CSV que abre bien en una
  hoja de cálculo, con acentos.
- [ ] [web, móvil] Con "Contar como avance del curso", al terminar, la cuenta A ve como
  completadas en "Mis cursos" / "Mi panel" las lecciones completas de la sala, con sus aciertos;
  la de la pregunta abierta no.
- [ ] [web, móvil] Si con eso la cuenta A completó un curso que da insignia, la ve en "Mis
  insignias".
- [ ] [web, móvil] Sin "Contar como avance del curso", el avance de los participantes no cambia.

### Accesibilidad

- [ ] [web, móvil] El tiempo restante siempre se dice con número y texto ("Quedan 12 segundos"),
  nunca solo con color; en los últimos 10 segundos también cambia su icono.
- [ ] [web, móvil] Con lector de pantalla se anuncian el cambio de paso ("Pregunta 3 de 10"), el
  tiempo restante (a los 60, 30, 10 y 5 segundos de una pregunta, y a los 30, 10, 5 y 1 minutos del
  total de un examen), la pausa, el cierre y el resultado.
- [ ] [web, móvil] Con "reducir movimiento", el reloj, el podio y los cambios de paso no se animan.
- [ ] [web, móvil] Todo lo que se pulsa en la vista del participante mide al menos 44 pt.
- [ ] [web] El proyector usa letra grande y superficies opacas, cumple el contraste en modo claro y
  oscuro y se puede manejar desde el panel con teclado (Siguiente, Revelar, Pausar).
- [ ] [web, móvil] La diapositiva tiene su texto disponible para el lector de pantalla.

### Seguridad

- [x] [backend] Un participante que manda una orden del docente, o un usuario que pide el panel o
  los resultados de una sala que no es suya, recibe un rechazo y la sala no cambia.
- [x] [backend] La foto que recibe un participante no trae ninguna solución en claro (la prueba
  automática lo comprueba con cada tipo).
- [x] [backend] Un participante que manda más de 5 mensajes por segundo recibe "Espera un
  momento." en los de más y la sala sigue normal.
- [x] [backend] Una respuesta con forma inválida (índices fuera de rango, más textos que espacios,
  textos más largos que el límite) se rechaza sin guardar nada.
- [ ] [web, móvil] Un nombre o un texto de curso con HTML se ve como texto en el panel, el
  proyector y la vista del participante.

### Carga

- [x] [backend] La prueba de carga con 100 participantes en una sala, en una instancia, termina con
  p95 de propagación de una orden por debajo de 500 ms, p95 de confirmación de una respuesta por
  debajo de 300 ms, cero respuestas perdidas o duplicadas y cero errores.

### Opcional y diseño

- [ ] [web, móvil] Con el aula en vivo apagada en la instancia, no aparece nada de en vivo en
  ningún cliente, y cursar, crear cursos y las aulas funcionan como antes.
- [ ] [web, móvil] El panel, el proyector y la vista del participante se ven bien con el aspecto
  "vidrio" y con "editorial", en modo claro y oscuro.

## Datos que toca

- **Sala en vivo** (nueva): la sesión de una clase en vivo. Título, modo, docente, código de 6
  dígitos, estado (en espera, en curso, en pausa, terminada), entrada bloqueada, configuración
  (tiempos, cerrar cuando respondan todos, orden aleatorio, mostrar resultados, contar como
  avance), aula y organización opcionales, presentación opcional, línea de tiempo congelada, paso
  actual con su fase y sus horas (abierto, cierre, pausa), y cuándo se creó, empezó y terminó.
- **Paso** (dentro de la sala): una diapositiva (su página) o una actividad (la actividad
  congelada, de qué lección y curso viene, y su tiempo).
- **Participante** (nuevo): un usuario en una sala. Cuándo entró, si está expulsado o con el nombre
  oculto, su tiempo extra y, a ritmo propio, su orden, su paso actual y sus horas de inicio y de
  entrega.
- **Respuesta en vivo** (nueva): lo que mandó un participante en un paso, cuándo llegó al
  servidor, si acertó y sus puntos.
- **Presentación** (nueva): un PDF de un docente, con su título, páginas, peso y bytes.
- **Progreso** y **Insignia** (F04, F08): se escriben al terminar una sala con "Contar como avance
  del curso".
- **Curso**, **Lección**, **Imagen** (F02, F03, F13): se leen para armar la sala y mostrar sus
  actividades.
- **Aula** (`Grupo`) y **Organización** (F16): a quién admite la sala.

## Supuestos

- Una sala que nadie empezó en 24 horas, o que lleva 12 horas sin ninguna orden del docente,
  termina sola, para liberar su código.
- Un docente puede tener hasta 30 presentaciones; no puede borrar una que usa una sala sin
  terminar.
- El proyector solo muestra la consigna de las preguntas (y las opciones en opción múltiple), para
  no adelantar respuestas; las actividades completas se ven en los dispositivos.
- En clase guiada y juego no hay tiempo extra por participante: la pregunta es la misma para todos
  y el docente puede esperar o cerrar cuando quiera.
- "Anterior" no reabre preguntas para no reescribir resultados; para volver a preguntar algo está
  "Repetir pregunta" (en clase guiada).
- Una actividad con imágenes de un curso que el participante no puede ver por su cuenta se le
  muestra igual dentro de la sala, porque el docente la eligió para ella.
- Las opciones se mezclan para cada participante como en una lección; si recarga antes de
  contestar, pueden quedar en otro orden.
- El docente es quien crea la sala; no hay codocentes.
