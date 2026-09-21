# 07 — Testing y observabilidad

El prototipo inicial no tenía tests. T-005 introdujo pruebas y la suite creció para pagos, checkout, frontend, shipping, MiCorreo, workers y SQL.

Jest se ejecuta con --runInBand.

Los tests importantes prueban invariantes: no preference sin order; no paid con monto incorrecto; no SKU desconocido; no duplicar efectos; no importar shipping inelegible; no confundir timeout con éxito.

DEC-017 formalizó logs seguros: evidencia suficiente para diagnosticar sin filtrar secretos o PII innecesaria.

Test demuestra comportamiento; log registra ejecución; auditoría contrasta implementación y evidencia contra reglas.

## Ejercicio

Escribí cinco casos de prueba para pending -> paid.
