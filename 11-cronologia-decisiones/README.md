# 11 — Cronología y decisiones

## Prototipo

D-001 a D-008: Checkout Pro; confirmación backend; external_reference; persistir antes de checkout; precio backend; service role backend; Express sirve API/UI; JS CommonJS sin framework.

## 2026-06-24

T-001/DEC-009 firma; T-002 persistencia previa; T-003/DEC-010 atomicidad paid; T-004 configuración; T-005 tests; T-006/DEC-012 esquema versionado.

## 2026-06-25

T-007/DEC-011 dinero; T-008 IDs; T-009 modularización; T-010/DEC-017 logs; T-011 limpieza; T-012/DEC-013 catálogo; T-013/DEC-016 deploy; T-014 codificación.

## 2026-06-26/27

Diagnóstico HMAC, staging/Docker y verificación productiva pending -> paid.

## 2026-08-21/22

DEC-019/T-015 política webhook; variantes; cliente/entrega; MiCorreo inicial; orders + order_items.

## 2026-09-11 a 13

DEC-021/T-016 carrito multítem; DEC-022/T-017 idempotencia durable.

## 2026-09-14 a 15

DEC-023/T-018 provider; DEC-024/T-019 cotización; DEC-025/T-020 cobro shipping; DEC-026/T-021 agencia.

## 2026-09-16 a 19

Hardening T-017 y luego T-022: outbox, import, worker, paid+queue, aislamiento, QA y reconciliación. DEC-027 formaliza unknown; DEC-028 la operación posterior.

## Cómo estudiar una DEC

Preguntá: qué riesgo existía; alternativas; decisión; invariante; archivo/migración/test que la hace real; evidencia de cierre.

Advertencia: los documentos fuente contienen cortes históricos. Una migración puede figurar “no aplicada” en un corte y aplicada en uno posterior.
