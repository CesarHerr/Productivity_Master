---
title: 'Refactor sweep'
type: 'refactor'
ticket: '5'
created: '2026-12-11'
status: 'built'
baseline_revision: 'web 9b958443ad6d5a6fa7318f2dc0cbd2b266527532'
route: 'oneshot'
route_source: 'auto'
risk: 'low'
review: 'quick'
review_source: 'pinned'
lenses_ran: ['quick']
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** al rechazarse un foco desde una fila de compromiso, el botón pulsado queda deshabilitado durante el envío y el foco del teclado se pierde (diferido en la 8.4).

**Approach:** devolver el foco del teclado al botón pulsado, como ya hace la tarjeta «¿Qué sigue?», y cerrar en `deferred-work.md` lo que la épica ya resolvió. Sin otros cambios de comportamiento.

</frozen-after-approval>

## Implementation Notes

Web: `ListaCompromisos.vue` devuelve el foco al botón del modo rechazado (con su `ref` el de «Libre»); el test de rechazo de `HoyView.spec.ts` cubre ambos modos y falla sin el arreglo. En `deferred-work.md` quedan marcadas como resueltas las dos entradas de la épica; el límite de zona sigue aceptado. Verificado: type-check, lint, `api:check`, Vitest 193, RSpec 578, Playwright 35 en Docker (chromium, 2 workers) y el foco del teclado en Chromium con una spec temporal.

## Review Triage Log

Pase 1 (lente quick): 2 hallazgos low.

| Hallazgo | Veredicto | Ruta | Evidencia / acción |
|---|---|---|---|
| En el caso «Libre» del test, `blur()` caía sobre un botón sin foco | low | patch | Ahora quita el foco del elemento que lo tenga. |
| Al elegir «Libre» en la fila, `aria-busy` marca «Pomodoro 25/5» | low | defer | Es real y viene de la 8.3; el intent excluye otros cambios. |
