# Fuentes y método

## Backend observado en solo lectura

`agusslepe-ui/checkout-mp-supabase-template`

## Fuentes primarias

- docs/DECISIONS.md: contexto, decisión, alternativas y consecuencias.
- docs/TASKS.md: objetivo, alcance, criterios, riesgos y resultado.
- docs/PROGRESS.md: cronología y evidencia de implementación/cierre.
- docs/CURRENT_CONTEXT.md y STATUS.md: estado posterior.
- docs/DESIGN.md: arquitectura.
- docs/SECURITY.md: riesgos/hardening.
- supabase/migrations/: reglas durables.
- src/: implementación.
- tests/: comportamiento verificable.

## Regla epistemológica

Si la fuente dice “motivo inferido”, esta enciclopedia no lo convierte en hecho. Si una decisión estaba pendiente en un corte, no se marca como implementada salvo evidencia posterior. Si dos documentos difieren por fecha, se conserva la cronología en lugar de fusionarlos silenciosamente.

## Qué significa completada

No todas las tareas cierran igual. Según la fuente, una tarea puede requerir código + tests, auditoría, SQL aplicado, deploy, QA manual o pago real. El expediente debe explicar el criterio concreto de cierre, no usar “completada” como etiqueta vacía.
