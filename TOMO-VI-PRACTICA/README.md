# Tomo VI — Prácticas

No copiamos el backend productivo. Construimos miniaturas aisladas para demostrar conceptos.

## Nivel 1
Explicar request/response, route, middleware, env, SKU, order, payment, webhook.

## Nivel 2
Dibujar sin ayuda: checkout, webhook y shipping worker. Justificar qué actor es autoridad en cada paso.

## Nivel 3
Ejercicios aislados:
- Express con POST /orders;
- catálogo in-memory autoritativo;
- carrito que agrupa SKU;
- comparación monetaria;
- UPDATE condicional simulado;
- verificación HMAC con secreto ficticio;
- máquina de estados de checkout;
- worker con retryable vs unknown.

## Nivel 4
Diseñar desde cero un mini ecommerce y justificar: persistencia previa, external_reference, idempotency key, RPC/transacción, webhook, política HTTP, outbox y worker.

## Regla

Los ejercicios usan datos y secretos ficticios. Nunca reutilizar credenciales, IDs de pago, referencias o PII del backend real.
