# 12 — Integración futura con frontend

Este módulo fija el límite conceptual; no modifica proyectos.

Frontend: presentación, selección, carrito local, formularios y UX.

Backend autoritativo: SKU, precio, cantidad válida, subtotal, shipping vigente, total, order, preference, confirmación financiera y cola logística.

```text
Frontend -> SKU/cantidad -> Backend -> resumen
Frontend -> customer/delivery/opción -> Backend
Backend -> recotiza -> order -> preference -> Mercado Pago
Mercado Pago -> webhook -> Backend
```

No mover lógica sensible al navegador porque la UI nueva sea más sofisticada. La integración debe empezar por contratos HTTP y entorno de prueba.
