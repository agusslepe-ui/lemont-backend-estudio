# Tomo II — Historia completa de construcción

Este tomo estudia el backend como una secuencia de problemas y soluciones, no como una foto final.

## Etapa 1 — prototipo y reglas fundacionales

D-001 a D-008 fijaron el modelo: Checkout Pro; confirmación backend mediante Payment.get; external_reference; order pending antes de preference; precio backend; Supabase service role solo servidor; Express para UI/API; JavaScript/CommonJS.

## Etapa 2 — 24 de junio: cerrar agujeros P0

T-001/DEC-009 agregó firma HMAC. T-002 hizo obligatorio persistir antes de preference. T-003/DEC-010 volvió atómica pending->paid. T-004 convirtió variables faltantes en error de arranque. T-005 introdujo tests. T-006/DEC-012 versionó SQL, constraints, índices y RLS.

La enseñanza es que el prototipo primero demostraba el camino feliz; esta fase comenzó a demostrar qué debía ocurrir cuando algo fallaba o llegaba duplicado.

## Etapa 3 — 25/26 de junio: precisión y mantenibilidad

T-007/DEC-011 formalizó centavos y moneda. T-008 dejó Date.now como identidad. T-009 separó responsabilidades en src/. T-010/DEC-017 estructuró logs. T-011 retiró diagnóstico productivo. T-012/DEC-013 creó catálogo backend. T-013/DEC-016 documentó EasyPanel/staging/rollback. T-014 corrigió UTF-8.

## Etapa 4 — incidente real del webhook

La bitácora del 26/06 documenta una investigación importante: simulación del panel validaba HMAC pero notificaciones reales no. DEC-018 resolvió hacer verificación técnica + prueba productiva controlada. La causa documentada fue notification_url sin `?source_news=webhooks`, que producía notificaciones IPN en lugar del mecanismo Webhooks esperado. También se corrigió la prioridad entre init_point y sandbox_init_point.

Resultado documentado: compra real -> order pending -> webhook válido -> verificación -> paid.

## Etapa 5 — agosto: endurecimiento y modelo de datos

DEC-019/T-015 corrigió una sutileza: responder 200 a un fallo temporal le dice al proveedor “ya terminé”. La matriz pasó a 401 para firma inválida, 200 para resultados definitivos/idempotentes y 503 para fallos recuperables.

DEC-020 y migración 004 introdujeron order_items y RPC atómica. PostgreSQL pasó a generar external_reference y a crear order + items como unidad.

## Etapa 6 — septiembre: carrito multítem

DEC-021/T-016 se dividió deliberadamente en cuatro pasos: dominio/resumen; checkout multítem; frontend/localStorage; regresiones/documentación. Cada paso debía dejar suite verde antes del siguiente.

## Etapa 7 — idempotencia durable

DEC-022/T-017 atacó doble request, timeout y resultado ambiguo. Se creó checkoutAttemptId, tabla durable, estados y lease. El cutover preservó la RPC vieja y agregó v2. Durante QA se descubrieron privilegios efectivos demasiado amplios por default privileges; migración 008 hizo reproducible el hardening.

## Etapa 8 — shipping

DEC-023/T-018 abstrajo provider y autenticación. DEC-024/T-019 hizo rates multítem. DEC-025/T-020 incorporó envío al total. DEC-026/T-021 incorporó agencia autoritativa.

## Etapa 9 — post-pago durable

T-022 separó verdad financiera de efectos logísticos. Migración 009 creó outbox/snapshot y leases; 010 unió paid+queue de forma legacy-safe; worker procesó un claim por ciclo; proceso automático quedó aislado.

DEC-027 decidió que unknown no se reintenta ciegamente. DEC-028 dejó revisión, pago del envío, etiqueta y tracking manuales por diseño.

## Regla histórica

No “actualizar” mentalmente documentos viejos. Cada bloque es evidencia de lo que se sabía en esa fecha. Un pendiente de junio puede estar cerrado en septiembre.
