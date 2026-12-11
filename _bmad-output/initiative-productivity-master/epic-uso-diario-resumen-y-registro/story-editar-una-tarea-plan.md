---
title: 'Editar una tarea'
type: 'feature'
ticket: '2'
created: '2026-12-10'
status: 'built'
route: 'full'
route_source: 'auto'
risk: 'medium'
review: 'quick'
review_source: 'pinned'
lenses_ran: ['quick']
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** un título o una meta mal escritos no se pueden corregir, aunque editar tareas está en el alcance (RF-010).

**Approach:** `PATCH /tareas/:id` cambia título y meta de una tarea ACTIVA con `lock_version`; cada cambio queda en `tarea_ediciones`, de solo agregar (RF-012). Lo planificado en los compromisos no cambia (CA-DEC62-15). La unidad de la meta no cambia con cantidades registradas vigentes ni con un PENDIENTE que planifique una cantidad.

</frozen-after-approval>

## Implementation Notes

- Se amplió el supuesto de la épica: también bloquea un PENDIENTE con cantidad planificada, porque lo restante mezclaría unidades. Revisable.
- Enviar lo mismo no registra nada. El historial se guarda y todavía no se muestra.
- Verificado: RSpec 488, Vitest 145, Playwright 29, type-check y lint.

## Review Triage Log

Revisión propia del diff, sin hallazgos.
