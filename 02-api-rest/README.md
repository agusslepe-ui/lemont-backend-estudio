# 02 — API y contratos HTTP

La API es el contrato navegador-servidor. Define entrada, validación, salida y errores.

El frontend puede enviar SKU y cantidad, pero no es autoridad sobre precio. El servidor resuelve el SKU y calcula.

Durante la evolución coexistieron el contrato multítem `items[]` y el legacy `sku + quantity`; la fuente prohíbe mezclarlos.

HTTP comunica resultados: 400 para entrada inválida, 409 para conflictos comerciales como una opción que dejó de estar disponible y 503 para indisponibilidad externa según el caso. La regla comercial vive en dominio; Express la traduce a HTTP.

## Ejercicio

Diseñá en papel POST /carrito/resumen y marcá qué datos vienen del usuario y cuáles debe producir autoritativamente el servidor.
