# 04 — Pedidos y carrito autoritativo

El carrito del navegador guarda intención mínima: SKU y cantidad. La fuente documenta lemont.cart versionado y sin PII.

Backend: SKU + cantidad -> resolveCart -> catálogo backend -> líneas válidas + importes.

Antes de Mercado Pago se crea order pending + order_items y una external_reference. Esa referencia correlaciona el mundo interno con Mercado Pago.

DEC-020 llevó la creación a PostgreSQL de forma atómica. DEC-021/T-016 evolucionó a carrito multítem.

No confundas cart, order, order_item y payment: intención temporal, compra durable, línea histórica y entidad externa son cosas distintas.

## Ejercicio

Explicá qué información confiarías al navegador y cuál recalcularías siempre en servidor.
