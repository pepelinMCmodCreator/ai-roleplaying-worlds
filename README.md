# AI Roleplaying Worlds

Repositorio oficial de conocimiento para un motor narrativo universal basado en ChatGPT.

## Principios

- El motor narrativo contiene únicamente protocolos y capacidades comunes.
- Los mundos y campañas son independientes y pueden activar sistemas opcionales.
- JSON almacena datos estructurados; Markdown almacena documentación y narrativa.
- GitHub es la fuente de verdad. Los cambios se realizan manualmente por el propietario.
- No hay dependencias obligatorias de APIs, bases de datos ni servicios externos.
- La arquitectura está diseñada para recuperación selectiva y uso con contextos limitados.

## Inicio rápido

1. Lee `docs/ARCHITECTURE.md`.
2. Lee `docs/GETTING_STARTED.md`.
3. Consulta `engine/README.md` para las instrucciones universales.
4. Duplica `worlds/_template/` para crear un mundo.
5. Duplica `campaigns/_template/` dentro del mundo correspondiente para crear una campaña.
6. Actualiza los índices del nivel correspondiente cada vez que añadas o retires elementos.

## Estructura principal

- `engine/`: protocolos universales del narrador.
- `docs/`: arquitectura, recuperación, memoria y mantenimiento.
- `schemas/`: contratos de datos JSON.
- `templates/`: plantillas reutilizables.
- `worlds/`: mundos y sus campañas.
- `integrations/`: contratos opcionales para futuras herramientas externas.
- `CHANGELOG.md`: cambios estructurales del repositorio.

## Estado del proyecto

Esta entrega define almacenamiento, documentación y convenciones. No implementa un narrador, automatizaciones, una interfaz ni sistemas de juego.
