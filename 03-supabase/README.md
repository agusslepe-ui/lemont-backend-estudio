# 03 — Supabase y PostgreSQL

Supabase es el cliente/plataforma usada por Node; PostgreSQL conserva estado durable y ejecuta invariantes mediante constraints, índices, privilegios y RPC.

## Migraciones

001 orders; 002 variante; 003 cliente/entrega; 004 order_items y creación atómica; 005 snapshot shipping; 006 agencia; 007 checkout_attempts; 008 hardening de privilegios; 009 shipping imports; 010 paid + queue legacy-safe; 011 reconciliación unknown.

Una migración es historia ejecutable del esquema.

DEC-020 formalizó crear order + items mediante RPC atómica: o se confirma todo o se revierte todo. Así no quedan pedidos incompletos.

La SUPABASE_SERVICE_ROLE_KEY es privilegiada y pertenece solo al backend.

Un pedido conserva snapshots históricos. El webhook compara contra lo persistido, no contra el precio actual del catálogo.

## Ejercicio

¿Por qué cambiar mañana el precio no debería alterar la validación de un pago iniciado ayer?
