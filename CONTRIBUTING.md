# Contribución

## Antes de cambiar código

1. Identificar escena y aprobación afectada.
2. Consultar el manual conceptual y la matriz de aprobación.
3. Confirmar si el cambio aplica a ambas expresiones.
4. Abrir una rama descriptiva.

## Convenciones

- Clases de componentes: prefijo `eq-`.
- Estados: `data-*` o clases explícitas.
- Tokens antes que valores aislados.
- Español para copy fuente.
- Comentarios sólo cuando expliquen una decisión no evidente.

## Pull requests

Incluir:

- resumen;
- escenas afectadas;
- capturas desktop y mobile;
- verificación Industrial Editorial y Precision Systems;
- reduced motion;
- aprobaciones o pendientes;
- riesgos conocidos.

No mezclar cambios de contenido aprobado con refactors extensos sin justificación.

## Revisión

- No hay nombres de clientes o usuarios.
- No hay secretos.
- No se eliminan pendientes sin evidencia.
- El contenido funciona sin animación.
- El foco de teclado es visible.
- No existe scroll-jacking.
- No se duplican componentes por tema.
