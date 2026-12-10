---
title: 'Refactor sweep de la épica Correcciones históricas'
type: 'refactor'
ticket: '5'
created: '2026-12-10'
status: 'built'
baseline_revision: 'api 239a4d9, web 161933a'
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

**Problem:** la épica dejó copias: en la API, las tres correcciones repiten la búsqueda del compromiso propio, la regla del día pasado y cerrado y la justificación obligatoria; en la web, el campo de esa justificación está cuatro veces y el estilo de las opciones dos; en los e2e, el cierre de ayer cuatro. Ningún plan ni revisión dejó algo diferido.

**Approach:** dejar cada una en un solo sitio, sin cambiar comportamiento, textos ni contrato.

</frozen-after-approval>

## Implementation Notes

- API: `Correcciones::Historica`. Web: `CampoJustificacionCorreccion.vue`, `.opciones` en `app.css`, `completarAyer` y `cerrarAyer` en los fixtures.
- Verificado: RSpec 475, Vitest 141, Playwright 27, type-check y lint. El contrato no cambia.

## Verification

**Commands:**
- API: `bin/docker-test` -- verde.
- Web: `npm run type-check && npm run lint && npm run test:unit -- --run` -- verde.
- Web: `docker compose run --rm e2e` -- verde.

## Review Triage Log

Revisión propia del diff, sin hallazgos.
