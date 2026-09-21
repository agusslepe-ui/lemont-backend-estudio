# Tomo IV — Expediente de tareas

Fuente principal: docs/TASKS.md, contrastada con PROGRESS/DECISIONS para estados posteriores.

## T-001 — firma webhook
Objetivo: demostrar criptográficamente origen antes de procesar. Implementación: secreto de entorno + x-signature/x-request-id antes de consultas. Cierre: firma inválida/ausente no toca pedidos; tests correspondientes. Por qué terminó: cumplió criterio de seguridad definido por DEC-009.

## T-002 — persistir antes de preference
Objetivo: impedir una preference huérfana. Implementación: si Supabase falla se detiene antes de MP y se devuelve error genérico. Cierre: test simula fallo y comprueba cero llamada a MP.

## T-003 — paid atómico
Objetivo: una sola transición bajo concurrencia. Implementación: UPDATE condicional pending + idempotencia. Cierre: concurrencia no duplica transición. Depende de DEC-010.

## T-004 — configuración al inicio
Objetivo: no aceptar tráfico con configuración incompleta. Verifica nombres obligatorios antes de app.listen y termina non-zero sin imprimir valores.

## T-005 — tests del dominio
Objetivo: suite reproducible sin red/DB real. La especificación inicial enumeró 13 casos: startup, persistencia, firma, approved/monto, estados, referencia, duplicado y concurrencia. Esto transformó decisiones de seguridad en regresiones ejecutables.

## T-006 — versionar Supabase
Crea migración 001 con constraints, índices y RLS; originalmente no debía aplicarse sin autorización. La tarea separa “versionar SQL” de “mutar una DB real”.

## T-007 — dinero explícito
Implementa importesCoinciden con centavos redondeados y currency. Cierre documentado: tests de decimales/moneda y logs sin valores reales.

## T-008 — identificadores
Sustituye Date.now como única fuente por UUID criptográfico. Posteriormente DEC-020 mueve la external_reference de orders a PostgreSQL; es importante estudiar ambas etapas, no borrar la primera.

## T-009 — separar responsabilidades
El crecimiento obliga a sacar configuración, orders, payments, firma y app del archivo monolítico. Objetivo pedagógico: modularizar sin cambiar comportamiento.

## T-010 — observabilidad segura
Helper log estructurado, request_id, route/method/timestamp y exclusión de firma, importes, external_reference, headers/body y secretos. Cierre con tests y búsqueda de console directos.

## T-011 — retirar diagnóstico
GET /webhook deja de existir en production; POST sigue. Enseña que una herramienta útil en desarrollo puede ampliar superficie en producción.

## T-012 — catálogo autoritativo
Crea catalog.js/getProduct. Cliente manda SKU/cantidad; backend calcula total/moneda/nombre. SKU/cantidad inválidos producen 400 y cero efectos. Cierre documentado con 29 tests.

## T-013 — deploy
Convierte DEC-016 en pasos EasyPanel, variables por nombre, staging y rollback. Solo documentación; deploy real correspondía al usuario.

## T-014 — UTF-8
Mantiene 400/body y agrega charset utf-8; test de regresión. Pequeña tarea, buen ejemplo de no mezclar un fix cosmético con refactors.

## T-015 — webhook resiliente
Implementa DEC-019: 401/200/503. No toca HMAC ni atomicidad. Cierre: suite crece 39→50 y respuestas 503 no filtran IDs, referencias, importes, moneda ni mensajes internos.

## T-016 — carrito multítem

### Paso 1 — dominio/resumen
`src/cart.js`, POST /carrito/resumen, max 50 entradas antes de agrupar, duplicados agrupados, maxQuantity temporal 4 por SKU, backend calcula. Sin persistencia ni MP. Cierre: 129/129.

### Paso 2 — checkout multítem
`{items,customer,delivery}` + legacy sin mezcla. p_items y preference.items salen del mismo cálculo. RPC falla => no preference. Cierre: 158/158.

### Paso 3 — frontend/localStorage
lemont.cart guarda solo version/SKU/quantity; agregar/comprar ahora; edición y resumen backend. No se auto-vacía por redirect/retorno. Cierre: QA visual + 158/158.

### Paso 4 — regresión/documentación
Alinea README/REQUIREMENTS/DESIGN/SKILLS/SECURITY/DEC-021. Sin migración. DEC-022 queda explícitamente fuera.

## T-017 — idempotencia durable

### 17.1 infraestructura
Migración 007 y dominio UUID; inicialmente auditada pero aún no aplicada.

### 17.2 backend
Matching contra snapshot, UNIQUE, lease 30s, estados reserved/creating_preference/ready/unknown, recuperación MP por external_reference. Hallazgo SDK: Preference.get debía usar preferenceId. Cierre histórico: 345/345.

### 17.3 frontend
crypto.randomUUID + digest SHA-256 de intención + sessionStorage lemont.checkoutAttempt.v1. Mantiene UUID en fallos temporales y distingue 409. Cierre: 369/369.

### 17.4-A cutover compatible
RPC vieja 26 parámetros se conserva; v2 agrega attempt como parámetro 27. Reduce riesgo de rollback.

### 17.4 ejecución
Aplica 007, verifica SQL, deploya runtime, QA doble clic/retry/nueva intención/pago. Hallazgo real: default privileges dieron más permisos a service_role de lo esperado. Corrección manual + migración 008. Resultado final: mismo intento no duplica order/preference y READY+paid responde 409 sin efectos.

## T-018 — provider MiCorreo
ShippingService -> ShippingProvider -> MiCorreoProvider. Token Basic, cache, expires/JWT exp, margen, timeout, retry controlado 401. 178/178 y prueba real POST /token sin exponer secretos.

## T-019 — rates multítem
1–4 unidades; perfiles 300g/5x25x35 TEMPORAL/QA; rates normalizados; envío aún informativo. 211/211 + POST /rates real. No shipping/import.

## T-020 — cobrar shipping
Recotiza durante checkout, persiste snapshot, suma envío, agrega ítem Envío a MP. 409 si opción desaparece. Paid QA real validó checkout -> MP -> webhook -> paid. Perfiles seguían temporales.

## T-021 — agencia
listAgencies, endpoint público mínimo, browser manda code, backend revalida y snapshot. HOME no requiere agencia; AGENCY sí. No implementa import.

## T-022 — import post-pago durable

### T-022.2 infraestructura
Migración 009: una fila por order, ext_order_id estable, snapshot, estados, lease, RLS/grants; RPC v3 crea snapshot en transacción. Claim usa FOR UPDATE SKIP LOCKED. Migración 010 agrega paid+queue legacy-safe.

### T-022.3 provider/mapping
Construye payload desde snapshot, no recalcula. HOME domicilio; AGENCY code. Solo Classic; Express UNSUPPORTED_SERVICE. Éxito exige 2xx + createdAt válido.

### T-022.4 worker
Un claim por invocación; lease 60s; backoff 1/5/15; máximo 4 retries automáticos; clasificación explícita failed/retryable/unknown. Ambigüedad posterior a POST -> unknown.

### T-022.5 paid + queue
Pago sigue siendo autoritativo aunque no pueda encolarse shipping legacy. Si snapshot elegible existe, paid+queued comparte transacción. Una excepción logística no revierte el pago.

### T-022.6-A manual
CLI one-shot con doble consentimiento: --execute + variable exacta. Máximo una operación.

### T-022.6-B automático
Proceso Node separado, polling 60s después de completar, una fila/ciclo, sin overlap/drain. Cinco errores inesperados consecutivos => fail-stop. Shutdown espera operación activa hasta 30s.

### T-022.6-C aislamiento
Dockerfile.worker y servicio EasyPanel separado; sin puerto HTTP. Validado en producción.

### Cierre QA
HOME Classic validó paid+queued -> claim -> POST -> created. DEC-027 cubre unknown. DEC-028 deja post-import manual. La fuente aún registra pendientes comerciales como perfiles físicos reales y, según corte, AGENCY Classic E2E/orderNumber.
