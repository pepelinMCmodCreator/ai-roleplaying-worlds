# Contrato conceptual de integración

Una herramienta externa futura debería intercambiar únicamente datos explícitos y versionados.

## Principios

- La campaña debe seguir siendo utilizable sin la herramienta.
- No asumir API, protocolo, formato ni disponibilidad.
- Toda modificación propuesta debe poder revisarse por el usuario.
- La fuente oficial seguirá siendo el repositorio.
- Los datos intercambiados deben identificar campaña, versión y referencias de origen.
- Ninguna integración puede introducir silenciosamente reglas en el motor universal.

Este documento es una reserva arquitectónica, no una especificación técnica ni una promesa de compatibilidad.
