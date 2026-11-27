# Guía de validación: F17 Aula en vivo

Cómo levantar todo y comprobar a mano cada criterio de [spec.md](./spec.md). Los pasos de
curl usan `$API=http://localhost:3000`. Esta guía se completa en cada etapa con lo que la
implementación deje más preciso (nombres de botones, ids de prueba).

## 1. Preparación

### 1.1 Levantar

```bash
# brote_backend_express
podman compose up -d
echo "AULA_EN_VIVO=1" >> .env          # ya viene en .env.example
npm run bd:migrar && npm run bd:generar
npm run bd:sembrar                     # cursos de prueba, con "Clase en vivo de prueba"
npm run presentaciones:prueba         # escribe los PDF de prueba en scripts/presentaciones-prueba/
npm run dev

# brote_web_react
npm run dev                            # http://localhost:5173

# brote_mobile_expo (EXPO_PUBLIC_URL_API con la IP de la computadora)
npx expo start
```

### 1.2 Datos de prueba

- **Docente**: `autor@brote.test` / `brote12345` (autor de "Clase en vivo de prueba").
- **Participantes**: "Cuenta A" y "Cuenta B" de `scripts/datos-prueba.ts` (mismas contraseñas).
- **Curso "Clase en vivo de prueba"**: lección "Todo en vivo" (una actividad de cada uno de los 8
  tipos en vivo, más una teoría y una tarjeta) y lección "Con pregunta abierta" (una opción
  múltiple y una pregunta abierta).
- **PDF**: `presentacion-5-paginas.pdf` (válido, una frase grande por página), `no-es-pdf.pdf`
  (un PNG renombrado), `201-paginas.pdf` y `26-mb.pdf`.
- **Aula**: crear en el Estudio un aula de "Clase en vivo de prueba" con el docente y unir a la
  cuenta A con su código (F16). La cuenta B no se une.

### 1.3 Cómo abrir varios clientes

- **Docente**: Chrome normal, en `/estudio?pestana=vivo`. El proyector, con "Abrir proyector",
  en otra ventana (o en una segunda pantalla).
- **Cuenta A**: el iPhone (Expo Go) o una ventana de incógnito.
- **Cuenta B**: otro perfil de Chrome (o Firefox).
- Para criterios "[web, móvil]", hacerlo una vez con un participante en la web y otro en el
  móvil.

### 1.4 Herramientas

- **En Windows**: si la API se arrancó en segundo plano con `npm start`, detener `npm` puede dejar
  vivo el `node` hijo con el puerto 3000; una API nueva dirá "No se pudo abrir el puerto 3000".
  Detén ese `node` (Administrador de tareas) antes de volver a arrancarla.

- **Cortar la red**: en la web, DevTools › Network › Offline; en el iPhone, modo avión.
- **Reiniciar la API**: `Ctrl+C` y `npm run dev` otra vez.
- **Reloj adelantado**: en el iPhone, Ajustes › General › Fecha y hora, sin "Automático".
- **Lector de pantalla**: VoiceOver en macOS (Cmd+F5) y en el iPhone; NVDA en Windows.
- **Pruebas automáticas**: `npm run pruebas` en el backend.
- **Carga**: `npm run carga:en-vivo -- --participantes 100` (sección 12).

## 2. Presentaciones

1. En "En vivo" del Estudio, "Subir presentación" con `presentacion-5-paginas.pdf`: se ve la
   página 1, "5 páginas" y el peso. "Guardar" y aparece en la lista.
2. Repetir con `no-es-pdf.pdf`, `26-mb.pdf` y `201-paginas.pdf`: cada uno con su mensaje
   (`noEsPdf`, `pdfPesado`, `pdfDemasiadasPaginas`) y nada nuevo en la lista.
3. La pantalla de subir tiene las instrucciones de PowerPoint, Keynote y Google Slides.
4. Backend:

   ```bash
   # con la cookie de la cuenta B (que no participa en ninguna sala que la use)
   curl -i -b b.txt $API/vivo/presentaciones/<id>/archivo        # 404 presentacionNoDisponible
   ```

## 3. Crear una sala

1. "Nueva sala", modo "Clase guiada", curso "Clase en vivo de prueba", "Agregar lección" "Con
   pregunta abierta": la pregunta abierta sale con "No disponible en vivo" y solo entra la opción
   múltiple.
2. Agregar las diapositivas 1 a 3, la lección "Todo en vivo" y la diapositiva 4; mover la 4
   antes de la lección con "Subir"; quitar la 2. Los números de paso se actualizan.
3. Cambiar a "Juego", poner "Sin límite" en una pregunta y "Crear sala": `juegoSinTiempo`, sin
   perder la línea de tiempo. En "Examen" sin tiempo total ni por pregunta: `examenSinTiempo`.
4. Marcar "Contar como avance del curso": el aviso dice que "Todo en vivo" cuenta y "Con
   pregunta abierta" no (tiene una actividad que no está disponible en vivo).
5. Crear la sala; en otra pestaña editar una pregunta del curso y guardarla; en el panel de la
   sala, la pregunta sigue como estaba.
6. En "Aulas" del Estudio, "Clase en vivo" en el aula de prueba: el armado abre con el aula y el
   curso elegidos.

## 4. Unirse

1. Cuenta A sin sesión en la web: abrir `http://localhost:5173/vivo/<código>` → "Entrar" →
   después de entrar, la sala de espera.
2. Cuenta B en la web: "En vivo" del encabezado, escribir 5 dígitos ("Entrar" deshabilitado) y
   luego los 6 → sala de espera.
3. Móvil: "Unirse a una clase" en "Explorar", escribir el código → sala de espera.
4. Móvil: "Escanear QR" apuntando al proyector → sala de espera. Con un QR de cualquier página
   web: "Este QR no es de una sala de Brote.".
5. Móvil: negar el permiso de la cámara (Ajustes › Expo Go › Cámara) → aviso con "Abrir
   ajustes"; el campo del código sigue sirviendo.
6. Cada participante aparece al momento, con su nombre, en el panel y en el proyector.
7. "Bloquear entrada": la cuenta B (que salió con la X) no puede volver (`entradaCerrada`); la
   cuenta A, que estaba, sale y vuelve a entrar.
8. "Expulsar" a la cuenta B: ve `expulsado`; con el código otra vez, el mismo mensaje.
9. "Ocultar nombre" de la cuenta A: proyector "Participante 1"; el panel, su nombre con el
   icono de oculto.
10. Sala del aula: la cuenta B (que no es del aula) ve `soloAula`.
11. Código `000000`: `salaNoExiste`.

## 5. Clase guiada

Sala con diapositivas 1 a 3, la lección "Todo en vivo" y las dos cuentas dentro.

1. "Empezar" y "Siguiente": el proyector y los dos participantes cambian a la vez (menos de un
   segundo a simple vista).
2. En la diapositiva 3, un participante va a la 2: ve "El presentador va en la diapositiva 3" y
   "Seguir al presentador"; intentar ir a la 4 no se puede.
3. Opción múltiple: comprobar en un participante → "Respuesta enviada"; el panel sube a "1 de
   2" y la distribución.
4. "Revelar respuesta": el proyector, la correcta y la distribución; cada participante, si
   acertó como en una lección.
5. Con "Cerrar cuando respondan todos", la siguiente pregunta se cierra al contestar los dos.
6. "Repetir pregunta" después de cerrar: se abre otra vez; en los resultados aparecen dos
   filas de esa pregunta.
7. Recorrer las 8 actividades en vivo, contestando bien en un participante y mal en el otro: el
   resultado de cada una coincide con el de la misma actividad cursada en la lección normal.
8. Tarjeta: "Voltear" en el panel la voltea en el proyector y en los dos participantes.

## 6. Juego

1. Sala "Juego" con 4 preguntas de 20 s.
2. Dejar que una pregunta se cierre por tiempo: cada participante ve si acertó y sus puntos; el
   proyector, la correcta y la distribución.
3. Contestar bien en el primer segundo (≈ 1000) y otro bien al final (≈ 500); uno mal (0, racha
   a cero).
4. Tres aciertos seguidos: el tercero dice "+200 de racha".
5. "Ver posiciones": el proyector, los 5 primeros; cada participante, su lugar. "Terminar sala":
   podio en el proyector.
6. Backend: mandar una respuesta con campos de más (`"acierto": true, "puntos": 5000`) →
   `400 respuestaInvalida`; una incorrecta bien formada → `puntos: 0` en la vista.

## 7. Ritmo propio

1. Sala "Ritmo propio" con "Orden aleatorio" y la lección "Todo en vivo".
2. Cada participante avanza solo y ve al momento si acertó; el panel muestra "Paso {n}" y los
   aciertos de cada uno.
3. Los dos ven las preguntas en distinto orden (anotar las tres primeras de cada uno).
4. Al terminar, "Acertaste {a} de {p}".

## 8. Examen

1. Sala "Examen", 5 min de tiempo total, 30 s por pregunta, "Mostrar resultados al terminar".
2. Enviar una respuesta: "Respuesta guardada", sin saber si acertó; ya no se puede volver.
3. El tiempo total se ve siempre; con 1 min de tiempo total, dejarlo acabar: se entrega solo.
4. A mitad, cerrar la app (o la pestaña) y volver a entrar con el código: misma pregunta, lo
   enviado sigue, el tiempo descontado.
5. "Dar tiempo extra" 50 % a la cuenta A antes de empezar: su tiempo total es 7:30 contra 5:00.
   Repetir dándolo a la mitad: su tiempo restante crece en la mitad del total.
6. Después de entregar, entrar con el código: `examenEntregado` y su pantalla final.
7. "Terminar sala": cada uno ve sus aciertos y, por pregunta, si acertó y la correcta. Repetir
   sin "Mostrar resultados": "Tu examen se entregó".

## 9. Control del docente y tiempo

1. "Pausar" con una pregunta abierta a 12 s: el reloj se queda en 12, todos ven "En pausa" y no
   se puede comprobar. Esperar 10 s y "Reanudar": sigue en 12.
2. iPhone con la hora adelantada 5 min: el tiempo restante es el mismo que en el proyector.
3. Respuesta tardía:

   ```bash
   # con la cookie de la cuenta A, después de que la pregunta cerró
   curl -i -b a.txt -H 'Content-Type: application/json' \
     -d '{"indicePaso":4,"respuesta":{"tipo":"opcionMultiple","elegida":0}}' \
     $API/vivo/salas/<id>/respuestas                               # 409 tiempoAgotado
   ```

4. "Saltar" en una pregunta abierta: se cierra y no aparece en los resultados.
5. "Terminar sala": pide confirmación; todos pasan a su pantalla final; el código ya no sirve.

## 10. Resiliencia

1. Con una pregunta abierta, poner Offline al participante web unos segundos y quitarlo: vuelve
   al paso con su respuesta (si la mandó) y sus puntos.
2. Offline, comprobar una respuesta ("Enviando…"), volver a conectar antes del cierre: cuenta una
   vez (el panel dice 1 y los resultados también).
3. Reiniciar la API a mitad de una pregunta: todos ven "Reconectando…" y vuelven; la pregunta
   cierra a su hora original y las respuestas siguen.
4. Cerrar el panel del docente y abrirlo desde "En vivo": la sala sigue igual.

## 11. Resultados y avance

1. Al terminar, comparar resultados por participante y por pregunta con lo que se contestó; las
   preguntas van de la más fallada a la menos.
2. "Exportar por participante" y "Exportar por pregunta": abrir los dos CSV en una hoja de
   cálculo; los acentos se ven bien.
3. Sala con "Contar como avance del curso" y las lecciones "Todo en vivo" y "Con pregunta
   abierta": la cuenta A ve "Todo en vivo" completada en "Mis cursos" (móvil) y "Mi panel" (web),
   con sus aciertos; "Con pregunta abierta", no.
4. Con un curso de una sola lección que da insignia: la cuenta A la ve en "Mis insignias".
5. Sin la opción, el avance no cambia.

## 12. Accesibilidad, seguridad, carga y diseño

- **Tiempo**: el reloj dice "Quedan {n} segundos"; en los últimos 10 cambia a `AlarmClock`.
  Con VoiceOver: se anuncian el cambio de paso, los 60/30/10/5 s, la pausa, el cierre y el
  resultado; en un examen, los 30/10/5/1 min.
- **Reducir movimiento** (macOS y iPhone): el reloj, el podio y los cambios de paso no se animan.
- **Áreas táctiles**: con el inspector de accesibilidad, todo lo pulsable mide al menos 44 pt.
- **Proyector**: letra grande, superficies opacas, contraste en claro y oscuro; con el teclado en
  el panel, Tab y Enter llegan a "Siguiente", "Revelar" y "Pausar".
- **Diapositiva**: VoiceOver lee el texto de la página.
- **Seguridad** (curl, con las cookies `a.txt` del participante y `b.txt` de otra cuenta):

  ```bash
  curl -i -b a.txt -H 'Content-Type: application/json' \
    -d '{"orden":{"tipo":"siguiente"},"version":1}' $API/vivo/salas/<id>/ordenes   # 403 soloDocente
  curl -i -b b.txt $API/vivo/salas/<id>/resultados                                # 403 soloDocente
  for i in $(seq 1 20); do curl -s -o /dev/null -w '%{http_code}\n' -b a.txt \
    -H 'Content-Type: application/json' -d '{"indicePaso":4,"respuesta":{"tipo":"opcionMultiple","elegida":0}}' \
    $API/vivo/salas/<id>/respuestas & done; wait                                  # algunos 429
  curl -i -b a.txt -H 'Content-Type: application/json' \
    -d '{"indicePaso":4,"respuesta":{"tipo":"opcionMultiple","elegida":99}}' \
    $API/vivo/salas/<id>/respuestas                                               # 400 respuestaInvalida
  ```

  `npm run pruebas` incluye la prueba de que ninguna foto de participante trae una solución en
  claro. Un nombre de cuenta `<b>Hola</b>` se ve tal cual en el panel, el proyector y el
  participante.
- **Carga**: `npm run carga:en-vivo -- --participantes 100` (la primera vez crea las cuentas
  `carga-NNN@brote.test`) imprime p50/p95/máx de propagación y de confirmación, respuestas esperadas contra guardadas y errores. Criterio: p95 < 500 ms y
  < 300 ms, cero perdidas o duplicadas, cero errores. Repetir con 300 y anotar el resultado.
- **Apagado**: quitar `AULA_EN_VIVO` del `.env` y reiniciar: no hay "En vivo" en el encabezado,
  el Estudio ni "Explorar"; `/vivo/123456` dice `noDisponible`; cursar, crear cursos y aulas
  funcionan.
- **Diseño**: revisar panel, proyector y participante con "vidrio" y "editorial", en claro y
  oscuro.
