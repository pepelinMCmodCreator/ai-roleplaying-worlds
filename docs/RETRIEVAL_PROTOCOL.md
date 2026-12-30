# Protocolo de recuperación selectiva

## Objetivo

Encontrar la información mínima suficiente para responder con continuidad, evitando releer el repositorio completo.

## Orden recomendado

1. Leer `engine/README.md` y los protocolos universales cuando se inicia el trabajo o cambian las instrucciones.
2. Leer `worlds/index.json` solo si hay que localizar un mundo.
3. Leer el índice del mundo elegido.
4. Leer el índice de campañas y el índice de la campaña activa.
5. Leer el estado actual y el resumen de continuidad.
6. Consultar entradas concretas de NPC, lugares, facciones, hechos o sistemas según la escena.

## Regla de recuperación

Cada índice incluye una descripción breve y una indicación `when_to_read`. Si la escena toca un tema descrito, recuperar ese archivo antes de narrar. Si no es relevante, no cargarlo.

## Evitar contradicciones

- El estado actual prevalece sobre un resumen antiguo para describir la situación vigente.
- Un registro histórico prueba que un acontecimiento ocurrió, pero no implica que sus consecuencias sigan vigentes.
- Un recuerdo de NPC refleja su perspectiva, no necesariamente la verdad objetiva.
- Ante conflicto entre documentos, no inventar una resolución: señalar la discrepancia y solicitar confirmación o aplicar la regla de precedencia documentada.
- Nunca convertir una posibilidad, rumor o creencia en hecho confirmado sin respaldo.

## Carga de sistemas opcionales

Leer `systems/manifest.json`. Recuperar únicamente los módulos marcados como activos y relevantes para la situación. Si no hay módulos activos, no introducir mecánicas.
