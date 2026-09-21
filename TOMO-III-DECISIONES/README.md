# Tomo III — Expediente de decisiones

Fuente: docs/DECISIONS.md del backend. Este índice preserva si un motivo está documentado o marcado como inferido.

## Fundacionales

### D-001 — Usar Checkout Pro
Decisión: checkout alojado por Mercado Pago. Motivo fuente: inferido, reducir alcance frontend/delegar UX. Consecuencia: preferences, retornos y webhooks.

### D-002 — Confirmar pagos desde backend
Payment.get es autoridad, no el body o redirect. Motivo: integridad.

### D-003 — external_reference
Misma referencia en order/preference para correlación. Evolucionó de UUID Node a referencia generada por PostgreSQL en DEC-020.

### D-004 — Persistir antes del checkout
Order pending antes de preference. T-002 lo hizo obligatorio; DEC-020 lo volvió atómico con items.

### D-005 — Producto/precio backend
El navegador no dicta importe. Más tarde DEC-013 formalizó catálogo.

### D-006 — Supabase service role
Solo backend. El motivo original está marcado como inferido en la fuente. Riesgo alto si se expone.

### D-007 — Express sirve UI/API
Un proceso por simplicidad del prototipo; motivo marcado como inferido.

### D-008 — JS/CommonJS, frontend sin framework
Plantilla pequeña; motivo marcado como inferido.

## DEC-009 — firma webhook
Problema: un endpoint público no debe confiar en cualquier POST. Decisión: validar x-signature/x-request-id con secreto de entorno antes de efectos. T-001 implementa y prueba firma válida/inválida/ausente.

## DEC-010 — paid atómico
Problema: webhooks concurrentes pueden leer pending a la vez. Decisión: UPDATE condicionado a status pending e idempotencia. T-003 lo implementa.

## DEC-011 — dinero
Problema: comparación directa de Number. Decisión: comparar centavos redondeados y validar currency contra order. T-007 implementa `importesCoinciden`.

## DEC-012 — esquema versionado
Problema: DDL solo documental no es reproducible. Decisión: migraciones SQL manuales, constraints/índices/RLS, sin CLI por esa etapa. T-006 crea 001.

## DEC-013 — catálogo/precios
Problema: constantes comerciales dentro del handler. Decisión: `src/catalog.js` como fuente autoritativa reemplazable. T-012 hace que cliente mande SKU/cantidad.

## DEC-014 — autenticación/autorización
Registrada como decisión pendiente en la historia. No inventar una resolución: consultar fuente vigente antes de estudiarla como implementada.

## DEC-015 — refunds/cancel/expire/reconciliation
También registrada inicialmente como pendiente. No atribuir implementación sin evidencia posterior específica.

## DEC-016 — deploy/staging/rollback
EasyPanel/VPS, variables externas, checklist y rollback. T-013 convierte la decisión en procedimiento.

## DEC-017 — logs
Logs JSON estructurados, correlación request_id y allowlist de datos. T-010 elimina logs sensibles/directos.

## DEC-018 — cómo verificar webhook real
Se eligió verificación técnica + prueba productiva controlada. La investigación documentó diferencia IPN/Webhooks por notification_url y corrigió el flujo.

## DEC-019 — HTTP del webhook
401 firma inválida; 200 éxito o resultado definitivo/idempotente; 503 fallo recuperable/ambiguo. Razón: no confirmar falsamente a Mercado Pago un procesamiento incompleto.

## DEC-020 — order + items atómicos
RPC SECURITY INVOKER crea order/items, valida suma y genera external_reference. Motivo: evolucionar a items sin romper verdad histórica/webhook.

## DEC-021 — carrito multítem
Browser guarda solo SKU/quantity. Backend agrupa, valida maxQuantity, resuelve precio y alimenta Supabase y MP desde el mismo cálculo. Compatibilidad legacy temporal. Idempotencia queda fuera a propósito.

## DEC-022 — idempotencia durable
checkoutAttemptId UUID + UNIQUE PostgreSQL + snapshot existente + estados/lease. Evita duplicar order/preference por doble request, timeout o retry.

## DEC-023 — ShippingService/Provider/MiCorreoProvider
Separa dominio de detalles del proveedor. Autenticación/token/cache/timeout se encapsulan. No habilita todavía toda la logística.

## DEC-024 — perfiles + rates multítem
Cotiza 1–4 unidades, perfiles TEMPORAL/QA, normaliza respuesta. En esa etapa el envío era informativo y no se cobraba.

## DEC-025 — cobro autoritativo shipping
Browser manda shippingOptionId; backend recotiza y persiste snapshot. orders.amount = products_subtotal + shipping_amount. Pago real validó el flujo.

## DEC-026 — agencia autoritativa
Browser recibe campos públicos y devuelve solo code. Backend deriva provincia, reconsulta y persiste snapshot mínimo. HOME y AGENCY tienen invariantes distintas.

## DEC-027 — unknown conservador
Ambigüedad externa no equivale a fallo. Si existe: mark_created; si no aparece: esperar; si humano confirma ausencia: requeue; si sigue ambiguo: unknown indefinido. Nunca retry ciego.

## DEC-028 — operación manual posterior
Después de created: revisión, pago del envío, etiqueta y tracking permanecen manuales por diseño. El pago es acción económica y se prefiere supervisión humana. No llamarlo “automatización pendiente”.
