# Memoria y persistencia narrativa

## Capas de memoria

### Estado vigente
`state/current/` describe cómo están las cosas ahora: situación, participantes, ubicaciones, relaciones vigentes y objetivos activos. Es la referencia principal para continuar la escena.

### Hechos persistentes
`memory/facts/` conserva hechos importantes, promesas, revelaciones, cambios duraderos y decisiones confirmadas. Cada hecho tiene fuente, fecha narrativa y estado de vigencia.

### Memoria individual de NPC
`memory/npc/` recoge recuerdos desde la perspectiva de cada NPC: qué presenció, qué cree, qué siente, qué desea y qué desconoce. No confundir memoria subjetiva con verdad objetiva.

### Capítulos
`memory/chapters/` conserva resúmenes secuenciales de segmentos de conversación. Los capítulos son unidades recuperables individualmente y no se eliminan al crear arcos.

### Arcos
`memory/arcs/` condensa varios capítulos en resúmenes de mayor nivel. Un arco referencia los capítulos que resume; no los sustituye ni los borra.

### Historial
`history/` conserva registros cronológicos de eventos y cambios. Es el archivo histórico, no una descripción automática del estado actual.

## Flujo de consolidación recomendado

1. Registrar el acontecimiento importante en `history/events/`.
2. Actualizar los archivos de estado afectados.
3. Actualizar recuerdos de NPC que hayan presenciado o conocido el hecho.
4. Añadir o actualizar hechos persistentes cuando corresponda.
5. Al cerrar un segmento, redactar un resumen de capítulo.
6. Al completar un arco, redactar un resumen de arco que cite los capítulos incluidos.
7. Actualizar los índices y el resumen de continuidad.

## Reglas de calidad

- Los resúmenes deben distinguir hechos, interpretaciones y asuntos pendientes.
- Mantener nombres, IDs, fechas narrativas y consecuencias verificables.
- No introducir información nueva al resumir.
- No borrar capítulos para ahorrar contexto: la recuperación selectiva evita tener que cargarlos todos.
- Corregir el resumen en su origen cuando se detecte una omisión.
- Los detalles críticos deben tener un hecho persistente o una entrada específica, no depender solo de un resumen general.

## Granularidad

No se fija un número obligatorio de mensajes por capítulo ni un número fijo de capítulos por arco. La longitud de las conversaciones y el ritmo narrativo varían. Crear capítulos cuando exista un bloque narrativo coherente y arcos cuando varios capítulos formen una unidad mayor.
