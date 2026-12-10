---
title: 'Refactor sweep de la épica Descanso y regularización'
type: 'refactor'
ticket: '4'
created: '2026-12-10'
status: 'built'
baseline_revision: 'fe101c51dba96e861b54c542d23931f0afff6b97'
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

**Problem:** la épica dejó copias en la web: la preparación del ayer en los e2e (seis veces), los envoltorios `ocupado` de las jornadas anteriores en `HoyView.vue` (tres iguales) y la variable `cerrando` de `JornadasAnteriores.vue`, que ya cubre abrir, cerrar y declarar descanso. Ningún plan ni revisión dejó algo diferido; la API no tiene copias que limpiar.

**Approach:** dejar cada una en un solo sitio y con un nombre que diga lo que hace, sin cambiar comportamiento. No se tocan la API, el contrato, los textos, los otros envoltorios `ocupado` (anteriores a la épica) ni el hallazgo rechazado en la historia 3.

</frozen-after-approval>

## Implementation Notes

- Ruta corta: menos de 100 líneas. Implementado directamente, sin subagente de código (preferencia del PO). `baseline_revision` es la de la web.
- `prepararAyer` en `e2e/fixtures.ts` y `bloqueando` en `HoyView.vue`; `cerrando` pasa a `enCurso`.
- Verificado: RSpec 411, Vitest 133, Playwright 23, type-check y lint. La API y el contrato no cambian.

## Verification

**Commands:**
- Web: `npm run type-check && npm run lint && npm run test:unit -- --run` -- verde.
- Web: `docker compose run --rm e2e` -- verde.

## Review Triage Log

Pasada 1 (quick): sin hallazgos.
