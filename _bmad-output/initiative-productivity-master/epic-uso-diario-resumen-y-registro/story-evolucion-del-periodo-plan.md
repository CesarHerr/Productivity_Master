---
title: 'Evolución del período en gráficos'
type: 'feature'
ticket: '4'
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

**Problem:** las cifras de una semana o un mes no muestran cómo se repartieron.

**Approach:** una tabla por día con una barra apilada de compromisos por resultado y otra de tiempo registrado, las mismas cifras en texto y un enlace a cada día. Solo web, sin librería de gráficos.

</frozen-after-approval>

## Implementation Notes

- Colores `--serie-1` a `--serie-4` en los tokens, validados contra las superficies de la app en claro y oscuro; en claro tres quedan bajo 3:1 de contraste, por eso cada cifra va en texto.
- Al mirar capturas se corrigió la disposición en teléfono de la barra superior, las cifras, la navegación y la tabla.

## Review Triage Log

Revisión propia del diff y de capturas en claro, oscuro y teléfono.
