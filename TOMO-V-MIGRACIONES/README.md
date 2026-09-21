# Tomo V — Migraciones 001–011

Este tomo explica qué problema nuevo obligó a cambiar el esquema.

| Migración | Papel histórico |
|---|---|
| 001 | orders, constraints, índices y RLS |
| 002 | variante/talle en order |
| 003 | datos de cliente y entrega |
| 004 | order_items + RPC atómica order/items |
| 005 | snapshot y monto de shipping |
| 006 | agencia de shipping |
| 007 | checkout_attempts + RPC v2/claim |
| 008 | hardening reproducible de privilegios efectivos |
| 009 | order_shipping_imports, snapshot físico, leases/state machine |
| 010 | transición paid + queue legacy-safe |
| 011 | reconciliación administrativa de unknown + auditoría |

## Cómo estudiarlas

Para cada SQL responderemos:
1. qué estado anterior era insuficiente;
2. qué tablas/columnas/constraints aparecen;
3. qué invariantes se mueven desde Node a PostgreSQL;
4. qué roles pueden ejecutar/leer/escribir;
5. cómo se preservó compatibilidad;
6. cómo se verificó en QA;
7. qué rollback o riesgo existía.

## Lección transversal

Una migración no es “crear una tabla”. Es una modificación versionada de las reglas durables del sistema. Las 007/008 son especialmente valiosas: 007 funcionaba, pero QA real descubrió privilegios heredados más amplios; 008 documentó y reprodujo el estado seguro corregido.
