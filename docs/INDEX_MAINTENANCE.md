# Mantenimiento de índices

Los índices son mapas de localización, no copias de los documentos.

## Reglas

- Toda entidad o documento que deba recuperarse individualmente debe aparecer en el índice de su ámbito.
- Usar rutas relativas desde la raíz del repositorio.
- `id` debe coincidir con el ID del documento.
- `description` explica qué contiene.
- `when_to_read` explica en qué situación conviene recuperarlo.
- Eliminar del índice referencias a archivos retirados.
- Comprobar que cada ruta apunta a un archivo existente.
- Mantener orden estable por ID para facilitar revisiones.

## Índices mínimos

- Índice global de mundos.
- Índice de entidades y campañas del mundo.
- Índice de campañas del mundo.
- Índice de entidades, memoria y sistemas de cada campaña.

La plantilla usa listas separadas por tipo para que un consumidor pueda localizar un recurso sin leer los demás.
