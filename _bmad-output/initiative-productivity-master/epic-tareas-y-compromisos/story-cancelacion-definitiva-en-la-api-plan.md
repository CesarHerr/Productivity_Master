---
title: 'Cancelación definitiva en la API'
type: 'feature'
ticket: '7'
created: '2026-12-09'
status: 'done'
baseline_revision: 'api 5d5e5d7'
route: 'full'
route_source: 'auto'
risk: 'high'
review: 'quick'
review_source: 'auto'
context: []
---

## Intent

**Problem:** una tarea con compromisos sin resolver no se puede dar por perdida: cancelar un compromiso no cancela la tarea (CA-DEC62-21) y el cierre del día exige resolver todo.

**Approach:** `Tareas::CancelarDefinitivamente` y `POST /api/v1/tareas/:id/cancelacion_definitiva` con `lock_version` de la tarea, `justificacion` y `resoluciones` (una por compromiso PENDIENTE). `Tareas::AplicarResoluciones` aplica las resoluciones reutilizando `Compromisos::Completar` y `Cancelar` y queda listo para la historia 9.

## Contract

Cuerpo: `{ lock_version, justificacion, resoluciones: [{ compromiso_id, lock_version, accion: CUMPLIR | CANCELAR, categoria?, explicacion? }] }`. 200 `{ tarea }`.

| Escenario | Resultado |
|---|---|
| Justificación ausente o en blanco | 422 `JUSTIFICACION_REQUERIDA`, nada cambia (CA-DEC62-22, CA-DEC65-07) |
| Falta la resolución de un PENDIENTE | 422 `RESOLUCIONES_FALTANTES` con `compromiso_ids` (CA-DEC62-28) |
| CANCELAR sin categoría o sin explicación | 422 `CATEGORIA_REQUERIDA` / `JUSTIFICACION_REQUERIDA` (CA-DEC65-10) |
| Acción desconocida, repetida o de un compromiso que no es PENDIENTE de la tarea | 422 `RESOLUCION_INVALIDA` |
| CUMPLIR en una jornada que no es ABIERTA | 422 `COMPROMISO_NO_COMPLETABLE`, todo revertido |
| Tarea no ACTIVA | 422 `TAREA_NO_CANCELABLE` |
| Versión de la tarea o de un compromiso vieja | 409 `CONFLICTO_VERSION`, todo revertido |
| Tarea ajena o inexistente | 404 |

## Decisions

- Bloqueo (AD-10): primero las jornadas de los PENDIENTES en orden de id, luego la tarea. Si tras bloquear aparece un PENDIENTE en una jornada no bloqueada, se responde 409 para reintentar.
- `Completar` y `Cancelar` ganan `bajo_lock:` (no bloquean otra vez); con él, `Cancelar` admite también jornadas SIN_ABRIR (decisión de la épica, 2026-12-06).
- La justificación de la tarea se guarda como `explicacion` de su transición, sin categoría; la transición lleva fecha y usuario (CA-DEC62-23).
- La web llega en la historia 8; la 9 reutiliza `AplicarResoluciones`.

## Verification

RSpec 186 ejemplos (22 de la operación, 11 de requests), rubocop, brakeman y contrato regenerado con solo adiciones. PR: api #13.
