# Glosario

**API:** contrato de requests/responses.
**Atomicidad:** todo se confirma o todo se revierte.
**Back URL:** retorno de navegador; no confirma pago.
**Backend autoritativo:** servidor que decide verdad comercial.
**Checkout attempt:** identidad durable para idempotencia.
**Checkout Pro:** checkout alojado por Mercado Pago.
**External reference:** correlación interna con Mercado Pago.
**HMAC:** firma con secreto compartido.
**Idempotencia:** repetir intención no duplica efecto.
**Lease:** propiedad temporal de trabajo.
**Migration:** cambio versionado de esquema.
**Order:** compra durable iniciada.
**Order item:** línea histórica de una order.
**Outbox:** trabajo externo pendiente persistido.
**Payment:** entidad de pago de Mercado Pago.
**Pending:** pedido aún no confirmado pagado.
**Preference:** configuración de Checkout Pro.
**Provider:** abstracción de servicio externo.
**RLS:** Row Level Security.
**RPC:** función PostgreSQL invocable desde app.
**Service role:** credencial privilegiada solo backend.
**Shipping snapshot:** copia histórica de datos/tarifa.
**SKU:** identificador de variante comercial.
**Webhook:** request servidor-a-servidor por evento.
**Worker:** proceso que consume trabajo durable.
**Unknown:** resultado logístico ambiguo; no reintentar ciegamente.
