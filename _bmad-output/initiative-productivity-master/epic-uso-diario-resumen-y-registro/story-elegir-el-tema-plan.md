---
title: 'Elegir el tema claro u oscuro'
type: 'feature'
ticket: '1'
created: '2026-12-10'
status: 'built'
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

**Problem:** la web sigue el tema del sistema operativo y no se puede cambiar.

**Approach:** un selector (sistema, claro, oscuro) en la barra y en el login que marca la raíz con `data-mode`, ya previsto en los tokens, y se recuerda en el navegador. Solo web.

</frozen-after-approval>

## Implementation Notes

- `src/tema.ts` y `SelectorTema.vue`; el tema se aplica en `main.ts` antes de montar.
- Verificado: Vitest 143, Playwright 28, type-check y lint.

## Review Triage Log

Revisión propia del diff, sin hallazgos.
