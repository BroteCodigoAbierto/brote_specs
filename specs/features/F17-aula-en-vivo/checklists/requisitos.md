# Lista de calidad de la spec: F17 Aula en vivo

**Propósito**: comprobar que la spec está completa y bien escrita antes de pasar a planear.
**Creada**: 2026-11-27
**Feature**: [spec.md](../spec.md)

## Una spec está completa cuando (curso de SDD)

- [x] Tiene objetivo, actor y precondiciones.
- [x] Los datos de entrada indican tipo y si son obligatorios.
- [x] Incluye estados de la pantalla y casos de error.
- [x] Dice explícitamente qué queda fuera de alcance.
- [x] Cada criterio de aceptación puede marcarse como cumplido o no cumplido sin discusión.
- [x] No menciona librerías, tablas ni endpoints.

## Calidad del contenido

- [x] Sin detalles de implementación (lenguajes, frameworks, APIs).
- [x] Centrada en lo que necesita el usuario y en para qué.
- [x] Escrita para alguien que no programa.
- [x] Todas las secciones obligatorias están completas.

## Requisitos completos

- [x] No quedan marcas `[POR ACLARAR]`.
- [x] Los requisitos se pueden probar y no son ambiguos.
- [x] Los criterios de aceptación se pueden verificar a mano (los de carga y los de "ninguna
  solución en claro" se apoyan en el script de carga y en las pruebas del motor, que se corren
  a mano).
- [x] Los criterios de aceptación no dependen de la tecnología.
- [x] Todos los escenarios de aceptación están definidos.
- [x] Los casos límite están identificados.
- [x] El alcance está bien delimitado.
- [x] Las dependencias y los supuestos están identificados.

## Lista para planear

- [x] Cada validación y caso de error tiene un criterio de aceptación claro.
- [x] Los flujos cubren presentaciones, armar la sala, unirse (enlace, código y QR), los cuatro
  modos, los controles del docente, las diapositivas sincronizadas, la reconexión, los
  resultados y el avance.
- [x] Los requisitos no funcionales del prompt (accesibilidad, resiliencia, seguridad, carga y
  diseño) están como criterios de aceptación.
- [x] No se filtran detalles de implementación en la spec.

## Notas

- Las decisiones de producto se tomaron con el usuario el 2026-11-27, una por una: dividir en F17
  y F18, SSE con `POST` y sondeo de respaldo, proceso persistente (apagado en Vercel), solo con
  cuenta y con el nombre de la cuenta, PDF dibujado en cada cliente, el cliente califica siempre
  con la solución ofuscada y el servidor recalifica, acierto + rapidez + racha, las 8
  autocorregibles, escáner de QR en la app y contar como avance si el docente lo elige
  (research.md).
- Al escribirla se eligieron, en "Supuestos": salas que terminan solas a las 24 h sin empezar o
  12 h sin órdenes, hasta 30 presentaciones por docente, el proyector sin las opciones salvo en
  opción múltiple, sin tiempo extra en clase y juego, "Anterior" que no reabre preguntas, y las
  imágenes de una actividad visibles dentro de la sala aunque el participante no vea su curso.
- `Repetir pregunta` solo en la clase guiada, y `Saltar` que quita la pregunta de todos los
  resultados, salen de la tabla "Controles del docente".
