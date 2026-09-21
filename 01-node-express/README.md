# 01 — Node.js y Express

Node ejecuta JavaScript fuera del navegador. Express 5 es la capa HTTP. El backend usa CommonJS: require y module.exports.

`package.json` define start/dev con Node, tests con Jest y scripts independientes de shipping.

La evolución del proyecto dejó `index.js` pequeño y movió responsabilidades a `src/`. Una ruta recibe request, adapta HTTP, llama dominio y devuelve response. No debería contener por sí sola toda la lógica de precios, pagos y base de datos.

`src/config.js` centraliza configuración externa. .env.example documenta nombres; los valores secretos no se versionan.

## Conceptos

Proceso Node, módulo CommonJS, npm, middleware, handler, request/response, status HTTP, JSON, variable de entorno y separación de responsabilidades.

## Ejercicio

Explicá la diferencia entre index.js, una ruta de app.js, un servicio como shipping.js y un repositorio como orders.js.
