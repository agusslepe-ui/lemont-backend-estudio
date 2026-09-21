# 06 — Webhooks, HMAC e idempotencia

Webhook = request servidor-a-servidor por un evento externo.

La defensa documentada combina HMAC (DEC-009), extracción controlada de ID, Payment.get, status approved, external_reference, comparación de importe/moneda persistidos, transición atómica pending -> paid (DEC-010) y política HTTP (DEC-019).

HMAC verifica firma; consultar Payment verifica el estado real en Mercado Pago. Son controles distintos.

Los reintentos no deben duplicar efectos. DEC-022/T-017 extiende idempotencia durable al propio checkout mediante intentos persistidos.

```text
evento recibido != pago confirmado
success page != pago confirmado
dato del cliente != pago confirmado
Payment.get + invariantes + transición válida = confirmación
```

Nunca copiar access token, webhook secret, service role o credenciales MiCorreo.

## Ejercicio

Imaginá un POST falso a /webhook. Enumerá qué barreras impiden que marque paid un pedido arbitrario.
