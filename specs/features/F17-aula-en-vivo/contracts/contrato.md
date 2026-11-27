# Cambios al contrato: F17 Aula en vivo (borrador)

`contrato/VERSION`: 0.14.0 → **0.15.0** (menor: tipos nuevos y un campo nuevo en
`ConfiguracionInstancia`, que los clientes viejos ignoran). Se aplica en la etapa A, después de
aprobarse el plan, y se copia con `npm run contrato:copiar`.

## Cambia

```ts
export type ConfiguracionInstancia = {
  modoInstancia: ModoInstancia;
  nombreInstancia: string;
  slugOrganizacionFija: string | null;
  aulaEnVivo: boolean; // F17: esta instancia tiene salas en vivo (AULA_EN_VIVO=1)
};
```

## Nuevo, al final del archivo

```ts
// ---------------------------------------------------------------------------
// Aula en vivo (F17, decisión 0021)
// ---------------------------------------------------------------------------

// Qué hace cada tipo de actividad en una sala. Al ser un Record, agregar un tipo a
// `Actividad` obliga a decidirlo aquí, como CALIFICA_ACTIVIDAD (principio IV).
// "pregunta": se contesta y la recalifica el servidor; "contenido": se muestra; "no": se salta.
export type UsoEnVivo = "pregunta" | "contenido" | "no";

export const EN_VIVO_ACTIVIDAD: Record<TipoActividad, UsoEnVivo> = {
  teoria: "contenido",
  tarjeta: "contenido",
  opcionMultiple: "pregunta",
  completarEspacios: "pregunta",
  preguntaAbierta: "no", // se autoevalúa
  emparejar: "pregunta",
  clasificar: "pregunta",
  ordenar: "pregunta",
  bancoPalabras: "pregunta",
  retoCodigo: "no", // se autoevalúa
  terminalSimulada: "pregunta",
  grafoCommits: "pregunta",
  escucharRepetir: "no", // se autoevalúa
};

// Lo que manda el participante al comprobar. Los índices son los de la actividad original
// (el cliente la desofuscó), no los de la pantalla mezclada.
export type RespuestaActividad =
  | { tipo: "opcionMultiple"; elegida: number } // índice en `opciones`
  | { tipo: "completarEspacios"; textos: string[] } // uno por espacio, como se escribió
  | { tipo: "emparejar"; parejas: { izquierda: number; derecha: number }[] } // índices en `parejas`
  | { tipo: "clasificar"; categorias: number[] } // por elemento, índice en `categorias`
  | { tipo: "ordenar"; orden: number[] } // índices de `elementos` en el orden del alumno
  | { tipo: "bancoPalabras"; fichas: number[] } // por espacio, índice en `fichas`
  | { tipo: "grafoCommits"; elegido: number } // índice en `commits`
  | { tipo: "terminalSimulada"; comando: string };

export const MODOS_SALA = ["claseGuiada", "juego", "ritmoPropio", "examen"] as const;

export type ModoSala = (typeof MODOS_SALA)[number];

export const NOMBRE_MODO_SALA: Record<ModoSala, string> = {
  claseGuiada: "Clase guiada",
  juego: "Juego",
  ritmoPropio: "Ritmo propio",
  examen: "Examen",
};

export type EstadoSala = "espera" | "enCurso" | "pausada" | "terminada";

// La fase de una pregunta a ritmo del docente; null en un paso de contenido.
export type FasePaso = "abierta" | "cerrada" | "revelada" | "posiciones";

export type ConfiguracionSala = {
  cerrarAlResponderTodos: boolean; // clase guiada y juego
  ordenAleatorio: boolean; // ritmo propio y examen
  tiempoTotal: number | null; // examen, en minutos
  mostrarResultados: boolean; // examen
  contarComoAvance: boolean; // F04/F08
};

// Un paso al armar la sala (POST /vivo/salas). El servidor copia la actividad de la lección.
export type PasoArmado =
  | { tipo: "diapositiva"; pagina: number } // 1, 2, 3, ...
  | {
      tipo: "actividad";
      idCurso: string;
      idLeccion: string;
      indiceActividad: number; // en `actividades` de la lección
      tiempo: number | null; // segundos; null sin límite
    };

export type CuerpoCrearSala = {
  titulo: string;
  modo: ModoSala;
  pasos: PasoArmado[];
  idPresentacion?: string | null;
  idGrupo?: string | null;
  idOrganizacion?: string | null;
  configuracion?: Partial<ConfiguracionSala>; // lo que falte, con los valores por defecto
};

// Un paso como lo ve el docente: con la actividad en claro.
export type PasoSala =
  | { tipo: "diapositiva"; pagina: number }
  | {
      tipo: "actividad";
      actividad: Actividad;
      uso: Exclude<UsoEnVivo, "no">;
      idCurso: string;
      idLeccion: string;
      tituloLeccion: string;
      indiceActividad: number;
      tiempo: number | null;
      saltado: boolean;
    };

// Una sala en "En vivo" del Estudio. GET /vivo/salas
export type ResumenSala = {
  id: string;
  codigo: string;
  titulo: string;
  modo: ModoSala;
  estado: EstadoSala;
  cantidadPasos: number;
  cantidadParticipantes: number;
  aula: { id: string; nombre: string } | null;
  organizacion: ReferenciaOrganizacion | null;
  creadaEn: string; // ISO 8601
  terminadaEn: string | null;
};

export type RespuestaSala = { sala: ResumenSala };
export type RespuestaSalas = { salas: ResumenSala[] }; // de la más reciente a la más antigua

// POST /vivo/unirse
export type CuerpoUnirse = { codigo: string };
export type RespuestaUnirse = { idSala: string };

// POST /vivo/salas/:id/ordenes. `version` es la de la última foto que vio el docente: si desde
// entonces se aplicó otra orden, 409 y esta no se aplica (un doble clic no hace dos veces lo
// mismo). Solo las órdenes suben la versión; lo que cambia solo (el cierre por tiempo) no.
export type OrdenDocente =
  | { tipo: "empezar" }
  | { tipo: "pausar" }
  | { tipo: "reanudar" }
  | { tipo: "siguiente" }
  | { tipo: "anterior" }
  | { tipo: "saltar" }
  | { tipo: "cerrarRespuestas" }
  | { tipo: "revelar" }
  | { tipo: "mostrarRespuestas" }
  | { tipo: "repetir" }
  | { tipo: "verPosiciones" }
  | { tipo: "voltear" }
  | { tipo: "bloquearEntrada"; bloqueada: boolean }
  | { tipo: "terminar" };

export type CuerpoOrden = { orden: OrdenDocente; version: number };

// POST /vivo/salas/:id/participantes/:idUsuario
export const TIEMPOS_EXTRA = [0, 25, 50, 100] as const; // porcentaje

export type CuerpoAccionParticipante =
  | { accion: "ocultarNombre" }
  | { accion: "mostrarNombre" }
  | { accion: "expulsar" }
  | { accion: "tiempoExtra"; porcentaje: (typeof TIEMPOS_EXTRA)[number] };

// POST /vivo/salas/:id/respuestas. Mandar la misma otra vez devuelve 200 sin cambiar nada.
export type CuerpoRespuestaEnVivo = { indicePaso: number; respuesta: RespuestaActividad };

// POST /vivo/salas/:id/avanzar (ritmo propio y examen). Pasa del paso `indicePaso` al
// siguiente; desde el último, entrega.
export type CuerpoAvanzar = { indicePaso: number };

// Lo que el servidor recalificó. null mientras el modo no lo deja ver (antes de revelar, o en
// el examen hasta terminar).
export type ResultadoRespuesta = { acierto: boolean | null; puntos: number | null };

export type RespuestaRespuestaEnVivo = { resultado: ResultadoRespuesta };

// --- Vistas: lo que llega por GET /vivo/salas/:id/vista y en cada evento -----------------

// Común a las dos vistas. `ahora` es la hora del servidor en ms (para el desfase del reloj);
// las horas de cierre van en ms desde la época.
type BaseVista = {
  version: number;
  ahora: number;
  sala: {
    id: string;
    codigo: string;
    titulo: string;
    modo: ModoSala;
    estado: EstadoSala;
    nombreDocente: string;
    entradaBloqueada: boolean;
    idPresentacion: string | null;
    paginasPresentacion: number | null;
    totalPasos: number;
    totalPreguntas: number;
    configuracion: ConfiguracionSala;
    // en pausa, desde cuándo: los relojes se quedan en terminaEn − pausadaEn
    pausadaEn: number | null;
  };
};

export type ParticipanteEnSala = {
  idUsuario: string;
  numero: number; // "Participante {numero}"
  nombre: string; // el real: solo lo ve el docente
  nombreOculto: boolean;
  conectado: boolean;
  tiempoExtra: number; // %
  respondioActual: boolean; // ritmo del docente
  posicion: number | null; // ritmo propio: en qué paso va (1, 2, ...)
  aciertos: number;
  preguntas: number; // las que ya cerraron para él
  puntos: number | null; // juego
  entregado: boolean; // examen
};

export type DistribucionRespuestas = {
  contestaron: number;
  conectados: number;
  aciertos: number;
  porOpcion: number[] | null; // opción múltiple y grafo: cuántos eligieron cada una
};

export type PosicionJuego = {
  lugar: number;
  numero: number;
  nombre: string; // ya con "Participante N" si está oculto
  puntos: number;
  racha: number;
};

export type VistaDocente = BaseVista & {
  vista: "docente";
  pasos: PasoSala[];
  actual: {
    indice: number;
    fase: FasePaso | null;
    abiertoEn: number | null;
    terminaEn: number | null; // en pausa, el reloj queda en terminaEn − sala.pausadaEn
    volteada: boolean;
    mostrarRespuestas: boolean;
  } | null; // null en espera y a ritmo propio
  paginaMaxima: number | null;
  participantes: ParticipanteEnSala[];
  respuestasActual: DistribucionRespuestas | null;
  posiciones: PosicionJuego[] | null; // juego, en "posiciones" y al terminar
};

// El paso que ve un participante. La actividad viaja ofuscada con su `clave`.
export type PasoParticipante =
  | { indice: number; posicion: number; tipo: "diapositiva"; pagina: number }
  | {
      indice: number; // en la línea de tiempo de la sala
      posicion: number; // en su recorrido: "Paso {posicion} de {totalPasos}"
      numeroPregunta: number | null; // "Pregunta 3 de 10"; null en contenido
      tipo: "actividad";
      uso: Exclude<UsoEnVivo, "no">;
      actividadOfuscada: string;
      fase: FasePaso | null; // ritmo del docente; a ritmo propio, "abierta" o "cerrada"
      abiertoEn: number | null;
      terminaEn: number | null; // ya con su tiempo extra; en pausa, ver sala.pausadaEn
      volteada: boolean;
      miRespuesta: { respuesta: RespuestaActividad; resultado: ResultadoRespuesta } | null;
    };

// Una pregunta en el resultado de un examen con "Mostrar resultados".
export type DetallePreguntaFinal = {
  actividadOfuscada: string;
  respuesta: RespuestaActividad | null; // null: no la contestó
  acierto: boolean;
};

export type FinalParticipante = {
  aciertos: number | null; // null en examen sin "Mostrar resultados"
  preguntas: number;
  puntos: number | null;
  lugar: number | null; // juego
  totalParticipantes: number;
  detalle: DetallePreguntaFinal[] | null; // examen con "Mostrar resultados"
};

export type VistaParticipante = BaseVista & {
  vista: "participante";
  clave: string; // para desofuscar; es de este participante
  yo: {
    idUsuario: string;
    nombre: string;
    puntos: number | null;
    racha: number | null;
    lugar: number | null; // juego, en "posiciones" y al terminar
    terminaEn: number | null; // examen: su tiempo total
    entregado: boolean;
  };
  paso: PasoParticipante | null; // null en espera, entregado o terminada
  paginaMaxima: number | null; // hasta dónde puede navegar por las diapositivas
  final: FinalParticipante | null; // al terminar la sala (o al entregar, a ritmo propio)
};

export type VistaSala = VistaDocente | VistaParticipante;

// GET /vivo/salas/:id/resultados (su docente)
export type ResultadoParticipante = {
  idUsuario: string;
  nombre: string;
  correo: string;
  aciertos: number;
  preguntas: number;
  sinContestar: number;
  puntos: number | null;
  entregado: boolean | null; // solo examen
};

export type ResultadoPregunta = {
  indicePaso: number;
  tipo: TipoActividad;
  resumen: string; // el inicio de la consigna o pregunta
  tituloLeccion: string;
  contestaron: number;
  aciertos: number;
  porcentajeAciertos: number; // 0 a 100, redondeado
  porOpcion: number[] | null;
};

export type ResultadosSala = {
  sala: ResumenSala;
  porParticipante: ResultadoParticipante[]; // por nombre
  porPregunta: ResultadoPregunta[]; // de la más fallada a la menos
};

// --- Presentaciones ----------------------------------------------------------------------

// POST /vivo/presentaciones?titulo=…&paginas=… con el PDF crudo (Content-Type: application/pdf)
export type Presentacion = {
  id: string;
  titulo: string;
  paginas: number;
  peso: number; // bytes
  subidaEn: string; // ISO 8601
  enUso: boolean; // la usa una sala sin terminar: no se puede borrar
};

export type RespuestaPresentacion = { presentacion: Presentacion };
export type RespuestaPresentaciones = { presentaciones: Presentacion[] };

// GET RUTA_PDFJS/pdf.min.mjs y RUTA_PDFJS/pdf.worker.min.mjs: pdf.js para la WebView del móvil
export const RUTA_PDFJS = "/vivo/pdfjs";

// --- Límites, puntos y mensajes ------------------------------------------------------------

// Longitudes en caracteres Unicode: Array.from(texto).length
export const LIMITES_VIVO = {
  tituloMax: 100,
  pasosMin: 1,
  pasosMax: 150,
  tiempoPreguntaMin: 10, // s
  tiempoPreguntaMax: 300,
  tiempoPreguntaJuego: 20, // el que propone el armado del juego
  tiempoTotalMin: 1, // min
  tiempoTotalMax: 240,
  participantesMax: 300,
  presentacionPesoMax: 25 * 1024 * 1024,
  presentacionPaginasMax: 200,
  presentacionesMax: 30,
  graciaRespuestaMs: 500,
  mensajesPorSegundo: 5,
  rafagaMensajes: 10,
  intentosUnirsePorMinuto: 10,
} as const;

// Modo juego (decisión del usuario, research de F17, punto 10)
export const PUNTOS_JUEGO = {
  aciertoMax: 1000, // al abrirse la pregunta
  aciertoMin: 500, // al cerrarse
  bonoRacha: 100, // por cada acierto anterior de la racha
  bonoRachaMax: 500,
} as const;

export const MENSAJES_VIVO = {
  noDisponible: "Esta instancia de Brote no tiene clases en vivo.",
  datosInvalidos: "Revisa los datos marcados.",
  tituloVacio: "Escribe un título.",
  tituloLargo: "El título puede tener hasta 100 caracteres.",
  sinPasos: "Agrega al menos un paso a la línea de tiempo.",
  demasiadosPasos: "La línea de tiempo puede tener hasta 150 pasos.",
  juegoSinTiempo: "En un juego, cada pregunta necesita tiempo.",
  examenSinTiempo: "Un examen necesita tiempo total, tiempo por pregunta o los dos.",
  actividadNoDisponible: "Esta actividad no está disponible en vivo.",
  cursoNoDisponible: "Este curso no existe o ya no está disponible.",
  paginaFueraDeRango: "Esa diapositiva no existe en la presentación.",
  // unirse
  codigoInvalido: "Escribe los 6 dígitos del código.",
  salaNoExiste: "No hay ninguna sala abierta con ese código.",
  entradaCerrada: "La entrada a esta sala está cerrada.",
  expulsado: "El docente te sacó de esta sala.",
  salaLlena: "Esta sala ya está llena.",
  soloAula: "Esta sala es solo para los alumnos de su aula.",
  soloOrganizacion: "Esta sala es solo para los miembros de su organización.",
  esDocente: "Eres el docente de esta sala.",
  examenEntregado: "Ya entregaste este examen.",
  // en la sala
  soloDocente: "Solo el docente de esta sala puede hacer esto.",
  salaNoDisponible: "Esta sala no existe o no tienes acceso.",
  salaCambio: "La sala cambió. Revisa antes de seguir.",
  ordenNoValida: "Esa acción no se puede hacer ahora.",
  tiempoAgotado: "Se acabó el tiempo de esta pregunta.",
  yaContestaste: "Ya contestaste esta pregunta.",
  respuestaInvalida: "La respuesta no corresponde a esta pregunta.",
  enPausa: "La sala está en pausa.",
  demasiadosMensajes: "Espera un momento.",
  // presentaciones
  noEsPdf: "Elige un archivo PDF.",
  pdfPesado: "El PDF puede pesar hasta 25 MB.",
  pdfIlegible: "No se pudo leer el PDF. Elige otro.",
  pdfSinPaginas: "El PDF no tiene páginas.",
  pdfDemasiadasPaginas: "El PDF puede tener hasta 200 páginas.",
  demasiadasPresentaciones: "Puedes tener hasta 30 presentaciones. Borra alguna para subir otra.",
  presentacionEnUso: "Esta presentación la usa una sala sin terminar.",
  presentacionNoDisponible: "Esta presentación no existe o no tienes acceso.",
  diapositivaNoCarga: "No se pudo mostrar esta diapositiva",
} as const;
```

## Notas

- `RetroalimentacionActividad` (`"inmediata" | "alRevelar" | "alTerminar"`) es una prop de los
  componentes de los clientes, no viaja: va en `src/actividades/tipos.ts` de cada cliente.
- Ofuscar y desofuscar son funciones, y el contrato solo lleva tipos: van en `utilidades` de
  cada cliente y en `servicios/vivo` del backend, iguales en los tres (las pruebas del backend
  fijan ejemplos que los clientes copian).
