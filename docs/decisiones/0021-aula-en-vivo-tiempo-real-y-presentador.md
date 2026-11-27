# 0021. Aula en vivo: tiempo real, estado de la sala, presentador y calificación

**Estado**: Propuesta (se acepta con el plan de F17) · **Fecha**: 2026-11-27

## Contexto

Con F17, Brote sirve también para clase guiada, juego y examen en vivo: un docente da órdenes
y hasta cientos de participantes deben enterarse en menos de medio segundo, contestar contra un
reloj que no dependa de su teléfono y ver diapositivas sincronizadas. Hasta ahora todo era REST
de petición y respuesta, las actividades se calificaban solo en el cliente y la API de
producción corre como función de Vercel. El detalle está en
`specs/features/F17-aula-en-vivo/research.md`; las decisiones de producto las tomó el usuario,
una por una, el 2026-11-27.

## Decisión

1. **Transporte**: SSE para lo que baja (`GET /vivo/salas/:id/eventos`) y `POST` REST para lo que
   sube, con sondeo de respaldo a la misma foto (`GET /vivo/salas/:id/vista`). Sin paquete
   nuevo en el servidor ni en la web; en el móvil, el *stream* se lee con `expo/fetch`.
2. **Estado**: PostgreSQL es la fuente de verdad durable y un motor en memoria, en **una sola
   instancia**, es el único que escribe: cada orden se guarda antes de anunciarse, cada
   respuesta es una fila única por (sala, participante, paso), el tiempo se guarda como horas
   absolutas (`terminaEn`) y cada evento lleva la foto completa con una `version`. Tras un
   reinicio, la sala se rehidrata de la base.
3. **Despliegue**: el aula en vivo necesita un proceso de Node persistente y se enciende con
   `AULA_EN_VIVO=1` (`GET /configuracion` lo expone en `aulaEnVivo`). En la API de Vercel queda
   apagada; mover la API de producción es una decisión aparte.
4. **Acceso**: solo con cuenta, en todos los modos, con el nombre de la cuenta.
5. **Presentaciones**: el docente sube un PDF, que se guarda en PostgreSQL (tabla
   `presentacion`, como `imagen` y `audio` en 0016 y 0017) sin que el servidor lo interprete.
   Cada cliente lo dibuja con pdf.js endurecido (versión fija ≥ 4.2.67, `isEvalSupported:
   false`, solo `canvas` y texto); en el móvil, dentro de `react-native-webview`, con pdf.js
   servido por la propia API. PowerPoint y otros formatos se exportan a PDF antes.
6. **Calificación**: el cliente recibe cada actividad **ofuscada** con una clave por
   participante, la desofusca, la dibuja con los componentes de siempre y **la califica al
   instante en todos los modos**; el **servidor recalifica** cada respuesta al recibirla, y su
   resultado es el único que cuenta para la tabla, el podio, los resultados, el CSV y el
   registro en F04/F08.
7. **Puntos del juego**: acierto entre 500 y 1000 según la hora de llegada al servidor, más un
   bono de racha de 100 por acierto seguido anterior, hasta 500.
8. **Actividades**: `EN_VIVO_ACTIVIDAD` en el contrato decide, por tipo, si es pregunta,
   contenido o no se usa en vivo. Pregunta abierta, reto de código y escuchar y repetir no se
   usan (se autoevalúan).
9. **Pruebas**: el motor en vivo lleva pruebas con `node:test` (Node 24, sin paquete), como
   permite la decisión 0012, y un script de carga con el objetivo de 100 participantes por sala.

## Alternativas consideradas

- **WebSocket con `ws`**: bidireccional y nativo en React Native, pero suma un paquete y un
  segundo protocolo con su propia autenticación, validación y reconexión, para un tráfico que es
  casi todo uno-a-muchos.
- **Solo sondeo**: funciona en Vercel, pero su latencia es injusta para los puntos por rapidez.
- **La base como única verdad, compatible con Vercel**: cada instancia consultaría la base cada
  segundo por sala; más carga, más latencia y un motor más complejo.
- **Invitados con código y apodo**: menos fricción en el salón, pero el usuario prefirió la
  identidad de la cuenta en todos los modos.
- **Convertir el PDF a imágenes** (en el navegador del docente o con LibreOffice en el
  servidor): no reparte un archivo ajeno a todos los dispositivos, pero el usuario prefirió el
  PDF en cada cliente; LibreOffice además es pesado, inseguro de mantener y no corre en Vercel.
- **Que el cliente nunca reciba la solución**: impide que alguien la vea leyendo el código del
  cliente, pero el usuario prefirió que el cliente calcule siempre.

## Consecuencias

- El contrato sube a 0.15.0 y se copia a los tres repos.
- Nuevas dependencias: `pdfjs-dist` (web, y en el backend solo como archivos estáticos), `uqr`
  (web), `react-native-webview` y `expo-camera` (móvil).
- **Riesgo aceptado**: como la solución viaja ofuscada, quien sepa leer el código del cliente
  puede ver las respuestas, también en un examen. Los puntajes no se pueden falsificar porque
  los recalcula el servidor. Se mitiga más adelante ofuscando el código de los clientes.
- Cada dispositivo interpreta el PDF del docente; por eso pdf.js va fijo, endurecido y se
  actualiza ante avisos de seguridad.
- Agregar un tipo de actividad obliga a decidir su `EN_VIVO_ACTIVIDAD` y, si es pregunta, su
  `RespuestaActividad` y su recalificación (se propone escribirlo en el principio IV).
- Una sala vive en un solo proceso: para varias instancias haría falta un canal entre ellas
  (Redis, o `LISTEN/NOTIFY` sin *pooler*), con una decisión nueva.
