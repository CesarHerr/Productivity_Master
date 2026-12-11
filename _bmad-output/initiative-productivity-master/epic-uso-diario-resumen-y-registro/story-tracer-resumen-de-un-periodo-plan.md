---
title: 'Tracer: resumen de un período'
type: 'feature'
ticket: '3'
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

**Problem:** para saber qué se hizo en una semana o un mes hay que abrir día por día (RF-034).

**Approach:** `GET /resumen?periodo=dia|semana|mes&fecha=` devuelve recuentos por estado, tiempo y cantidad por unidad, jornadas cerradas, de descanso y abiertas, y el detalle por día; `/resumen` lo muestra y el día y «Hoy» muestran su recuento (S-05). Sin porcentajes. Los compromisos cuentan en la fecha de su jornada y lo registrado en su fecha de ejecución (AD-4).

</frozen-after-approval>

## Implementation Notes

- La vista de un día ahora relee tras cada corrección, para que su recuento no quede viejo.
- Verificado: RSpec 495, Vitest 145, Playwright 30, type-check y lint.

## Review Triage Log

Revisión propia del diff, sin hallazgos.
