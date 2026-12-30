# Arquitectura del repositorio

## 1. Modelo de tres niveles

### Motor universal (`engine/`)
Contiene instrucciones y protocolos aplicables a cualquier historia: agencia del jugador, narración, continuidad, memoria, estado y recuperación. No define atributos, dados, combate, magia, economía ni progresión.

### Mundo (`worlds/<world_id>/`)
Contiene la identidad del mundo, su lore, lugares, facciones, personajes de referencia y el catálogo de sistemas disponibles. Un mundo puede contener varias campañas independientes.

### Campaña (`worlds/<world_id>/campaigns/<campaign_id>/`)
Contiene el estado y la historia de una partida concreta: participantes, NPC presentes, memoria, acontecimientos, capítulos, arcos, relaciones y sistemas activados. No debe almacenar copias innecesarias del lore mundial.

## 2. Fuente de verdad y propiedad

GitHub es la fuente oficial. El usuario modifica el repositorio manualmente. ChatGPT consulta los archivos y puede proponer cambios en texto, pero no debe asumir que un cambio está guardado hasta que el usuario lo publique.

## 3. Identificadores y rutas

- Usar IDs estables, únicos dentro de su ámbito y en `snake_case`.
- No reutilizar IDs retirados.
- Referenciar entidades mediante IDs, no mediante nombres visibles.
- Los índices contienen rutas relativas desde la raíz del repositorio.
- Al renombrar o mover un archivo, actualizar todas sus referencias e índices.
- Los nombres de carpetas y archivos están en inglés; los contenidos explicativos, en español.

## 4. Separación de información

- Datos estructurados y estados: JSON.
- Lore, protocolos, resúmenes y documentación: Markdown.
- Estado vigente: `state/current/`.
- Información histórica: `history/` y `memory/chapters/`, `memory/arcs/`.
- Recuerdos recuperables: `memory/npc/` y `memory/facts/`.

## 5. Sistemas opcionales

Cada campaña declara los sistemas que utiliza en `systems/manifest.json`. Los sistemas son módulos independientes y optativos. El motor universal no presupone que exista ninguno. Una campaña narrativa puede dejar la lista vacía.

## 6. Dungeon Mind y futuras integraciones

`integrations/` define únicamente un punto de integración conceptual. No contiene código, API, formatos propietarios ni dependencias. Dungeon Mind podrá desarrollarse en el futuro como sistema externo e independiente.

## 7. Índices

Cada nivel dispone de un índice de entrada:
- `worlds/index.json`
- `worlds/<world_id>/index.json`
- `worlds/<world_id>/campaigns/index.json`
- `campaigns/<campaign_id>/index.json`

Los índices deben ser pequeños y contener referencias, etiquetas y descripciones breves; no deben duplicar documentos completos.

## 8. Escalabilidad y límites

No se recomienda un único archivo JSON gigantesco. Cada entidad importante tiene su propio archivo. El historial se divide en documentos secuenciales. Las plantillas son ejemplos vacíos, no contenido canónico.
