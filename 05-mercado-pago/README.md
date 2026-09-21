# 05 — Mercado Pago Checkout Pro

D-001 eligió Checkout Pro. Backend crea una preference con items, external_reference, notification_url y back_urls; Mercado Pago devuelve la URL de checkout.

Las credenciales privadas nunca pertenecen al frontend.

Success/failure/pending son navegación y UX, no prueba financiera. La confirmación ocurre por backend.

T-020/DEC-025 incorporó shipping al total autoritativo: backend recotiza y Mercado Pago recibe productos más envío.

## Modelo mental

```text
order LEMONT -> preference -> Checkout Pro
                         -> navegador vuelve por back_url
Mercado Pago -> webhook -> backend verifica Payment
```

## Ejercicio

¿Por qué success.html no puede convertir por sí sola una order en paid?
