# LEMONT Backend — Enciclopedia de estudio

Este repositorio existe para entender el backend real de LEMONT sin modificarlo.

Fuente de verdad estudiada: `agusslepe-ui/checkout-mp-supabase-template`.

La documentación de estudio se deriva de su código, migraciones, tests y documentación histórica. Cuando una fuente contiene un estado histórico luego superado, se conserva la cronología.

Regla de seguridad: nunca copiar secretos, tokens, claves service_role, credenciales de Mercado Pago/MiCorreo ni valores reales de .env.

## Método de estudio

Cada módulo responde: qué es; para qué lo necesitó LEMONT; dónde aparece; cómo circulan los datos; qué decisión se tomó; qué riesgo resolvió; qué deberías poder explicar; y qué ejercicio conviene hacer.

## Ruta

- [00 Mapa general](00-mapa-general/README.md)
- [01 Node y Express](01-node-express/README.md)
- [02 API REST](02-api-rest/README.md)
- [03 Supabase](03-supabase/README.md)
- [04 Pedidos y carrito](04-ordenes-carrito/README.md)
- [05 Mercado Pago](05-mercado-pago/README.md)
- [06 Webhooks y seguridad](06-webhooks-seguridad/README.md)
- [07 Testing y observabilidad](07-testing-observabilidad/README.md)
- [08 Deploy y operación](08-deploy-operacion/README.md)
- [09 Shipping y MiCorreo](09-shipping-micorreo/README.md)
- [10 Workers y reconciliación](10-workers-reconciliacion/README.md)
- [11 Cronología y decisiones](11-cronologia-decisiones/README.md)
- [12 Integración futura](12-integracion-frontend/README.md)
- [Glosario](GLOSARIO.md)
- [Progreso](PROGRESO_ESTUDIO.md)

## Flujo maestro

```text
Navegador
  -> Express
  -> validación + catálogo autoritativo
  -> shipping autoritativo
  -> PostgreSQL/Supabase: order pending + items
  -> Mercado Pago Checkout Pro
  -> webhook firmado
  -> Payment.get + invariantes
  -> pending -> paid atómico
  -> cola logística durable
  -> worker -> MiCorreo
```

El navegador propone una compra. El backend decide qué es válido. Mercado Pago informa; el backend verifica. La logística empieza después de establecer la verdad financiera.

## Tomos históricos detallados

- [Tomo II — Historia](TOMO-II-HISTORIA/README.md)
- [Tomo III — Decisiones D/DEC](TOMO-III-DECISIONES/README.md)
- [Tomo IV — Tareas T](TOMO-IV-TAREAS/README.md)
- [Tomo V — Migraciones](TOMO-V-MIGRACIONES/README.md)
- [Tomo VI — Prácticas](TOMO-VI-PRACTICA/README.md)
- [Fuentes y método](FUENTES_Y_METODO.md)
