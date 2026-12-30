# Memoria de campaña

Contiene recuerdos y resúmenes. Los documentos se conservan como unidades consultables; los índices permiten recuperar solo lo pertinente.


## Índice y validación

El archivo `index.json` contiene las referencias a los documentos de memoria de la campaña.

Su estructura se valida mediante:

`schemas/memory-index.schema.json`

Las categorías del índice son:

- `chapters`: resúmenes de capítulos.
- `arcs`: resúmenes de arcos narrativos.
- `npc_memories`: recuerdos individuales de NPC.
- `facts`: hechos persistentes.

Cada entrada debe identificar el documento mediante su ID y ruta, proporcionar una descripción y especificar cuándo conviene recuperarlo.

El índice localiza los documentos; el esquema define y valida su estructura. Ninguno sustituye al contenido de los archivos de memoria.

