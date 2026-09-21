# 00 — Mapa general

## Qué construimos

La fuente describe un ecommerce LEMONT con Node.js/CommonJS, Express 5, Supabase/PostgreSQL, Mercado Pago Checkout Pro, JavaScript vanilla y, posteriormente, MiCorreo.

Evolucionó desde una prueba mínima de una remera hasta un backend modular con carrito multítem, pedidos atómicos, webhook validado, shipping autoritativo, selección de sucursal, idempotencia durable y worker logístico.

## Capas

```text
UI public/
   ↓ HTTP
src/app.js              rutas y orquestación HTTP
   ↓
dominio                 cart, checkout, shipping
   ↓
repositorios/adaptadores orders, attempts, imports
   ↓
Supabase/PostgreSQL     persistencia + RPC

Mercado Pago = pagos
MiCorreo = tarifas, agencias, importación logística
```

## Archivos clave

`index.js` arranca; `src/app.js` compone Express; `config.js` configura; `catalog.js` define catálogo autoritativo; `cart.js` resuelve carrito; `checkoutInput.js` valida entrada; `checkoutFlow.js` coordina checkout; `orders.js` persiste; `payments.js` integra pagos; `webhookSignature.js` verifica firma; `shipping.js` contiene dominio logístico; `shippingProvider.js` define contrato; `micorreo.js` adapta MiCorreo; `checkoutAttempts.js` aporta idempotencia; `shippingImports.js` y `shippingImportWorker.js` implementan trabajo durable.

## Principios

Backend autoritativo; persistir antes de cobrar; dinero explícito; atomicidad; idempotencia; y fail-closed ante ambigüedad.

## Ejercicio

Dibujá de memoria compra y confirmación como dos flujos distintos. Señalá dónde viven la verdad comercial, financiera y logística.
