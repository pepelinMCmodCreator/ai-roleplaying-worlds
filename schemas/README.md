# Contratos JSON

Los archivos de esta carpeta describen la forma esperada de los datos. Son contratos de referencia para validar manualmente o mediante herramientas gratuitas. No implementan validación automática ni obligan a instalar software.

Los esquemas usan JSON Schema Draft 2020-12.


## Esquemas específicos

Además de los esquemas generales, existen validadores especializados para estructuras que necesitan categorías y campos propios.

- `memory-index.schema.json`: valida la estructura de `memory/index.json`, incluyendo capítulos, arcos, recuerdos de NPC y hechos persistentes.

El archivo de datos conserva las referencias reales de la campaña. El esquema define qué estructura y campos son válidos.

