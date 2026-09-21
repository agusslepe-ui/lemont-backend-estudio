# 10 — Workers, outbox y reconciliación

Crear un envío es un efecto externo posterior al pago. T-022 separa confirmación financiera de ejecución logística.

```text
paid + shipping queued (transacción DB)
              ↓
        worker independiente
              ↓
          MiCorreo
```

La intención queda durable aunque el proceso caiga.

Estados documentados: not_requested, queued, processing, created, retryable, unknown, failed.

Un lease da propiedad temporal de una tarea a un worker.

Retryable significa que repetir es razonable. Unknown significa que el resultado externo es ambiguo. Si MiCorreo creó el envío pero la respuesta se perdió, repetir ciegamente puede duplicarlo.

DEC-027 adopta reconciliación conservadora. DEC-028 separa operación manual posterior: revisión, pago de envío, etiqueta y tracking.

## Ejercicio

MiCorreo crea un envío y la red se corta antes de responder. Explicá por qué no es un simple error reintentable.
