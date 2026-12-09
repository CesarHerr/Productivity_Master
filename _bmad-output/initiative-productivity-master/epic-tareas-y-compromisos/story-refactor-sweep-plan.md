---
title: 'Refactor sweep de la épica Tareas y compromisos'
type: 'refactor'
ticket: '10'
created: '2026-12-09'
status: 'in-review'
route: 'full'
risk: 'low'
review: 'quick'
context: []
---

## Intent

**Problem:** la 2.9 duplicó el bloque de bloqueo y transición de `CancelarDefinitivamente` en `Completar`, y quedó anotado para esta historia.

**Approach:** `Tareas::CierreConResoluciones` (api #18) concentra el procedimiento (AD-10: jornadas en orden de id, luego la tarea; resoluciones; transición). Cada operación solo valida su entrada y declara `estado_destino`, `codigo_rechazo`, `verbo` y `explicacion`. Sin cambios de comportamiento.

## Decisions

- Fuera de alcance, por cambiar comportamiento y no ser una limpieza: `Errores.justificacion!` con `strip` (acepta NBSP/U+3000) y exigir `lock_version` en cierre y reapertura de jornada. Siguen en `deferred-work.md`, a decisión del PO.
- La nota de `web/CLAUDE.md` sobre credenciales no se toca: es un archivo de contexto de agente.

## Verification

API: RSpec 267 y rubocop, igual que antes del cambio. La revisión con subagentes no se ejecutó.
