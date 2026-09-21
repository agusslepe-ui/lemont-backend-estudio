# 09 — MiCorreo y shipping

T-018/DEC-023: autenticación y ShippingProvider. T-019/DEC-024: cotización multítem/perfiles. T-020/DEC-025: envío cobrado. T-021/DEC-026: agencia autoritativa. T-022: importación post-pago durable.

`shippingProvider.js` define contrato; `micorreo.js` implementa el proveedor; `shipping.js` mantiene dominio.

```text
dominio -> ShippingService -> ShippingProvider -> MiCorreoProvider -> API
```

El adaptador obtiene/cachea token y diferencia errores. El servidor deriva customerId privado, origen y perfiles; normaliza tarifas y agencias.

En checkout se recotiza: una tarifa mostrada antes puede cambiar. El navegador selecciona shippingOptionId, pero no dicta su precio.

Los perfiles TEMPORAL/QA históricos demuestran que un valor en código no necesariamente es una verdad comercial final.

## Ejercicio

¿Por qué se acepta un ID de opción desde UI pero se vuelve a resolver el precio en backend?
