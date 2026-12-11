---
title: 'Refactor sweep'
type: 'refactor'
ticket: '6'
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

**Problem:** el registro dejó duplicado con el inicio de sesión y textos que aún dicen «único usuario».

**Approach:** concern `Cuentas` para ambos controladores; README, seed y `.env.example` al día. Sin cambios de comportamiento.

</frozen-after-approval>

## Review Triage Log

Revisión propia del diff. Los planes de la épica no dejaron trabajo diferido.
