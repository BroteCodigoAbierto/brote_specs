# Decisiones

Un registro corto por cada decisión de arquitectura o de forma de trabajo:
qué se decidió, por qué y qué se descartó. Sirven para no volver a discutir lo
mismo y para poder explicar el proyecto.

- Una decisión no se edita para cambiarla: se escribe una nueva que la
  **reemplaza**, y en la vieja se cambia el estado a "Reemplazada por NNNN".
- Formato del nombre: `NNNN-titulo-corto.md`.

| # | Decisión | Estado |
|---|---|---|
| [0001](0001-sdd-con-spec-kit.md) | SDD con Spec Kit y el formato del curso | Aceptada |
| [0002](0002-repos-separados-con-hub.md) | Repos separados con `brote_specs` como hub | Aceptada |
| [0003](0003-alcance-de-cada-cliente.md) | La web cursa y crea; el móvil cursa | Aceptada |
| [0004](0004-typescript-e-identificadores-en-espanol.md) | TypeScript e identificadores en español | Aceptada |
| [0005](0005-contrato-por-copia.md) | Contrato compartido por copia | Aceptada |
| [0006](0006-postgresql-y-prisma.md) | PostgreSQL con Prisma | Aceptada |
| [0007](0007-better-auth.md) | Autenticación con Better Auth | Aceptada |
| [0008](0008-web-vite-react-router.md) | Web como SPA con Vite y React Router | Aceptada |
| [0009](0009-estilos-css-modules.md) | Estilos web con CSS Modules y variables | Aceptada |
| [0010](0010-datos-con-fetch-propio.md) | Datos de la API con `fetch` propio y hooks | Aceptada |
| [0011](0011-estado-con-context.md) | Estado global con Context y useReducer | Aceptada |
| [0012](0012-validacion-manual.md) | Validación manual, sin pruebas automáticas | Aceptada |
| [0013](0013-flujo-de-ramas.md) | Ramas feature → dev → main con PR | Aceptada |
| [0014](0014-publicacion-con-revision.md) | Publicación con revisión manual | Reemplazada en parte por 0018 |
| [0015](0015-sistema-de-diseno-vidrio.md) | Sistema de diseño de vidrio, compartido por web y móvil | Aceptada |
| [0016](0016-imagenes-en-postgresql.md) | Imágenes de los cursos en PostgreSQL | Aceptada |
| [0017](0017-audios-en-postgresql.md) | Audios de los cursos en PostgreSQL | Aceptada |
| [0018](0018-moderacion-en-mi-panel.md) | Moderación de cursos en "Mi panel" | Aceptada |
| [0019](0019-catalogo-sin-cursos-completados.md) | El catálogo no muestra los cursos completados | Aceptada |
| [0021](0021-aula-en-vivo-tiempo-real-y-presentador.md) | Aula en vivo: tiempo real, estado de la sala, presentador y calificación | Aceptada |
