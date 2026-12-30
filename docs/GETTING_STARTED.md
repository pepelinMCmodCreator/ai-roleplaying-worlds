# Guía de inicio

## Crear un mundo

1. Copia `worlds/_template/` y renómbrala con un ID estable, por ejemplo `my_world`.
2. Edita `world.json` y `README.md`.
3. Completa únicamente los archivos de lore que necesites.
4. Actualiza `worlds/index.json` y el `index.json` del mundo.
5. No añadas mecánicas al motor universal.

## Crear una campaña

1. Dentro de `worlds/<world_id>/campaigns/`, copia `_template/` y asigna un ID único.
2. Completa `campaign.json`.
3. Completa `campaign_guidelines.md` para establecer las preferencias narrativas particulares de la campaña. Estas preferencias prevalecen sobre el tono general del mundo cuando exista alguna diferencia.
4. Declara los sistemas opcionales en `systems/manifest.json`; usa una lista vacía si no hay mecánicas.
5. Inicializa `state/current/` con los datos disponibles.
6. Actualiza los índices de campañas y del mundo.

## Durante una partida

- Consulta primero el índice de campaña y el estado actual.
- Recupera solo los documentos pertinentes a la escena.
- Registra los cambios persistentes en el estado actual.
- Añade acontecimientos relevantes al registro.
- Mantén recuerdos individuales de NPC cuando cambien de forma significativa.
- Crea resúmenes de capítulos y arcos según la guía de memoria.

## Retomar una campaña en otra conversación

Recupera, en este orden:
1. `campaign.json` y `state/current/`.
2. `memory/continuity_brief.md`.
3. Índice de recuerdos y hechos relevantes.
4. Último capítulo y arco activo, si existen.
5. Documentos concretos señalados por el índice para la escena actual.

No cargues todos los capítulos, NPC o documentos del mundo por defecto.

## Publicación manual

Extrae el ZIP y sube el contenido de la carpeta `ai-roleplaying-worlds/` a la raíz de la rama `main`. No subas la carpeta contenedora como un nivel adicional si quieres que `README.md` quede en la raíz.
